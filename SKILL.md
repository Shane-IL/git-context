---
name: git-context
description: >
  Git-native context management for AI-assisted development. Stores structured reasoning notes
  in .git/COMMIT_CONTEXT/{hash}.md, coupled to exact commit hashes. Use this skill whenever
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
# Context for {SHORT}: {MSG}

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

Replace `{SHORT}` and `{MSG}` with the values from the bash variables above.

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
# Detect the default branch
if git show-ref --verify --quiet refs/heads/main; then
  BASE="main"
elif git show-ref --verify --quiet refs/heads/master; then
  BASE="master"
else
  BASE=$(git rev-list --max-parents=0 HEAD | head -1)
fi

MERGE_BASE=$(git merge-base "$BASE" HEAD 2>/dev/null || echo "$BASE")
GIT_DIR=$(git rev-parse --git-dir)
for HASH in $(git log "$MERGE_BASE"..HEAD --reverse --format="%H"); do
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

## Handling Rebases, Amends, and Cherry-Picks

When a commit hash changes (rebase, amend, cherry-pick), the old context becomes orphaned. Handle this:

**After an amend:** The old HEAD hash changed. Check if a context file existed for the pre-amend hash and migrate it:

```bash
GIT_DIR=$(git rev-parse --git-dir)
NEW_HASH=$(git rev-parse HEAD)
# Look at reflog to find the pre-amend hash
OLD_HASH=$(git reflog -1 --format="%H" HEAD@{1})
if [ -f "$GIT_DIR/COMMIT_CONTEXT/$OLD_HASH.md" ] && [ ! -f "$GIT_DIR/COMMIT_CONTEXT/$NEW_HASH.md" ]; then
  mv "$GIT_DIR/COMMIT_CONTEXT/$OLD_HASH.md" "$GIT_DIR/COMMIT_CONTEXT/$NEW_HASH.md"
  # Update the header line to reflect the new short hash
  NEW_SHORT=$(git rev-parse --short HEAD)
  sed -i "1s/^# Context for [a-f0-9]*:/# Context for $NEW_SHORT:/" "$GIT_DIR/COMMIT_CONTEXT/$NEW_HASH.md"
fi
```

**After a rebase:** Multiple hashes change. Walk the reflog to find old-to-new mappings:

```bash
GIT_DIR=$(git rev-parse --git-dir)
# For each commit in the rebased range, check reflog for context files to migrate
for NEW_HASH in $(git log --format="%H" ORIG_HEAD..HEAD 2>/dev/null); do
  NEW_SHORT=$(git rev-parse --short "$NEW_HASH")
  NEW_MSG=$(git log -1 --format="%s" "$NEW_HASH")
  # Search for orphaned context files whose header matches this commit message
  for OLD_FILE in "$GIT_DIR/COMMIT_CONTEXT/"*.md; do
    [ -f "$OLD_FILE" ] || continue
    OLD_HASH=$(basename "$OLD_FILE" .md)
    # Skip if this hash still exists in the repo
    git cat-file -t "$OLD_HASH" >/dev/null 2>&1 && continue
    # Match by commit message in the context header
    if head -1 "$OLD_FILE" | grep -qF "$NEW_MSG"; then
      mv "$OLD_FILE" "$GIT_DIR/COMMIT_CONTEXT/$NEW_HASH.md"
      sed -i "1s/^# Context for [a-f0-9]*:/# Context for $NEW_SHORT:/" "$GIT_DIR/COMMIT_CONTEXT/$NEW_HASH.md"
      break
    fi
  done
done
```

**Cleanup orphaned context:** Periodically (or when asked), remove context files whose hashes no longer exist in the repo:

```bash
GIT_DIR=$(git rev-parse --git-dir)
for FILE in "$GIT_DIR/COMMIT_CONTEXT/"*.md; do
  [ -f "$FILE" ] || continue
  HASH=$(basename "$FILE" .md)
  if ! git cat-file -t "$HASH" >/dev/null 2>&1; then
    echo "Orphaned: $HASH ($(head -1 "$FILE"))"
    # rm "$FILE"  # uncomment to actually delete, or ask user first
  fi
done
```

Always ask the user before deleting orphaned context — they may want to review it first.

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
- On Windows, `sed -i` may behave differently — use `sed -i ''` on macOS or write to a temp file and move it if needed. Prefer using the Edit/Write tools over bash sed when available.
