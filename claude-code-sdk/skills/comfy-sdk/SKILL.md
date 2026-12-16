---
name: comfy-sdk
description: Build an app that generates images, video or audio through Comfy Router using the Comfy SDK (Python `comfy-sdk` or TypeScript `@comfyorg/sdk`). Use when a task mentions the Comfy SDK, Comfy Router, `models.run`, or adding generation to an app via api.comfy.org. Not for driving the `comfy` CLI, ComfyUI workflows or custom nodes (see the `comfy` skill).
---

# comfy-sdk — build with Comfy Router

Steering only. Model names, schemas, prices and default timeouts change:
discover them at run time (section 3) or read them off the installed SDK, and
never paste one from memory.

## 1. Pick the right client

- **Router** (partner models, `https://api.comfy.org`) is reached through the
  `models` namespace:
  - Python: `Comfy().models` (`AsyncComfy().models` for asyncio).
  - TypeScript: the **module-level** `comfy.models`, after `comfy.config({ credentials })`
    or with `COMFY_API_KEY` set. `new Comfy({ apiKey })` is the Comfy Cloud
    *workflow* client and has **no** `.models`.
- **Cloud** (`/api/v2/jobs`, run a ComfyUI workflow) is the class client in both SDKs.
- Both use the same `COMFY_API_KEY`. Hosts are separate: `COMFY_ROUTER_BASE_URL`
  redirects Router, `COMFY_BASE_URL` redirects Cloud. Leave both unset in production.

```python
from comfy_sdk import Comfy

client = Comfy()  # reads COMFY_API_KEY
result = client.models.run("<provider>/<model>", {<provider's native body>})
```

```ts
import { comfy } from "@comfyorg/sdk";

comfy.config({ credentials: process.env.COMFY_API_KEY });
const { kind, data, requestId } = await comfy.models.run("<provider>/<model>", {<native body>});
```

## 2. Credentials stay on the server

- The SDKs read `COMFY_API_KEY` from the **process environment**; neither loads a
  `.env` file. Your framework does that (`python-dotenv`, Next.js `.env.local`,
  etc.). An explicit `api_key=` / `credentials` argument always wins over the variable.
- Never expose the key to a browser bundle (no `NEXT_PUBLIC_` / `VITE_` prefix). Call
  Router from a server route and return the result to the page.
- Preflight before any paid call: list models (section 3). A `401` there means the
  key, not the model, is wrong.

## 3. Discover, then call

- `GET /v2/models` lists what the credential can run, with billing facts. Paginate
  with `next_cursor` while `has_more` is true; treat cursors as opaque.
- `GET /v2/models/{provider}/{model}/openapi.json` is that model's input/output schema.
  The second argument to `run` / `submit` is the provider's **native body**, forwarded
  unchanged, so build it from this schema, not from another provider's shape.
- TypeScript wraps both: `comfy.models.list()` walks the catalog and
  `comfy.models.schema(model)` fetches the document. In Python, if the installed
  `client.models` has no such helper, call the two routes on the Router host
  yourself with `Authorization: Bearer <COMFY_API_KEY>`.
- A model id is exactly two segments, `provider/model`.

## 4. `run`, `submit` or `subscribe`

- `run` blocks until the generation is finished. The wait is **server side**:
  Router holds the connection up to its own deadline, then answers
  `504 deadline_exceeded`. The SDK retries that with the same `Idempotency-Key`
  and `Retry-After`, collecting the running generation rather than starting a
  second one.
- `submit` returns a handle with a `request_id` at once. Use it in any web request
  handler, serverless function or job queue that cannot hold a connection for
  minutes. Collect later, even from another process, with
  `models.handle(model, request_id)` then `get()` / `status()` / `cancel()`.
- `subscribe` is submit + poll + collect with a progress callback. Its timeout is
  **client side only**; when it expires it makes one best-effort cancel. A
  generation already running at the partner completes and is billed regardless.
- There are no webhooks or push events: the status route is how you follow a
  request. `submit` / `handle` / `subscribe` need `comfy-sdk` / `@comfyorg/sdk`
  0.3.0 or newer.

## 5. Timeouts: units and what they bound

- Python `models.run(..., timeout=)` is **seconds** and defaults to the SDK's own
  run timeout, sized to Router's deadline. `Comfy(timeout=...)` sizes ordinary API
  calls and does **not** change the run default.
- TypeScript `{ timeoutMs }` is **milliseconds**; its default is longer than
  Router's deadline so a same-key collect still fits. Prefer an `AbortSignal` to
  `timeoutMs: null`.
