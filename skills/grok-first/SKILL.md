---
name: grok-first
description: "Route implementation work to Grok Build CLI; Claude specs, reviews, verifies."
---

# Grok First

Claude Code sessions only. Grok Build / other harnesses: skip; never self-delegate.

Rationale: Claude (Opus/Sonnet) tokens are metered + expensive; Grok Build is the cheap/fast coding workhorse. Grok Build is usually better and faster at writing/implementing code at volume; Claude wins at ergonomics — judgment, design, spec-writing, review, orchestration. So Grok types, Claude thinks and verifies.

## Route

Delegate to Grok Build (default for hands-on work):

- implementation from a frozen spec; refactors; mechanical migrations
- bug fixes with known repro; test writing; coverage fills
- CI fixes, dependency bumps, scripts/tooling
- bulk codebase exploration where raw reading ≫ the answer

Keep in Claude:

- design, API design, architecture, naming, UX judgment
- tasks where writing the spec IS the work (ambiguity = design)
- tiny edits (~<20 lines, single obvious change) — delegation overhead loses
- anything needing session tools Claude alone has: MCP (browser/computer-use/chronicle), 1Password, secrets
- destructive/irreversible ops, releases, pushes, GitHub mutations — Claude-side per git rules
- review of Grok output — never delegated, never skipped

Mixed task: Claude designs first, freezes spec, delegates build-out.
Heuristic: prompt reads as a work order → delegate; writing it forces decisions → design, Claude.
Portfolio/multi-repo work: `$maintainer-orchestrator` instead.

## Invoke

Prompt via temp file, never inline quoting:

```bash
P=$(mktemp); cat >"$P" <<'EOF'
<goal, repo + key paths, constraints ("don't touch X"), non-goals, proof expected, output shape>
EOF
command grok --prompt-file "$P" --cwd <repo> \
  --yolo --effort high \
  > /tmp/grok-last.md 2>/dev/null
```

- `--yolo` / `--always-approve` is the house default; Grok may run commands/tests freely. Keep prompts scoped to the target repo.
- `command grok` bypasses interactive shell wrappers/aliases; if not on PATH: `~/.grok/bin/grok` or `~/.local/bin/grok`
- Auth: interactive login is fine on a laptop; for CI/headless set `XAI_API_KEY`
- stderr suppressed (thinking/noise bloats context); drop `2>/dev/null` only to debug a failing run
- read `/tmp/grok-last.md` for the result; don't parse streaming-json unless you need it
- optional model pin: `-m grok-build` (or current default coding model)
- optional self-check: add `--check` so Grok appends a verification loop before exit
- long runs: Bash `run_in_background`, read the output file on exit; don't kill quiet runs <30 min
- parallel independent tasks OK: separate repos/dirs, separate output files (`/tmp/grok-<task>.md`)
- isolate side effects when useful: add `--worktree [name]` (optionally `--ref <branch/commit>`)

Need session id for later resume — use JSON once, then plain:

```bash
OUT=$(mktemp)
command grok --prompt-file "$P" --cwd <repo> \
  --yolo --effort high --output-format json \
  >"$OUT" 2>/dev/null
jq -r '.text // empty' "$OUT" > /tmp/grok-last.md
SID=$(jq -r '.sessionId // empty' "$OUT")
# persist SID if you will resume by id: echo "$SID" > /tmp/grok-last.sid
```

Follow-up fixes — cheaper than fresh runs, keeps context. Prefer continue-in-cwd or explicit resume:

```bash
# most recent session for that cwd
command grok --prompt-file "$P2" --cwd <repo> \
  --yolo --effort high -c \
  > /tmp/grok-last.md 2>/dev/null

# or explicit session id from a prior --output-format json run
command grok --prompt-file "$P2" --cwd <repo> \
  --yolo --effort high --resume "$SID" \
  > /tmp/grok-last.md 2>/dev/null
```

Optional: `grok export <sessionId>` dumps a full transcript as Markdown if you need more than the last assistant message.

## Prompt contract

Grok starts with zero Claude-session context. Every prompt: goal, exact repo/paths, constraints, non-goals, proof expected (exact test command), output shape ("report files changed + test output"). Spec quality decides success. Point at AGENTS.md / key files by path when conventions matter — Grok discovers project rules from `--cwd`, but a frozen work-order still wins.

## Verify (Claude, always)

- `git status -sb` + read the full diff; judge like a contributor PR
- run focused tests yourself or demand proof output; Grok claims are advisory
- iterate via `-c` / `--resume`; after 2 failed rounds, take over and do it directly
- normal closeout still applies: `$autoreview` before ship

## Economics

Win = generation + exploration tokens moved to Grok Build; Claude spends only on spec + diff review. Don't ping-pong trivia through delegation; don't re-read what Grok already summarized.
