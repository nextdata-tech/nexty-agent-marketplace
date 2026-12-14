# Explicit custom contracts in desktop closures

## Contents

- What belongs in a custom contract
- CSV-first support boundary
- Generated layout and public DSL wiring
- Verification scripts
- Preflight checks

## What belongs in a custom contract

The active `dp-blueprint.md` is v3 prose-first Markdown. A user expresses guarantees
as natural-language **Expectations** under an Input and **Promises** under an
Output; there is no user-authored `Contracts`, `Delivery`, or standalone policy
payload. The compiler derives the internal contract inventory from those
expectations and promises. The v3 lock records that inventory and the self-check
compares it with actual `spec.py` wiring.

The settled handoff carries what generation needs:

| handoff value | what it decides here |
|---|---|
| `name` | the verifier filename under `contracts/` |
| `model` | which model the verifier reads |
| `phase` | whether the verifier runs before or after the transform |
| `guarantee` | the user's words; the contract's `.description(...)` |
| `rule` | the executable body |
| `fields` | which columns the rule reads |

The handoff must state the attachment point and phase. The extraction layer may
derive those fields from the prose, but must show the interpretation in the
echo-back and ask an Open Question when the attachment is ambiguous. An input
expectation and an output promise must be attached at the phase stated in the
approved proposal.

Custom contracts are executable positive checks, not a vocabulary for absence
or redaction rules. Every name in `fields` must be a non-empty column declared
by the contract's `model`; an excluded or redacted column must therefore never
be represented by a contract whose fields point at that column, and an empty
`fields` list is not a valid workaround. Express that requirement by leaving
the sensitive field out of the approved model and output schema, then prove
the absence across the required physical and governed surfaces in the
scenario evidence. If a contract refers to a field that is not declared by
its model, admission should fail and the proposal must be regenerated without
that field rather than patched or retried with the same payload.

**A contract never replaces a Step-3b assert.** They check different things: a
contract checks what the user guaranteed about a value, an assert checks the
source-vs-derived relationship, which no verifier can see. Dropping an assert
because a contract covers the same column removes the only check that would
catch a wrong derivation. Contract names are unique across **both** sections —
the name selects the verifier filename, so a collision silently overwrites.

**Authority is settled in the handoff.** A type, nullability, key or enum
inferred from profiling is a real constraint but is **not** a custom contract:
it belongs in the model and an ordinary `.promise(model)`. Do not promote one
into `contracts/` — that relabels your own inference as the user's guarantee.

