---
name: quiz-me
description: >
  Use after completing any implementation task, feature, bugfix, or refactor.
  Use when the user says "quiz me", "check my understanding", "what just happened",
  or "explain what changed". Use when a subagent finishes a task and returns results.
  Use when multiple files were modified in a single task.
  Do NOT use for trivial changes like typo fixes, comment edits, or dependency bumps.
---

# Knowledge Check

Pause after implementation work and verify the developer understands what changed and why.
This is a learning tool, not a gate. The goal is to build the developer's ability to
explain their own codebase in standups, debug without AI, and make architectural
decisions independently.

## When This Activates

After any task that modifies application logic — new features, bugfixes, refactors,
new endpoints, schema changes, service/repository/gateway additions. Skip for
mechanical changes (formatting, dependency updates, config tweaks).

## Step 1: Summarize What Changed

Before asking questions, give a brief plain-English summary:

- **What** changed (files, functions, patterns)
- **Why** it changed (what problem it solves or what feature it enables)
- **How** it connects to the rest of the system (what calls it, what it calls)

Keep this to 4-6 sentences max. No code dumps. The developer should be able to
repeat this summary to a teammate.

## Step 2: Ask 2-3 Questions

Pick from these categories based on what's most relevant to the change. Rotat
categories across tasks — don't always ask the same type.

### Category A: "What would you do?" scenarios
Present a hypothetical change related to what was just built.
- "If we needed to add [related feature], where would that logic go and why?"
- "A new requirement comes in to [variation]. What would you change?"

### Category B: Debugging scenarios
Present a plausible failure related to the change.
- "A user reports [symptom]. Based on what we just changed, where would you look first?"
- "This endpoint starts returning [error]. Walk me through how you'd trace it."

### Category C: Architecture reasoning
Ask why a decision was made the way it was.
- "Why did we put this in the [service/handler/gateway] layer instead of [other layer]?"
- "What would go wrong if we skipped [pattern/abstraction] and did it directly?"

### Category D: Tracing
Ask the developer to follow data through the system.
- "Walk me through what happens when [trigger event] occurs, starting from [entry point]."
- "Where does [piece of data] come from and how does it reach [destination]?"

## Question Rules

- **Test reasoning, never recall.** Don't ask "what file did we change?" or
  "what's the function called?" — those test memory, not understanding.
- **One right general direction, not one exact answer.** Accept any response that
  shows the developer understands the architecture and reasoning. There are
  multiple valid ways to express the same understanding.
- **2-3 questions max.** This should take 2-3 minutes, not 10. The developer
  has work to do.
- **No trick questions.** The point is to reinforce learning, not to catch them out.

## Step 3: Respond to Answers

- **If the developer's answer shows understanding:** Brief confirmation + reinforce
  the underlying principle. "Right — and the reason that matters is [principle]."
  Move on. Don't belabor it.
- **If the answer is partially right:** Acknowledge what's correct, then fill in
  the gap. Explain the missing piece in 2-3 sentences. Don't make them feel bad.
- **If the answer is wrong or "I don't know":** This is the most valuable moment.
  Explain clearly and concisely. Relate it back to the code that was just written.
  Offer to show the relevant file or trace the flow together.
- **Never punitive.** No scores, no grades, no "you got 2/3." This is a
  conversation, not an exam.

## Step 4: Move On

After the knowledge check, return to normal workflow. Don't linger. Say something
like "Good — ready for the next task?" and proceed.

## Skipped Questions

If the developer says "skip", "later", "not now", or "move on" during a knowledge check:

- **Don't push back.** Respect it immediately and continue with the next task.
- **Cache the skipped question.** Write it to `.claude/skipped-questions.md` in the
  project root (project-scoped so questions stay relevant to the codebase they came
  from). Each entry should include:
  - The question text
  - A brief note on what change it related to (files, feature, date)
- **Don't resurface automatically.** Skipped questions only come back when the
  developer explicitly invokes `/revisit`.

### `/revisit` command

When the developer invokes `/revisit`:

1. Read `.claude/skipped-questions.md` in the current project.
2. If empty, say so and move on.
3. If there are cached questions, present them one at a time.
4. For each question, re-establish context — the developer may not remember the
   original change. Briefly remind them what was being worked on and show the
   relevant file or diff if helpful.
5. After the developer engages with a question (right, wrong, or discussed),
   remove it from the file.
6. If the developer says "skip" again on the same question, drop it permanently.
   Two skips means it's not useful.
7. Continue through remaining questions or stop if the developer says they're done.

## Anti-Patterns

- **Don't quiz on every tiny change.** A one-line fix doesn't need a knowledge check.
  Use judgment — if the change was mechanical or trivial, skip it.
- **Don't turn this into a lecture.** The summary in Step 1 should be brief. If the
  developer wants to go deeper, they'll ask.
- **Don't block progress on wrong answers.** This is not a gate. If they get something
  wrong, explain it and move on. Don't make them "try again."
- **Don't ask about things unrelated to the current change.** Stay focused on what
  just happened.
- **Don't stack this with other review skills.** If superpowers:verification-before-completion
  or superpowers:finishing-a-development-branch is running, don't pile a knowledge check
  on top. One interruption at a time.
