# /review-team

Adversarial code review skill for [Claude Code](https://claude.com/claude-code). Uses 3 isolated AI agents to review code changes from multiple perspectives and verify findings with high fidelity.

## How it works

Inspired by the adversarial bug hunting technique from [/bug-hunt](https://github.com/danpeg/bug-hunt), adapted for multi-perspective code review:

1. **Reviewer** — Scans your code through multiple lenses (correctness, security, testing, performance, etc.) and reports every possible issue (biased to over-report)
2. **Critic** — Tries to disprove each finding by defending the code author (biased to dismiss false positives)
3. **Lead** — Reads the code independently and makes final verdicts as the tech lead

Each agent runs in a **completely isolated context** — they can't see each other's reasoning, only structured findings. This prevents anchoring bias and produces high-fidelity results.

## Install

```bash
git clone https://github.com/ronneylira/review-team.git ~/.claude/skills/review-team
```

Claude Code auto-discovers skills in `~/.claude/skills/`.

## Update

```bash
cd ~/.claude/skills/review-team && git pull
```

## Uninstall

```bash
rm -rf ~/.claude/skills/review-team
```

## Usage

```
/review-team 123                        # Review PR #123 changed files
/review-team -b feature-xyz             # Review files changed in feature-xyz vs main
/review-team -b feature-xyz --base dev  # Review files changed in feature-xyz vs dev
/review-team src/                       # Review specific directory
/review-team src/auth.ts                # Review specific file
/review-team                            # Review all staged + unstaged changes
```

**PR mode** (`/review-team 123`) fetches the PR's title, description, comments, and review threads so the Reviewer can check code against PR claims.

**Branch diff mode** (`-b`) scans only files changed in a branch compared to a base branch (defaults to `main`). It reads the full file contents — not just the diff — so review quality is preserved.

**Working changes mode** (no arguments) reviews all staged and unstaged changes — useful for a quick check before committing.

## How the scoring works

The scoring incentives are load-bearing — they exploit each agent's desire to maximize its score:

- **Reviewer**: +1/+5/+10 for low/medium/critical findings. Motivates thoroughness across all review perspectives.
- **Critic**: Earns points for disproving false positives, but pays **2x penalty** for wrongly dismissing real issues. Creates calibrated caution.
- **Lead**: Symmetric +1/-1 scoring with "ground truth" framing. Makes verdicts precise rather than biased toward either side.

## Review perspectives

The Reviewer examines code through every relevant lens:

| Lens | What it checks |
|------|---------------|
| Correctness | Logic errors, wrong conditions, missing returns, broken control flow |
| Security | Auth gaps, injection risks, data exposure, missing input validation |
| Error handling | Uncaught exceptions, swallowed errors, missing error states |
| Data integrity | Race conditions, stale data, missing transactions |
| API design | Breaking changes, inconsistent naming, wrong HTTP methods/status codes |
| Type safety | Any/unknown abuse, null checks, type assertion issues |
| Testing | Coverage gaps, inaccurate mocks, untested edge cases |
| Performance | N+1 queries, unnecessary re-renders, unbounded loops |
| Frontend | Component anti-patterns, missing states, accessibility |
| DX | Dead code, confusing naming, maintainability concerns |

Irrelevant lenses are automatically skipped based on the changes being reviewed.

## Output

The final report includes:

- **Confirmed issues** table sorted by severity, with actionable fix suggestions
- **Low-confidence items** flagged for manual review
- **Dismissed findings** (collapsed) for transparency

## License

MIT