- The exact defaults move between releases. Read them from the installed SDK
  (the `run` signature, `DEFAULT_RUN_TIMEOUT_MS`) instead of hard-coding a number.
- Do not set a run timeout below a realistic generation (tens of seconds to
  minutes). If your platform caps request duration (serverless, proxies), switch
  to `submit` instead of lowering the timeout.

## 6. Retries and idempotency are already handled

- Every `run` / `submit` mints an `Idempotency-Key` and reuses it for its own
  retries, so a retried attempt is charged at most once. Calling `run` again is a
  **new key and a new charge**: do not wrap it in your own retry loop.
- To retry one logical call across processes or restarts, pass
  `idempotency_key=` / `{ idempotencyKey }` yourself and keep the body identical;
  the same key with a different body is refused `409 invalid_input` (use a new key).

## 7. Errors: branch on the bucket

A Router error response carries Router's wire bucket (also the
`X-Comfy-Error-Type` header), but where you read it depends on the language and
the call:

- **Python**, every call: Router responses raise classes from
  `comfy_sdk.router_exceptions`, all descending from `RouterError`; read
  `exc.error_type`.
- **TypeScript `comfy.models.run`** (synchronous): throws `ComfyError` and its
  subclasses (`InsufficientCredits`, `Forbidden`, `Unauthorized`, `NotFound`),
  **not** `routerErrors.*`. Read `err.code`; there is no `errorType`, and
  `instanceof routerErrors.RouterError` is `false`.
- **TypeScript queued** (`submit` / `handle` / `subscribe`): a Router error
  response throws `routerErrors.*`, all descending from
  `routerErrors.RouterError`; read `err.errorType`.

Failures on the client side are **not** Router responses and carry no bucket:

- SDK-raised: a plain `ComfyError` (Python and TypeScript). An unreadable reply
  is `code` `invalid_response` in Python and on the TypeScript queued calls, but
  `unexpected_response` from TypeScript `comfy.models.run`. A TypeScript queued
  call exceeding `timeoutMs` is `request_timeout`.
- Transport: a dropped connection or read timeout surfaces as the HTTP library's
  own error once the SDK's retries are spent: `httpx.HTTPError` in Python, a
  native `TypeError` from `fetch` in TypeScript.
- Waits and cancellation: Python `subscribe` past its `timeout=` raises
  `TimeoutError` (a `run` past its `timeout=` is a transport read timeout).
  A TypeScript caller's own `AbortSignal` rethrows its abort reason unchanged
  (an `AbortError` by default).

So a TypeScript app needs a `ComfyError` catch on both paths, a
`routerErrors.RouterError` catch on the queued one, and a final catch for
transport errors and its own aborts; a Python app catches `RouterError`, then
`ComfyError`, `httpx.HTTPError` and `TimeoutError`.

- `insufficient_credits` (`402`): stop and tell the user to add credits. Never retry.
- `content_policy_violation`: do not resend the same prompt.
- `rate_limited` / `concurrency_limit_exceeded` (`429`): wait `Retry-After`, then
  resend. Python `run` does this for you. TypeScript does **not** retry a `429`;
  wait `err.retryAfter` seconds yourself, or tell the user to try again.
- `not_enabled` (`403`): the workspace is not on this model or route yet; terminal.
- `provider_timeout` vs `deadline_exceeded`: both `504`; the first is the partner,
  the second is Comfy's bound. The SDK retries the second with the same key.
- Keep a catch-all branch. An unrecognised bucket surfaces as the base class:
  `RouterError` in Python and for Router responses on the TypeScript queued path,
  `ComfyError` from TypeScript `run` and from SDK-raised client-side failures.
- A queued request can finish as `COMPLETED` **with** an `error_type`; `get()` raises
  the typed error, and the event iterator yields it as the last observation.

## 8. Results

- Python `run` returns the provider's payload as-is. TypeScript returns
  `{ kind, data, requestId }` (`kind` is `"json"` or `"binary"`; branch on it) and
  caps the buffered body (`maxBytes`).
- Asset URLs in a result are time-limited. Download or re-host what you want to
  keep before responding to the user; do not store a partner URL as a permanent link.

## 9. Unattended and scheduled runs

Comfy has no scheduler. A daily or recurring job is your own script, started by
cron, a CI schedule (GitHub Actions `on: schedule`) or your platform's job runner.

- Put `COMFY_API_KEY` in the scheduler's secret store, never in the repository.
  Expose it only to the scheduled job (or its environment), never print it, and
  do not let other triggers on the same workflow (for example
  `pull_request_target`) run untrusted code with it.
