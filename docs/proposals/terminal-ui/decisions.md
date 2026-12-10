# Decision register — proposals only

**All entries are proposed, not accepted.** This file intentionally records choices, competing options, confidence and evidence needed to change status. Its purpose is to preserve research for later refinement; it does not authorize a new implementation or public compatibility surface.

## TUI-001 — One design language, separate renderers

**Proposed:** Keep the Design System's current HTML/CSS web implementation and add platform-independent *semantic and interaction* documentation. Map to native Ratatui widgets for terminal. Do not create a universal renderer or demand same visual output.

**Alternatives:** (A) separate autonomous TUI design system (duplication/drift); (B) universal component abstraction that replaces web CSS (breaks current intent, premature complexity); (C) CSS itself as runtime input to every platform (unsupported syntax and semantics). **Confidence:** high as a starting architecture. **Promotion gate:** two unrelated consumers implement common pattern contracts without hiding platform semantics.

## TUI-002 — Tokens before runtime stylesheets

**Proposed:** Prove a typed Rust theme palette projected from public semantic role identities, retaining CSS token authority and release contracts. CSS-like terminal style parsers are research alternatives rather than mandatory dependencies.

**Alternatives:** duplicate palette per app; generated platform-neutral schema replacing CSS authority; CSS runtime cascade. **Confidence:** medium, because exact value/source propagation through CSS overrides is unsolved. Role coverage and drift checking are *not* unsolved: the Tailwind adapter's `projection.tsv` and `ds-check tailwind` already provide that pattern, so only per-brand, per-scheme value resolution is new. **Promotion gate:** live browser computed-token comparison; quantified drift; brand alias/scheme behavior; low-color tests.

## TUI-003 — Patterns before component breadth

**Proposed:** Publish internal pattern specs first (focus navigation, list/picker, confirmation, feedback). Start reusable code only after consumer evidence. Component contract is state/events/a11y/keyboard behavior + styling roles, not just a screenshot or widget name.

**Alternatives:** import full component library as the Design System; copy controls independently to each app; build generic runtime now. **Confidence:** high. **Promotion gate:** demonstration in Prompt-TUI **and** a materially different Rust terminal consumer.

## TUI-004 — Ratatui first, runtime optional

**Proposed:** Ratatui + compatible Crossterm for initial terminal proof; compare native widgets, `ratatui-textarea`, and ratcn for real interactions. Do not introduce a second event engine by default. Test the existing Workbench backend/event policies rather than silently overriding them.

**Alternatives:** Cursive, bare Crossterm, tui-realm, ratcn for all controls, bespoke runtime. **Confidence:** medium-high given existing consumers. **Promotion gate:** measured task and lifecycle tests with dependency analysis.

## TUI-005 — Accessibility is an independent platform obligation

**Proposed:** Define keyboard-only operation, text/status feedback, no-color, linear CLI fallback and terminal capability handling. Treat accessible-technology support as unverified until tested. ARIA/HTML and CSS WCAG evidence cannot be inherited by Ratatui.

**Alternatives:** claim equivalence through common naming; provide only full-screen visual UI. **Confidence:** high. **Promotion gate:** real terminal, screen-reader/assistive-tech tests where support exists, explicit unresolved limitations.

## TUI-006 — Documentation and packaging boundary

**Proposed:** Keep this research in `docs/proposals/terminal-ui/`, classified `internal`, linked from source documentation but not the published CSS archive. No `core.css`, `exports.tsv`, `tokens.tsv` or shipped release inventory modifications. New Rust adapter/crate requires a separate release and compatibility decision.

**Alternatives:** add draft docs into the consumer release (risks implicit promises and broken references); place plans only in application workspaces (knowledge divergence). **Confidence:** high. **Promotion gate:** explicit packaging and consumer contract review.

## TUI-007 — One presentation contract for CLI, TUI and shell themes

**Proposed (owner direction, 2026-12-08):** Extend the semantic roles and token projection beyond interactive TUI to the human-readable presentation of non-interactive CLI output and to generated themes for terminals, prompts, editors, pagers and diff views. The Design System owns semantic roles, presentation conventions and theme projections. Each consumer owns its commands, result data and machine-readable schema, exit-code meanings, side effects and operational behavior, and machine output carries no presentation. The tools workspace owns tool discovery, any registry and generic tool implementations. Conventions are applied through established CLI and TUI libraries, not per-tool styling, and must be usable without a Design System crate. An optional shared styling library comes only after the evidence below and a separate packaging decision (as in TUI-006); this proposal changes no export, token or release inventory. See the [ownership table](README.md#owner-direction-2026-12-08-cli-output-shell-themes-and-shared-libraries).

**Alternatives:** each tool styles its own output (drift); a single CLI framework mandated for every consumer (over-coupling); Design System conventions that also fix result schemas or exit codes (takes over consumer behavior); TUI-only scope (CLI output and shell themes stay inconsistent). **Confidence:** medium; the CLI output conventions need a survey of current consumer output first. **Promotion gate:** the same conventions shown in two materially different command-line consumers, with redirected plain and JSON stdout free of ANSI sequences, progress and diagnostics on stderr, correct `NO_COLOR` and no-TTY behavior, and each consumer's exit codes and result schema unchanged against its own pre-trial baseline; plus one generated terminal theme whose role mapping is checked against `tokens.tsv` and whose contrast is verified after quantization to 256, 16 and monochrome. These gates are independent of the TUI gates in TUI-003 to TUI-005: evidence for one does not satisfy the other. Planning documents are not evidence of implementation.

## Questions to answer in later sessions

1. Should the longer-term authoritative source become a neutral typed schema generating CSS, or remain CSS with a validated Rust projection? What are the costs to current browser/theming contracts?
2. What is the lowest stable pattern unit: documentation, theme/style helpers, a headless interaction controller, or full widgets? Which pairs can be demonstrated in two products? Prior art: gpui-component splits unstyled behavior (`gpui-base`) from the styled layer, and ratcn splits paint-only widgets from optional event routing.
3. How much cross-platform behavioral parity is useful when web uses native semantics and terminal uses manual focus/event routing?
4. Which terminal emulators, platforms, accessibility tools and workbench/SSH configurations form the support matrix?
5. Will a future GPUI desktop consumer actually exist? If not, avoid native-desktop adapter commitments. If one does, compare Zed's `ui` crate and longbridge/gpui-component as the reference component layers.
6. Can existing ratcn/ratatui components be used as dependencies, or does source-copy maintenance better fit audited/pinned releases?
7. Who owns token generation and versioning if terminals add additional roles such as status/pending/focus border that current CSS tokens do not express?
8. What explicit owner acceptance and new ADR format should mark these proposals as decided?
9. If an optional terminal styling library is earned (TUI-007), does it live in this repository's `adapters/` beside the Tailwind adapter, or in the tools workspace as a consumer of the projection? Who packages and distributes generated themes to stations?

See the [roadmap](verification-and-roadmap.md) and [source ledger](sources.md).

