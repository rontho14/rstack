# Sources

| source | author | license | upstream | pinned revision | relationship |
|---|---|---|---|---|---|
| `pstack` | Lauren Tan (poteto) | MIT | https://github.com/cursor/plugins/tree/main/pstack | `af458a9b16b38f5777f6961c27cd628910380dfa` | source of truth for adapted `tdd`, `unslop`, `correct`, `create-/maintain-verification-skill`, `create-/maintain-formal-verification-skill`, and `statechart` (re-synced 2026-12-30; vendor snapshot at `23a56e2dac2efd54788056db8eced26e371d7b5e`) |
| `cursor-team-kit` | Cursor | MIT | https://github.com/cursor/plugins/tree/main/cursor-team-kit | `23a56e2dac2efd54788056db8eced26e371d7b5e` | cherry-picked, reviewed per skill |
| `mattpocock-skills` | Matt Pocock | MIT | https://github.com/mattpocock/skills | `6654f6b60cd9d5be8b54c6fafe44346dabeb3b76` | under evaluation |
| `openclaw` | OpenClaw Foundation | MIT | https://github.com/openclaw/openclaw/tree/main/.agents/skills/test-audit | `5050eb796c4ec58f301cf20fd5269e506a257c8d` | `test-audit` only; adapted into rstack (imported 2026-09-24) |
| `tstack` | Theo Browne | MIT | https://github.com/t3dotgg/tstack/tree/main/skills/council | `1085050f3baed1ac724caa4a8166145fb2ac88af` | `council` only; adapted into rstack (imported 2026-11-06) |

Imported 2026-09-01. Update the pinned revision on every re-sync.

## Known name collisions

| name | where | note |
|---|---|---|
| `unslop` | pstack, rstack | rstack's was adapted from pstack's |
| `grill-me` | mattpocock, rstack | rstack's was adapted from mattpocock's |
| `research` | mattpocock, rstack | rstack's was adapted from mattpocock's |

No collisions between pstack and cursor-team-kit.
