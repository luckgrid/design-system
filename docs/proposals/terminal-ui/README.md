# Terminal UI patterns and cross-platform Design System research

**Status:** proposed research; not an accepted architecture decision or consumer API.
**Opened:** 2026-11-18. **Evidence baseline:** Design System `main` at `09199f763ffebb9258717310c45312b5c74b4103`.
**Owner:** Design System. **Consumers for validation:** Prompt-TUI, wiki-reader, Workbench/Workstation.
**Scope:** design language and reusable interface contracts, not application behavior, harness execution, or a new frontend runtime.

## Why this exists

The current Design System is web-platform-first: semantic HTML, CSS-first styling, the published `core.css` preview, reference and semantic tokens, themes, classless base, layout hooks, surface/action primitives, and reproducible release verification. Emerging Rust terminal applications need consistent focus, navigation, density, feedback, controls, and visual semantics even though terminal rendering does not use browser CSS. The goal is to **share meaning and patterns, not a DOM or a universal renderer**.

The questions are (1) what reusable contracts belong in Design System, (2) which token semantics transfer to terminal cells, (3) whether Ratatui alone, third-party component systems or CSS-like styling add enough value, and (4) what consumer evidence is needed before an implementation or public API.

## Read in this order

1. [Architecture and boundaries](architecture.md): proposed division between platform-neutral design language and renderer-owned behavior.
2. [Token and theme projection](tokens-and-themes.md): explicit CSS-to-terminal mapping, fallbacks, non-transferable roles, brand themes, capability matrix.
3. [Patterns and components](patterns-and-components.md): candidate taxonomy and concrete interaction contracts.
4. [Technology evaluation](technology-evaluation.md): Ratatui, Crossterm, ratcn, CSS-like engines, cross-renderer references and GPUI.
5. [Verification and roadmap](verification-and-roadmap.md): staged prototype, measurements, acceptance, risks and non-goals.
6. [Decision register](decisions.md): proposal-level decisions, alternatives, questions and evidence needed to promote them.
7. [Source ledger](sources.md): inspected evidence, direct project links, limits and reassessment triggers.
8. [Discovery record](discovery-2026-11-18.md): session provenance and handoff context.
9. [Review record](review-2026-11-20.md): the pre-merge review pass, its corrections and rechecked versions.
10. [C9 output survey](c9-output-survey.md) (2026-12-11): plain, JSON, partial and error results for `markdown-index`, `rs-validate` and `prose-check`; `NO_COLOR` matrix; escape and clipboard safety; DS-R03 and DS-R04. `site-kit` and `wb` deferred to guest/CI. Selected captures under [c9-captures/](c9-captures/clipboard-safety.txt).
11. [System-alignment pivot audit](../../records/2026-12-11-system-alignment-pivot-audit.md) (TH-45).

## Existing authorities that must not be silently changed

