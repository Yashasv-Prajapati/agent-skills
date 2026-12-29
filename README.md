# Agent skills

A collection of skills for AI agents and chatbots.
Each skill is a directory containing a `SKILL.md` file
with instructions for the agent.

## Skills

- **feynman-techniques** — checks whether you actually understand a concept.
  You explain it in plain language, the agent marks jargon, skipped steps,
  missing prerequisites, and unshown math work, and you rewrite until the
  explanation holds.

## How to use

With a coding agent that supports the common `SKILL.md` format, copy the
skill directory into your agent's skills folder, then ask the agent to use
it ("check my understanding of X").

For a coding agent that reads project skills:

```bash
mkdir -p .cursor/skills
cp -R feynman-techniques .cursor/skills/
```

For a personal install, copy `feynman-techniques/` into your agent's
personal skills directory.

With a plain chatbot, paste the body of the skill's `SKILL.md` into the
chat (or into a custom/system prompt), followed by what you want it to do.

## Feynman Technique

You explain a concept in plain language, as if teaching a beginner. The
agent marks jargon, skipped steps, and handwaving. You restudy those spots
and rewrite until the explanation holds.

At the start, you agree what background the listener already has. If the
topic depends on a prerequisite you only named, the skill pauses and checks
that prerequisite first. For math, proofs, and algorithms, you also show
the steps or work a small example.

This is a teach-back, not a lecture and not a full tutoring course.

Try prompts like:

- "Use the Feynman technique on TCP handshake. I'll explain it."
- "Check my understanding of attention in transformers."
- "Let me explain how Raft elects a leader."

One-off questions such as "what is a mutex?" should still get a normal
answer. The skill starts when you want your own explanation tested.

During a session you can say `assume [topic]`, `assume nothing`, `hint`,
`just tell me`, `show the work`, `open book`, `next concept`, or
`save note`.

## Repo layout

```
feynman-techniques/
  SKILL.md       # agent instructions
  examples.md    # sample teach-back sessions
```

## License

MIT