**Source drift must fail through a named contract.** A transform that raises on a
missing field or an unexpected enum or stage value surfaces no named failure:
validation reports `validation/scratch_transform_failed` with empty stderr and no
`failed_contracts`, so nobody can say what changed. Required fields and accepted
enum or stage values the user declared belong in an Input expectation (CSV inputs,
before the transform) or an Output promise (after it; the only option for an API
source), whose verifier names each drift in `VerifyResult.context`, for example
`unexpected_stage_values: ["verbal_commit"]` and `unexpected_stage_count: 1`
(shape it as described in "Shape `VerifyResult.context` so it survives" below). An Output promise only runs
after the transform, so the transform must land the drift rather than raise: map a
missing declared field to null and pass an undeclared enum or stage value through
unchanged, so the promise fails and names it. A promise on top of a transform that
still raises (including an implicit `KeyError` from `row["amount"]`) reproduces the
empty `scratch_transform_failed`.
This holds even when the plan says an unexpected value "fails the build": the
blocking promise is what fails it, so the transform never rejects the value itself.
Landing a null only works when the column's type is pinned: give every declared
column an explicit dlt type hint
([derived-models.md](derived-models.md#a-column-that-is-all-none-is-dropped-not-landed-as-nulls)).
Unpinned, a column that is null in every row is dropped, and the run fails at load
on the missing column before any promise runs. That failure also reaches you only
as an unexplained transform failure, so pin the types before the first validation.

A rename the transform maps to null instead of raising is the quieter failure: with
`item.get("amount")` after `amount` became `deal_value`, every current row lands
null, the model is nullable, and nothing the user declared is violated, so the drift
is found only after all-null totals are published. A field that a published measure
or governed output depends on must not land null for every row: propose a named
Promise under that Output in `dp-blueprint.md` (fresh approval, like any other drift
Promise) that fails when it is null across all current rows, unless the blueprint
records all-null as an accepted state. Never add it to the closure alone. Have the transform also land a bounded diagnostic of
the unmapped source key names (in the fixed model below) (names only, never values or PII) so the promise's
`context` names both the missing field and the unseen ones, for example
`null_field_count: 1` and `unmapped_source_keys: ["deal_value"]`, with any prose
under `detail`. Land each unmapped key's observed kind of value (`bool` first, since a Python
bool is also an int; then `number` for any int, float or `Decimal`, and for a decimal
string your precision hook wrote, so mixed values stay one entry; `string`, `dict`,
`list`; a `null` counts toward the row count but not the kind, so `deal_value:number:6`
when one of six is null)
and the number of current rows it appears on as identifiers too, with the current row count, for
example `unmapped_key_shapes: ["deal_value:number:6", "champion:dict:2"]` and
`current_row_count: 6`, so a rename candidate can be told apart from an unrelated
new field without a shell.

**Drift diagnostics go in one fixed table, copied verbatim.** An output promise
is its own `script(...)` and reads only landed tables, and on this runtime every
landed model is published, so for an API source (which has no custom input
expectation here) the transform must land the diagnostics for the promise to read
them. Land them in exactly this model and nothing else: no other diagnostics table,
column, metric or view, and no bespoke wording. Declare it as an optional
`.model(source_diagnostics)` in `spec.py`, list it in both `PHYSICAL_MODELS` and
`OPTIONAL_EMPTY_MODELS` (when nothing drifted it has no rows, so no table), and copy
this block and its descriptions verbatim into `models.py` and, as one Output line
("`source_diagnostics`: fixed drift diagnostics, see custom-contracts.md"), into the
blueprint. Current Nexty Desktop publishes the absent table as an empty one, so a
query on it returns no rows. Its only role is a bare `primary_key()`, so the whole model is absent from
`describe_models` and answers no user question. Self-check therefore reports
`struct.key_not_groupable` and `struct.model_not_queryable` for it; both are expected
here, so never add a dimension, metric or view to clear them:

```python
source_diagnostics = (
    semantic_model("source_diagnostics")
    .description(
        "Fixed drift diagnostics for the output promises. One row per source key "
        "the transform did not map. Not for analysis."
    )
    .schema(
        {
            "key_name": field(string(), primary_key(),
                description="A source key the transform did not map. Names only."),
            "value_kind": field(string(),
                description="bool, number, string, dict or list; empty when every value is null."),
            "row_count": field(int64(),
                description="Current rows on which the key is present, nulls included."),
            "current_row_count": field(int64(),
                description="Current rows in this run; the same on every row."),
        }
    )
)
```

The promise reads it through `output.full_table_name("source_diagnostics")` and
puts what it finds in its failure `VerifyResult.context` as above. On a run without
drift the table does not exist: check `duckdb_tables()` first and treat an absent
table as zero unmapped keys, never as an error. The table holds
key names, kinds and counts only, never values or PII. A passing validation reports
nothing about it. If a review or self-check finding concerns this model's fixed
wording, roles or queryability, answer that the model is prescribed here verbatim
and is not a plan change. For a CSV input, an
input expectation can diff the header instead, and no diagnostics model is needed.

A promise that fails with only a count, naming no field, cannot be acted on: write
one check per field within that promise's verifier (or include per-field null counts
in the failure context) so the failure names the field. This keeps the promise's id
and fields unchanged; splitting it into several promises changes the approved
contract inventory. A revised transform is re-derived from the live source, not
copied from the earlier version.

