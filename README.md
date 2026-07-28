# Using AI on Assessments: Rules and Prompting Patterns

This document sets out how you must document and conduct any use of AI (large
language models such as Claude, ChatGPT, Google AI Mode, and similar tools) when
AI assistance is permitted on an assessment. It has two parts: **Basic rules**
(what you must do) and **Prompting patterns** (effective techniques you are
encouraged to use, each shown with real examples).

Rules and patterns each carry a hard-coded ID (e.g. Rule B2, Pattern Y3) so they
can be referred to precisely — for example, "your submission breaches Rule C4."

## 1. Basic rules

The rules fall into four themes, A to D.

### A. Logging and records

- **Rule A1: Keep a log of every AI session.** Store logs in a `vibe-coding/`
  (or `ai-assistance/`) folder in your repository. Where a project has many
  sessions, group them in a `vibe-coding-logs/` subfolder.
- **Rule A2: One log file per session, named by date.** Use the format
  `YYYY-MM-DD-toolname.md` (e.g. `2026-07-14-claude.md`). For a second session
  with the same tool on the same day, add a numeric suffix (e.g.
  `2026-07-06-claude-1.md`). Record which tool you used, and start a fresh,
  clearly named log whenever you switch tools.
- **Rule A3: Log every turn in full and in order.** Each log alternates between
  a "User request" section (what you typed) and an "LLM response" section (what
  the tool produced). Reproduce your prompts verbatim, including any code, data,
  error messages, or specifications you pasted in. Do not paraphrase or tidy up
  requests after the fact — the log must be a faithful record.
- **Rule A4: Log clarifying questions and your answers.** When the tool asks a
  question before proceeding, record both the question (Q:) and your answer (A:)
  so the reasoning behind each decision is traceable.

### B. Version control and attribution

- **Rule B1: Tag every AI-assisted commit.** The commit title must begin with
  `[AI-assisted]`, followed by a single space and a type tag (see Rule B2).
- **Rule B2: Use a consistent commit-type tag.** After `[AI-assisted]`, choose
  the first that applies: `[feat]` if new features are introduced, else `[fix]`
  for bug/defect fixes, else `[refactor]` for changes that reduce technical debt
  with no user-facing change, else `[docs]` if only documentation changed, else
  `[chore]`.
