# peakmark

Gate WebAssembly modules on size and memory against a baseline kept in the
repository.

peakmark measures a built `.wasm` module — its size on disk and on the wire,
and the capacity of its linear memory after a scenario — and compares the result with
a budget and with the values you last accepted. Over the budget, the check
fails. Past the baseline, it warns and names the command that accepts the
growth on purpose.

> Built for modules made with `wasm-bindgen`; the commands are `check`,
> `accept` and `history`.

Documentation: <https://casoon.github.io/peakmark/>

## Install

```bash
npm install --save-dev peakmark
```

The npm package ships the release binaries for macOS and Linux (arm64, x64).
Without Node, install the binary on macOS or Linux:

```bash
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/casoon/peakmark/releases/latest/download/peakmark-installer.sh | sh
```

On Windows (x64 and arm64), in PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://github.com/casoon/peakmark/releases/latest/download/peakmark-installer.ps1 | iex"
```

Both installers verify the SHA-256 checksum and put `peakmark` into
`~/.local/bin`, adding that directory to `PATH` if it is missing. Set
`PEAKMARK_UNMANAGED_INSTALL=<dir>` to install elsewhere without touching
`PATH`. With Rust: `cargo install peakmark`.

Official binaries come only from the GitHub releases of `casoon/peakmark`,
built there by the release workflow, never on a developer machine. Each release
lists the SHA-256 of every file in `sha256.sum` and carries signed build
provenance. To verify a download by hand:

```bash
shasum -a 256 -c peakmark-aarch64-apple-darwin.tar.gz.sha256
gh attestation verify peakmark-aarch64-apple-darwin.tar.gz --repo casoon/peakmark
```

Scenarios run in Node.js, so `node` has to be on the `PATH`. A configuration
without scenarios needs no Node.

## Quick start

Describe the modules in `peakmark.toml`, next to the baseline it will keep:

```toml
#:schema https://casoon.github.io/peakmark/peakmark.schema.json

[[module]]
name     = "engine"
artifact = "pkg/engine_bg.wasm"
glue     = "pkg/engine.js"

[module.budget]
brotli         = "170 kB"
peak_memory    = "26 MiB"
growth_per_run = "0"

[[scenario]]
module = "engine"
file   = "bench/pivot.mjs"
repeat = 5
```

Accept the first measurement, then check on every change:

```bash
peakmark accept --all --reason "first measurement"
peakmark check
```

With the peak-memory budget lowered to 20 MiB, the check fails and names the
scenario (a real run, on the engine module of opengrid):

```text
✖ peakmark check: over budget: engine

  Modules: 1   Over budget: 1   Grown: 0

● engine (1)
  - Peak memory 23.6 MiB, budget 20.0 MiB [mem/peak] at bench/pivot.mjs

Next steps:
  • Shrink the module, or raise its budget in the configuration on purpose
```

When something changed, `check` also lists up to three evidence-backed
[explanations](https://casoon.github.io/peakmark/docs/concepts/explanations/) under the findings: the
part that moved with before and after, how sure that is, what it does not cover and what to look at
next. They never change the verdict, accept a baseline or run anything.

How scenarios are written, what is measured and how budget and baseline work
together is in the [documentation](https://casoon.github.io/peakmark/docs/).

## License

MIT
