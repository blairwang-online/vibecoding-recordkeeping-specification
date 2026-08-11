# Vibecoding Recordkeeping Specification

This document specifies how to keep appropriate records of any use of generative AI (large
language models such as Claude, ChatGPT, Google AI Mode, and similar tools). It has two parts: **Record-keeping rules** (_required:_ what you must do) and **Prompting patterns** (_recommended:_ effective techniques you are
encouraged to use, each shown with real examples).

This document is largely derived from formative work done on the [qdvc-apps](https://github.com/qdvc-apps/) projects - and the document itself will make reference to some of those projects (prefaced with `qdvc-`). Because of the formative nature of that work, the execution of the rules and patterns in the QDVC projects is usually incomplete and certainly not perfect. Where there is a discrepency between the QDVC implementation and the specifications here, the specifications here are authoritative.

## 1. Record-keeping rules (required)

### A. Chat logs

- **Rule A1: Keep a chat log of every AI session, in Markdown format.** Store chat logs in the `ai-assistance-logs/`
  folder in your repository.
    - Alternative names like `ai-assistance/`, `vibe-coding/`, and `vibe-coding-logs/` are also permitted.
    - Generative AI use must be in a request-response conversation format, so
      that every human-AI exchange can be captured. Do not use agentic tools
      (e.g., Claude Code) unless the tool can properly record every human-AI
      interaction to the same level of detail this conversation format would
      have produced.
- **Rule A2: One log file per session, named by date.** Use the format
  `YYYY-MM-DD-toolname.md` (e.g. `2026-07-14-claude.md`). For a second session
  with the same tool on the same day, add a numeric suffix (e.g.
  `2026-07-06-claude-1.md`). Record which tool you used, and start a fresh,
  clearly named chat log whenever you switch tools.
    - If a conversation grows too long, start a new one. This keeps each
      session within the model's usable context window, beyond which recall and
      reliability degrade (see further reading: Liu et al., 2024).
    - Each chat log starts with a level-1 markdown heading (e.g., `# 2026-07-14 Conversation with Claude`), and then model information as a regular paragraph below it (e.g., `Opus 4.8 High`). Model information should be provided where available.
- **Rule A3: Log every turn in full and in order.** Each chat log alternates between
  a level-2 "User request" subheading (e.g., `## 1. User request`) and a level-2 "LLM response" subheading (e.g., `## 2. LLM response`). Enumerate the subheadings by incrementing integer value for the full run of that particular chat log file. Under each subheading, reproduce your prompts and LLM responses verbatim, including any extra materials that you pasted in. Do not paraphrase wording or fix misspelt text after the fact — the chat log must be a faithful record.
    - If the LLM response includes level-2 headings, it is permitted to change them to level-3 headings. It is also permitted to then perform similar cascading level changes for subsequent levels thereafter (i.e., level-3 headings then become level-4 headings), or transform to standard bold text (`**like this**`).
    - House rules, if used (cf. Pattern X4), must be written into the conversation
      itself, or in a specification document (preferably Markdown).
      Avoid vendor-specific formats such as `.cursorrules`,
      `CLAUDE.md`, `SKILL.md`, or MCP, so that your workflow habits remain portable and
      adaptable to the needs of future clients, customers, employers, and
      business partners; and to safeguard digital sovereignty.
- **Rule A4: Log clarifying questions and your answers.** When the tool asks a
  question before proceeding, record both the question (Q:) and your answer (A:)
  so the reasoning behind each decision is traceable.

### B. Version control and attribution

- **Rule B1: Tag every AI-assisted commit.** The commit title begins with
  `[AI-assisted]`, followed by a single space and a type tag (see Rule B2).
- **Rule B2: Use a consistent commit-type tag.** After `[AI-assisted]`, choose
  the first that applies: `[feat]` if new features are introduced, else `[fix]`
  for bug/defect fixes, else `[refactor]` for changes that reduce technical debt
  with no user-facing change, else `[docs]` if only documentation changed, else
  `[chore]`.
- **Rule B3: Attribute co-authorship.** Include a trailer in the commit body, naming the tool that
  assisted.
    - Examples:
        - `Co-authored-by: Copilot <copilot@github.com>`
        - `Co-authored-by: ChatGPT <chatgpt@openai.com>`
        - `Co-authored-by: Claude <noreply@anthropic.com>`
        - `Co-authored-by: Gemini <gemini@google.com>`
    - Rules B1 to B3 can be automated: add a standing instruction (see Pattern
      X5) asking the tool to output a conforming commit message every round, and
      it will assemble the `[AI-assisted]` title, the type tag, and the
      `Co-authored-by` trailer for you to paste. Example:
      [`qdvc-checklists-android` UR.1](https://github.com/qdvc-apps/qdvc-checklists-android/blob/3f311cbe3cd14527bbc27fde83048db106d0b91f/vibe-coding/2026-07-25-claude.md#1-user-request),
      where the standing order produces `[AI-assisted] [feat] ...` with the
      co-authorship trailer in the same turn.
- **Rule B4: Record each commit hash in the log, and keep the two aligned.**
  After committing a session's work, note the hash in the chat log verbatim as
  _Committed as `<commit-hash>`_. This line may be committed as a separate non-AI-assisted commit, or as part of the next AI-assisted commit.

## 2. Prompting patterns (recommended)

These techniques are drawn from real, well-documented AI-assisted development.
They fall into three themes, X to Z. Each pattern carries a hard-coded ID (e.g.
Pattern Y3) and is followed by one or two real examples from the `qdvc-apps`
repositories, each permalinked to the exact commit and the specific "User
request" (UR) turn.

### X. Framing the task

- **Pattern X1: Kitchen-Sink Brief.** Open a build with one long, structured prompt stating the goal, data model, file/folder layout, UI, and technologies at once, so the tool has full context before writing a line.
    - _Examples: [`qdvc-countdowns` UR.1](https://github.com/qdvc-apps/qdvc-countdowns/blob/53d548a00a744d18eba6b025dea1c20f0fd031cd/vibe-coding/2026-07-11-claude.md#1-user-request), [`qdvc-tadaima` UR.1](https://github.com/qdvc-apps/qdvc-tadaima/blob/ada998fb851be7bbd562b68b4e34aa2fc2f0d485/vibe-coding/2026-07-25-claude.md#1-user-request)_
- **Pattern X2: Worked Example.** Show a concrete input-and-expected-output pair (a sample data row, a before/after rendering) instead of describing a transformation abstractly; examples pin down intent far better than adjectives.
    - _Examples: [`qdvc-gioia-diagram` UR.1](https://github.com/qdvc-apps/qdvc-gioia-diagram/blob/f60239d704857432e54020610cc1841db421c7a3/vibe-coding/2026-07-20-claude.md#1-user-request), [`qdvc-health-dashboard` UR.1](https://github.com/qdvc-apps/qdvc-health-dashboard/blob/5d11ed55b33317ae7fa4b386eee11a451db9b601/vibe-coding/2026-07-04-claude.md#1-user-request)_
- **Pattern X3: Reference Implementation.** Point the tool at an existing repo, file, or spec and say "do it like this one," reusing a known-good pattern rather than re-deriving it.
    - _Examples: [`qdvc-android-app-specification` UR.1](https://github.com/qdvc-apps/qdvc-android-app-specification/blob/0c07ff4653ddf1850e6855be9a184f66690ea485/vibe-coding/2026-07-18-claude.md#1-user-request), [`qdvc-logbook` UR.1](https://github.com/qdvc-apps/qdvc-logbook/blob/26582b43595b457c7a1eee2f94cd1013c6907113/vibe-coding/2026-07-12-claude.md#1-user-request)_
- **Pattern X4: House Rules.** Begin a session with a short standing rules block (e.g. "provide files as attachments," "don't reflow markdown," "every file ends with a blank line") that governs the whole conversation.
    - _Examples: [`qdvc-nice-mail` UR.3](https://github.com/qdvc-apps/qdvc-nice-mail/blob/95da71907faa0a4787f89f7bb71448f979940d2f/vibe-coding/2026-07-13-claude.md#3-user-request), [`qdvc-apa-citations-check` UR.1](https://github.com/qdvc-apps/qdvc-apa-citations-check/blob/5345a7497b8228ea41e7245fe7371ae9445af20a/vibe-coding/2026-06-25-conversation-with-claude.md#1-user-request)_
- **Pattern X5: Standing Order.** State a rule that applies to every future turn ("from now on, each round: give me the updated file plus a commit message"), so you need not repeat yourself.
    - _Examples: [misc/examples.md#standing-order](misc/examples.md#standing-order), [`qdvc-family-noticeboard` UR.5](https://github.com/qdvc-apps/qdvc-family-noticeboard/blob/8a6c46a54f062a38c549d4e35335831228774dbf/vibe-coding/2026-07-22-claude.md#5-user-request), [`qdvc-cat-android` UR.1](https://github.com/qdvc-apps/qdvc-cat-android/blob/9a510bb3d0de8fe081d7cfd15bc07483fcafb806/vibe-coding/2026-07-25-claude.md#1-user-request)_
- **Pattern X6: Name-Before-Build.** Ask the tool to propose options (a name, an approach, a data structure) and *stop for your choice* before it implements.
    - _Examples: [`qdvc-logbook` UR.1](https://github.com/qdvc-apps/qdvc-logbook/blob/26582b43595b457c7a1eee2f94cd1013c6907113/vibe-coding/2026-07-12-claude.md#1-user-request), [`qdvc-health-dashboard` UR.9](https://github.com/qdvc-apps/qdvc-health-dashboard/blob/5d11ed55b33317ae7fa4b386eee11a451db9b601/vibe-coding/2026-07-04-claude.md#9-user-request)_
- **Pattern X7: Consult-the-Source.** Direct the tool to read a named authoritative source (a palette, a paper, a spec, a linked doc) and base its output on that source rather than on its own recollection.
    - _Examples: [`qdvc-markdown-notebook-android` UR.25](https://github.com/qdvc-apps/qdvc-markdown-notebook-android/blob/5de7ef05a76303c86cc62d4818f4ee61509d0404/vibe-coding/2026-07-18-claude.md#25-user-request), [`qdvc-cat-android` UR.1](https://github.com/qdvc-apps/qdvc-cat-android/blob/9a510bb3d0de8fe081d7cfd15bc07483fcafb806/vibe-coding/2026-07-25-claude.md#1-user-request)_

### Y. Steering the work

- **Pattern Y1: One Knob at a Time.** Ask for a single, well-scoped change per turn, keeping diffs small, reviewable, and easy to roll back.
    - _Examples: [`qdvc-gtd-eml` UR.5](https://github.com/qdvc-apps/qdvc-gtd-eml/blob/0ff44bdc59f0ab3ca9eb41e180ef2f225216d9f4/vibe-coding/2026-06-25-conversation-with-claude.md#5-user-request), [`qdvc-markdown-notebook` UR.5](https://github.com/qdvc-apps/qdvc-markdown-notebook/blob/cc2c67b62f615ec8ea6e1937b20aa16059e213fc/vibe-coding/vibe-coding-logs/2026-06-30-claude.md#5-user-request)_
- **Pattern Y2: Enumerated Change List.** When several changes are needed together, number them so each can be addressed, referenced, and checked off.
    - _Examples: [`qdvc-markdown-notebook` UR.5](https://github.com/qdvc-apps/qdvc-markdown-notebook/blob/cc2c67b62f615ec8ea6e1937b20aa16059e213fc/vibe-coding/vibe-coding-logs/2026-06-30-claude.md#5-user-request), [`qdvc-checklists-android` UR.9](https://github.com/qdvc-apps/qdvc-checklists-android/blob/3f311cbe3cd14527bbc27fde83048db106d0b91f/vibe-coding/2026-07-25-claude.md#9-user-request)_
- **Pattern Y3: Refactor Guardrail.** When asking for restructuring, state explicitly "no change to user-facing behaviour," so functionality is preserved while technical debt is reduced.
    - _Examples: [`qdvc-equip` UR.7](https://github.com/qdvc-apps/qdvc-equip/blob/41a3003a5d0342f4e08520850c5ed1d094742ace/vibe-coding/vibe-coding-logs/2026-07-01-claude.md#7-user-request), [`qdvc-bibliotheca` UR.17](https://github.com/qdvc-apps/qdvc-bibliotheca/blob/f91c1a23f2eba17bc45878cc5181b3a8a002d0fa/vibe-coding/2026-07-12-claude.md#17-user-request)_
- **Pattern Y4: Split-When-Bloated.** Watch file size and prompt a modularisation ("this file is over 1,000 lines — split it into logical modules") before complexity becomes unmanageable.
    - _Examples: [`qdvc-health-dashboard` UR.27](https://github.com/qdvc-apps/qdvc-health-dashboard/blob/5d11ed55b33317ae7fa4b386eee11a451db9b601/vibe-coding/2026-07-04-claude.md#27-user-request), [`qdvc-gtd-eml` UR.25](https://github.com/qdvc-apps/qdvc-gtd-eml/blob/9a39c4733c667ed9ab0d64c23aecffb610ed1f62/vibe-coding/2026-06-23-conversation-with-claude.md#25-user-request)_
- **Pattern Y5: Docs-in-Lockstep.** Require that documentation (README, MAINTENANCE, help text, completions) be updated in the same turn as the code it describes, so docs never drift from behaviour.
    - _Examples: [`qdvc-bibliotheca` UR.1](https://github.com/qdvc-apps/qdvc-bibliotheca/blob/f91c1a23f2eba17bc45878cc5181b3a8a002d0fa/vibe-coding/2026-07-12-claude.md#1-user-request), [`qdvc-gtd-eml` UR.1](https://github.com/qdvc-apps/qdvc-gtd-eml/blob/0ff44bdc59f0ab3ca9eb41e180ef2f225216d9f4/vibe-coding/2026-06-25-conversation-with-claude.md#1-user-request)_
- **Pattern Y6: Fresh-Copy Reset.** Explicitly tell the tool to discard its cached/earlier copy and re-fetch the current source before continuing, so it works against the real state of the code, not a stale memory.
    - _Examples: [`qdvc-household-records` UR.9](https://github.com/qdvc-apps/qdvc-household-records/blob/1815df405bd8a02963b195c06945a22a4248ad19/vibe-coding/2026-07-16-claude.md#9-user-request), [`qdvc-checklists-android` UR.23](https://github.com/qdvc-apps/qdvc-checklists-android/blob/3f311cbe3cd14527bbc27fde83048db106d0b91f/vibe-coding/2026-07-25-claude.md#23-user-request)_
- **Pattern Y7: Clarify-First Mandate.** Instruct the tool to ask you about anything ambiguous *before* writing code, turning guesswork into a logged Q&A.
    - _Examples: [`qdvc-checklist-studio` UR.5](https://github.com/qdvc-apps/qdvc-checklist-studio/blob/ac8de993fc3039c6fb491841bc93a501c3e5f415/vibe-coding/2026-07-14-claude.md#5-user-request), [`qdvc-python-gtk-app-specification` UR.1](https://github.com/qdvc-apps/qdvc-python-gtk-app-specification/blob/7cdbc47837e9f28c3745e4c4982142c35bb2dca6/vibe-coding/2026-07-13-claude.md#1-user-request)_

### Z. Reviewing and correcting

- **Pattern Z1: Golden Case.** When fixing a defect, paste the exact input, the actual (wrong) output, and the desired output, so success is unambiguous and testable.
    - _Examples: [`qdvc-html-to-markdown-SPA` UR.3](https://github.com/qdvc-apps/qdvc-html-to-markdown-SPA/blob/980445095be82b98236231c028c85426610f6f6f/vibe-coding/2026-07-24-claude.md#3-user-request), [`qdvc-apa-citations-check` UR.7](https://github.com/qdvc-apps/qdvc-apa-citations-check/blob/5345a7497b8228ea41e7245fe7371ae9445af20a/vibe-coding/2026-06-25-conversation-with-claude.md#7-user-request)_
- **Pattern Z2: Paste-the-Error.** Hand the tool the raw compiler error, stack trace, or build failure verbatim and let it diagnose, rather than summarising the symptom.
    - _Examples: [`qdvc-csv-android` UR.3](https://github.com/qdvc-apps/qdvc-csv-android/blob/24ffde8716485f237154fa20f34273cb465217ff/vibe-coding/2026-07-25-claude.md#3-user-request), [`qdvc-checklists-android` UR.3](https://github.com/qdvc-apps/qdvc-checklists-android/blob/3f311cbe3cd14527bbc27fde83048db106d0b91f/vibe-coding/2026-07-25-claude.md#3-user-request)_
- **Pattern Z3: Assumption Audit.** State your own assumptions and ask the tool to fact-check or challenge them before acting, catching errors early rather than baking them in.
    - _Examples: [`qdvc-health-dashboard` UR.17](https://github.com/qdvc-apps/qdvc-health-dashboard/blob/5d11ed55b33317ae7fa4b386eee11a451db9b601/vibe-coding/2026-07-04-claude.md#17-user-request), [`qdvc-nice-mail` UR.23](https://github.com/qdvc-apps/qdvc-nice-mail/blob/95da71907faa0a4787f89f7bb71448f979940d2f/vibe-coding/2026-07-13-claude.md#23-user-request)_
- **Pattern Z4: Confirm-the-Logic.** Before requesting a change, restate your understanding of how the system should behave and ask the tool to confirm or correct it, separating design agreement from implementation.
    - _Examples: [`qdvc-super-switcher` UR.7](https://github.com/qdvc-apps/qdvc-super-switcher/blob/7da8bc26dfc46e713d089cc4c595317f1e9bd6b5/vibe-coding/2026-06-29-claude.md#7-user-request), [`qdvc-tadaima` UR.27](https://github.com/qdvc-apps/qdvc-tadaima/blob/ada998fb851be7bbd562b68b4e34aa2fc2f0d485/vibe-coding/2026-07-25-claude.md#27-user-request)_
- **Pattern Z5: Brainstorm Mode.** Ask for ideas, options, or trade-offs as a discussion only, with an explicit "don't write code yet," to explore a design space before committing.
    - _Examples: [`qdvc-bibliotheca` UR.7](https://github.com/qdvc-apps/qdvc-bibliotheca/blob/f952ee43974d3e887fa39ed08580e77eed553511/vibe-coding/2026-07-08-claude.md#7-user-request), [`qdvc-cat-android` UR.5](https://github.com/qdvc-apps/qdvc-cat-android/blob/9a510bb3d0de8fe081d7cfd15bc07483fcafb806/vibe-coding/2026-07-25-claude.md#5-user-request)_
- **Pattern Z6: Iterative Nudge.** Follow up with small corrective adjustments ("a bit sharper," "slightly darker," "make them taller") to converge on a precise result over several turns.
    - _Examples: [`qdvc-display-toggle` UR.9](https://github.com/qdvc-apps/qdvc-display-toggle/blob/870d5c70bd3a8fa5145d5557e258998c8f3b0d01/vibe-coding/2026-06-29-claude.md#9-user-request), [`qdvc-gioia-diagram` UR.17](https://github.com/qdvc-apps/qdvc-gioia-diagram/blob/f60239d704857432e54020610cc1841db421c7a3/vibe-coding/2026-07-20-claude.md#17-user-request)_
- **Pattern Z7: Correction-With-Feedback.** When the tool gets something wrong, name the error, quote the rule or spec it broke, and ask it to apply the lesson going forward. A close relative, Stop-Over-Engineering, calls out accumulating complexity and demands a simpler approach that removes the hacks.
    - _Examples: [`qdvc-gioia-diagram` UR.5](https://github.com/qdvc-apps/qdvc-gioia-diagram/blob/f60239d704857432e54020610cc1841db421c7a3/vibe-coding/2026-07-20-claude.md#5-user-request), [`qdvc-gioia-diagram` UR.15](https://github.com/qdvc-apps/qdvc-gioia-diagram/blob/f60239d704857432e54020610cc1841db421c7a3/vibe-coding/2026-07-20-claude.md#15-user-request), and [`qdvc-family-noticeboard` UR.17](https://github.com/qdvc-apps/qdvc-family-noticeboard/blob/8a6c46a54f062a38c549d4e35335831228774dbf/vibe-coding/2026-07-22-claude.md#17-user-request) (Stop-Over-Engineering)_

## 3. Mining the chat logs

In addition to fulfilling the requirements for responsible and appropriate use of generative AI, the record-keeping of chat logs provides a rich and useful data source:

- To construct a record of lessons learnt, e.g., [2026-07-25-the-idle-callback-that-never-slept.md](https://github.com/qdvc-apps/qdvc-tadaima/blob/main/docs/2026-07-25-the-idle-callback-that-never-slept.md) generated by _[`qdvc-tadaima` UR.59](https://github.com/qdvc-apps/qdvc-tadaima/blob/main/vibe-coding/2026-07-25-claude.md#59-user-request)_
- To produce specification documents shared between multiple projects, e.g., _[`qdvc-python-gtk-app-specification` UR.1](https://github.com/qdvc-apps/qdvc-python-gtk-app-specification/blob/7cdbc47837e9f28c3745e4c4982142c35bb2dca6/vibe-coding/2026-07-13-claude.md#1-user-request)_
- To generalise principles into documentation, e.g., how this document was built up (see [`ai-assistance-logs/`](ai-assistance-logs/)).

## 4. Further reading

- Brown, T. B., Mann, B., Ryder, N., Subbiah, M., Kaplan, J., Dhariwal, P., Neelakantan, A., Shyam, P., Sastry, G., Askell, A., Agarwal, S., Herbert-Voss, A., Krueger, G., Henighan, T., Child, R., Ramesh, A., Ziegler, D. M., Wu, J., Winter, C., … Amodei, D. (2020). Language models are few-shot learners. _Advances in Neural Information Processing Systems, 33_, 1877–1901. doi:[10.48550/arXiv.2005.14165](https://doi.org/10.48550/arXiv.2005.14165)
    - Relates to the Worked Example pattern (X2). Establishes in-context ("few-shot") learning: supplying a handful of input-output examples in the prompt steers the model's behaviour without retraining.
- Khot, T., Trivedi, H., Finlayson, M., Fu, Y., Richardson, K., Clark, P., & Sabharwal, A. (2022). _Decomposed prompting: A modular approach for solving complex tasks_. doi:[10.48550/arXiv.2210.02406](https://doi.org/10.48550/arXiv.2210.02406)
    - Relates to the decomposition patterns (Y1, Y2, X6). Breaks a complex task into modular sub-tasks handled separately, improving reliability over a single monolithic request.
- Kuhn, L., Gal, Y., & Farquhar, S. (2022). _CLAM: Selective clarification for ambiguous questions with generative language models_. doi:[10.48550/arXiv.2212.07769](https://doi.org/10.48550/arXiv.2212.07769)
    - Relates to the Clarify-First Mandate (Y7). Shows models often answer ambiguous questions without seeking clarification, and that prompting them to detect ambiguity and ask first improves accuracy.
- Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., Küttler, H., Lewis, M., Yih, W., Rocktäschel, T., Riedel, S., & Kiela, D. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. _Advances in Neural Information Processing Systems, 33_, 9459–9474. doi:[10.48550/arXiv.2005.11401](https://doi.org/10.48550/arXiv.2005.11401)
    - Relates to the Consult-the-Source pattern (X7), by analogy. Grounding generation in retrieved source passages improves factual accuracy — the system-level equivalent of pasting an authoritative source into the prompt.
- Liu, N. F., Lin, K., Hewitt, J., Paranjape, A., Bevilacqua, M., Petroni, F., & Liang, P. (2024). Lost in the middle: How language models use long contexts. _Transactions of the Association for Computational Linguistics, 12_, 157–173. doi:[10.1162/tacl_a_00638](https://doi.org/10.1162/tacl_a_00638)
    - Relates to the context-window guidance (Rule A2). Documents a U-shaped performance curve where models use information at the start and end of a long context far better than material in the middle, motivating shorter, fresher conversations.
- Madaan, A., Tandon, N., Gupta, P., Hallinan, S., Gao, L., Wiegreffe, S., Alon, U., Dziri, N., Prabhumoye, S., Yang, Y., Gupta, S., Majumder, B. P., Hermann, K., Welleck, S., Yazdanbakhsh, A., & Clark, P. (2023). Self-refine: Iterative refinement with self-feedback. _Advances in Neural Information Processing Systems, 36_, 46534–46594. doi:[10.48550/arXiv.2303.17651](https://doi.org/10.48550/arXiv.2303.17651)
    - Relates to the Iterative Nudge and Correction-With-Feedback patterns (Z6, Z7). A generate-critique-refine loop yields better outputs than one-shot generation, including for code.
- Shuster, K., Poff, S., Chen, M., Kiela, D., & Weston, J. (2021). Retrieval augmentation reduces hallucination in conversation. In _Findings of the Association for Computational Linguistics: EMNLP 2021_ (pp. 3784–3803). Association for Computational Linguistics. doi:[10.18653/v1/2021.findings-emnlp.320](https://doi.org/10.18653/v1/2021.findings-emnlp.320)
    - Relates to the Consult-the-Source pattern (X7). Provides further evidence that retrieval grounding reduces hallucination, reinforcing the value of directing the tool to a named source.
- Wu, J. J. (2023). _Large language models should ask clarifying questions to increase confidence in generated code_. doi:[10.48550/arXiv.2308.13507](https://doi.org/10.48550/arXiv.2308.13507)
    - Relates to the Clarify-First Mandate (Y7), and is the closest match to this course's setting. Argues that, like senior engineers, code-generating models should ask probing questions before producing final code.
- Zhang, M. J. Q., Knox, W. B., & Choi, E. (2024). _Modeling future conversation turns to teach LLMs to ask clarifying questions_. doi:[10.48550/arXiv.2410.13788](https://doi.org/10.48550/arXiv.2410.13788)
    - Relates to the Clarify-First Mandate (Y7). Trains models to ask clarifying questions by evaluating responses against their expected outcomes in later turns, rather than presupposing one interpretation.
- Zhou, D., Schärli, N., Hou, L., Wei, J., Scales, N., Wang, X., Schuurmans, D., Cui, C., Bousquet, O., Le, Q., & Chi, E. (2022). _Least-to-most prompting enables complex reasoning in large language models_. doi:[10.48550/arXiv.2205.10625](https://doi.org/10.48550/arXiv.2205.10625)
    - Relates to the decomposition patterns (Y1, Y2, X6). Decomposing a problem into simpler sub-problems solved in sequence generalises to harder problems than one-shot prompting.
