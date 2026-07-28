# Using AI on Assessments: Rules and Prompting Patterns

This document sets out how you must document and conduct any use of AI (large
language models such as Claude, ChatGPT, Google AI Mode, and similar tools) when
AI assistance is permitted on an assessment. It has two parts: **Basic rules**
(what you must do) and **Prompting patterns** (effective techniques you are
encouraged to learn and use).

## 1. Basic rules

1. **Keep a log of every AI session.** Store logs in a `vibe-coding/` (or
   `ai-assistance/`) folder in your repository. Where a project has many
   sessions, use a `vibe-coding-logs/` subfolder.

2. **Use one log file per session, named by date.** Use the format
   `YYYY-MM-DD-toolname.md` (for example, `2026-07-14-claude.md`). If you have
   more than one session with the same tool on the same day, add a numeric
   suffix (for example, `2026-07-06-claude-1.md`).

3. **Record the tool you used** in each log (e.g. Claude, Google AI Mode). If
   you switch tools, start a new, clearly named log.

4. **Log every turn in full and in order.** Each log alternates between a
   "User request" section (what you typed) and an "LLM response" section (what
   the tool produced). Do not paraphrase, summarise, or tidy up your requests
   after the fact — the log must be a faithful record.

5. **Reproduce your prompts verbatim, including any pasted material.** If you
   pasted code, data, error messages, or a specification into the prompt,
   include it in the "User request" section exactly as you sent it.

6. **Record clarifying questions and your answers to them.** When the tool asks
   you a question before proceeding, log both the question (Q:) and your answer
   (A:) so the reasoning behind each decision is traceable.

7. **You are responsible for everything you submit.** The AI is a collaborator,
   not an author. You must read, understand, test, and be able to explain every
   line of AI-generated work you hand in. "The AI wrote it" is never an excuse
   for an error.

8. **Verify all factual claims the AI makes.** Treat citations, references,
   dates, statistics, and library/API details as unverified until you have
   checked them against a primary source. Assume the AI may hallucinate.

9. **Attribute AI contributions in your version control.** Every AI-assisted
   commit must (a) begin its title with the tag `[AI-assisted]`, and (b) include
   a co-authorship trailer, e.g. `Co-authored-by: Claude <noreply@anthropic.com>`.

10. **Use a consistent commit-type tag** after `[AI-assisted]`, choosing the
    first that applies: `[feat]` if new features are introduced, else `[fix]`
    for bug/defect fixes, else `[refactor]` for changes that reduce technical
    debt with no user-facing change, else `[docs]` if only documentation
    changed, else `[chore]`.

11. **Do not paste secrets, credentials, or another person's private data** into
    an AI tool. Do not paste an entire assessment brief if doing so would breach
    your institution's rules; check what is permitted before you start.

12. **Disclose AI use as required by the assessment.** Submitting the log folder
    is the baseline. If the assessment requires an additional declaration,
    complete it honestly. Undisclosed AI use is academic misconduct.

## 2. Prompting patterns

These are techniques observed in effective, well-documented AI-assisted
development. Learn to recognise and apply them.

- **Kitchen-Sink Brief** — Open a new build with one long, structured prompt that
  states the goal, the data model, the file/folder layout, the UI, and the
  technologies all at once, so the tool has full context before writing a line.

- **Worked Example** — Show a concrete input-and-expected-output pair (a sample
  CSV row, a before/after rendering, a target file name) instead of describing
  the transformation in the abstract; examples pin down intent far more tightly
  than adjectives.

- **Golden Case** — When fixing a specific defect, paste the exact input, the
  actual (wrong) output, and the desired output, so success is unambiguous and
  the fix is testable.

- **Reference Implementation** — Point the tool at an existing repo, file, or
  spec and say "do it like this one," reusing a known-good pattern rather than
  re-deriving it.

- **House Rules** — Begin a working session with a short standing rules block
  (e.g. "provide files as attachments," "don't reflow markdown," "every file
  ends with a blank line") that governs the whole conversation.

- **Standing Order** — State a rule that should apply to every future turn ("from
  now on, each round: give me the updated file plus a commit message"), so you
  don't have to repeat yourself.

- **One Knob at a Time** — Ask for a single, well-scoped change per turn (or a
  tightly grouped batch), which keeps diffs small, reviewable, and easy to roll
  back.

- **Enumerated Change List** — When several changes are needed together, number
  them so each can be addressed, referenced, and checked off individually.

- **Refactor Guardrail** — When asking for restructuring, state explicitly "no
  change to user-facing behaviour," so the tool preserves functionality while
  reducing technical debt.

- **Split-When-Bloated** — Watch file size and prompt a modularisation ("this
  file is over 1,000 lines — split it into logical modules") before complexity
  becomes unmanageable.

- **Fresh-Copy Reset** — Explicitly tell the tool to discard its cached/earlier
  copy and re-fetch the current source before continuing, so it works against
  the real state of the code, not a stale memory.

- **Docs-in-Lockstep** — Require that documentation (README, MAINTENANCE, help
  text, shell completions) be updated in the same turn as the code it describes,
  so docs never drift from behaviour.

- **Name-Before-Build** — Ask the tool to propose options (a name, an approach,
  a data structure) and *stop for your choice* before it commits to
  implementation.

- **Clarify-First Mandate** — Instruct the tool to ask you about anything
  ambiguous *before* writing code, turning guesswork into a logged Q&A.

- **Assumption Audit** — State your own assumptions and ask the tool to
  fact-check or challenge them before acting, catching errors early rather than
  baking them in.

- **Confirm-the-Logic** — Before requesting a change, restate your understanding
  of how the system should behave and ask the tool to confirm or correct it,
  separating design agreement from implementation.

- **Iterative Nudge** — Follow up with small corrective adjustments ("a bit more
  space," "slightly darker grey," "make them a little taller") to converge on a
  precise result over several turns.

- **Correction-With-Feedback** — When the tool gets something wrong, name the
  error, quote the rule or spec it broke, and ask it to apply the lesson going
  forward.

- **Stop-Over-Engineering** — When the tool piles on complexity chasing a fix,
  call it out and demand a simpler approach that removes the accumulated hacks.

- **Quote-to-Confirm** — Quote back the tool's own earlier suggestion and say
  "yes, do that," to approve a specific proposed option without ambiguity.

- **Brainstorm Mode** — Ask for ideas, options, or trade-offs as a discussion
  only, with an explicit "don't write code yet," to think through a design space
  before committing.

- **Consult-the-Source** — Direct the tool to read a named authoritative source
  (a palette, a paper, a spec, a linked doc) and base its output on that source
  rather than on its own recollection.