- **Rule B3: Attribute co-authorship.** Include a trailer in the commit body,
  e.g. `Co-authored-by: Claude <noreply@anthropic.com>`, naming the tool that
  assisted.
    - _Rules B1 to B3 can be automated: add a standing instruction (see Pattern
      X5) asking the tool to output a conforming commit message every round, and
      it will assemble the `[AI-assisted]` title, the type tag, and the
      `Co-authored-by` trailer for you to paste. Example:
      [`qdvc-checklists-android` UR#1](https://github.com/qdvc-apps/qdvc-checklists-android/blob/3f311cbe3cd14527bbc27fde83048db106d0b91f/vibe-coding/2026-07-25-claude.md#1-user-request),
      where the standing order produces `[AI-assisted] [feat] ...` with the
      co-authorship trailer in the same turn._
- **Rule B4: Anchor each log to the commit that contains it, and keep the two
  aligned.** When you cite or hand in a session, reference the log by its commit
  hash (a permalink to `.../blob/<commit-hash>/vibe-coding/...`), not the moving
  `main` branch, so the "committed as" hash lines up exactly with the state of
  the work in your commit log. The sequence of logged sessions should correspond
  to the sequence of commits in your history.

### C. Verification and accountability

- **Rule C1: You are responsible for everything you submit.** The AI is a
  collaborator, not an author. You must read, understand, test, and be able to
  explain every line of AI-generated work you hand in. "The AI wrote it" is
  never an excuse for an error.
- **Rule C2: Verify all factual claims.** Treat citations, references, dates,
  statistics, and library/API details as unverified until checked against a
  primary source. Assume the AI may hallucinate.
- **Rule C3: Test and confirm behaviour before accepting it.** Run the code,
  reproduce the claimed result, and confirm the output matches what was
  requested before you build on it or submit it.
- **Rule C4: Be able to reproduce and defend your process.** Your log plus your
  commit history should let an examiner follow how the work was produced. Be
  prepared to explain any turn on request.

### D. Integrity and disclosure

- **Rule D1: Disclose AI use as required.** Submitting the log folder is the
  baseline. If the assessment requires an additional declaration, complete it
  honestly. Undisclosed AI use is academic misconduct.
- **Rule D2: Stay within the permitted scope.** Use AI only where the assessment
  allows it, and only for the activities it allows. If in doubt, ask before you
  start.
- **Rule D3: Protect confidential and personal data.** Do not paste secrets,
  credentials, another person's private data, or restricted material into an AI
  tool. Check what may be shared before pasting an assessment brief.
- **Rule D4: Keep the work your own.** AI may assist your thinking, but the
  submitted understanding, judgement, and decisions must be yours. Do not
  present AI output as your own unaided work where unaided work is required.

## 2. Prompting patterns

These techniques are drawn from real, well-documented AI-assisted development.
They fall into three themes, X to Z. Each pattern carries a hard-coded ID (e.g.
Pattern Y3) and is followed by one or two real examples from the `qdvc-apps`
repositories, each permalinked to the exact commit and the specific "User
request" (UR) turn.

### X. Framing the task

- **Pattern X1 — Kitchen-Sink Brief:** Open a build with one long, structured prompt stating the goal, data model, file/folder layout, UI, and technologies at once, so the tool has full context before writing a line.
    - _Examples: [`qdvc-countdowns` UR#1](https://github.com/qdvc-apps/qdvc-countdowns/blob/53d548a00a744d18eba6b025dea1c20f0fd031cd/vibe-coding/2026-07-11-claude.md#1-user-request), [`qdvc-tadaima` UR#1](https://github.com/qdvc-apps/qdvc-tadaima/blob/ada998fb851be7bbd562b68b4e34aa2fc2f0d485/vibe-coding/2026-07-25-claude.md#1-user-request)_
- **Pattern X2 — Worked Example:** Show a concrete input-and-expected-output pair (a sample data row, a before/after rendering) instead of describing a transformation abstractly; examples pin down intent far better than adjectives.
    - _Examples: [`qdvc-gioia-diagram` UR#1](https://github.com/qdvc-apps/qdvc-gioia-diagram/blob/f60239d704857432e54020610cc1841db421c7a3/vibe-coding/2026-07-20-claude.md#1-user-request), [`qdvc-health-dashboard` UR#1](https://github.com/qdvc-apps/qdvc-health-dashboard/blob/5d11ed55b33317ae7fa4b386eee11a451db9b601/vibe-coding/2026-07-04-claude.md#1-user-request)_
- **Pattern X3 — Reference Implementation:** Point the tool at an existing repo, file, or spec and say "do it like this one," reusing a known-good pattern rather than re-deriving it.
    - _Examples: [`qdvc-android-app-specification` UR#1](https://github.com/qdvc-apps/qdvc-android-app-specification/blob/0c07ff4653ddf1850e6855be9a184f66690ea485/vibe-coding/2026-07-18-claude.md#1-user-request), [`qdvc-logbook` UR#1](https://github.com/qdvc-apps/qdvc-logbook/blob/26582b43595b457c7a1eee2f94cd1013c6907113/vibe-coding/2026-07-12-claude.md#1-user-request)_
- **Pattern X4 — House Rules:** Begin a session with a short standing rules block (e.g. "provide files as attachments," "don't reflow markdown," "every file ends with a blank line") that governs the whole conversation.
    - _Examples: [`qdvc-nice-mail` UR#3](https://github.com/qdvc-apps/qdvc-nice-mail/blob/95da71907faa0a4787f89f7bb71448f979940d2f/vibe-coding/2026-07-13-claude.md#3-user-request), [`qdvc-apa-citations-check` UR#1](https://github.com/qdvc-apps/qdvc-apa-citations-check/blob/5345a7497b8228ea41e7245fe7371ae9445af20a/vibe-coding/2026-06-25-conversation-with-claude.md#1-user-request)_
- **Pattern X5 — Standing Order:** State a rule that applies to every future turn ("from now on, each round: give me the updated file plus a commit message"), so you need not repeat yourself.
    - _Examples: [`qdvc-family-noticeboard` UR#5](https://github.com/qdvc-apps/qdvc-family-noticeboard/blob/8a6c46a54f062a38c549d4e35335831228774dbf/vibe-coding/2026-07-22-claude.md#5-user-request), [`qdvc-cat-android` UR#1](https://github.com/qdvc-apps/qdvc-cat-android/blob/9a510bb3d0de8fe081d7cfd15bc07483fcafb806/vibe-coding/2026-07-25-claude.md#1-user-request)_
- **Pattern X6 — Name-Before-Build:** Ask the tool to propose options (a name, an approach, a data structure) and *stop for your choice* before it implements.
    - _Examples: [`qdvc-logbook` UR#1](https://github.com/qdvc-apps/qdvc-logbook/blob/26582b43595b457c7a1eee2f94cd1013c6907113/vibe-coding/2026-07-12-claude.md#1-user-request), [`qdvc-health-dashboard` UR#9](https://github.com/qdvc-apps/qdvc-health-dashboard/blob/5d11ed55b33317ae7fa4b386eee11a451db9b601/vibe-coding/2026-07-04-claude.md#9-user-request)_
- **Pattern X7 — Consult-the-Source:** Direct the tool to read a named authoritative source (a palette, a paper, a spec, a linked doc) and base its output on that source rather than on its own recollection.
    - _Examples: [`qdvc-markdown-notebook-android` UR#25](https://github.com/qdvc-apps/qdvc-markdown-notebook-android/blob/5de7ef05a76303c86cc62d4818f4ee61509d0404/vibe-coding/2026-07-18-claude.md#25-user-request), [`qdvc-cat-android` UR#1](https://github.com/qdvc-apps/qdvc-cat-android/blob/9a510bb3d0de8fe081d7cfd15bc07483fcafb806/vibe-coding/2026-07-25-claude.md#1-user-request)_

### Y. Steering the work

- **Pattern Y1 — One Knob at a Time:** Ask for a single, well-scoped change per turn, keeping diffs small, reviewable, and easy to roll back.
    - _Examples: [`qdvc-gtd-eml` UR#5](https://github.com/qdvc-apps/qdvc-gtd-eml/blob/0ff44bdc59f0ab3ca9eb41e180ef2f225216d9f4/vibe-coding/2026-06-25-conversation-with-claude.md#5-user-request), [`qdvc-markdown-notebook` UR#5](https://github.com/qdvc-apps/qdvc-markdown-notebook/blob/cc2c67b62f615ec8ea6e1937b20aa16059e213fc/vibe-coding/vibe-coding-logs/2026-06-30-claude.md#5-user-request)_
- **Pattern Y2 — Enumerated Change List:** When several changes are needed together, number them so each can be addressed, referenced, and checked off.
    - _Examples: [`qdvc-markdown-notebook` UR#5](https://github.com/qdvc-apps/qdvc-markdown-notebook/blob/cc2c67b62f615ec8ea6e1937b20aa16059e213fc/vibe-coding/vibe-coding-logs/2026-06-30-claude.md#5-user-request), [`qdvc-checklists-android` UR#9](https://github.com/qdvc-apps/qdvc-checklists-android/blob/3f311cbe3cd14527bbc27fde83048db106d0b91f/vibe-coding/2026-07-25-claude.md#9-user-request)_
- **Pattern Y3 — Refactor Guardrail:** When asking for restructuring, state explicitly "no change to user-facing behaviour," so functionality is preserved while technical debt is reduced.
    - _Examples: [`qdvc-equip` UR#7](https://github.com/qdvc-apps/qdvc-equip/blob/41a3003a5d0342f4e08520850c5ed1d094742ace/vibe-coding/vibe-coding-logs/2026-07-01-claude.md#7-user-request), [`qdvc-bibliotheca` UR#17](https://github.com/qdvc-apps/qdvc-bibliotheca/blob/f91c1a23f2eba17bc45878cc5181b3a8a002d0fa/vibe-coding/2026-07-12-claude.md#17-user-request)_
- **Pattern Y4 — Split-When-Bloated:** Watch file size and prompt a modularisation ("this file is over 1,000 lines — split it into logical modules") before complexity becomes unmanageable.
    - _Examples: [`qdvc-health-dashboard` UR#27](https://github.com/qdvc-apps/qdvc-health-dashboard/blob/5d11ed55b33317ae7fa4b386eee11a451db9b601/vibe-coding/2026-07-04-claude.md#27-user-request), [`qdvc-gtd-eml` UR#25](https://github.com/qdvc-apps/qdvc-gtd-eml/blob/9a39c4733c667ed9ab0d64c23aecffb610ed1f62/vibe-coding/2026-06-23-conversation-with-claude.md#25-user-request)_
- **Pattern Y5 — Docs-in-Lockstep:** Require that documentation (README, MAINTENANCE, help text, completions) be updated in the same turn as the code it describes, so docs never drift from behaviour.
    - _Examples: [`qdvc-bibliotheca` UR#1](https://github.com/qdvc-apps/qdvc-bibliotheca/blob/f91c1a23f2eba17bc45878cc5181b3a8a002d0fa/vibe-coding/2026-07-12-claude.md#1-user-request), [`qdvc-gtd-eml` UR#1](https://github.com/qdvc-apps/qdvc-gtd-eml/blob/0ff44bdc59f0ab3ca9eb41e180ef2f225216d9f4/vibe-coding/2026-06-25-conversation-with-claude.md#1-user-request)_
- **Pattern Y6 — Fresh-Copy Reset:** Explicitly tell the tool to discard its cached/earlier copy and re-fetch the current source before continuing, so it works against the real state of the code, not a stale memory.
    - _Examples: [`qdvc-household-records` UR#9](https://github.com/qdvc-apps/qdvc-household-records/blob/1815df405bd8a02963b195c06945a22a4248ad19/vibe-coding/2026-07-16-claude.md#9-user-request), [`qdvc-checklists-android` UR#23](https://github.com/qdvc-apps/qdvc-checklists-android/blob/3f311cbe3cd14527bbc27fde83048db106d0b91f/vibe-coding/2026-07-25-claude.md#23-user-request)_
- **Pattern Y7 — Clarify-First Mandate:** Instruct the tool to ask you about anything ambiguous *before* writing code, turning guesswork into a logged Q&A.
    - _Examples: [`qdvc-checklist-studio` UR#5](https://github.com/qdvc-apps/qdvc-checklist-studio/blob/ac8de993fc3039c6fb491841bc93a501c3e5f415/vibe-coding/2026-07-14-claude.md#5-user-request), [`qdvc-python-gtk-app-specification` UR#1](https://github.com/qdvc-apps/qdvc-python-gtk-app-specification/blob/7cdbc47837e9f28c3745e4c4982142c35bb2dca6/vibe-coding/2026-07-13-claude.md#1-user-request)_

### Z. Reviewing and correcting

- **Pattern Z1 — Golden Case:** When fixing a defect, paste the exact input, the actual (wrong) output, and the desired output, so success is unambiguous and testable.
    - _Examples: [`qdvc-html-to-markdown-SPA` UR#3](https://github.com/qdvc-apps/qdvc-html-to-markdown-SPA/blob/980445095be82b98236231c028c85426610f6f6f/vibe-coding/2026-07-24-claude.md#3-user-request), [`qdvc-apa-citations-check` UR#7](https://github.com/qdvc-apps/qdvc-apa-citations-check/blob/5345a7497b8228ea41e7245fe7371ae9445af20a/vibe-coding/2026-06-25-conversation-with-claude.md#7-user-request)_
- **Pattern Z2 — Paste-the-Error:** Hand the tool the raw compiler error, stack trace, or build failure verbatim and let it diagnose, rather than summarising the symptom.
    - _Examples: [`qdvc-csv-android` UR#3](https://github.com/qdvc-apps/qdvc-csv-android/blob/24ffde8716485f237154fa20f34273cb465217ff/vibe-coding/2026-07-25-claude.md#3-user-request), [`qdvc-checklists-android` UR#3](https://github.com/qdvc-apps/qdvc-checklists-android/blob/3f311cbe3cd14527bbc27fde83048db106d0b91f/vibe-coding/2026-07-25-claude.md#3-user-request)_
- **Pattern Z3 — Assumption Audit:** State your own assumptions and ask the tool to fact-check or challenge them before acting, catching errors early rather than baking them in.
    - _Examples: [`qdvc-health-dashboard` UR#17](https://github.com/qdvc-apps/qdvc-health-dashboard/blob/5d11ed55b33317ae7fa4b386eee11a451db9b601/vibe-coding/2026-07-04-claude.md#17-user-request), [`qdvc-nice-mail` UR#23](https://github.com/qdvc-apps/qdvc-nice-mail/blob/95da71907faa0a4787f89f7bb71448f979940d2f/vibe-coding/2026-07-13-claude.md#23-user-request)_
- **Pattern Z4 — Confirm-the-Logic:** Before requesting a change, restate your understanding of how the system should behave and ask the tool to confirm or correct it, separating design agreement from implementation.
    - _Examples: [`qdvc-super-switcher` UR#7](https://github.com/qdvc-apps/qdvc-super-switcher/blob/7da8bc26dfc46e713d089cc4c595317f1e9bd6b5/vibe-coding/2026-06-29-claude.md#7-user-request), [`qdvc-tadaima` UR#27](https://github.com/qdvc-apps/qdvc-tadaima/blob/ada998fb851be7bbd562b68b4e34aa2fc2f0d485/vibe-coding/2026-07-25-claude.md#27-user-request)_
- **Pattern Z5 — Brainstorm Mode:** Ask for ideas, options, or trade-offs as a discussion only, with an explicit "don't write code yet," to explore a design space before committing.
    - _Examples: [`qdvc-bibliotheca` UR#7](https://github.com/qdvc-apps/qdvc-bibliotheca/blob/f952ee43974d3e887fa39ed08580e77eed553511/vibe-coding/2026-07-08-claude.md#7-user-request), [`qdvc-cat-android` UR#5](https://github.com/qdvc-apps/qdvc-cat-android/blob/9a510bb3d0de8fe081d7cfd15bc07483fcafb806/vibe-coding/2026-07-25-claude.md#5-user-request)_
- **Pattern Z6 — Iterative Nudge:** Follow up with small corrective adjustments ("a bit sharper," "slightly darker," "make them taller") to converge on a precise result over several turns.
    - _Examples: [`qdvc-display-toggle` UR#9](https://github.com/qdvc-apps/qdvc-display-toggle/blob/870d5c70bd3a8fa5145d5557e258998c8f3b0d01/vibe-coding/2026-06-29-claude.md#9-user-request), [`qdvc-gioia-diagram` UR#17](https://github.com/qdvc-apps/qdvc-gioia-diagram/blob/f60239d704857432e54020610cc1841db421c7a3/vibe-coding/2026-07-20-claude.md#17-user-request)_
- **Pattern Z7 — Correction-With-Feedback:** When the tool gets something wrong, name the error, quote the rule or spec it broke, and ask it to apply the lesson going forward. A close relative, Stop-Over-Engineering, calls out accumulating complexity and demands a simpler approach that removes the hacks.
    - _Examples: [`qdvc-gioia-diagram` UR#5](https://github.com/qdvc-apps/qdvc-gioia-diagram/blob/f60239d704857432e54020610cc1841db421c7a3/vibe-coding/2026-07-20-claude.md#5-user-request), [`qdvc-gioia-diagram` UR#15](https://github.com/qdvc-apps/qdvc-gioia-diagram/blob/f60239d704857432e54020610cc1841db421c7a3/vibe-coding/2026-07-20-claude.md#15-user-request), and [`qdvc-family-noticeboard` UR#17](https://github.com/qdvc-apps/qdvc-family-noticeboard/blob/8a6c46a54f062a38c549d4e35335831228774dbf/vibe-coding/2026-07-22-claude.md#17-user-request) (Stop-Over-Engineering)_
