# Examples

## Documentation

Now please create:

- `README.md`, a very simple and brief cover page for GitHub, intended as a quick overview for users.
- `MAINTENANCE.md`, a detailed manual for a human or AI worker who needs to maintain this codebase and understand its technical design and architecture.

## Standing order

If any of the above is not clear, then ensure that you clarify with me before proceeding.

Thereafter, going forward:

1. At the end of each conversational turn, provide the updated codebase as a ZIP file.
2. Avoid the use of level-1 or level-2 headings in your responses.
3. At the end of each conversational turn, generate a recommended commit message. Write it as regular text rather than in a code fence - the problem with the code fence approach is that you tend to introduce line breaks to reflow text, which does not look good in a commit message - so do not do that here either. Please include the following:
    - Commit title, which begins with `[AI-assisted]`, and then one spacebar, and then: `[feat]` if new features are introduced, else `[fix]` if bug/defect fixes are made AND NO NEW FEATURES ARE INTRODUCED, else `[refactor]` if no change apart from reducing technical debt (i.e., pure refactoring, no user-facing changes, NO NEW FEATURES AND NO BUG FIXES), else `[docs]` if only updating documentation, else `[chore]`.
    - Commit description - do not exceed 3 sentences, do not use multiple paragraphs.
    - Co-authored-by: Claude <noreply@anthropic.com> (or whatever attribution you prefer)
