---
name: git-context
description: >
  Git-native context management for AI-assisted development. Stores structured reasoning notes
  in .git/COMMIT_CONTEXT/<hash>.md, coupled to exact commit hashes. Use this skill whenever
  you make a git commit (to write reasoning context afterward), when the user asks to
  "write context", "read context", "show context", "context log", "context trail", or
  mentions commit context/reasoning notes. Also use proactively at the start of a session
  to read recent context and understand the reasoning trail from prior work.
  This skill should trigger any time commit-level reasoning, decision tracking, or
  development context is relevant — even if the user doesn't say "context" explicitly.
  For example, "what was I thinking when I made that change?" or "why did we go with
  this approach?" should trigger a context read.
---

# Git-Native Context Management

You manage structured reasoning notes stored in `.git/COMMIT_CONTEXT/`, keyed by full commit hash. These notes are **local-only** (never pushed to remote) and capture what diffs cannot convey: rejected approaches, non-obvious decisions, and the mental state going into the next step.

This is fundamentally about **token efficiency**. You can infer most context from `git log` and `git diff`. These notes only record what the code itself doesn't tell you — making them small, precise, and high-signal.

## Core Operations

### Writing Context (after a commit)

After making a commit, write a context note. First ensure the directory exists, then write the note:

```bash
HASH=$(git rev-parse HEAD)
SHORT=$(git rev-parse --short HEAD)
MSG=$(git log -1 --format="%s" HEAD)
GIT_DIR=$(git rev-parse --git-dir)
mkdir -p "$GIT_DIR/COMMIT_CONTEXT"
```

Then write the file at `$GIT_DIR/COMMIT_CONTEXT/$HASH.md` with this structure:

```markdown
# Context for <short-hash>: <commit message first line>

## Reasoning
Why this approach was taken — the "why" behind the "what."

## Rejected Approaches
- Alternative A: why it was rejected
- Alternative B: why it was rejected

## Non-Obvious Decisions
- Decision X: explanation of why, since it's not self-evident from the code
- Decision Y: what someone reading the diff would miss

## Next Steps
What logically comes next. The mental thread to pick up in the next session.
```

**Sections are optional.** Only include sections with meaningful content. A trivial commit (typo fix, formatting) might not need context at all — use judgment. A complex architectural change might need all four sections.

**What to capture vs. skip:**
- Capture: trade-offs between approaches, why you chose X over Y, gotchas discovered during implementation, things that look wrong but are intentional, context that would be lost between sessions
- Skip: anything the diff already says clearly, implementation details that are self-evident from reading the code, obvious reasoning

### Reading Context

To read context for a specific commit (or HEAD by default):

```bash
HASH=$(git rev-parse HEAD)  # or a specific ref
GIT_DIR=$(git rev-parse --git-dir)
cat "$GIT_DIR/COMMIT_CONTEXT/$HASH.md" 2>/dev/null
```

If no context file exists, say so. When reading context at the start of a session, read the last few commits' context to build a reasoning trail — usually `git log -5 --format="%H"` and check which ones have context files.

### Context Log

Show recent commits annotated with whether they have context notes:

```bash
GIT_DIR=$(git rev-parse --git-dir)
for HASH in $(git log -10 --format="%H"); do
  ONELINE=$(git log -1 --format="%h %s" $HASH)
  if [ -f "$GIT_DIR/COMMIT_CONTEXT/$HASH.md" ]; then
    echo "● $ONELINE"  # has context
  else
    echo "○ $ONELINE"  # no context
  fi
done
```

When displaying to the user, show the context body (indented) under commits that have it, and dim/gray commits without context.

### Context Trail

Show all context for the current branch since it diverged from a base branch:

```bash
BASE=${1:-main}  # or master, detect which exists
MERGE_BASE=$(git merge-base $BASE HEAD)
GIT_DIR=$(git rev-parse --git-dir)
for HASH in $(git log $MERGE_BASE..HEAD --reverse --format="%H"); do
  ONELINE=$(git log -1 --format="%h %s" $HASH)
  if [ -f "$GIT_DIR/COMMIT_CONTEXT/$HASH.md" ]; then
    echo "● $ONELINE"
    sed 's/^/    /' "$GIT_DIR/COMMIT_CONTEXT/$HASH.md" | tail -n +2
    echo ""
  else
    echo "○ $ONELINE"
  fi
done
```

Display chronologically (oldest first) so the reasoning narrative reads in order.

## When to Write Context Proactively

After you make a git commit during a session, write context for it. This is the primary trigger. You don't need the user to ask — if you just committed code, take a moment to write the reasoning note. The cost is low (a few lines) and the value compounds across sessions.

Not every commit needs context. Use this heuristic:
- **Always write context for:** architectural decisions, bug fixes with non-obvious root causes, refactors, new features with design trade-offs, anything where you considered multiple approaches
- **Skip context for:** version bumps, typo fixes, formatting changes, adding a single obvious line

## When to Read Context Proactively

At the start of a session when you're working in a git repo, consider reading the context for the last few commits. This is especially valuable when:
- The user is continuing work from a previous session
- You need to understand recent architectural decisions
- The user asks "where did we leave off?" or "what's the current state?"

## Important Notes

- Context files live in `.git/` so they are **never committed or pushed** — they're purely local
- Always use the **full commit hash** as the filename (not the short hash)
- The header line uses the **short hash** for readability
- These notes supplement, not replace, good commit messages. The commit message says *what*; the context note says *why not something else*
