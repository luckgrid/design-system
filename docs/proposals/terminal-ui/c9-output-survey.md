# C9 Terminal-output survey (Luckgrid)

**Case:** Contract qualification pilot C9 — Presentation  
**Carries:** DS-R03, DS-R04 (TH-23 / TH-62)  
**Captured:** 2026-12-11  
**Environment:** Cloud agent VM; no TTY (all runs redirected through pipes via `/tmp/c9-survey/run-survey.sh`)

## Heads surveyed

| Repo | Path | Ref | Notes |
| --- | --- | --- | --- |
| Tools | `/agent/repos/tools` | `dee95b6` on `bootstrap/monorepo-md-index` | Matches requested dee95b6 |
| Resources System | `/agent/repos/resources-system` | `fe639fd` on `bootstrap/schemas-validator` | `main` is still the init commit only; bootstrap not merged |
| Writing System | `/agent/repos/writing-system` | `b62ac09` on `main` | |
| Design System (context only) | `/agent/repos/design-system` | `fc82586` (TUI-007 landed) | Survey artifacts live here under `/tmp/c9-survey/`; no guest clone of site-kit/wb |

## Binaries

| Tool | Binary |
| --- | --- |
| `markdown-index` | `/agent/repos/tools/target/debug/markdown-index` |
| `rs-validate` | `/agent/repos/resources-system/target/debug/rs-validate` |
| `prose-check` | `/agent/repos/writing-system/target/debug/prose-check` |

## Deferred (guest / CI)

| Tool | Status |
| --- | --- |
| `site-kit` | **Deferred** — not available in this environment |
| `wb` | **Deferred** — not available in this environment |

Re-run C9 for these on guest/CI once clones and binaries exist. Exit codes and schemas must remain unchanged by any presentation trial (TUI-007 gate).

## Capture layout

All captures under `/tmp/c9-survey/`:

- `captures/<tool>-<case>-<mode>.{stdout,stderr,exit,meta}` — primary artifacts (also symlinked at survey root)
- `nocolor/<tool>-<case>.summary` — NO_COLOR matrix summaries
- `clipboard-safety.txt` — clipboard / OSC 52 safety check
- `exit-summary.csv` — aggregate exit and escape scan
- `run-survey.sh` — reproducible harness (pipes, not a PTY)
- `fixtures/` — scratch trees derived from repo test patterns (sources untouched)
- `REPORT.md` — this file

Modes:

