### 2026.12.13.1100

> Main passes markdown-allowlist and readme-dedupe again.

- Docs: `CONTRIBUTING.md` moves to `.github/CONTRIBUTING.md`, which GitHub reads and the default allowlist covers.
- Docs: the `docs/usage` pages are deleted; their facts move into the Javadoc of `LogPlugin`, `JfrPlugin` and both OpenTelemetry plugins.
- Docs: the README keeps its title and summary; the field visibility rule moves into the `Event` Javadoc.
