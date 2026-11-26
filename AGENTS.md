# AGENTS Guide — Imp Workbench

Integration workspace for the Imp repos. **Not** an Imp implementation: workbench-owned files are `.devcontainer/`, `docker/`, `scripts/`, and these docs.

## Repos

Siblings of this workbench (`../<repo>`; inside containers `/workspaces/<repo>`). Follow each repo's own `AGENTS.md` when editing it.

| Repo | Role |
| --- | --- |
| `../imp-spec` | Language-neutral specs |
| `../imp-ts` | TypeScript implementation |
| `../imp-rs` | Rust implementation |

## Cross-repo Imp changes

Functional Imp changes update **spec and implementations together** (`imp-spec` plus `imp-ts` and/or `imp-rs`). Watch for drift between docs, TypeScript, and Rust; reconcile in-scope divergence in the same task and call out any that remains.

## Running things

Toolchains live in Compose services, not on the host. From the workbench root (`-C` targets a sibling, like `git -C`):

```bash
scripts/run [-C <dir>] <service> <cmd...>  # starts the service if needed; maps $PWD to /workspaces/...
scripts/compose ps | logs <svc> | build <svc>
scripts/compose rebuild <svc>     # after Dockerfile changes
```

| Service | Toolchain | Example (from the workbench root) |
| --- | --- | --- |
| `imp-rs` | Rust | `scripts/run -C ../imp-rs imp-rs cargo test` |
| `imp-ts` | Bun | `scripts/run -C ../imp-ts imp-ts bun run test` |
| `workbench` | none (optional IDE attach, profile `ide`) | — |

Don't `down` or recreate services without asking: Cursor may be attached to the stack.

## Plan verification

| Repo | Full verify |
| --- | --- |
| workbench | none (tooling/docs) — `scripts/compose config -q` when compose changes |
| `../imp-spec`, `../imp-ts`, `../imp-rs` | see that repo's `AGENTS.md` (run via `scripts/run`) |

## Conventions

- `.devcontainer/.env` is local (template: `.env.example`); defaults assume sibling checkouts.
- Skills (`.claude/skills`, `.agents/skills`) are symlinks into the sibling `../silentorb-agents` checkout.
- `scripts/push` pushes the sibling repos and this one.
- Keep Dockerfile / compose changes focused.