If a guarantee is missing a threshold, accepted set, time zone, tolerance or
reconciliation population, that gap belongs back in the spec as an **Open
Questions** entry, not filled in here. Do not work around it by choosing a
number at codegen time.

## CSV-first support boundary

The local desktop runtime supports executable **custom input expectations only for a declared
CSV source-aligned input**. Every desktop source-aligned input — custom or not
— must use `.source(_csv)`, where `_csv` binds exactly to
`/infra-profile/desktop-local#/services/csv-source`. That unlabeled service
uses `nxd:local/file/storage:0.1.0` and is also the transform secret via
`.secrets([_csv])`. Labeled CSV services are supported only as transform
secrets on this runtime; do not bind one through `.input(...).source(...)`.

The input expectation receives `LocalFileInput` and runs **before** the DLT
transform. It reads only the models its input declares from the pinned export.
DLT separately loads that same export during the transform; a verifier does
not receive a DLT loader or connection context.

For a true database or API source, do not pretend the same local runtime can
run a custom input expectation. Explain that input custom verification is not
supported on the CSV-first desktop path and stop the current approved inventory.
Do not omit its verifier or offer a live API-to-CSV workaround. A change to the
phase or guarantee requires an explicit recorded scope decision, amended proposal,
fresh prepare and fresh consent; a supported output promise is not a mechanical
substitute for a pre-transform guarantee. A different source scope is permitted
only after an independent user request. Never emit a decorative script that is
not wired to an input.

An output promise may be generated for another connector only when the actual
output storage and contract compute context are known to support the verifier.
That runtime dependency is a ruling: land it as a `## decisions` row in the
spec, with `provenance: agent_authored`, so it travels as reviewable data.
Otherwise explain the gap rather than claiming the promise will execute.

## Generated layout and public DSL wiring

Add one script per contract the spec declares — no more, no fewer:

```
contracts/
├── expectations/
│   └── accepted-currency.py       # exactly one CSV input verifier
└── promises/
    └── order-total-reconciles.py  # exactly one DuckDB output verifier
```

Do not create a `contracts/` directory, placeholder script, or empty
`__init__.py` without an explicit custom contract. A `script(...)` executes the
whole file and the custom name does not select one function, so sharing one
phase-wide script can run unrelated checks. Do not duplicate the ordinary
schema promises: every physical output model still keeps `.promise(model)`.

For a CSV input, define `_csv` and `_compute` once in `spec.py`:

```python
from nxd.spec import custom

_csv = "/infra-profile/desktop-local#/services/csv-source"
_compute = "/infra-profile/desktop-local#/services/python-compute"
```

The transform explicitly uses one host-owned trigger:

```python
.transform(
    script("transform/main.py")
    .compute(_compute)
    .secrets([_csv])
    .when(simple_sensor(startup=False, when="any"))
)
```

