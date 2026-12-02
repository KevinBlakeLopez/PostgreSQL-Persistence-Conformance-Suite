# Errata for recorded runs

Recorded runs are kept as recorded. When a recording says something wrong that does not change a classification, the correction is listed here, and the recording is left unchanged.

## Fault wording names node-postgres for every adapter

Found 2026-10-24 (`research/python-ecosystem-contribution-audit.md`, §4.4 item 5). Listed here 2026-12-02.

### What is wrong

Six cases in `specifications/transactions.v1.json` describe their fault in node-postgres terms:

| Case | Category | Wording |
| --- | --- | --- |
| `TX-01B.commit-reply-discarded` | D | `mechanism`: "inside the adapter's driver layer (node-postgres, pg.Client.prototype.query)". `preconditions`: "the instrumented pg module (recorded as trace_sees_framework_pg)". |
| `TX-01B.commit-reply-unseen` | E | `mechanism`: "This is not the category D simulation, which closes the socket after node-postgres has already parsed the reply." |
| `TX-02.savepoint-rollback-not-sent` | C | `mechanism`: "(node-postgres, pg.Client.prototype.query)". `preconditions`: "the instrumented pg module". |
| `TX-02.savepoint-rollback-rejected` | C | `preconditions`: "the instrumented pg module". |
| `TX-03.rollback-not-sent` | C | `mechanism`: "(node-postgres, pg.Client.prototype.query)". `preconditions`: "the instrumented pg module". |
| `TX-03.statement-error-rollback-not-sent` | C | `mechanism`: "(node-postgres, pg.Client.prototype.query)". `preconditions`: "the instrumented pg module". |

Every case file copies its case's `fault` object, whether or not the case ran, and `summary.md` prints `fault.mechanism` under each finding. The catalog has one text per case, so every adapter's files carry it.

The wording is right only for the adapters whose driver is node-postgres: `pg-control`, Lucid, MikroORM, TypeORM, Drizzle, `drizzle-rc`, and Prisma. For every other adapter, the `description` in its `adapter.json` says where it injects the fault. For example, SQLAlchemy says that `ROLLBACK TO SAVEPOINT` "is withheld or rewritten in before_cursor_execute", on psycopg 3.

### What is not affected

Classifications. By source reading, `harness/lib/classify.mjs` does not read the `fault` text: it classifies from what the adapter reported and what PostgreSQL shows. No run was repeated to check this.

### Where it appears

26 of the 45 recorded runs, in 363 case files of adapters outside the node-postgres list above. Counted on 2026-12-02 by matching `node-postgres`, `pg.Client`, `pg module`, or `trace_sees_framework_pg` in each case file's `fault` object.

- [`2026-10-17T23-08-15Z-6704a7`](2026-10-17T23-08-15Z-6704a7/summary.md): 2 case files
- [`2026-10-18T13-08-22Z-6d8443`](2026-10-18T13-08-22Z-6d8443/summary.md): 5 case files
- [`2026-10-18T16-08-25Z-9b025d`](2026-10-18T16-08-25Z-9b025d/summary.md): 5 case files
- [`2026-10-19T00-49-25Z-3673a3`](2026-10-19T00-49-25Z-3673a3/summary.md): 5 case files
- [`2026-10-19T12-35-51Z-64c5c5`](2026-10-19T12-35-51Z-64c5c5/summary.md): 5 case files
- [`2026-10-19T12-45-38Z-c45624`](2026-10-19T12-45-38Z-c45624/summary.md): 5 case files
- [`2026-10-19T12-51-00Z-0a0698`](2026-10-19T12-51-00Z-0a0698/summary.md): 9 case files
- [`2026-10-19T15-02-38Z-8a2f4d`](2026-10-19T15-02-38Z-8a2f4d/summary.md): 9 case files
- [`2026-10-21T15-45-57Z-c3c03b`](2026-10-21T15-45-57Z-c3c03b/summary.md): 5 case files
- [`2026-10-21T16-24-17Z-231161`](2026-10-21T16-24-17Z-231161/summary.md): 20 case files
- [`2026-10-21T19-39-32Z-b559f2`](2026-10-21T19-39-32Z-b559f2/summary.md): 15 case files
- [`2026-10-21T20-00-07Z-cff349`](2026-10-21T20-00-07Z-cff349/summary.md): 18 case files
- [`2026-10-21T23-50-08Z-87af6a`](2026-10-21T23-50-08Z-87af6a/summary.md): 14 case files
- [`2026-10-22T12-58-46Z-d4a7fc`](2026-10-22T12-58-46Z-d4a7fc/summary.md): 11 case files
- [`2026-10-22T13-24-28Z-606909`](2026-10-22T13-24-28Z-606909/summary.md): 26 case files
- [`2026-10-22T18-40-05Z-7b77ec`](2026-10-22T18-40-05Z-7b77ec/summary.md): 18 case files
- [`2026-10-23T12-49-21Z-094ceb`](2026-10-23T12-49-21Z-094ceb/summary.md): 3 case files
- [`2026-10-23T14-18-35Z-5a6ff7`](2026-10-23T14-18-35Z-5a6ff7/summary.md): 24 case files
- [`2026-10-23T15-58-35Z-e10aeb`](2026-10-23T15-58-35Z-e10aeb/summary.md): 21 case files
- [`2026-10-23T21-43-35Z-ef04a0`](2026-10-23T21-43-35Z-ef04a0/summary.md): 26 case files
- [`2026-10-23T21-46-47Z-b3b7bd`](2026-10-23T21-46-47Z-b3b7bd/summary.md): 17 case files
- [`2026-10-24T14-25-38Z-b2394a`](2026-10-24T14-25-38Z-b2394a/summary.md): 24 case files
- [`2026-10-24T14-28-18Z-d11ad8`](2026-10-24T14-28-18Z-d11ad8/summary.md): 11 case files
- [`2026-10-24T14-30-51Z-855e81`](2026-10-24T14-30-51Z-855e81/summary.md): 21 case files
- [`2026-10-24T14-34-22Z-ef64d0`](2026-10-24T14-34-22Z-ef64d0/summary.md): 26 case files
- [`2026-10-24T14-36-42Z-a550ea`](2026-10-24T14-36-42Z-a550ea/summary.md): 18 case files

### Fix

Planned for the next catalog version: each adapter states its own injection for these cases, and the report prints the adapter's text. That changes the catalog and harness digests, so `--expect` would refuse every CI comparison file. The fix goes in with the next re-recording of those files. Until then, read the adapter's `adapter.json`.
