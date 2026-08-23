---
allowed-tools: Bash(gh issue list:*), Bash(gh issue view:*), Bash(gh pr list:*), Bash(gh api:*), Agent
description: "Analyze repo issues without PRs, classify by difficulty + token/business impact. Args: owner/repo (e.g. rtk-ai/rtk)"
---

# Issue Backlog Analysis — Difficulty x Business Impact

Analyze open issues that have NO associated PR, then classify each by implementation difficulty and business impact (token savings for RTK-like projects, or user value for others).

## Input

The user provides a repo identifier as argument: `$ARGUMENTS`

- If `$ARGUMENTS` is empty or missing, detect the repo from the current git directory: `gh repo view --json nameWithOwner -q .nameWithOwner`
- If `$ARGUMENTS` is provided, use it as-is (e.g. `rtk-ai/rtk`, `anthropics/claude-code`)

Store the resolved repo in `$REPO`.

## Contribution Policy

Some maintainers have asked that contributions to their project come from people
who genuinely understand it, and be human-authored and human-reviewed. Before
collecting anything, check whether `$REPO` carries such a policy and, if it does,
print the warning below.

This step **informs, it does not block**: reading public issues is something
github.com already does for everyone, and this command is a triage aid for humans
as much as for agents. The hard stop belongs in the command that actually opens
pull requests — that one must refuse these repos outright, with no override.

```bash
readonly POLICY_HUMAN_REQUIRED="human-contribution-required"

# owner/repo -> policy, as requested by that project's maintainers
declare -A CONTRIBUTION_POLICY=(
  ["docker/compose"]="$POLICY_HUMAN_REQUIRED"
  ["nuxt/nuxt"]="$POLICY_HUMAN_REQUIRED"
  ["compose-spec/compose-go"]="$POLICY_HUMAN_REQUIRED"
  ["compose-spec/compose-spec"]="$POLICY_HUMAN_REQUIRED"
)

if [ -n "$REPO" ] && [ "${CONTRIBUTION_POLICY[$REPO]:-}" = "$POLICY_HUMAN_REQUIRED" ]; then
  echo "⚠  $REPO: contributions must be human-authored and human-reviewed."
  echo "   The maintainers have asked not to receive automated contributions."
  echo "   Agent-authored pull requests are likely to be rejected."
  echo "   Analysis continues read-only — do NOT open a pull request here."
fi
```

> **Maintainer?** Open a PR adding your `owner/repo` to `CONTRIBUTION_POLICY`
> above. You will be credited in [CONTRIBUTORS.md](../../CONTRIBUTORS.md).

## Phase 1 — Data Collection (parallel)

Run these commands in parallel:

```bash
# All open issues with full metadata
gh issue list --repo $REPO --state open --limit 200 \
  --json number,title,labels,body,createdAt,assignees

# All open PRs (for cross-referencing)
gh pr list --repo $REPO --state open --limit 200 \
  --json number,title,body,headRefName

# Recently closed PRs (may reference issues)
gh pr list --repo $REPO --state closed --limit 50 \
  --json number,title,body,headRefName,mergedAt
```

## Phase 2 — Cross-Reference Issues ↔ PRs

An issue "has a PR" if ANY of these match:
1. A PR title or body contains `fixes #N`, `closes #N`, `resolves #N` (case-insensitive)
2. A PR branch name contains the issue number (e.g. `fix/issue-42`)
3. A PR number equals the issue number (same number = PR, not orphan issue)

**Output**: list of orphan issues (no PR match).

If 0 orphan issues → print "All open issues have associated PRs." and stop.

## Phase 3 — Classification

For each orphan issue, classify on two axes:

### Difficulty (effort to implement)

| Level | Label | Time Estimate | Signals |
|-------|-------|---------------|---------|
| XS | Trivial | <1h | Config change, constant tweak, typo fix, one-line regex |
| S | Small | 1-4h | Single function, simple filter, flag handling fix |
| M | Medium | 1-2 days | New command module, parser changes, multi-file edit |
| L | Large | 3-5 days | Architecture change, cross-module refactor, new subsystem |
| XL | Epic | >1 week | Major redesign, new engine, multi-PR effort |

Infer from: body complexity, files affected, whether it's a bug fix (usually smaller) or feature (usually larger), labels like `good first issue` or `effort-small`.

### Business Impact (value to end users)

| Level | Icon | Description |
|-------|------|-------------|
| CRITICAL | 🔴 | **Negative ROI bug**: RTK currently LOSES signal, costs MORE tokens, or breaks commands. Fixing this prevents user harm. |
| HIGH | 🟠 | **Direct token savings**: New filter for high-frequency command, or fix to core filter (git, grep, cargo). Directly saves tokens. |
| MEDIUM | 🟡 | **Moderate savings**: New filter for moderate-frequency command, DX improvement that indirectly saves tokens, accuracy fix. |
| LOW | 🟢 | **Minimal savings**: Platform support, niche integration, documentation, CI/CD, cosmetic. |
| NONE | ⚪ | **No savings**: Question, out-of-scope, already handled, duplicate. |

For non-RTK repos, adapt the impact scale:
- CRITICAL = breaks existing users / data loss / security
- HIGH = high-demand feature / blocks many users
- MEDIUM = moderate demand / nice improvement
- LOW = niche / cosmetic / docs
- NONE = questions / duplicates / won't fix

## Phase 4 — Output

### Group by ROI (impact ÷ difficulty), best first:

**1. Quick Wins** (XS-S difficulty + CRITICAL-HIGH impact)
→ These deliver maximum value per hour of work. Do first.

**2. High Value** (M+ difficulty + CRITICAL-HIGH impact)
→ Worth investing in but need planning.

**3. Nice to Have** (any difficulty + MEDIUM impact)
→ Backlog candidates for slow weeks.

**4. Low Priority** (LOW impact)
→ Accept community PRs, don't prioritize.

**5. Close/Skip Candidates** (NONE impact)
→ Questions to answer, duplicates to close, out-of-scope to reject.

### Table Format

For each group, output:

```
| # | Title | Diff | Impact | Rationale |
|---|-------|------|--------|-----------|
| 618 | git status: file list caps too aggressive | XS | 🔴 CRITICAL | Hardcoded .take(5) hides files LLM needs for commit |
```

### Summary Section

After all tables:

```
## Summary

- **Total open issues**: N
- **With PR**: N (skipped)
- **Orphan (no PR)**: N (analyzed)

### Distribution
- Quick Wins: N issues (do THIS WEEK)
- High Value: N issues (plan for next sprint)
- Nice to Have: N issues
- Low Priority: N issues
- Close candidates: N issues

### Top 5 Actions by ROI
1. #NNN — reason (difficulty, impact)
2. ...
```

### Copy to clipboard

After displaying, copy the full output to clipboard:
```bash
pbcopy <<'EOF' || xclip -selection clipboard <<'EOF' || true
{full output}
EOF
```

Confirm: "Backlog analysis copied to clipboard."

## Rules

- Always use `gh` CLI, never hardcode owner/repo
- Keep rationale to ONE line per issue — be surgical
- If >100 orphan issues, cap output to top 50 by ROI and note the truncation
- Labels like `P0`, `P1-critical`, `good first issue` are strong signals — use them
- For issues with `[Feature]` or `feat:` prefix, bias toward MEDIUM unless clearly high-frequency
- For issues with `bug` label or `fix:` prefix, check if it LOSES signal (→ CRITICAL) or is cosmetic (→ LOW)
- Questions with `resolved-pending-close` label → always CLOSE candidate