When the approved plan asks for a schedule or a refresh on an upstream
product's publish, use that condition in place of `simple_sensor(...)`, as
[local-upstream-products.md](local-upstream-products.md#running-on-a-schedule-or-on-the-upstreams-publish)
shows. Do not write both: a condition always replaces the sensor.

Attach an input expectation to the declared source-aligned CSV input before
the transform. Attach an output promise to the DuckDB output after the
transform, while keeping its schema promise:

```python
.input(
    "orders-source",
    source_aligned_input()
    .source(_csv)
    .config({"model_paths": {"orders": "orders/orders.csv"}})
    .expectation(
        custom("accepted-currency")
        .description("User-stated: currency must be EUR or USD.")
        .model(orders)
        .verify(script("contracts/expectations/accepted-currency.py").compute(_compute))
    ),
)
.output(
    data_product_output()
    .promise(orders)
    .promise(
        custom("order-total-reconciles")
        .description("User-stated: output line totals reconcile to order totals.")
        .model(orders)
        .verify(script("contracts/promises/order-total-reconciles.py").compute(_compute))
    )
    .port("duckdb", storage(_duckdb))
)
```

`compute()` is called on the `script(...)` verifier spec, inside
`verify(...)`; `custom(...).verify(...).compute(...)` is not a valid chain.
Use each name exactly once across input expectations and output promises.

The profile declares:

```yaml
- name: csv-source
  driver: nxd:local/file/storage:0.1.0
  attributes: []
```

Keep `csv-source-path` relative. It selects the pinned export root; it is not
a secret value and no absolute host path may enter the closure.
Each CSV source-aligned input also declares `model_paths` relative to that
root, one exact `model: model/model.csv` mapping per attached model. Do not
scan a root directory or hard-code a path inside a verifier. Keep the model
name, the `data/<model>/` folder and the CSV file stem identical, as in
`orders/orders.csv`, and call `path_for` with that name. Observed failure: a
model named `events` over `events/subscription_events.csv` failed every
validation with `Invalid model name 'events'. Available:
['subscription_events']` and nothing published, so the name `path_for` accepted
was the CSV file stem, not the name chosen in the mapping.

## Verification scripts

Verifier entrypoints must be synchronous `def` functions. The desktop runtime does not await
an `async def` verifier, so the closure self-check rejects coroutine entrypoints.

Each script has exactly one `@data_product.on_verify()` verifier and ends with
`if __name__ == "__main__": data_product.verify()`. It must be parseable and
has one small `verify` function for its named custom contract; make its
diagnostics name the contract, model, and observed/expected values.

Use concrete runtime contexts. **Every context and result type comes from the
one module** — there is no `nxd.core.contract`, and importing it is the natural
guess that fails at verification time, after the transform has already run:

```python
from nxd import data_product
from nxd.core.context import (
    DuckDbOutput,        # output promise context
    LocalFileInput,      # CSV input expectation context
    VerifyResult,
    VerifyResultEnum,
)
```

A CSV expectation takes `LocalFileInput`, reads only `source.path_for("model")`
with `csv.DictReader`. Input expectations run before the transform, and an
input expectation's `path_for` takes only a model the input itself declares
(see the `model_paths` paragraph above for how to name it). A model the
transform produces is not available there and raises `ValueError`, so checks on
transform outputs belong in output promises. An output promise takes
`DuckDbOutput`, resolves its table through `output.full_table_name("model")`,
and opens `output.path` read-only with `duckdb`. Resolve **every** table that way, including a second one the check
joins to — never spell a table name as a literal.

`VerifyResult`'s second argument is `context: Optional[dict[str, Any]]` — a
**dict, not a message string**. A string is accepted by Python and reaches a
reviewer as an unreadable blob, so make it structured and make it name the
observed-vs-expected values:

```python
    if rows:
        return VerifyResult(
            VerifyResultEnum.FAILED,
            {
                "contract": "order-total-reconciles",
                "model": "orders",
                "detail": "output line totals do not reconcile to order totals",
                "observed_offending_rows": len(rows),
                "expected_offending_rows": 0,
                "offending_order_ids": [str(order_id) for order_id, *_ in rows[:3]],
            },
        )
    return VerifyResult(
        VerifyResultEnum.PASS,
        {"contract": "order-total-reconciles", "model": "orders",
         "observed_offending_rows": 0},
    )
```

**Shape `VerifyResult.context` so it survives.** The agent sees a failed custom
contract's context in `failed_contracts[].context`, but only after a fail-closed
filter. Every `FAILED` (and `WARNING`) context MUST carry `contract`, set to
exactly the name passed to `custom("...")`, and `model`, set to the model it
checks, both identifier-shaped. Without them the supervisor drops the whole
failure: the agent then sees only an unexplained
`validation/scratch_transform_failed` with no `failed_contracts`. These two keys
identify the failure; they do not carry the finding. `column` is optional, and
`sample(s)`, `example(s)`, `row(s)`, `value(s)`, `data` and `record(s)` are
skipped, so the finding goes in other identifier-valued keys plus `detail`. Put
prose only under the keys `detail`, `message` or `reason`. Any
finding key must be identifier-shaped (ASCII letters, digits and `_ . : -`, at most
128 bytes), and its value must be a number, a boolean, an identifier string (same
characters, no spaces, no `=`) or a flat list of those with at most 20 items.
Nested dicts, dicts inside lists, and strings with spaces or `=` (such as
`stage=count`, e.g. `verbal_commit=1`) are dropped silently, so the failure then
reaches the agent without the detail you meant to give it. Report drift as
separate identifier-valued keys:
`unexpected_stage_values: ["verbal_commit"]`, `unexpected_stage_count: 1`,
`unmapped_source_keys: ["deal_value"]`, and put any explanation in `detail`.

**A stronger enforcement keeps the failure readable.** A rule that only accepts
values from an allowed set is checked by a verifier whose `FAILED` or `WARNING`
context names the offending values and their counts. When a review says that
rule is not enforced where the plan says it is, strengthen the check or add a
matching stop in the transform, but never swap the readable check for a silent
stop: a bare `raise` reaches the user as an opaque `RuntimeError` with nothing to
decide on. A stop in the transform raises with the same offending values and
counts in its message, and the verifier stays.

**Write an allowed-set check in one shape.** One read-only query selects the
offending values with their counts, a missing value included, and one `if` on
that result returns the verdict. Do not pre-check the schema, seed the result
with an empty default, or combine it with another count in the same test. To
turn a `FAILED` rule into a provisional `WARNING`, change only the verdict and
`detail`; keep the query and the branch. Return the verdict literally in that
branch, never through a variable: a sub-case that must still fail (every row
missing the value, say) gets its own earlier `if` returning `FAILED`:

```python
"""Output promise: every order's status is on the official list."""

import duckdb

from nxd import data_product
from nxd.core.context import DuckDbOutput, VerifyResult, VerifyResultEnum

CONTRACT = "status_in_official_list"
MODEL = "orders"
ALLOWED = ("pending", "paid", "shipped", "cancelled")


@data_product.on_verify()
def verify(output: DuckDbOutput) -> VerifyResult:
    table = output.full_table_name(MODEL)
    placeholders = ", ".join("?" for _ in ALLOWED)
    con = duckdb.connect(output.path, read_only=True)
    try:
        offending = con.execute(
            f"SELECT status, COUNT(*) FROM {table} "
            f"WHERE status IS NULL OR status NOT IN ({placeholders}) "
            f"GROUP BY status ORDER BY status",
            list(ALLOWED),
        ).fetchall()
    finally:
        con.close()
    if offending:
        return VerifyResult(
            VerifyResultEnum.FAILED,
            {
                "contract": CONTRACT,
                "model": MODEL,
                "detail": "rows carry a status outside the official list",
                "unexpected_status_values": [str(status) for status, _ in offending][:20],
                "unexpected_status_count": sum(int(count) for _, count in offending),
            },
        )
    return VerifyResult(VerifyResultEnum.PASS, {"contract": CONTRACT, "model": MODEL})
```

The current enum values are `PASS`, `WARNING`, and `FAILED`; use `FAILED` for a
broken user guarantee. A bare `pass`, `...`, or unconditional PASS is a
decorative verifier and fails preflight.

**Write the predicate against the landed types, not the authored ones.** A
column whose CSV carries an empty cell lands as `VARCHAR`, so `TRIM()` on a
column dlt typed as `TIMESTAMP`, or `upper_bound + 1` on one it typed as
`VARCHAR`, fails with a DuckDB binder error at verification time rather than a
failed promise. Cast the reference model's numeric columns in the transform (see
[derived-models.md](derived-models.md) § "Reading the sources yourself") so the
landed type matches what `models.py` declares, and the verifier's SQL can be
written plainly.

