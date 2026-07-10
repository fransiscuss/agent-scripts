---
name: copilot-first
description: "Route implementation work to GitHub Copilot CLI; Claude specs, reviews, verifies."
---

# Copilot First

Claude Code sessions only. Copilot CLI / other harnesses: skip; never self-delegate.

Rationale: Claude (Opus/Sonnet) tokens are metered + expensive; GitHub Copilot CLI rides an existing Copilot subscription and is a strong bulk coding/agent workhorse. Copilot is usually better value at writing/implementing code at volume in GitHub-centric repos; Claude wins at ergonomics — judgment, design, spec-writing, review, orchestration. So Copilot types, Claude thinks and verifies.

## Route

Delegate to Copilot CLI (default for hands-on work):

- implementation from a frozen spec; refactors; mechanical migrations
- bug fixes with known repro; test writing; coverage fills
- CI fixes, dependency bumps, scripts/tooling
- bulk codebase exploration where raw reading ≫ the answer
- GitHub-flavored work that benefits from built-in GitHub MCP (issues/PRs) when enabled

Keep in Claude:

- design, API design, architecture, naming, UX judgment
- tasks where writing the spec IS the work (ambiguity = design)
- tiny edits (~<20 lines, single obvious change) — delegation overhead loses
- anything needing session tools Claude alone has: MCP (browser/computer-use/chronicle), 1Password, secrets
- destructive/irreversible ops, releases, pushes, GitHub mutations — Claude-side per git rules
- review of Copilot output — never delegated, never skipped

Mixed task: Claude designs first, freezes spec, delegates build-out.
Heuristic: prompt reads as a work order → delegate; writing it forces decisions → design, Claude.
Portfolio/multi-repo work: `$maintainer-orchestrator` instead.

## Invoke

Prompt via temp file, never inline quoting. Non-interactive mode is `-p` / `--prompt` (required for scripting). House default auto-approves tools:

```bash
P=$(mktemp); cat >"$P" <<'EOF'
<goal, repo + key paths, constraints ("don't touch X"), non-goals, proof expected, output shape>
EOF
command copilot -C <repo> \
  -p "$(cat "$P")" \
  --yolo --effort high -s \
  > /tmp/copilot-last.md 2>/dev/null
```

- `--yolo` / `--allow-all` is the house default (tools + paths + URLs). Minimum for non-interactive tool use is `--allow-all-tools` (also via `COPILOT_ALLOW_ALL`). Prefer scoped prompts over blanket path access when possible.
- `-C <directory>` sets the working directory before anything else (same idea as Codex `-C`).
- `-s` / `--silent` prints only the agent response (cleaner for Claude to read).
- `command copilot` bypasses interactive shell wrappers/aliases; install via GitHub’s Copilot CLI package.
- Auth: `copilot login` on a laptop; for CI/headless set (first match wins) `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, or `GITHUB_TOKEN`. Fine-grained PAT needs **Copilot Requests**; classic `ghp_` PATs are not supported.
- stderr suppressed (noise bloats context); drop `2>/dev/null` only to debug a failing run
- read `/tmp/copilot-last.md` for the result; don't parse JSONL unless you need events
- optional model pin: `--model gpt-5.4` (or `auto` / whatever the account exposes)
- optional effort: `--effort` / `--reasoning-effort` with `none|minimal|low|medium|high|xhigh|max`
- optional: `--add-dir <path>` for extra allowed roots; `--share[=path]` to dump a session markdown after non-interactive completion
- long runs: Bash `run_in_background`, read the output file on exit; don't kill quiet runs <30 min
- parallel independent tasks OK: separate repos/dirs, separate output files (`/tmp/copilot-<task>.md`)

Need event stream / machine parsing — use JSONL once:

```bash
OUT=$(mktemp)
command copilot -C <repo> -p "$(cat "$P")" --yolo --effort high \
  --output-format json >"$OUT" 2>/dev/null
# JSONL: one object per line; extract last agent text as needed
# prefer -s text mode for simple Claude consumption
cp "$OUT" /tmp/copilot-last.jsonl
```

Follow-up fixes — cheaper than fresh runs, keeps context:

```bash
# most recent session
command copilot -C <repo> -p "$(cat "$P2")" \
  --yolo --effort high -s --continue \
  > /tmp/copilot-last.md 2>/dev/null

# explicit session id / name / id-prefix
command copilot -C <repo> -p "$(cat "$P2")" \
  --yolo --effort high -s --resume="$SID" \
  > /tmp/copilot-last.md 2>/dev/null
```

Optional: `--share=/tmp/copilot-session.md` after non-interactive runs for a full transcript; or name sessions with `-n` / `--name` for easier `--resume="my feature"`.

## Prompt contract

Copilot starts with zero Claude-session context. Every prompt: goal, exact repo/paths, constraints, non-goals, proof expected (exact test command), output shape ("report files changed + test output"). Spec quality decides success. Point at `AGENTS.md` / `.github/copilot-instructions.md` / key files by path when conventions matter — Copilot loads project instructions from the cwd, but a frozen work-order still wins.

## Verify (Claude, always)

- `git status -sb` + read the full diff; judge like a contributor PR
- run focused tests yourself or demand proof output; Copilot claims are advisory
- iterate via `--continue` / `--resume`; after 2 failed rounds, take over and do it directly
- normal closeout still applies: `$autoreview` before ship

## Economics

Win = generation + exploration tokens moved to Copilot CLI; Claude spends only on spec + diff review. Don't ping-pong trivia through delegation; don't re-read what Copilot already summarized. Watch Copilot AI credits / plan limits on long YOLO runs (`--max-ai-credits` if you need a hard cap).
