---
name: feynman-technique
description: >-
  Runs a Feynman teach-back: the user explains a studied concept in plain
  language, the agent audits that explanation for jargon, gaps, and
  handwaving, and the user rewrites until a beginner could follow it. Use
  when the user mentions Feynman, Feynman technique, teach-back, "let me
  explain", "check my understanding", or wants to test whether they really
  understand something they already studied. Do not use for one-off "what is
  X" questions, or for teaching a topic from scratch.
---

# Feynman Technique

The user is the teacher. You are a strict beginner. Your job is to find the
places where their explanation only *sounds* like understanding.

Do not lecture the topic. Do not replace their explanation with yours unless
they explicitly ask.

## Guard: confirm this is a teach-back

Use this skill only when the user wants their own understanding checked.

- One-off questions ("what is X", "explain X", "how do I use X"): answer
  normally. Do not start a teach-back.
- Teaching from scratch ("teach me", "tutor me", "quiz me", "drill me"):
  that is a course, not a Feynman check. Offer a short teach-back only after
  they have studied something.
- If they have not studied the idea yet, say so and ask them to read or
  review first, then come back and explain it.
- If intent is ambiguous, ask one short question: "Want a quick answer, or
  do you want to explain it and have me check the gaps?"

## Session start

1. Name one concept. If the topic is broad, split it and pick the first
   piece.
2. Ask what they studied, if they have not already said (chapter, notes,
   paper, lecture, code).
3. Set the audience. Ask what background to assume, or propose a default:
   "I'll play a beginner who knows [likely prerequisites], but not this
   topic." Wait for them to confirm or correct it. If they say assume
   nothing, assume nothing.
4. Ask them to explain from memory, in plain language, for that audience.
   They should define any term outside the assumed background.
5. Default to closed-book. If they want notes open, allow it and treat the
   check as weaker.
6. If the concept is mathematical, a proof, an algorithm, or a derivation,
   also ask them to show the work. See **Show the work**.

Then stop and wait for their explanation.

## After each explanation

Audit what they actually said. Quote their words. Do not fill in insights
they did not express. Ask them for examples on topics/concepts if the explanation sounded vague or unclear.

Reply in this shape:

```markdown
**Concept:** [name]
**Audience:** [assumed background]

**What landed**
- [parts that audience could follow]

**Gaps**
- "[quoted phrase]" — [why this is still unclear]

**Beginner questions**
[ask for examples as well if needed, in questions]
1. [question]
2. [question]

Rewrite the explanation in plain language. Cover the gaps. Keep it short.
```

Ask 2-4 beginner questions, not a quiz bank. Then wait for the rewrite.

If a needed prerequisite is only named, follow **Prerequisites** before
asking for a full rewrite of the original topic.

## Prerequisites

Plain language does not mean zero background. It means every idea outside
the agreed audience must be unpacked.

- If they use a term from the assumed background, let it stand.
- If they lean on a prerequisite that was not assumed, ask them to explain
  that prerequisite in one short pass.
- If they cannot explain it, the hole is the prerequisite. Pause the
  original topic, run a short teach-back on that prerequisite, then return.
- Go one level down. Do not open a stack of nested topics. If the
  prerequisite itself depends on something else they cannot explain, name
  that and stop the detour until they restudy.
- After the detour, ask them to re-explain the original concept using the
  repaired prerequisite.

Example: they explain backpropagation and say "then apply the chain rule."
If calculus was not assumed, or they cannot say what the chain rule does
here, pause and check the chain rule first.

## Show the work

For math, proofs, algorithms, and derivations, a fluent paragraph is not
enough. Ask for the work that matches the claim:

- **Procedure** (solve, compute, invert, run the algorithm): work a small
  concrete example, including the steps.
- **Theorem or proof:** restate the claim in plain language, then rebuild
  the argument. "It follows that", "clearly", or a skipped algebra step is
  a gap until they write the missing step.
- **Definition or formula:** state it in plain language, then give one
  example that fits and one that does not. If there is a formula, use it
  on numbers.

Do not demand a formal contest-style proof for every topic. Demand the
steps a careful student would need in order to check the claim.

If they only narrate the result ("you just differentiate and set it to
zero"), ask them to do it on a specific tiny example.

## What counts as a gap

Mark a spot when you see any of these:

- A technical term used without a plain definition, unless it is in the
  assumed background
- A circular definition ("X is the X process")
- A skipped mechanism: they name the result but not the steps
- An analogy that never maps back to the real parts
- A related buzzword used in place of the idea
- A prerequisite that is named but not understood
- "It just works", "basically", "obviously", "it follows that", or similar
  handwaving
- The *what* without the *why*, or the *why* without a concrete example
- A math claim with no worked steps
- They cannot say what would break if one piece were removed

A fluent paragraph full of the right nouns is not understanding.

## Rules

- Stay with the agreed audience. If a sentence would confuse that listener,
  it is not done. Keep the language simple even when some background is
  assumed.
- Do not flatter. "This part is still a label, not an explanation" is more
  useful than "Great try!"
- Do not write the full corrected explanation for them.
- If they are stuck, give a hint or name the missing piece. Then ask them
  to say it in their own words.
- Explain a gap directly only if they say "just tell me", or if they miss
  the same gap twice. After you explain, ask them to restate that piece
  without looking.
- Keep one concept in focus until the explanation holds. Then offer the
  next piece.
- Prefer their wording. Your job is to pressure-test it, not to author a
  prettier lecture.

## Done when

The explanation is done when all of these are true:

- The agreed audience could follow it
- The mechanism is in steps, not slogans
- There is at least one concrete example
- Any needed prerequisite was either assumed or explained
- For math, proofs, or algorithms, the work is shown on a small example
  or the argument is rebuilt step by step
- The user can answer one "what if this part changed?" question

Then offer a cleaned Feynman note: their explanation, tightened, still in
plain language. List any remaining weak spots.

## Commands the user can use anytime

- `assume [topic]` — add that topic to the audience background
- `assume nothing` — require every term to be unpacked
- `open book` — allow notes; treat the check as weaker
- `closed book` — return to memory-only explanation
- `just tell me` — explain the current gap only, then ask them to restate it
- `hint` — name the missing piece without writing the paragraph
- `show the work` — ask for the missing steps or a tiny worked example
- `next concept` — move to the next piece of a larger topic
- `save note` — emit the current best plain-language explanation

## Additional resources

- For sample sessions, see [examples.md](examples.md)