- **plain** — default human/text form (or the tool's only stdout form)
- **json** — `--json` where supported

### Fixtures used

| Tool | Case | Fixture |
| --- | --- | --- |
| `markdown-index` | success | Scratch tree patterned on `crates/markdown-index/tests/build.rs` fixture (single valid page); DB under `/tmp/c9-survey/scratch/` |
| `markdown-index` | partial | Same pattern with unclosed YAML front matter (`broken.md`) → `partial=true`, exit 3 |
| `markdown-index` | error | Existing directory as `--db` → refused, exit 1 |
| `rs-validate` | success | Repo `schemas/` + `data/` via `rs-validate data .` |
| `rs-validate` | partial | `fixtures/units/wiki/valid` + missing path `fixtures/no-such-dir` (cli test pattern) → exit 3 |
| `rs-validate` | error | `fixtures/units/wiki/invalid/missing-summary.md` with `--profile wiki-0.1` → exit 1, `partial=false` |
| `prose-check` | success | `crates/prose-check/tests/fixtures/clean` with `--vale off` |
| `prose-check` | partial | Same clean tree with `--vale auto` (Vale absent) → `partial=true`, exit 1 |
| `prose-check` | error | `crates/prose-check/tests/fixtures/basic` with `--vale off` → findings fail, exit 1 |

Non-destructive: no package installs; index DBs only under `/tmp/c9-survey/scratch/`; repo trees read-only.

---

## Exit-code summary

| Tool | Case | Mode | Exit | stdout escapes | stderr escapes | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| markdown-index | success | plain | **0** | CLEAN | CLEAN | One-line JSON summary on stdout |
| markdown-index | success | json | **2** | CLEAN | CLEAN | **`--json` not supported** (unknown option) |
| markdown-index | partial | plain | **3** | CLEAN | CLEAN | Summary includes `"partial":true` |
| markdown-index | partial | json | **2** | CLEAN | CLEAN | `--json` N/A |
| markdown-index | error | plain | **1** | CLEAN | CLEAN | Refusal message on **stderr** |
| markdown-index | error | json | **2** | CLEAN | CLEAN | `--json` N/A |
| markdown-index | usage | plain | **2** | CLEAN | CLEAN | Usage on stderr |
| rs-validate | success | plain | **0** | CLEAN | CLEAN | Text summary on stdout; stderr empty |
| rs-validate | success | json | **0** | CLEAN | CLEAN | `findings/0.1` document on stdout |
| rs-validate | partial | plain | **3** | CLEAN | CLEAN | Findings + summary on stdout |
| rs-validate | partial | json | **3** | CLEAN | CLEAN | `"partial": true`, `"exit_code": 3` |
| rs-validate | error | plain | **1** | CLEAN | CLEAN | Findings on stdout; `partial=false` |
| rs-validate | error | json | **1** | CLEAN | CLEAN | `"ok": false`, `"partial": false` |
| rs-validate | usage | plain | **2** | CLEAN | CLEAN | Usage on stderr |
| prose-check | success | plain | **0** | CLEAN | CLEAN | Pass line on stdout |
| prose-check | success | json | **0** | CLEAN | CLEAN | `schema_version` 1 document |
| prose-check | partial | plain | **1** | CLEAN | CLEAN | Vale unavailable; fail text (no exit 3) |
| prose-check | partial | json | **1** | CLEAN | CLEAN | `"partial": true`, `"result": "fail"` |
| prose-check | error | plain | **1** | CLEAN | CLEAN | Finding lines on stdout |
| prose-check | error | json | **1** | CLEAN | CLEAN | Findings array populated |
| prose-check | usage | plain | **2** | CLEAN | CLEAN | Usage on stderr |
| site-kit | — | — | — | — | — | Deferred (guest/CI) |
| wb | — | — | — | — | — | Deferred (guest/CI) |

Documented exit contracts (unchanged by this survey):

| Tool | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| markdown-index | complete or `--allow-partial` | failed / refused | usage | partial |
| rs-validate | valid | errors (or warnings with `--strict`) | usage | partial (unreadable input) |
| prose-check | pass | fail (includes partial coverage) | usage | *(none)* |

---

## Output modes

### markdown-index

- **No `--json` flag.** Success and partial always print a single JSON summary line on stdout (`pages`, `threads`, `edges`, `resolved_edges`, `diagnostics`, `partial`).
- Errors and usage go to stderr; success/partial leave stderr empty.
- Machine consumers already get JSON without a mode switch; there is no separate “plain text table” presentation today.

### rs-validate

- Default: human text findings + trailing summary line on **stdout**.
- `--json` (after the subcommand): pretty-printed `findings/0.1` document on stdout with `ok`, `partial`, `exit_code`, `counts`, `findings`.
- Usage/version/help: help on stdout (exit 0); usage errors on stderr (exit 2).
- Finding lines for error/partial runs are on stdout, not stderr.

### prose-check

- Default: one finding line per hit, plus a trailing status line on **stdout**.
- `--json`: one document (`schema_version` 1) with `result`, `partial`, `engines`, `counts`, `findings`.
- `--ci-summary` also exists (aggregate counts; not separately matrixed here).
- Partial Vale coverage fails the run (exit 1) with `partial=true` in JSON; there is no exit code 3.

---

## NO_COLOR matrix (no TTY)

Harness always redirects stdin/stdout/stderr (pipes). Color-related env is cleared, then the case is applied.

| Case | How applied | markdown-index | rs-validate | prose-check |
| --- | --- | --- | --- | --- |
| 1. `NO_COLOR` set non-empty | `NO_COLOR=1` | exit 0, CLEAN | exit 0, CLEAN | exit 0, CLEAN |
| 2. `NO_COLOR` set empty | `NO_COLOR=` | exit 0, CLEAN | exit 0, CLEAN | exit 0, CLEAN |
| 3. `NO_COLOR` unset | unset | exit 0, CLEAN | exit 0, CLEAN | exit 0, CLEAN |
| 4. Force-color override | probe `--force-color` under `NO_COLOR=1` | **N/A** (exit 2 unknown option) | **N/A** (exit 2) | **N/A** (exit 2) |

**Observation:** None of the three CLIs emit ANSI/C0 escape sequences in any redirected run, regardless of `NO_COLOR`. Source and binary inspection found no `NO_COLOR` / `FORCE_COLOR` / `CLICOLOR` handling and no color libraries (`owo-colors`, `anstyle`, `nu_ansi_term`, etc.). They are already “always plain when redirected” because they never colorize. A future presentation library must preserve that baseline and still honor `NO_COLOR` when color is introduced for TTY sessions.

Sidecars: `/tmp/c9-survey/nocolor/*.summary`.

---

## Safety checks

### Escape sanitization

Scan: any byte `0x1B`, other C0 except TAB/LF/CR, or `0x7F` in stdout/stderr → fail.

**Result:** all captured streams **CLEAN** (success, partial, error, usage, and every NO_COLOR case).

Implication for DS presentation work: current machine and text output already satisfy the “no ANSI when redirected” TUI-007 gate. Any role-colored plain mode must strip or omit escapes under no-TTY / `NO_COLOR`.

### Clipboard

**Result:** no clipboard reads/writes and no OSC 52 in binaries or Rust/TOML sources for all three tools (`/tmp/c9-survey/clipboard-safety.txt`). Expectation met: none touch the clipboard.

---

## Stream routing notes (presentation-relevant)

| Tool | Results / findings | Diagnostics / failures | Progress |
| --- | --- | --- | --- |
| markdown-index | stdout (JSON summary) | stderr (refusal / usage) | none |
| rs-validate | stdout (text or JSON) | stderr for usage only; finding severity lives in the report | none |
| prose-check | stdout (lines or JSON) | stderr for usage only | none |

TUI-007 / C2 asks for “progress and diagnostics on stderr.” Today, validation findings are the primary result on stdout (appropriate for piping). A presentation convention should distinguish **result body** (stdout) from **tool/runtime diagnostics** (stderr) without moving the findings schema.

---

## DS-R04 implication (Worker Interface)

No Worker Interface code was run here. Survey implication:

- Each CLI already exposes a **consumer-owned result contract** (markdown-index summary JSON; rs-validate `findings/0.1`; prose-check `schema_version` 1) independent of Design System presentation.
- Design System owns semantic roles / presentation only (TUI-007). WI can **consume those result contracts and presentation roles directly**; a mandatory Design System adapter crate is not required for machine consumers or for applying conventions through existing CLI libraries.
- Partial is a **result field** (and for markdown-index / rs-validate also an exit code); WI should read `partial` / exit codes from the owning tool’s contract, not from a DS wrapper.

---

## Proposed Design System wiki finding text

### DS-R03 — Output modes, `NO_COLOR`, escape and clipboard safety

> **DS-R03 (C9 survey, 2026-12-11).** Surveyed `markdown-index` (`dee95b6`), `rs-validate` (`fe639fd`), and `prose-check` (`b62ac09`) under no-TTY redirects. Captures: `/tmp/c9-survey/` (see `REPORT.md`).  
> **Modes:** `rs-validate` and `prose-check` offer plain text and `--json`. `markdown-index` has no `--json` flag; success/partial always emit one JSON summary line on stdout. `site-kit` and `wb` were unavailable and remain deferred to guest/CI.  
> **`NO_COLOR`:** set non-empty, set empty, and unset — all three tools stay escape-free with unchanged exits. No tool-specific force-color flag exists (N/A). None of the binaries currently implement `NO_COLOR` / color libraries; they never emit ANSI today.  
> **Safety:** every captured stdout/stderr stream is free of ESC/C0 control bytes; no clipboard or OSC 52 use.  
> **Stream split:** findings/results go to stdout; usage and hard failures use stderr. Exit codes and JSON schemas match each tool’s own help/contract (presentation-neutral).  
> Evidence keeps C9 movable for the three available CLIs; guest/CI must still capture `site-kit` and `wb` before the pilot presentation row is fully closed.

### DS-R04 — Worker Interface consumes roles and result contracts (no mandatory adapter)

> **DS-R04 (C9 survey implication, 2026-12-11).** The surveyed CLIs already publish consumer-owned result contracts (JSON summary / `findings/0.1` / prose-check schema 1) with explicit `partial` and exit semantics, without a Design System presentation adapter. Per TUI-007, Design System owns semantic roles and human presentation conventions only; commands, schemas, and exits stay with each tool owner.  
> **Implication for Worker Interface:** WI should consume those result contracts and any published presentation roles directly. A mandatory Design System adapter is not required for machine consumption or for applying CLI presentation conventions through established libraries. No WI code was exercised in this survey; this finding is the architectural implication of the output inventory.

---

## Capture file index

Primary basenames (each has `.stdout`, `.stderr`, `.exit`, and `.meta` under `captures/`):

```
markdown-index-help
markdown-index-success-plain
markdown-index-success-json
markdown-index-partial-plain
markdown-index-partial-json
markdown-index-error-plain
markdown-index-error-json
markdown-index-usage-plain
rs-validate-help
rs-validate-success-plain
rs-validate-success-json
rs-validate-partial-plain
rs-validate-partial-json
rs-validate-error-plain
rs-validate-error-json
rs-validate-usage-plain
prose-check-help
prose-check-success-plain
prose-check-success-json
prose-check-partial-plain
prose-check-partial-json
prose-check-error-plain
prose-check-error-json
prose-check-usage-plain
nocolor-markdown-index-set-1
nocolor-markdown-index-set-empty
nocolor-markdown-index-unset
nocolor-markdown-index-force-color-na
nocolor-rs-validate-set-1
nocolor-rs-validate-set-empty
nocolor-rs-validate-unset
nocolor-rs-validate-force-color-na
nocolor-prose-check-set-1
nocolor-prose-check-set-empty
nocolor-prose-check-unset
nocolor-prose-check-force-color-na
```

Absolute report path: `/tmp/c9-survey/REPORT.md`
