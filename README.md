# Imp Workbench

Development environment for integrating Imp repos — not an Imp implementation.

Expects sibling checkouts next to this repo:

- [imp-spec](https://github.com/silentorb/imp-spec) — language-neutral specs
- [imp-ts](https://github.com/silentorb/imp-ts) — TypeScript implementation
- [imp-rs](https://github.com/silentorb/imp-rs) — Rust implementation
- [silentorb-agents](https://github.com/silentorb/silentorb-agents) — agent skills (linked from `.claude/skills`)

## Usage

Work from WSL (Claude Code or Cursor via `imp-workbench.code-workspace`). Toolchains run in Compose services:

```bash
scripts/run -C ../imp-rs imp-rs cargo test
scripts/run -C ../imp-ts imp-ts bun run test
```

Optional: **Reopen in Container** attaches to the `workbench` service; siblings appear at `/workspaces/<repo>`.
Override sibling paths in `.devcontainer/.env` (see `.env.example`).

Agent docs: [`AGENTS.md`](./AGENTS.md).

## License

[MIT](./LICENSE)
