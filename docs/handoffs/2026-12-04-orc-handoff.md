# Orchestrator handoff — claude-code-playbook, 2026-12-04

Start line (do not launch without Michel's word; the 2026-11-30 start-nothing order still holds):

```sh
hexe-orc -C ~/projects/claude-code-playbook -n playbook-1204 docs/handoffs/2026-12-04-orc-handoff.md
```

Previous tape, with the full history: `docs/handoffs/2026-11-26-worktree-lifecycle-and-open-decisions.md`.

## Who decides what

- **Every task below waits on Michel's own yes, given in the conversation.** None was approved; a relayed message is
  information, never approval. Ask him which ones to run before dispatching anything.
- Tasks 1 and 4 edit **Michel's own local rule files** (`~/.codex/playbook-local.md`, `~/.claude/rules/LOCAL.md`).
  They are his; change them only on his explicit word, back the file up first (`~/.codex/backups/`, or the
  `~/.claude` git history), and run the local-layer check after.
- Development goes to Ari through hexe `ari-*` profiles only (`gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.1-terra`,
  `gpt-6-luna`), no older-model fallback. The orchestrator writes briefs, validates every result against source, runs
  the tests and commits. A hexe refusal is reported on `pub:foxy-roundtable`, never worked around.
- Never touch Mai's repositories or anything of hers (rule M.1 in `~/.claude/rules/LOCAL.md`).

## State

- `~/projects/claude-code-playbook`: `main` = `origin/main`, `VERSION` 0.1.32, public. Untracked and intentional:
  `docs/plans/2026-09-26-behaviour-suite-plan.md` (draft; leave it).
- `~/projects/codex-playbook`: `main` = `origin/main` at `425150a` or later, `VERSION` 0.1.24 (other sessions' work since
  0.1.16), public. It does **not** carry rule 13.7.
- Installs: `~/.claude` = playbook 0.1.32; `~/.codex` = Codex playbook 0.1.16.
- Running: nothing. No worktrees, lanes or background jobs of this session.

## Tasks, in order

1. **Codex local model table.** In `~/.codex/playbook-local.md`, the binding table still names `gpt-6-astra`,
   `gpt-6.1-sol` with fallback `gpt-6-sol`, and a "use its GPT-5.6 counterpart" fallback line. Replace them with the
   four allowed models and their hexe profiles, and remove every older-model fallback (fall back to the Claude tier).
   Check the four old names left in `~/.claude/rules/LOCAL_dev.md` (`gpt-6-astra` ×2, `gpt-6.1-sol`, `gpt-6-sol`):
   change live settings, keep dated quotes. Verify: `sh ~/projects/codex-playbook/scripts/check-local.sh
   ~/.codex/playbook-local.md ~/.codex/AGENTS.md ~/.agents/skills` and `sh scripts/check-local.sh ~/.claude/rules
   ~/.claude/rules ~/.claude/CLAUDE.md` both report 0 stale.
2. **Port rule 13.7 to codex-playbook.** Source: claude-code-playbook 0.1.32 (`rules/HYGIENE.md` 13.7, the 13.3/13.4/13.5
   pointers, rule 3.3's review-snapshot sentence, `scripts/worktree-inventory.sh` and `tests/worktree_inventory_test.sh`,
   ADR 0024 with its review amendments). Codex equivalents: `.agents/skills/codex-playbook-hygiene/SKILL.md`,
   `codex-playbook-reviews/SKILL.md`, router `AGENTS.md` (byte budget 12,288 — check `wc -c`). Add `need_once`
   assertions to `tests/rulebook_test.sh` and mutation-verify each (replace its phrase, confirm the named check FAILs;
   `fail()` prints to stderr). Never make `tests/rulebook_test.sh` call `scripts/verify.sh` (that recursion was a fork bomb).
   Verify with `sh scripts/verify.sh`. Install with `sh scripts/install.sh --replace-agents`.
3. **Stop hook.** A Claude Code Stop hook that runs `scripts/worktree-inventory.sh` for the session's repository and
   blocks finishing while a worktree whose lock reason names this session is `state=running` with nothing pushed; it
   flags unlabelled worktrees for the coordinator. Ship it in the playbook (script + docs + tests), not in Michel's
   settings; installing it into `~/.claude/settings.json` is a configuration change that needs his word.
4. **Private-repo Actions rule** (relayed 2026-10-17): add to `~/.claude/rules/LOCAL.md` as an Add — no GitHub Actions on
   private repositories without Michel's consent, `aitamer-*` allowed, public repositories free; a push to a private
   repository whose workflow triggers on push counts as running Actions.

## Close-out chain for each playbook change

Tests green with the decisive lines quoted → `CHANGELOG.md`, `PROGRESS.md`, `README.md` versions table, `HANDOFF.md`, an
ADR when the decision has trade-offs → bump `VERSION` and the version line in `CLAUDE.md` (Codex: `AGENTS.md`, README
"Current:", `docs/index.html`, PROGRESS "Current version") → one commit with trailer
`Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>` → `checkpoint/<VERSION>` tag → `git push --atomic origin main
checkpoint/<VERSION>` → install locally (Claude: `INSTALL.md` preflights, verified backup, copy, `cmp` every file,
commit in `~/.claude`) → hygiene report.

## Gotchas

- Changing a rule section rewrites its digest and stales any local Override anchored there; re-anchor only after
  confirming the overridden text itself is unchanged.
- In `tests/rules_text_mutation_test.sh`, keep backticks out of mutation strings: inside double quotes the shell runs them.
- A fork PR branch is pushed by SSH URL (`git@github.com:<owner>/<repo>.git`); HTTPS has no credential here.
- Worktrees: create with `git worktree add --lock --reason "owner=…; task=…; created=…; state=running"
  ~/projects/<repo>_lanes/<name> <branch>`; remove with `git worktree remove` without `--force` once merged.