**Verify against an independent witness, one verifier per promised output.**
Every output the approved blueprint promises gets its own verifier. When two
outputs make parallel promises (for example unmatched rows on each side of a
join), write one verifier for each and never assume one covers the other. A
verifier that only checks a landed row against its own columns (`cpa_cents`
against the same row's `spend_cents / conversions`, or a diagnostics row's
rate against its own counts) restates the transform's arithmetic and cannot
catch a wrong total. Recompute the promised figure from a second landed table
that sits closer to the source: re-aggregate the base or pair models with
`GROUP BY` and compare, or `COUNT(*)` the physical input tables and compare
them with the reported counts. Resolve each such table with
`output.full_table_name(...)`. Internal consistency checks can stay as extra
rows, but the independent comparison is what makes the verifier evidence.
The adversarial reviewer treats a self-consistency-only verifier as assert
theatre, so each one missed here costs a reset, recapture and review round.

**A reconciling promise reads the movements.** An output promise that reconciles a
bridge or waterfall (opening, movements, closing) must read the published
movement rows and the balances and check that they tie: opening plus the sum of
the signed movements equals closing for each period. Its `models` must list the
movement model. Declare both by chaining `.model(...)` once per model:

```python
.promise(
    custom("balance-ties-to-movements")
    .description("User-stated: opening plus signed movements equals closing for each period.")
    .model(balances)
    .model(movements)
    .verify(script("contracts/promises/balance-ties-to-movements.py").compute(_compute))
)
```

