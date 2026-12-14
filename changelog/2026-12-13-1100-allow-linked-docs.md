### 2026.12.13.1100

> Main passes markdown-allowlist and readme-dedupe again.

- Fix: `markdownAllowlist.allow` names only `CONTRIBUTING.md` and the three `docs/usage` pages, by exact path, with no glob and no default entry.
- Fix: the `checkVersions` pin, which matched the default, is gone.
- Docs: the README keeps its title and summary; the field visibility rule moves into the `Event` doc comments.
