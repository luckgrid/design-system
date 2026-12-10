# Documentation

This directory documents the code and public-preview contracts in this
repository. No external planning context is required.

Start with [Architecture](architecture/README.md) for the CSS entrypoint,
integration model, tokens, theme, base styles, layouts, primitives, hooks, and
the optional Tailwind adapter.

The [terminal UI research proposal](proposals/terminal-ui/README.md) explores
cross-platform semantic roles, native Ratatui patterns, optional style adapters,
and tests for future Rust terminal consumers. Since 2026-12-08 it also covers
presentation conventions for CLI output, possible optional terminal styling
libraries and generated shell themes; consumers keep their commands, data and
exit semantics. These pages are internal research, not supported consumer
exports or current architecture decisions.

For the browsers verified for the initial preview, and those that are not, see
[Browser support](browser-support.md).

For how the release archive is assembled and verified, see [Release](release.md).

For runnable examples, see the [fixtures guide](/fixtures/README.md). For
contributor commands and browser coverage, see the
[tests guide](/tests/README.md) and [CONTRIBUTING.md](/CONTRIBUTING.md).
