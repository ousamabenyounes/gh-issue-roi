# gh-issue-roi

> A Claude Code slash command that analyzes a GitHub repository's open issues, filters out those already covered by a PR, and ranks the remaining ones by **ROI = Business Impact ÷ Implementation Difficulty**.

Stop guessing what to work on next. `gh-issue-roi` gives you a prioritized backlog in seconds.

---

## Why this exists

When contributing to an open source project (or managing your own), three things slow you down:

1. **You pick an issue already covered by an open PR** — wasted effort, awkward duplicate.
2. **You work on a low-impact issue while critical bugs go unnoticed** — wrong priorities.
3. **You spend an hour triaging manually** — reading every issue, every PR, cross-referencing.

`gh-issue-roi` solves all three automatically.

---

## How it works

```
┌─────────────────────────────────────────────────────────────┐
│                     gh-issue-roi flow                       │
└─────────────────────────────────────────────────────────────┘

  GitHub API (parallel)
  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐
  │ Open issues  │  │  Open PRs    │  │  Recently closed PRs │
  │  (up to 200) │  │  (up to 200) │  │  (last 50)           │
  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘
         └─────────────────┴──────────────────────┘
                           │
                    Cross-reference
               (fixes #N / branch names)
                           │
                    ┌──────▼──────┐
                    │  Orphan     │  ← issues with NO open PR
                    │  issues     │
                    └──────┬──────┘
                           │
                 Classify on 2 axes
          ┌────────────────┴────────────────┐
          │                                 │
   Difficulty (XS→XL)             Business Impact (NONE→CRITICAL)
   time to implement               value delivered to users
          │                                 │
          └────────────────┬────────────────┘
                           │
                    ROI ranking
                  (Impact ÷ Effort)
                           │
              ┌────────────▼────────────┐
              │   Prioritized backlog   │
              │  • Quick Wins           │
              │  • High Value           │
              │  • Nice to Have         │
              │  • Low Priority         │
              │  • Close Candidates     │
              └─────────────────────────┘
```

---

## Installation

This is a [Claude Code](https://claude.ai/code) slash command. Clone or copy the command file into your project or global commands folder:

```bash
# Option 1: project-level (available in this repo only)
mkdir -p .claude/commands
cp .claude/commands/issue-backlog.md /your/project/.claude/commands/

# Option 2: global (available in all projects)
cp .claude/commands/issue-backlog.md ~/.claude/commands/
```

**Prerequisites**: `gh` CLI installed and authenticated (`gh auth login`).

---

## Usage

```
/issue-backlog [owner/repo]
```

| Example | Description |
|---------|-------------|
| `/issue-backlog` | Auto-detects repo from current git directory |
| `/issue-backlog rtk-ai/rtk` | Explicit repo |
| `/issue-backlog anthropics/claude-code` | Any public repo |

---

## Example output

```
## Quick Wins  (XS-S difficulty × CRITICAL-HIGH impact)

| # | Title | Diff | Impact | Rationale |
|---|-------|------|--------|-----------|
| 618 | git status: file list caps too aggressive | XS | 🔴 CRITICAL | Hardcoded .take(5) hides files the LLM needs for commit decisions |
| 601 | cargo test: warning lines leak into filtered output | S | 🟠 HIGH | Warnings inflate token count by ~30% on large workspaces |
| 589 | gh pr view: ASCII table not stripped | S | 🟠 HIGH | Raw ASCII box adds ~200 tokens per PR view |

## High Value  (M+ difficulty × CRITICAL-HIGH impact)

| # | Title | Diff | Impact | Rationale |
|---|-------|------|--------|-----------|
| 555 | Add pytest filter | M | 🟠 HIGH | Python projects have no filter; 0% savings on test runs |
| 542 | docker logs: no truncation on long container output | M | 🔴 CRITICAL | Unfiltered logs can flood context with 10k+ tokens |

## Nice to Have  (any difficulty × MEDIUM impact)

| # | Title | Diff | Impact | Rationale |
|---|-------|------|--------|-----------|
| 612 | Add --json flag passthrough for gh commands | S | 🟡 MEDIUM | Useful for scripting but not a savings driver |
| 598 | Support pnpm workspaces in list filter | M | 🟡 MEDIUM | Monorepo users would benefit, niche audience |

## Low Priority  (LOW impact)

| # | Title | Diff | Impact | Rationale |
|---|-------|------|--------|-----------|
| 577 | Update installation docs for Arch Linux | XS | 🟢 LOW | Cosmetic doc fix, no functional impact |

## Close / Skip Candidates  (NONE impact)

| # | Title | Diff | Impact | Rationale |
|---|-------|------|--------|-----------|
| 603 | Question: does rtk support zsh completions? | — | ⚪ NONE | Question answered in docs, resolve-pending-close |

---

## Summary

- **Total open issues**: 47
- **With PR**: 12 (skipped)
- **Orphan (no PR)**: 35 (analyzed)

### Distribution
- Quick Wins: 3 issues (do THIS WEEK)
- High Value: 5 issues (plan for next sprint)
- Nice to Have: 14 issues
- Low Priority: 9 issues
- Close candidates: 4 issues

### Top 5 Actions by ROI
1. #618 — 1-line fix, prevents signal loss (XS, CRITICAL)
2. #601 — single filter tweak, high-frequency command (S, HIGH)
3. #589 — strip ASCII table, immediate savings (S, HIGH)
4. #542 — docker logs unbounded, critical for container users (M, CRITICAL)
5. #555 — Python ecosystem uncovered (M, HIGH)
```

---

## Classification reference

### Difficulty

| Level | Time | Signals |
|-------|------|---------|
| **XS** | < 1h | One-liner, constant tweak, regex fix |
| **S** | 1–4h | Single function, simple filter, flag fix |
| **M** | 1–2 days | New module, parser change, multi-file edit |
| **L** | 3–5 days | Architecture change, cross-module refactor |
| **XL** | > 1 week | Major redesign, new engine, multi-PR effort |

### Business Impact

| Level | Icon | Meaning |
|-------|------|---------|
| CRITICAL | 🔴 | Tool currently **loses** signal or costs MORE than baseline |
| HIGH | 🟠 | Direct, measurable value for frequent use cases |
| MEDIUM | 🟡 | Moderate value, niche audience, or indirect benefit |
| LOW | 🟢 | Cosmetic, docs, CI, platform edge cases |
| NONE | ⚪ | Questions, duplicates, out-of-scope |

---

## Rules & behavior

- Issues already referenced by an open PR (via `fixes #N`, `closes #N`, branch name, or same number) are **excluded** — no duplicate work.
- Repo is auto-detected from your current git directory if no argument is given.
- If > 100 orphan issues, output is capped to top 50 by ROI.
- Labels like `P0`, `good first issue`, `effort-small` are used as classification signals.
- Full output is copied to clipboard automatically after display.

---

## License

MIT