- Use one idempotency key per scheduled slot and per generation in that slot
  (for example `daily-cover-2026-12-06-hero`), and keep that call's body
  identical. Take the date from the slot in a fixed time zone, not from the clock
  when the job starts: schedulers start late, and a late run that crosses
  midnight would otherwise get a new key and a new charge.
- A same-key call protects against a duplicate fire only while the server still
  holds the key and the result, which is a limited time (see the Router docs for
  the current window). It prevents a second charge, not a second run of your own
  steps. A marker written after success is not enough on its own: two
  overlapping fires can both see no marker, and a crash between publishing and
  writing it repeats the publish. Stop fires overlapping (for example a CI
  `concurrency` group per schedule), and make the publish itself idempotent per
  slot and generation (the destination's idempotency key, or an upsert keyed by
  slot id plus generation name, so a slot's hero does not overwrite its
  thumbnail). An overlap guard can drop a waiting fire (a GitHub Actions
  concurrency group keeps one pending run and cancels the older one), so have
  each run also handle any earlier slot that has no marker yet, not only its own.
- Record each submission before relying on that catch-up, per slot AND per
  generation (a slot's hero and thumbnail are two records). Just BEFORE calling
  `submit`, save an attempt record (slot id, generation name, model id, key,
  start time) durably, apart from the success marker; when `submit` returns,
  add the `request_id` to that same record. A crash between the two leaves an
  attempt with no `request_id`: retry it with the SAME key only while its start
  time is inside the server's key retention window (the server answers with the
  first submission, not a new charge); past it, the attempt needs an operator.
  Catch-up works generation by generation: collect one that has a saved
  `request_id` (with its saved model id, not whatever the name resolves to
  today), submit one that has no record, and never submit a new generation for
  one whose first attempt is older than the retention window. Also record a
  generation that ended in a terminal error, and have catch-up skip it, so a
  cleared alert does not replay the same stored failure.
- To re-run a slot on purpose after a terminal failure, use a fresh key (add an
  attempt suffix). The same key returns the stored failure, and the same key with
  a corrected body is refused `409 invalid_input` (section 6). Never mint a new
  key automatically in response to that `409`.
- If the runner caps how long a job may take, `submit`, then save the
  `request_id`, the model id, the slot id and the generation name to durable storage outside the runner (CI
  runners are wiped). Collect with `models.handle(model, request_id)` from a
  separate collector job, not from the next slot: finished results and asset
  URLs are kept only for a limited time (sections 4, 8). Schedule the collector
  on a fixed interval shorter than the shortest result-URL lifetime of the
  models you use (see the Router docs; for example every 10 minutes) that repeats while
  any saved `request_id` remains, so a request still running at one collector
  run is picked up by the next. Keep each collector run bounded, because a
  generation can outlast it: call `status()` (one poll, no waiting) and call
  `get()` only once it reports `COMPLETED` (Python: `is_completed`; TypeScript:
  `completed`, or `status === "COMPLETED"`). While it is still queued or
  running, leave the saved `request_id` and model id in place and end the run.
  After a successful `get()`, download and publish the output to durable
  storage (the slot and generation name are the publish key), write that
  generation's success marker, and only then delete the saved entry; a CI
  runner's local copy is wiped with the runner. On a terminal error, alert,
  record the terminal outcome, and only then delete the entry rather than
  retrying. A crash between steps then leaves a record catch-up can read, never
  a generation with neither marker nor `request_id`. `get()` waits for
  completion, so calling it early lets the runner kill the job before the paid
  result is downloaded.
- Download outputs inside the collecting job. Result URLs expire (section 8).
- Nobody is watching, so send terminal errors to an alert and stop: `401`,
  `403` (`not_enabled`, or a plan the account does not have),
  `insufficient_credits`, `content_policy_violation`, and a `409 invalid_input`
  from a body that changed under a slot key. Do not loop on them. A stopped run
  is fired again at the next slot, so after a terminal error disable the
  schedule or save an alert flag that later runs check before submitting.

## 10. Before the first generation

1. Key read server side; `GET /v2/models` succeeds.
2. Model chosen from that list; body built from its `openapi.json`.
3. `run` only where the process can wait minutes; otherwise `submit`.
4. Timeout in the right unit, or left at the default.
5. `insufficient_credits` surfaced to the user, not retried.

## Read next

- Quickstart: https://docs.comfy.org/development/comfy-router/quickstart
- Queued delivery: https://docs.comfy.org/development/comfy-router/queue
- Error buckets: https://docs.comfy.org/development/comfy-router/reference#error-buckets
- SDK READMEs: https://github.com/Comfy-Org/comfy-python-sdk and
  https://github.com/Comfy-Org/comfy-typescript-sdk
