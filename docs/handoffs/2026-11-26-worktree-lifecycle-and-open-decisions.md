# Handoff — 2026-11-26: worktree lifecycle merged; open decisions

Written because the owner's plan reached 97 % usage: start nothing new, write the handoff, go quiet.

## Exact state

- **claude-code-playbook:** `main` = `origin/main` at `33ecd2f` (merge of PR #2), `VERSION` 0.1.32, tag
  `checkpoint/0.1.32` pushed. All suites green on that commit: 207 / 93 / 53 / 403 wording / 216 mutation /
  291 installer / 22 worktree-inventory. Untracked and intentionally left: `docs/plans/2026-09-26-behaviour-suite-plan.md`
  (a draft; its size is still undecided).
- **codex-playbook:** `main` at `04ca7ea`, `VERSION` 0.1.16, `checkpoint/0.1.16` pushed. It does **not** yet carry rule 13.7.
- **Owner installs:** `~/.claude` = 0.1.32 (commit `ebf8e17` in `~/.claude`, backup `~/.claude/rules.backup-2026-11-02-050901/`),
  local layer current (`check-local.sh`: 6 searches, 0 stale). `~/.codex` = Codex 0.1.16.
- **Running:** nothing. No subagents, no hexe lanes, no background commands, no worktrees of this session.
  The only extra worktrees on these two repositories are hexe's own runs (4 on claude-code-playbook, 5 on
  codex-playbook, under `~/.local/share/hexe/worktrees/`) — not this session's, untouched.

## Done since the last handoff (2026-09-29)

0.1.26 refusal is not a classification · 0.1.27 batched mechanical review (ADR 0021) · 0.1.28 Haiku 5.5 qualified for
mechanical review (ADR 0022) · 0.1.32 PR #2 merged with review amendments (secret check before `rescue/` pushes,
rule 3.3 review snapshot moved to `<repo>_lanes/`, tool-managed worktrees left in place, claim in the creating
command `git worktree add --lock --reason`, ADR 0024). Codex editions 0.1.14–0.1.16 ported the first three.
Owner's local layer: MAI boundary rewritten (Uncle Opus owns her code; Foxy and Uncle Opus her runtime freely).

## Next, in order — each waits on the owner's yes

1. **Codex local model table** (`~/.codex/playbook-local.md`): still names `gpt-6-astra`, `gpt-6.1-sol` with fallback
   `gpt-6-sol`, and a GPT-5.6 fallback rule. The owner's relayed rule (2026-11-24) allows only `gpt-6.2-astra`,
   `gpt-6.2-sol`, `gpt-6.1-terra`, `gpt-6-luna`, through hexe `ari-*` profiles, with no older-model fallback.
   Not edited, because the instruction arrived relayed. `LOCAL_dev.md` was updated by another session; four old
   names remain there, unchecked whether live or historical.
2. **Port rule 13.7 to codex-playbook.**
3. **Stop hook:** block a session from finishing while it owns a worktree still `state=running` with nothing pushed,
   built on `scripts/worktree-inventory.sh`.
4. **Relayed rule not yet in the local layer:** no GitHub Actions on private repos (except `aitamer-*`) without the
   owner's consent; offered to add it to `LOCAL.md`, no answer yet.

Dispatched work for any of these goes through hexe `ari-*` profiles only (owner's relay, 2026-11-25); Claude
coordinates and validates.

## Gotchas

- This session has no bridge identity; shared-channel replies went through foxymai's session by native message.
- Pushing to a contributor's fork needs the SSH URL (`git@github.com:<owner>/<repo>.git`); HTTPS has no credential here.
- In `tests/rules_text_mutation_test.sh`, a phrase with backticks inside the double-quoted mutation is run by the shell
  and tests nothing; keep backticks out of mutation strings.

## Addendum — 2026-12-01, before tokens run out

- **State unchanged here:** claude-code-playbook `main` = `origin/main` at `bc1c7fd` before this addendum, `VERSION` 0.1.32.
  codex-playbook `main` = `origin/main` at `425150a` (moved by other sessions' dashboard work since 0.1.16; this session
  made none of it). Owner installs unchanged.
- **Running:** nothing. No subagents, no hexe lanes, no background commands, no worktrees of this session. Teardown: none needed.
- **New standing orders, relayed (2026-11-24 to 11-29), followed in this session but not written into any rule file:**
  development goes only to Ari through hexe `ari-*` profiles (`gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.1-terra`,
  `gpt-6-luna`), no older model as a fallback; Claude does orchestration and validation only; Uncle Opus is exempt in
  Mai's project; a hexe refusal is reported on `pub:foxy-roundtable`, never worked around on Claude. Whoever picks up the
  four items above dispatches the edits to Ari and validates them.
- **Disk:** hygiene passes on 11-25, 11-28, 11-29 (twice) and 11-30 freed nothing here, because this session owns no build
  output. `/` swung between 19 and 109 GB free. Largest holders measured 2026-11-29, none this session's:
  `~/.local/share` 68 GB, `~/.cache` 31 GB, `~/.rustup` 26 GB, `headless-executioner` 44 GB, `mini-mrv-evidence` 27.5 GB,
  `task-orc` 24.8 GB, `the-one-mcp` 19.5 GB.
- **The four decisions above still wait on the owner's own yes**, unchanged.
