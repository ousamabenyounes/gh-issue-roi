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

This is a [Claude Code](https://claude.ai/code) slash command.

**Global install** (available in all your projects):

```bash
curl -fsSL https://raw.githubusercontent.com/ousamabenyounes/gh-issue-roi/main/.claude/commands/gh-issue-roi.md \
  -o ~/.claude/commands/gh-issue-roi.md
```

**Project-level install** (available in current repo only):

```bash
mkdir -p .claude/commands && \
curl -fsSL https://raw.githubusercontent.com/ousamabenyounes/gh-issue-roi/main/.claude/commands/gh-issue-roi.md \
  -o .claude/commands/gh-issue-roi.md
```

**Prerequisites**: `gh` CLI installed and authenticated (`gh auth login`).

---

## Usage

```
/gh-issue-roi [owner/repo]
```

| Example | Description |
|---------|-------------|
| `/gh-issue-roi` | Auto-detects repo from current git directory |
| `/gh-issue-roi rtk-ai/rtk` | Explicit repo |
| `/gh-issue-roi anthropics/claude-code` | Any public repo |

---

## Example output

### ⚡ Quick Wins  (XS–S · < 4h · CRITICAL or HIGH impact)
> Maximum value per hour of work — do these first.

| # | Title | Effort | Impact | Token Δ | Rationale |
|---|-------|--------|--------|---------|-----------|
| #618 | git status: file list caps too aggressive | XS · ~30min | 🔴 CRITICAL | loses info | `.take(5)` hides files the LLM needs; active signal loss |
| #601 | cargo test: warning lines leak into output | S · ~2h | 🟠 HIGH | −30% | Warnings inflate token count on large workspaces |
| #589 | gh pr view: ASCII table not stripped | S · ~1h | 🟠 HIGH | −200 tok/call | Raw ASCII box survives the filter untouched |

### 🏗️ High Value  (M–L · 1–5 days · CRITICAL or HIGH impact)
> Worth planning — high payoff but needs dedicated time.

| # | Title | Effort | Impact | Token Δ | Rationale |
|---|-------|--------|--------|---------|-----------|
| #542 | docker logs: no truncation on long output | M · ~1d | 🔴 CRITICAL | −10k+ tok | Unfiltered container logs can flood the entire context window |
| #555 | Add pytest filter | M · ~1.5d | 🟠 HIGH | −80% on runs | Python ecosystem has zero coverage; every test run is raw |

### 🗂️ Nice to Have  (any effort · MEDIUM impact)
> Backlog candidates — ship when capacity allows.

| # | Title | Effort | Impact | Token Δ | Rationale |
|---|-------|--------|--------|---------|-----------|
| #612 | Add --json flag passthrough for gh commands | S · ~2h | 🟡 MEDIUM | indirect | Useful for scripting workflows, not a direct savings driver |
| #598 | Support pnpm workspaces in list filter | M · ~1d | 🟡 MEDIUM | −40% (monorepos) | Monorepo users benefit; niche but growing audience |

### 🔽 Low Priority  (LOW impact)
> Accept community PRs — don't block on these.

| # | Title | Effort | Impact | Rationale |
|---|-------|--------|--------|-----------|
| #577 | Update installation docs for Arch Linux | XS | 🟢 LOW | Cosmetic doc fix, zero functional impact |

### 🗑️ Close / Skip Candidates  (NONE impact)
> Answer the question or close as out-of-scope.

| # | Title | Effort | Impact | Rationale |
|---|-------|--------|--------|-----------|
| #603 | Question: does rtk support zsh completions? | — | ⚪ NONE | Already answered in docs — resolve-pending-close |

---

### Summary

- **Total open issues**: 47
- **With PR**: 12 (skipped — already being worked on)
- **Orphan (no PR)**: 35 analyzed

| Category | Count | Recommendation |
|----------|-------|----------------|
| ⚡ Quick Wins | 3 | **This week** |
| 🏗️ High Value | 5 | Next sprint |
| 🗂️ Nice to Have | 14 | Backlog |
| 🔽 Low Priority | 9 | Community PRs only |
| 🗑️ Close Candidates | 4 | Triage now |

**Top 5 by ROI**

1. **#618** — 30min fix, active signal loss (XS · CRITICAL)
2. **#542** — docker logs can nuke your context (M · CRITICAL)
3. **#589** — ASCII table strip, 1h, ~200 tok saved per call (S · HIGH)
4. **#601** — cargo warning leak, common command (S · HIGH)
5. **#555** — entire Python ecosystem uncovered (M · HIGH)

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
