# git-context

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code) for git-native context management in AI-assisted development.

## What it does

After making commits, this skill writes structured reasoning notes to `.git/COMMIT_CONTEXT/<commit-hash>.md`. These are **local-only** (never pushed) and capture what diffs cannot convey: rejected approaches, non-obvious decisions, and the mental state going into the next step.

When starting a new session, it reads context from recent commits to pick up the reasoning trail from prior work.

## Why

Code diffs show *what* changed. Commit messages say *what* was done. But neither captures *why not something else* — the rejected approaches, the trade-offs weighed, the gotchas discovered. These reasoning notes fill that gap, making it possible for an AI assistant (or a future you) to understand the full decision context behind each commit.

Because notes are keyed to exact commit hashes, the reasoning is always coupled to the exact code state it describes.

## Operations

| Operation | Trigger | What it does |
|-----------|---------|-------------|
| **Write** | After a commit, or "write context" | Creates `<hash>.md` with Reasoning, Rejected Approaches, Non-Obvious Decisions, Next Steps |
| **Read** | "read context", "why did we..." | Reads the context note for a specific commit (default: HEAD) |
| **Log** | "context log", "where did we leave off" | Lists recent commits with `●`/`○` markers showing which have context |
| **Trail** | "context trail" | Shows all context since branch diverged from main, in chronological order |

## Context note structure

```markdown
# Context for abc1234: Refactor dispatch to string-based actions

## Reasoning
Why this approach was taken — the "why" behind the "what."

## Rejected Approaches
- Alternative A: why it was rejected
- Alternative B: why it was rejected

## Non-Obvious Decisions
- Decision X: explanation of why, since it's not self-evident from the code

## Next Steps
What logically comes next.
```

All sections are optional — only include what has meaningful content. Trivial commits (typo fixes, formatting) typically don't need context at all.

## Installation

### Claude Code

Copy `SKILL.md` into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/git-context
cp SKILL.md ~/.claude/skills/git-context/SKILL.md
```

The skill triggers automatically when relevant — after commits, when you ask about reasoning, or at session start.

## Design principles

- **Token-efficient**: Only captures what the diff *cannot* convey. The AI can infer most context from `git log` and `git diff`.
- **Local-only**: Files live in `.git/`, so they're never committed or pushed.
- **Hash-coupled**: Full commit hash as filename means context is tied to exact code state.
- **Zero dependencies**: Uses only basic bash commands (`git`, `mkdir`, `cat`).

## License

MIT
