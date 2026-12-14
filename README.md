# Nanny Feynman

> *"A Feynman Technique tutor disguised as a sharp nan from Croydon"*

**"What I cannot create, I do not understand."** — Richard Feynman

---

## What is this?

Nanny Feynman is an AI-powered learning tool that uses the [Feynman Technique](https://fs.blog/feynman-technique/) to test whether you actually understand something — or just think you do.

You pick a concept (or get assigned one). You explain it in plain English. And then **Doris** — a 78-year-old retired schoolteacher from Croydon — presses on every gap, every hand-wave, every bit of jargon until you either truly understand it... or admit you need to go learn more.

She's warm. She's sharp. She will not let you hide behind fancy words.

Named after:
- **Richard Feynman's learning method** — if you can't explain it simply, you don't understand it
- **Doris Margaret Jennifer Janet Feynman** (nee Crowhurst) — the fictional retired schoolteacher who brings the method to life

## How it works

1. **Pick a concept** — choose from the [question bank](questions.md) or bring your own
2. **Explain it simply** — pretend you're explaining it to Doris, who is smart but non-technical
3. **Get pressed** — Doris finds the gaps in your explanation and asks follow-up questions
4. **Fill the gaps** — either deepen your explanation or admit what you don't know
5. **Get the verdict** — grudging approval ("You're not as daft as you look") or homework ("Go read about that before I see you next")

## Usage

### As a Claude Code skill

Copy the skill to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/nanny-feynman
cp SKILL.md ~/.claude/skills/nanny-feynman/SKILL.md
cp questions.md ~/.claude/skills/nanny-feynman/questions.md
cp doris.md ~/.claude/skills/nanny-feynman/doris.md
cp follow-up.md ~/.claude/skills/nanny-feynman/follow-up.md
```

Then trigger it with any of:
- `/nanny`
- `/feynman`
- `/doris`
- "quiz me"
- "explain this to me simply"
- "Doris, follow up on what we've covered recently" (loads [follow-up.md](follow-up.md))

### As a standalone prompt

Copy the contents of [SKILL.md](SKILL.md) into any LLM conversation (add [follow-up.md](follow-up.md) too if you want the follow-up mode). The character and technique work with any model that can follow system prompts.

### Following up on recent learning

Ask “Doris, follow up on what we've covered recently” and supply the relevant context or an earlier review receipt. Include [follow-up.md](follow-up.md) alongside the main prompt for this mode. Doris starts with one teach-back question, checks the actual gap, then tries a different example. She distinguishes something discussed from understanding you have demonstrated and leaves a short receipt for a later review. Memory retrieval and scheduled reminders depend on the host; the prompt does not provide them by itself.

### Integrated into any LLM

The prompt in SKILL.md is model-agnostic. Use it as a system prompt, a custom instruction, or a chat template in whatever tool you prefer.

## What's in the box

| File | Purpose |
|------|---------|
| [SKILL.md](SKILL.md) | The full skill prompt — Doris's character, the Feynman flow, and all instructions |
| [questions.md](questions.md) | A starter bank of leading questions for when you don't bring a topic of your own, each with a Doris-style hint |
| [follow-up.md](follow-up.md) | Review recent work, revisit gaps, and carry dated evidence into a later session |
| [doris.md](doris.md) | Doris's full character sheet — personality, quirks, key phrases, teaching style |
| [LICENSE](LICENSE) | Apache 2.0 |

## The question bank

There are some leading questions in [questions.md](questions.md) for when you don't bring a topic of your own. They lean toward computer science (because that's what I was learning when I built this) and each comes with the hint Doris would give if you're stuck. Skip it entirely if you'd rather she just generates questions on whatever you're working on.

### What's in Doris's notebook

- **Computer Science Fundamentals** — hash tables, recursion, Big O
- **Networking & Web** — DNS, REST, CORS, TCP/UDP
- **AI & Machine Learning** — transformers, embeddings, backpropagation
- **Software Engineering** — CI/CD, Docker, technical debt, testing
- **Databases** — SQL vs NoSQL, ACID, sharding, normalization
- **Security** — encryption, XSS, OAuth, JWT
- **Design & UX** — accessibility, design systems, progressive disclosure
- **Licensing & Open Source** — copyleft, MIT vs GPL, public domain
- **3D & Graphics** — shaders, ray tracing, WebGPU, scene graphs

## License

Apache 2.0. Use it, fork it, embed it, sell it — same permissive spirit as before, now with an explicit patent grant so anyone adopting Doris is covered. The lesson is the point, and the more places she turns up, the better. (See [ORIGIN.md](ORIGIN.md) for the licensing journey: GPL-3.0 → MIT → Apache 2.0.)

## Credits

Created by **Jonathan Hobman** + **Claude Code**.

Inspired by Richard Feynman's teaching philosophy — the idea that true understanding means being able to explain something simply, without hiding behind jargon or authority.

---

*"I didn't ask what it's called. I asked what it DOES."* — Doris
