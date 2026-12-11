# Reading another local data product

A Desktop data product can read a product that is already published on the
same machine, instead of re-reading that product's source files. Use this when
the user wants one product built from another, for example "daily revenue built
from the cleaned orders product", and especially when the downstream should
refresh by itself whenever the upstream publishes.

## Contents

- [When to use it](#when-to-use-it)
- [Build order](#build-order)
- [The spec](#the-spec)
- [Running on a schedule or on the upstream's publish](#running-on-a-schedule-or-on-the-upstreams-publish)
- [The transform](#the-transform)
- [Loops are refused](#loops-are-refused)
- [Telling the user](#telling-the-user)

## When to use it

- The user names an existing local product as the source, or asks for a second
  product built from one you are building now.
- The downstream must see exactly what the upstream published, including its
  cleaning and de-duplication. Reading the upstream's raw files again would
  repeat that logic and drift from it.

Do not use it for a platform (deployed) product; that is
`nxd-query-data-product`. Do not use it to merge two products into one: one
product reading another is a separate product with its own blueprint,
approval and build.

## Build order

1. Build and publish the upstream first. A downstream that names a product with
   no published release is refused.
2. Then write a separate blueprint for the downstream. Its `## Inputs` entry
   names the upstream product and says the downstream reads that product's
   published release, not the source files. When the product should refresh
   on the upstream's publish or on a schedule, say so on a `Runs:` line at the
   top of its `## Transform` section (see **nxd-run-job-loop**'s
   `reference/dp-blueprint.md`). Add a `.when(...)` only when that line is in
   the approved plan.
3. Build the downstream as its own workflow. Keep one product in flight at a
   time: finish the upstream before starting the downstream.

The downstream keeps the usual `csv-source` script secret for its decisions
ledger (`data/nxd_decisions/`). It ships no copy of the upstream's source files.

## The spec

```python
from nxd.spec import data_product, data_product_input, data_product_output, script, storage
from nxd.spec.conditions import updated

_csv = "/infra-profile/desktop-local#/services/csv-source"
_compute = "/infra-profile/desktop-local#/services/python-compute"
_duckdb = "/infra-profile/desktop-local#/services/duckdb"

spec = (
    data_product(name="daily_revenue", domain="desktop.local", infra_profile="desktop-local")
    .input(
        "cleaned_orders",
        data_product_input().source(
            "https://example.com/data-product/desktop-local/cleaned_orders#/output/port/duckdb"
        ),
    )
    .output(data_product_output().port("duckdb", storage(_duckdb)))  # plus the usual .promise(...) per model
    .transform(
        script("transform/main.py")
        .compute(_compute)
        .secrets([_csv])
        .when(updated("cleaned_orders"))
    )
)
```

Rules for the source URL:

- The last path segment is the upstream product's `name=` exactly as its own
  `spec.py` declares it (`cleaned_orders` above), not its workflow id or a
  display title.
- The segment before it is the domain and accepts only letters, digits, `_`,
  `-` and `/`. Write `desktop-local`; `desktop.local` is refused.
- The fragment `#/output/port/duckdb` names the upstream's output port. A
  generated closure always calls it `duckdb`.
- The host is not used to find the product on Desktop; keep `example.com`.

The first argument to `.input(...)` is the input name. You choose it; it names
the transform parameter and the trigger below.

## Running on a schedule or on the upstream's publish

A product runs when it is asked to, or when the condition on its script fires.
Put the condition on `script(...)` with `.when(...)`; there is no
`.schedule(...)` method.

| Wanted | `.when(...)` |
|---|---|
| Refresh whenever the upstream publishes | `.when(updated("<input name>"))` |
| Refresh on a schedule | `.when(scheduled("*/5 * * * *"))` |
| Schedule, and also run once when it starts | `.when(scheduled("0 6 * * *"), startup=True)` |
| Either of two conditions | `.when(any_of(updated("<input name>"), scheduled("0 6 * * *")))` |

- `updated(...)` takes the **input name** given to `.input(...)`, never the
  upstream product's name.
- `scheduled(...)` takes a cron expression and runs in UTC unless you pass
  `tz=` (an IANA name such as `"Europe/Madrid"`).
- Do not add `startup=True` to `updated(...)`: a downstream already picks up the
  upstream's latest release when it starts.
- A second `.when(...)` replaces the first. Combine conditions with `any_of`
  or `all_of` from `nxd.spec.conditions`.
- A condition takes the place of the `simple_sensor(...)` trigger that
  [custom-contracts.md](custom-contracts.md) uses: the compiled product keeps
  the condition and drops the sensor, whichever `.when(...)` comes last.
  `any_of` cannot hold a sensor. A product with custom contracts that should
  run on a schedule or on the upstream's publish uses the condition from this
  table instead of `simple_sensor(...)`.

This is the script-level `.when(...)`. It is different from the model-level
`.when(...)` warned against in
[incremental-transforms.md](incremental-transforms.md#do-not).

A product with a condition keeps running in the background once it is started
with `run_data_product`; see **nxd-run-job-loop**'s
`reference/running-products.md` for starting, listing and stopping it.

A file-backed upstream on a schedule re-reads the same sealed source rows on
every run. New source data still needs a refresh in place of the upstream;
its downstream then refreshes on that publish.

## The transform

The transform gets one extra parameter named after the input and typed
`DuckDbOutput`. It points at the upstream release the run is pinned to. Read it
with `duckdb` in read-only mode, drop dlt's own `_dlt*` columns, and land your
models through dlt like every Desktop output; a table written any other way
fails the artifact check.

```python
@data_product.on_transform()
def ingest(duckdb: DuckDbOutput, cleaned_orders: DuckDbOutput, secrets: dict[str, Any]) -> None:
    import duckdb as engine

    run_dir = Path(duckdb.path).parent
    pipelines_dir = run_dir / "dlt-pipelines"
    pipelines_dir.mkdir(parents=True, exist_ok=True)
    os.environ["DLT_DATA_DIR"] = str(run_dir / "dlt-data")
    pipeline = dlt.pipeline(
        pipelines_dir=str(pipelines_dir),
        destination=dlt.destinations.duckdb(credentials=duckdb.path),
        dataset_name=duckdb.schema,
    )

    upstream = engine.connect(cleaned_orders.path, read_only=True)
    try:
        table = f'"{cleaned_orders.schema}"."{cleaned_orders.model_tables["cleaned_orders"]}"'
        cursor = upstream.execute(f"SELECT * FROM {table}")
        columns = [column[0] for column in cursor.description]
        orders = [
            {name: value for name, value in zip(columns, row) if not name.startswith("_dlt")}
            for row in cursor.fetchall()
        ]
    finally:
        upstream.close()

    # Derive the downstream models from `orders` with the usual Step 3b asserts.
    pipeline.run(
        [dlt.resource(daily_revenue_rows(orders), name=duckdb.model_tables["daily_revenue"])],
        write_disposition="replace",
    )
    (run_dir / ".transform-complete").touch()
```

- `model_tables` on the input is keyed by the **upstream's** model names; on
  `duckdb` it is keyed by this product's model names.
- Never hard-code the upstream's file path or schema. Both change with every
  upstream release.
- Read only the upstream's public models.

## Loops are refused

Two products that read each other, directly or through a third, never build:
Desktop refuses the second one with a message saying the products read each
other in a loop. Do not retry it. Explain to the user that a product cannot
depend on itself, and offer a one-way chain instead (for example: B reads A,
and A reads only its own files).

## Telling the user

- Say which product the downstream reads, and that it reads the published
  release, not the files.
- When the downstream triggers on the upstream, say that it refreshes by itself
  each time the upstream publishes, as long as both are running.
- When the upstream has a schedule, say how often it runs and that it keeps
  running in the background after the chat closes, until it is stopped.
