---
id: DS-REC-2026-12-11-PIVOT-AUDIT
kind: research
title: System alignment pivot audit (Design System)
summary: "TH-45 audit of Design System against the system-alignment goal, in the form of Site System #18. Product and adapter expansion is re-sequenced behind the terminal presentation contract (TH-23), pilot case C9, and shared contracts (TH-62)."
status: proposed
created: 2026-12-11
updated: 2026-12-11
related: [WN-GOAL-SYSTEM-ALIGNMENT, WN-THREADS, SS-REC-2026-12-10-PIVOT-AUDIT, SA-ARCH-CQ-PILOT]
---

# System alignment pivot audit (Design System)

**Source.** System-alignment hub, 2026-12-11. Form follows [Site System #18](https://github.com/luckgrid/site-system/pull/18). Read Design System `main` at `fc82586` and Wiki Nest `main` at `a92b1f7` or later.

**Status: proposed.**

## The owner's direction

TH-45: infrastructure and system-wide goals before individual products. Design System owns presentation roles and conventions (TUI-007, TH-23); it does not own CLI result schemas or exit codes (owner split, 2026-12-09).

## Steps, re-sequenced

| Work | Position | After the pivot (proposed) |
| --- | --- | --- |
| Terminal UI proposal (#36) | Landed `fc82586` | Unchanged; C9 survey is the next evidence |
| C9 output survey (TH-23 / TH-62) | Captured in this PR | Keep open until `site-kit` and `wb` run on guest/CI |
| New adapter surfaces / brand packs | Preview path | **Paused** behind C9 close and TH-62 E1–E5 |
| Tool registries (TH-23 later) | Not started | **Re-sequenced** after presentation conventions trial (TUI-007 C2) |
| `design-system` Agents skill (M6) | Not started in Agents | Stays with Agents; no product work here |

## Alignment with the system goals

| System goal | Design System today | Gap |
| --- | --- | --- |
| Terminal presentation (TH-23) | TUI-007 landed | C9 partial: three CLIs surveyed; `site-kit`/`wb` deferred |
| Shared contracts (TH-62) | Survey owns F8 / C9 | Full C9 row waits on guest/CI |
| Visible `wiki/` (TH-55) | Docs under `docs/` | No `wiki/` yet; graduation is separate |
| Token economy (TH-04) | N/A product | Prefer short records; no session logs |

## Findings

| ID | Severity | Finding | Disposition |
| --- | --- | --- | --- |
| DS-R03 | medium (survey) | Output modes, `NO_COLOR`, escape and clipboard safety for available CLIs | Recorded in c9-output-survey.md (`docs/proposals/terminal-ui/c9-output-survey.md`); `site-kit`/`wb` still open |
| DS-R04 | low (architecture) | WI should consume tool contracts and presentation roles directly; no mandatory DS adapter | Recorded in the same survey |
| DS-R05 | nit | Repository still lacks a visible `wiki/` tree (TH-55) | Defer; do not invent a second knowledge root in this PR |

## Owner questions

None new for Design System; guest/CI must finish C9 for `site-kit` and `wb`.
