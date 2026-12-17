# Semantic tokens and terminal theme projection

**Status:** research/specification candidate. No terminal tokens or API have been published.

## Existing source of truth

The current CSS authority is [tokens.tsv](https://github.com/luckgrid/design-system/blob/main/tokens.tsv), [token architecture](https://github.com/luckgrid/design-system/blob/main/docs/architecture/tokens.md) and [theme](https://github.com/luckgrid/design-system/blob/main/docs/architecture/theme.md). Semantic `--ds-*` roles are public-preview; `--ds-ref-*` reference values are internal and **not** an override seam. Brand themes map to public roles. Light/dark color values can resolve through CSS `light-dark()` using the effective `color-scheme`; the documented browser contract is a root `data-ds-scheme` hook and system preference.

Do **not** generate another authoritative source by copy/pasting resolved RGB values into unrelated apps. A terminal projection should reference role identity, and explicitly record how theme values were resolved. A stable shared source format and export compiler remain open questions.

## In-repository precedent: the Tailwind adapter projection

The repository already projects semantic roles to a second target and checks that projection mechanically. [`adapters/tailwind/projection.tsv`](https://github.com/luckgrid/design-system/blob/main/adapters/tailwind/projection.tsv) maps all 38 `public-preview` semantic `--ds-*` roles to Tailwind theme variables and explicitly excludes the 29 internal `--ds-ref-*` values, one row per role with a recorded disposition. `ds-check tailwind` verifies that table against `tokens.tsv`, `adapter-exports.tsv` and `bootstrap-surfaces.tsv`, so an added, removed or renamed role fails the check rather than drifting silently. See the [Tailwind adapter architecture](https://github.com/luckgrid/design-system/blob/main/docs/architecture/tailwind.md).

A terminal projection should reuse this shape rather than invent a new one:

- a `projection.tsv`-style table with one row per public role and a disposition such as `projected`, `reinterpreted` (e.g. spacing to cells) or `omitted` (e.g. font families), so the mapping candidate below becomes checkable data instead of prose;
- internal `--ds-ref-*` rows recorded as excluded, exactly as the Tailwind table does;
- a `ds-check` subcommand that fails when `tokens.tsv` and the terminal table disagree;
- registration through `adapter-exports.tsv` and the existing `adapters/` directory if code is ever promoted.

**Where the precedent stops.** The Tailwind adapter uses `@theme inline` so the browser keeps resolving live aliases, `light-dark()` and consumer overrides at runtime. A terminal has no CSS engine, so a terminal projection needs **resolved** color values per brand and scheme. That resolution step (the computed-browser fixture described below) is the genuinely new part, and the only part not already solved in this repository.

## Mapping candidate

| Current semantic role | Terminal candidate | Transfer status / limits |
| --- | --- | --- |
| `--ds-color-canvas` | pane/screen background | semantic yes; terminal defaults may be transparent/unknown |
| `--ds-color-surface` | separated panel fill | yes; omit fill or draw border in constrained palettes |
| `--ds-color-text` | foreground | yes |
| `--ds-color-text-muted` | secondary copy | yes; terminal contrast depends on actual palette |
| `--ds-color-border` | separators/border glyph color | yes; terminals may lack contrast or box-drawing glyphs |
| `--ds-color-accent` | primary emphasis | yes; avoid color-only focus/selection |
| `--ds-color-on-accent` | text over accent background | yes; validate contrast after quantization |
| `--ds-color-critical` | errors/destructive actions | yes; pair with text/symbol |
| `--ds-color-highlight` | selected/current background | yes; distinguish selection from focus |
| `--ds-color-focus` | focused border/marker/emphasis | semantic yes; CSS alias of accent by default, but terminal needs non-color cue |
| `--ds-font-body` / heading / code | terminal-provided glyph face | **not** portable as font family settings |
| `--ds-text-*` / `--ds-leading-*` | text hierarchy by labels, emphasis and region spacing | not pixel/line-height transferable |
| `--ds-weight-*` | normal/bold modifiers | conditional; font/terminal determines effect |
| `--ds-space-*` | integer cell gutters, gaps, controls | relationship transferable; values require new cell-specific scale |
| border width, focus width/offset, radius | border glyphs and separate focus indicator | meaning partially transferable, not CSS units/rounded corners |
| `--ds-size-target-min` | minimum usable keyboard/pointer target | reinterpret for cells and keyboard, not 2.75rem |
| `--ds-size-measure` | capped column/line width | translate to display cells after Unicode-width measurement |

These mappings are **proposals**, not one-to-one transformations. No terminal adapter should claim standards compliance solely by inheriting the CSS token names.

## Projection pipeline hypotheses

**Preferred first experiment: typed Rust palette using role identities.** For a chosen brand and scheme, resolve the CSS public roles in a controlled browser fixture, export explicit RGB/theme fixture values for comparison, and load a typed terminal palette. Any generated snapshot is a *derivative fixture*, not the canonical token definition. Document regeneration, and implement drift detection the way the Tailwind projection does: a role table checked against `tokens.tsv` by `ds-check`. Terminal-only style modifiers (bold, underline, reversed, border glyph) stay terminal-specific.

**Alternative A: declarative source-of-truth schema.** Define typed semantic tokens once, generate CSS and Rust projections. This could remove duplicate values but would relocate existing CSS authority and alter release validation. Requires separate ADR, migration plan, and proof that dynamic CSS semantics, consumer overrides and light/dark behavior are preserved. Do **not** assume it is a harmless refactor. [Opaline](https://github.com/hyperb1iss/opaline) shows the shape working outside this repository (one token file, a Ratatui adapter and a `css` feature that emits CSS), but its CSS output is a flat palette, not this repository's cascade layers, `light-dark()` aliases and consumer override seam.

**Alternative B: CSS-like runtime engine.** Evaluate a defined CSS subset and map properties to Ratatui `Style`. Assess `var()`, theme aliases, selector specificity, inheritance, supported color parsing, event-state selectors, binary size and runtime cost. Current `core.css` includes constructs (including `light-dark()` and fluid `clamp()`) that cannot be presumed supported by a terminal CSS parser; partial compatibility is not full reuse.

## Capabilities and fallback

Define a capability record rather than blindly trusting `TERM` or `COLORTERM`. Trial ordered appearance levels: truecolor -> 256 color -> 16 color -> monochrome; support no-color, limited glyphs, unknown background, no mouse, no OSC 52 and reduced-animation behavior. For terminal default colors, do not assume the background matches CSS “canvas”: either choose intentional opaque panel backgrounds or use terminal-default foreground/background with a proven contrast strategy. Many terminals answer a query for their current foreground and background colors; ratcn's optional terminal session uses that reply to solve an adaptive theme and re-solves it when the user changes theme. That is prior art for picking the light or dark scheme, with a fallback for terminals and multiplexers that don't answer.

- Treat `NO_COLOR` and redirected output as distinct use cases; no ANSI control sequences in machine-oriented output.
- Support explicit app-selected theme and system/terminal preference where detectable; unlike browsers, terminals have no universal `prefers-color-scheme` or root `data-ds-scheme`.
- Quantize color with measured contrast checks, not naive conversion. After quantization verify text/selection/focus distinguishability and legibility in both dark and light emulator themes.
- Validate visual meaning in low-color/monochrome and after removing color. Critical, focus, selected and disabled states must have independent text/glyph cues.
- Handle wide characters, grapheme clusters, wrapping, cursor alignment and border fallback via display-cell measurements; byte length and Unicode scalar count are not layout width.
- Keep brand-specific themes with the consumer; document a mapping seam only after a real downstream mapping is proven.

## Example of a conceptual typed adapter (not compiled or committed API)

    struct TerminalPalette {
        accent: Color,
        on_accent: Color,
        text: Color,
        focus: Color,
        critical: Color,
    }

    fn action_style(p: &TerminalPalette) -> Style {
        Style::default().fg(p.on_accent).bg(p.accent)
    }

The real prototype must specify error handling, source role mapping, scheme choice, terminal capabilities, and state modifiers. The simple example cannot encode accessibility by itself.

## Theme acceptance probes

1. Browser default light/dark and an overridden brand theme: enumerate **computed** public color roles, compare with projected truecolor RGB for both schemes.
2. Verify alias behavior: changing accent maps focus where its CSS alias follows the default; verify deliberate independent focus overrides.
3. Verify actual 256/16/mono appearance in a real terminal; retain focus, selected, critical and disabled distinctions after color removal.
4. Test default terminal light/dark backgrounds, SSH/herdr nesting, resize and no-color cases.
5. Verify that unsupported role types are **documented omissions**, never silent constant substitutions.
6. Detect token inventory changes and fail projection/fixture checks rather than shipping stale mappings.
7. Separate static theme configuration from the app's ephemeral focused/selected/loading states.

Further research: [Ratatui Style](https://docs.rs/ratatui/latest/ratatui/style/struct.Style.html), [Opaline](https://github.com/hyperb1iss/opaline), [ratatui-style](https://docs.rs/ratatui-style/latest/ratatui_style/), [NO_COLOR](https://no-color.org/).


## TOML feasibility evidence (2026-12-17)

**Disposition: evidence only; M1/C3 implementation not authorized.** Keep CSS and
`tokens.tsv` authoritative. TOML is a promising *derived, internal fixture format*,
not a second source of truth, supported export, or endorsed schema. This is the
parallel token-configuration track, not completion of the terminal roadmap.
The pivot audit and C9/shared-contract gates remain unchanged.

### Small experiment

Pinned Design System `main` at
`554378b432480ddb851670cd1a43dcb42623f8c2`. Read the exact blobs of the reference
and semantic CSS, theme CSS, `tokens.tsv`, and fictional Tidewater brand fixture;
verified Git blob identities locally. No real brand or environment was accessed.
The inventory contains 38 public-preview roles and 29 internal references.

Selected six existing color roles: canvas, text, accent, on-accent, highlight,
and focus (alias of accent). The scratch representation used typed OKLCH
triples (lightness 0..1, chroma, hue in degrees), role types, reference bindings,
and semantic alias bindings. Illustrative fragment only; not a complete schema:

```toml
[reference.gray100]
type = "color"
oklch = [1.0, 0.0, 0.0]

[semantic]
color-canvas = "color"
color-focus = "color"

[theme.base.light]
color-canvas = { ref = "gray100" }
color-focus = { alias = "color-accent" }

[theme.tidewater]
extends = "base"
```

The test had complete light/dark maps for base, inherited Tidewater overrides
from the existing root brand fixture, and a synthetic higher-contrast profile
extending base. Overrides apply by role before aliases resolve, so focus
follows accent unless separately overridden. Reject missing/unknown bindings,
alias or inheritance cycles, nonfinite/mistyped/out-of-range values and
unrecognized fields in the tested scope. The synthetic contrast profile is
not a third `data-ds-scheme` value, browser forced-colors mode, or accessibility
qualification; scheme and contrast preference are separate dimensions.

| Target | Scratch output | Limit |
| --- | --- | --- |
| CSS | Isolated root declarations of the six public roles, OKLCH light/dark expressions, retained focus alias | Not imported into `core.css`; not a general CSS or cascade generator |
| Terminal | Per-profile/scheme TOML role-to-sRGB hex fixture, no ANSI or installation | Not an emulator format, runtime adapter or published contract; fail closed on out-of-gamut values |

Each target separately dispositions every inventory role: six in scope, 32
public roles explicitly out of scope, 29 internal references excluded from
projection. The scratch copy included only the source reference values needed
for the six roles, plus a synthetic black for contrast. CSS geometry, fluid
`clamp()`, font stacks, line heights and font weights are not portable terminal
values and were not projected.

### Observed results

Cloud scratch, Python 3.12.16 stdlib `tomllib`, no dependencies installed.
A restricted source-expression reader independently followed the pinned
`light-dark(var(...), var(...))`, `var(...)` and OKLCH literals for these six
roles, using only the known root brand overrides. Compared with resolved
TOML values and reparsed generated CSS expressions. This was **expression-level
parity, not browser-computed parity**.

| Profile | Scheme | CSS expression parity | Terminal fixture | Text/canvas; on-accent/accent; text/highlight (modeled sRGB) |
| --- | --- | --- | --- | --- |
| Base | light | 6/6 | 6/6 | 20.26; 5.19; 16.50 |
| Base | dark | 6/6 | 6/6 | 18.10; 8.11; 12.26 |
| Tidewater | light | 6/6 | Refused | Out of gamut |
| Tidewater | dark | 6/6 | 6/6 | 16.30; 10.45; 11.92 |
| Synthetic contrast | light | 6/6 self-consistency | 6/6 | 21.00; 21.00; 18.76 |
| Synthetic contrast | dark | 6/6 self-consistency | 6/6 | 21.00; 21.00; 20.26 |

The source Tidewater light accent `oklch(42% 0.09 195)` converts to linear
sRGB approximately `(-0.017422, 0.105808, 0.107489)`. A direct conversion is
outside gamut, so the terminal projection refused the whole palette rather
than silently clipping it. CSS preserved the original OKLCH and the focus
alias. **Resolve a color-space/gamut policy and measure perceptual drift
before claiming brand parity.** No browser gamut-mapping equivalence was assumed.

Two runs with different Python hash seeds and reversed input table ordering
produced identical outputs: three isolated CSS snippets and five terminal
palettes (the sixth refused); sorted output bundle SHA-256
`9836f022dd9c58eb8ef3210357ea9477e3f8318457548bf3d8a3217c35a7f5b9`.
Nine negative probes refused unknown override role, missing reference,
unknown alias, alias cycle, inheritance cycle, invalid color, wrong reference
type, wrong semantic type, and missing role; a tenth refused a simulated
added inventory role. Focus followed accent in all six configurations; an
independent focus override resolved correctly, but generation of a CSS
scheme-varying alias was deliberately refused. The test pinned the inventory
blob, so it cannot silently validate a different inventory.

A modeled nearest-distance quantization (RGB Euclidean, fixed reference
xterm-like 256/16 palettes, not an observed terminal) exposed a second
failure: base-light highlight and both synthetic contrast highlights
collapsed onto canvas in 16 colors. In base light, modeled on-accent/accent
was 5.80:1 at 256 colors and 4.77:1 at 16 colors. Contrast ratios alone do not
establish selection distinguishability. A selected label, marker or other
non-color cue and a separate focus cue remain necessary; actual terminal
palettes, monochrome and no-TTY/NO_COLOR behavior were not executed.

Reproducibility limits: the scratch probe and its outputs are not committed
as an implementation. The commands were
`PYTHONHASHSEED=1 python3 check.py` and
`PYTHONHASHSEED=42 python3 check.py`, with output diff empty, and the pinned
source blobs were checked using `git hash-object`. Probe SHA-256:
`2653df593e42f7e1776e5616fd01dbc5b4f011d3d107ce91a601fd0d9e297b46`;
TOML input SHA-256:
`5655f486365260525fa7b052366d668ab1a0679931a8f0b556a60f4828e84153`.
These fingerprints identify the run, not a checked-in test.
Browser launch failed because Playwright had no browser binary; the Chromium
wrapper also lacked its executable. Rust/Cargo was unavailable. No rendered
browser or terminal check, native repository check, release rehearsal, or
independent review is claimed.

### Smallest proposed implementation (held)

After explicit owner release of M1/C3 scope in an authorized code environment,
add one internal fixture and typed Rust resolver/validator with two projections
(CSS comparison fixture and terminal palette); classify every new tracked path
as internal. Use the existing Tailwind projection table pattern and
`ds-check` to require exhaustive dispositions across all public roles and
excluded internal references. Build from the pinned CSS inventory, not an
independently editable production palette. Strict parsing, deterministic
serialization (sorted roles, fixed numeric normalization, UTF-8 and LF),
type-checked reference/alias graph, single-parent inheritance with cycle
rejection, explicit scheme/profile, and intentional unsupported-role errors
are acceptance requirements. Use pinned dependencies only after review.

For generalization later, keep a typed resolved value model independent of
TOML: color (color space and channels), number (finite), length (unit and
value or explicit fluid expression), font-family (ordered families). Do not
flatten browser-relative units into terminal cells or replace a live CSS
alias with a fixed palette value silently. TOML maps naturally to typed
structures; JSON or another serialization can carry the same model when a
consumer warrants it. TypeScript and Rust consumers need not agree on a
runtime or install any parser if they consume deterministic derivatives.
Concrete Rust palette types, terminal emulator files, editor/pager themes,
and native GPUI/Swift formats are separate target mappings, each with
explicit supported roles, capabilities, rejection policy and tests; no
format or crate is approved here. Consumer brand overrides stay consumer-owned.

Acceptance: browser-computed defaults and Tidewater light/dark plus explicit
root overrides and focus alias cases; deterministic generation with reordered
input; stale-role/type and malformed/cyclic/unsupported negatives; defined
gamut handling and measured 256/16/mono fallback with legible state cues;
real terminal and no-color/no-TTY evidence; release inventory and CSS source
bytes unchanged, native checks at an exact candidate head. No release
migration is needed for this evidence-only change. M1 then C3 require
separate qualification, C9 remains partial pending site-kit/wb, E1–E5 and
the two-consumer/publication/owner gates remain open. Do not add an adapter,
crate, supported export, install, or consumer migration from this evidence.

**Human next:** decide whether to release only the isolated M1 proof (and
which gamut policy to assess), while preserving C9 and shared-contract
priorities. **Agent next:** independent evidence review; upon explicit
authorization, reproduce in a native checkout and prepare a separate
implementation candidate.
