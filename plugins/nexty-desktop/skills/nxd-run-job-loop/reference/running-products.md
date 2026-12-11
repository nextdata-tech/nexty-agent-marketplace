# Running built products in the background

## Contents

- [When this applies](#when-this-applies)
- [List built and running products](#list-built-and-running-products)
- [Run a product](#run-a-product)
- [Stop a product](#stop-a-product)
- [Tell the user it keeps running](#tell-the-user-it-keeps-running)
- [Refusal codes](#refusal-codes)

A built product can run again on fresh data without being built again. Nexty
Desktop runs it in a background process that is not tied to this conversation.
Running and serving are separate: a run publishes a new release, and an endpoint
from `resume_data_product` answers from the newest release on its next request.

## When this applies

Use this page when the user asks to run a built product again as it is, keep it
running, stop or pause it, or asks which products are running. A refresh with
new source data, or any change to the product, is not this page: it is
[workflow-v2.md § Refresh in place](workflow-v2.md#refresh-in-place), a
recapture of the same workflow that validates before it runs. Use it only when the connected Desktop lists `run_data_product` and
`stop_data_product`. Without them, say that this Desktop cannot run products
in the background, and for new data follow
[Refresh in place](workflow-v2.md#refresh-in-place). Never reset or remove a
published workflow to imitate a run.

A product that is not built yet goes through the job loop first. Running is not
a build: it never re-validates, and it refuses a product whose code, models or
spec changed since it was validated.

## List built and running products

Call `list_data_products`. Each entry carries `run_state`:

| `run_state.status` | Say |
|---|---|
| `idle` | Built and not running. `last_run` says how the last background run ended, if there was one. |
| `starting` | A run was requested and is about to start. |
| `running` | A run is in flight. |
| `background` | Kept running: it waits for its own triggers (its schedule), and runs whenever they fire. |
| `failed` | The last request failed; `run_state.failure` says why. A product kept running stops after three failed runs in a row. |

"Which products are running" means the entries whose status is `starting`,
`running` or `background`. Report them by
their product name and status, never by internal ids alone.

`run_state` covers background runs only. A build still in progress shows in
`inspect_workflow` and `inspect_run`, as before.

## Run a product

1. Call `run_data_product` with `workflow` exactly as `list_data_products`
   reports it. It returns at once.
2. Read `list_data_products` again for that product's `run_state`:
   - A product without a schedule runs once: `starting`, then `running`, then
     `idle` with `last_run.outcome: published` (or `failed` with the reason).
   - A product built with a schedule, or with a trigger on another product it
     reads, is kept running: its status settles to `background`. It runs
     whenever its schedule or trigger fires, not now. For two chained
     products, start both: the downstream only refreshes while it is running.
     `run_data_product` only honours a schedule the product was built with: it
     never adds one. A product built without one runs once, and giving it a
     schedule is a change to the product, not a run request.
3. Calling it again for a product that is already running or kept running
   starts nothing new. Do not call it in a loop.

Wait for a run-once product the same way as for a build: keep reading
`list_data_products` in this turn until it is `idle` or `failed`, and never
start a timer and end the turn. Once it is published, an endpoint already
resumed answers from the new release; show the new release as Step 4a says
(inline card, or `nxd-render-static-artifact`) before quoting figures from it.

## Stop a product

Call `stop_data_product` with the `workflow` id. It cancels the run in flight,
removes a run still waiting to start, and stops a product kept running in the
background. It is safe to repeat and safe when nothing is running. `stopped`
says whether anything was cancelled or removed; `was_running` whether a run in
flight was cancelled or a kept-running product was stopped. A cancelled run
publishes nothing, so the previous release stays current and can still be
queried.

Stopping is not retiring. To delete a product, follow
[workflow-v2.md § Retire a product](workflow-v2.md#retire-a-product).

## Tell the user it keeps running

When `run_data_product` keeps a product running (status `background`), tell the
user, once, in plain words:

- it keeps running in the background after this conversation closes and after
  Claude quits, whenever its schedule fires;
- it stops only when they ask to stop it (`stop_data_product`), when the product
  is removed or reset, or after three failed runs in a row;
- if the computer restarts or Desktop's background process stops, it does not
  start again by itself: list it, and run it again if they want it back;
- each run publishes a new release, so the figures they query can change
  between questions.

Say it again only if they ask. Do not repeat it for a product that runs once.

## Refusal codes

Refusals carry `code` and `retryable`:

| Code | Meaning and next step |
|---|---|
| `run/requires_validation` | Not built, or its code changed since it was validated. Build it again through workflow-v2. |
| `run/requires_session` | It was validated with credentials from the environment. Build it again with credentials connected in Desktop. |
| `run/mapper_not_supported` | Products with an AI scoring step cannot run in the background yet. |
| `run/capacity_reached` | Eight products are already kept running. Ask which one to stop. |
| `workflow/unsupported_rebuild` | A run is already open. Wait for it. |
| `run/runtime_unavailable`, `run/runtime_version_mismatch` | Retryable. Try once more; if it persists, say Desktop's background runtime is not available. |