The second `.model(...)` belongs only in this `spec.py` wiring. The approved
blueprint promise keeps its single `model` (the balance model) and its
`fields` stay within that model, so proposal validation does not reject it
with `v3.contract.field_ref`. A verifier that reads a model the promise does
not declare in `spec.py` does not count as covering it. This is in addition to the independent witness above, not
instead of it: also re-derive the balances (or the movement totals) from a
table closer to the source and compare. A verifier that only re-derives
balances never reads the movement amounts; one that only ties published
movements to balances computed from them restates the transform.

**Prove the predicate is non-vacuous before shipping it.** Run it against the
landed rows, then against a deliberately broken copy, and confirm it returns
zero rows and then non-zero. A contract that cannot fail is worse than no
contract: it reports PASS forever and reads as evidence.

Verifiers only inspect their supplied input/output context and return the
runtime's supported pass/fail result. They never mutate tables, repair rows,
call an LLM, hide a failure behind a warning, embed secrets, or resolve a path
outside the closure. An aggregate, reconciliation, or freshness check must use
the runtime context actually supplied by the corresponding contract phase; if
that context cannot provide the needed rows or clock, record it as unsupported
instead of writing a fake check.

## Preflight checks

The closure self-check must fail when any custom-contract invariant is broken:

- a referenced `contracts/**/*.py` file is absent, decorative, outside the
  closure, cannot be parsed, has anything other than one registered verifier,
  or does not invoke `data_product.verify()` under its main guard;
- a custom contract has no literal unique name, no non-empty `.description(...)`,
  no `.model(...)`, or no verifier;
- any desktop source-aligned input is not `.source(_csv)` with `_csv` bound to
  the exact unlabeled desktop-local `csv-source`;
- the DuckDB output port is bound to a service other than `duckdb`;
- `csv-source-path` is missing, absolute, or escapes the closure, or a
  `model_paths` entry resolves to no CSV under it;
- `infra-profile.yaml` omits a service `spec.py` references, binds one to the
  wrong driver, or is not named `desktop-local`;
- the verifier script path escapes the closure; or
- a contract script imports `nxd.core.contract`, which does not exist — the
  contexts and result types are in `nxd.core.context`; or
- a contract script carries a literal secret.

**What it does NOT check**, so the gap is stated rather than assumed: it does
not verify *where* a `custom(...)` is attached — a promise wired inside
`.input(...)`, or an expectation on the output, passes — and it approximates
"exports the expected callable" by counting `@data_product.on_verify()`
decorators rather than resolving the symbol.

The self-check remains structural/offline. A pass proves the generated closure
is parseable and wired, not that a live Desktop contract execution succeeded.
