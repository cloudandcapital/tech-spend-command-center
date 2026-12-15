# Supplied cloud bills: explicit partial reports (draft)

Install the `billing` extra to use the pinned companion FinOps Lite and Watchdog
drafts. The released CCAC 0.2.0 validator is used without schema changes. The
default five-producer complete-report command/policy stays unchanged.

Use `run_billing_pipeline` to receive exact canonical artifact strings and a
read-only presentation in memory.
It invokes FinOps Lite, then Watchdog, assembles manifests/report using the
existing canonical catalogs, and validates the actual run before returning.

```python
from pathlib import Path
from tech_spend_command_center.billing import run_billing_pipeline

bundle = run_billing_pipeline({
    "current": [{"name": "bill.csv", "text": Path("bill.csv").read_text()}],
    # "previous": [{"name": "earlier.csv", "text": ...}],
    # "options": {"current": {"duplicatePolicy": "keep"}},
})
```

**Command-line migration.** The draft command no longer writes billing results
or validation messages to stdout. Existing callers that read stdout must switch
to the function above or provide a dedicated result pipe. On POSIX, run
`python -m tech_spend_command_center.billing --result-fd 3` with a JSON request
on stdin and a separate writable pipe or socket inherited as descriptor 3.
Read UTF-8 JSON from the other end while the process runs. Exit 0 returns the
bundle. Exit 2 indicates invalid input or a missing or unsuitable channel.
Treat both the bundle and validation errors as confidential. Do not log them.
Other inherited descriptor numbers above 2 are also accepted.

Amounts and comparisons are owned by FinOps Lite. Watchdog owns eligible daily
diagnostics using its existing history/statistical/materiality rules. Command
Center assembles their emitted results, preserves exact service reconciliation,
and explicitly omits direct AI, SaaS and resilience producers when their input
is absent. Cloud billed cost is partial and ineligible for all-in Technology
Spend. Missing domains are never zeroed or populated from an example fixture.

`validate_billing_run` enforces producer inventories, identities, quality, run
and period consistency, upstream/manifest/artifact hashes, safe fixed filenames,
omission state, CCAC run validation, and exact report ownership of every catalog
entry. A rehashed altered chart or finding still fails the producer comparison.
This adapter does not weaken the separate default complete-report validator.

The presentation copies metric values as decimal strings and keeps their IDs;
it contains no secondary aggregation engine. Finding templates refer to the
canonical finding's own metric references. Original exact JSON artifact strings
remain available to download; JavaScript JSON-number rounding cannot alter them.

The runner holds the five artifacts in memory. An uncompressed in-memory ZIP
provides the directory interface for the released validator. Guard terminates
the WebAssembly worker after each run. There is no cloud login, hosted upload endpoint, analytics payload,
AI transfer, public workflow run or retained customer file. The bundled code
and validator run on the visitor's device. Lumen is a deterministic guide over
that same validated presentation; the separate sample-only AI API is unchanged.

Tests use invented bills and adversarial artifact changes. Guard adds native/
WebAssembly parity and real browser interaction checks. Keep this draft linked
to Guard #32 and the producer drafts until the coordinated release is approved.