- [Design tokens](https://github.com/luckgrid/design-system/blob/main/docs/architecture/tokens.md), [theme](https://github.com/luckgrid/design-system/blob/main/docs/architecture/theme.md), [primitives](https://github.com/luckgrid/design-system/blob/main/docs/architecture/primitives.md) and [layouts](https://github.com/luckgrid/design-system/blob/main/docs/architecture/layouts.md) define the current **web** contracts.
- `tokens.tsv` describes public-preview semantic CSS roles and internal reference roles. `exports.tsv` declares the CSS export; `bootstrap-surfaces.tsv` classifies tracked files; `release/inventory.tsv` governs shipped artifacts.
- The Design System explicitly has no promoted general-purpose component layer yet. A terminal pattern catalog does not retroactively promote web components.
- These research files are **internal documentation**. They are deliberately absent from the immutable `0.1.0-preview.1` CSS release inventory and are not a Rust package, schema, hook, or public-preview surface.
- The planned interfaces are **examples**, not normative Rust traits or stable wire formats.
- Links to Prompt-TUI's plans in `luckgrid/wiki-nest` and to `luckgrid/workstation` point to Luckgrid repositories that are not public yet, so readers without access get a 404. These pages restate what the proposal takes from them; the links are for maintainers with access.

## Scope and ownership

| Owner | Owns | Does not own |
| --- | --- | --- |
| Design System | semantic interaction contracts, pattern taxonomy, projection guidance, optional future Ratatui adapter | app content, persistence, model selection, harness gateway, application state machine |
| Prompt-TUI | prompt brief, editable fields, output slot selection/export, narrow-pane composition | common theme authority or general harness gateway |
| Workbench / Workstation | terminal/worktree orchestration, harness handoffs, terminal tooling and environment policies | cross-product design contracts |
| wiki-reader | its own navigation, content and editor/view state; candidate consumer tests | default Design System API solely because it uses Ratatui |

## Change discipline

Research -> measured prototype -> two materially different consumers -> reviewed compatibility boundary -> optional packaged preview. Do not expand `core.css`, add a general CSS parser, publish a crate, or claim accessibility conformance from this proposal alone. Keep product-specific layouts consumer-owned.

## Status of the proposal

No runtime, dependency or styling change is authorized by these documents. Every choice in [decisions.md](decisions.md) remains proposed until owner acceptance and consumer evidence.

## Owner direction (2026-12-08): CLI output, shell themes and shared libraries

The owner wants this proposal's scope widened from interactive TUI patterns to every terminal surface, so that output stays consistent across tools. The direction is recorded here as proposed [TUI-007](decisions.md#tui-007--one-presentation-contract-for-cli-tui-and-shell-themes); the change discipline above still applies, and nothing is accepted. The Design System's part is **presentation**: how a result looks to a person. What a command does, and what its result means, stay with the command's owner.

- **CLI output presentation:** shared conventions for the human-readable form of non-interactive output. They cover status words and the semantic roles behind them, each with a text or glyph cue that survives without color; table and list layout; color with `NO_COLOR`, no-TTY and redirected fallbacks; and how progress and errors are shown. When a consumer also offers a machine form (such as JSON), that form carries no presentation: no ANSI sequences, role names or theme data. Its schema is the consumer's, not a Design System contract. Conventions are applied through established CLI libraries and frameworks rather than per-tool styling; the Design System does not provide an argument parser or CLI framework.
- **Optional shared styling libraries:** a Rust crate that projects the semantic roles into terminal styles for CLI and TUI consumers (help output, tables, status lines, Ratatui) is a possible later step, earned only through the gates in the [roadmap](verification-and-roadmap.md#cli-output-and-generated-themes-track-tui-007). Where it would live is open. No crate, export, `adapter-exports.tsv` row or release inventory change is part of this direction.
- **Generated themes for the shell and lower layers:** terminal, prompt, editor, pager and diff themes generated from the same role projection as any terminal palette. A generated theme is a derivative file, not a second token authority, and brand themes stay with their consumers. Installing a theme into a station or user profile belongs to that environment's owner.
- **Contracts without a crate:** each convention must be usable from its written form and from generated theme files alone, because some consumers cannot take a Rust dependency. Workstation, for example, keeps its own source free of Rust until its cutover (WS-ADR-0007, as cited in the [Workstation audit record](https://github.com/luckgrid/workstation/blob/b8f4abd9d1d808d9e2df223136c96c1ab2bfce04/wiki/records/2026-12-08-goal-based-workflow-audit/relay-conventions-and-tools-2026-12-08.md#5-work-interface-small-tools-first)).

| Owner (proposed) | Owns | Does not own |
| --- | --- | --- |
| Design System | semantic roles and their non-color cues, CLI and TUI presentation conventions, the role-to-terminal projection, generated theme projections, and any later optional styling library | commands, flags, result data or JSON schemas, exit-code meanings, side effects, operational behavior, theme installation |
| Each consuming tool (Workstation and Workbench commands, Prompt-TUI, wiki-reader, tools in the tools workspace) | its commands, stdout result data and schema, exit semantics, side effects and operational behavior; which conventions it adopts and when; brand themes | shared role meanings or theme projection |
| Tools workspace (planned `luckgrid/tools`) | tool discovery and any registry, generic tool implementations, packaging and installation of tools | presentation roles, conventions or theme projection |

**Alignment with the tools workspace and Workstation.** The [Workstation audit record](https://github.com/luckgrid/workstation/blob/b8f4abd9d1d808d9e2df223136c96c1ab2bfce04/wiki/records/2026-12-08-goal-based-workflow-audit/relay-conventions-and-tools-2026-12-08.md#7-proposals-from-the-answers-and-side-threads) records the owner's choice of a planned tools workspace, `luckgrid/tools` (a private moon monorepo, Rust by default), with a `~/Tools` folder and registry only if needed later. Its small work-interface tools (`stations`, `events`, `inbox`, `goals`) each emit JSON first as their contract, then gain a terminal view and later a GPUI slot. That ordering fits this split: the JSON contract and the registry stay with the tools, and the Design System supplies presentation roles and conventions for their terminal views. A GPUI view falls under the conditional M5 milestone in the [roadmap](verification-and-roadmap.md#m5--future-native-adapter-conditional).

**Consumers to validate against:** Workstation and Workbench commands, tools in the planned tools workspace, Prompt-TUI, wiki-reader, and the planned GPUI work interface. The tools workspace and the GPUI work interface do not exist yet. A planned GPUI consumer bears on open question 5 in the [decision register](decisions.md), which stays open until that consumer exists.

## Lineage and bounded proof

The shared UI/config packages in [LG Gnosys](https://github.com/luckgrid/lg-gnosys) and Luna's CSS shared between interactive and static applications are historical evidence for portable presentation, not requirements to adopt those stacks. The current web release remains the independent consumer boundary; Site System's pinned CSS consumption is a different proof from terminal role projection. Terminal, web and future native consumers may share meanings without sharing a framework, runtime or release cadence.

For the TUI-007 CLI trial, inventory existing commands before building a styling library. [µWiki](https://github.com/luckgrid/uwiki) already documents equivalent human/JSON facts, stdout/stderr separation, exit codes and no-color behavior; it is a useful candidate comparison with a Workstation command, not evidence of adoption or permission to change either tool. Keep the two-consumer and generated-theme gates in the roadmap. Prefer existing renderer libraries, with no new shared dependency until the small proofs justify one.
