---
name: gemini-first
description: "Route implementation work to Gemini CLI; Claude specs, reviews, verifies."
---

# Gemini First

Claude Code sessions only. Gemini CLI / other harnesses: skip; never self-delegate.

Rationale: Claude (Opus/Sonnet) tokens are metered + expensive; Gemini CLI is a strong bulk coding/agent workhorse (Pro/Flash via Google). Gemini is usually better value at writing/implementing code at volume; Claude wins at ergonomics — judgment, design, spec-writing, review, orchestration. So Gemini types, Claude thinks and verifies.

## Route

Delegate to Gemini CLI (default for hands-on work):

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
- review of Gemini output — never delegated, never skipped

Mixed task: Claude designs first, freezes spec, delegates build-out.
Heuristic: prompt reads as a work order → delegate; writing it forces decisions → design, Claude.
Portfolio/multi-repo work: `$maintainer-orchestrator` instead.

## Invoke

Prompt via temp file, never inline quoting. Gemini has no `--cwd` / `--prompt-file`; run from the target repo and feed the work order via stdin + `-p`:

```bash
P=$(mktemp); cat >"$P" <<'EOF'
<goal, repo + key paths, constraints ("don't touch X"), non-goals, proof expected, output shape>
EOF
(cd <repo> && command gemini \
  --approval-mode=yolo \
  -m pro \
  -p "Execute the work order on stdin fully. Report files changed + proof." \
  <"$P" > /tmp/gemini-last.md 2>/dev/null)
```

Equivalent short form (prompt entirely in `-p` if small enough):

```bash
(cd <repo> && command gemini --approval-mode=yolo -m pro -p "$(cat "$P")" \
  > /tmp/gemini-last.md 2>/dev/null)
```

- `--approval-mode=yolo` is the house default (auto-approve all tools). `-y` / `--yolo` still works but is deprecated in favor of `--approval-mode`. Alternatives: `auto_edit` (edits only), `plan` (read-only), `default` (prompts).
- `command gemini` bypasses interactive shell wrappers/aliases; install via npm `@google/gemini-cli` (needs a modern Node, typically ≥20).
- Auth: interactive `gemini` login on a laptop; for CI/headless set `GEMINI_API_KEY` (or the project’s configured Google auth).
- stderr suppressed (noise bloats context); drop `2>/dev/null` only to debug a failing run
- read `/tmp/gemini-last.md` for the result; don't parse `stream-json` unless you need tool events
- model pin: `-m pro` (reasoning/complex), `-m flash` (fast/cheap), `-m auto` (default), or a concrete id
- optional: `--include-directories ../lib,../docs` for multi-root; `-w` / `--worktree [name]` for isolated git worktrees (may require experimental worktrees setting)
- optional: `-s` / `--sandbox` for safer shell execution
- long runs: Bash `run_in_background`, read the output file on exit; don't kill quiet runs <30 min
- parallel independent tasks OK: separate repos/dirs, separate output files (`/tmp/gemini-<task>.md`)

Need structured output / session stats — use JSON once:

```bash
OUT=$(mktemp)
(cd <repo> && command gemini --approval-mode=yolo -m pro \
  -o json -p "$(cat "$P")" >"$OUT" 2>/dev/null)
jq -r '.response // empty' "$OUT" > /tmp/gemini-last.md
# optional: jq '.stats' "$OUT"
```

Exit codes worth knowing: `0` success, `1` general/API error, `42` bad input, `53` turn limit exceeded.

Follow-up fixes — cheaper than fresh runs, keeps context. Resume latest or by id/index:

```bash
# most recent session for the project
(cd <repo> && command gemini --approval-mode=yolo -m pro \
  -r latest -p "$(cat "$P2")" > /tmp/gemini-last.md 2>/dev/null)

# by session index from --list-sessions
(cd <repo> && command gemini --list-sessions)   # discover index
(cd <repo> && command gemini --approval-mode=yolo -m pro \
  -r 5 -p "$(cat "$P2")" > /tmp/gemini-last.md 2>/dev/null)
```

## Prompt contract

Gemini starts with zero Claude-session context. Every prompt: goal, exact repo/paths, constraints, non-goals, proof expected (exact test command), output shape ("report files changed + test output"). Spec quality decides success. Point at `GEMINI.md` / `AGENTS.md` / key files by path when conventions matter — Gemini loads project context from the cwd, but a frozen work-order still wins.

## Verify (Claude, always)

- `git status -sb` + read the full diff; judge like a contributor PR
- run focused tests yourself or demand proof output; Gemini claims are advisory
- iterate via `-r latest` / `-r <id>`; after 2 failed rounds, take over and do it directly
- normal closeout still applies: `$autoreview` before ship

## Economics

Win = generation + exploration tokens moved to Gemini CLI; Claude spends only on spec + diff review. Don't ping-pong trivia through delegation; don't re-read what Gemini already summarized. Prefer `-m flash` for mechanical bulk and `-m pro` when the work order needs deeper reasoning.
