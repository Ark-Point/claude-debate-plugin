# /debate — AI Expert Debate Plugin for Claude Code

Two AI experts debate any topic in structured rounds. You watch the argumentation unfold in real-time.

**The debate process itself is the deliverable** — not just a summary.

## What it does

1. You give a topic (and optionally paste background material)
2. Two expert personas are generated with contrasting perspectives
3. They debate in 2-4 rounds: argument → rebuttal → counter-rebuttal
4. A moderator synthesizes convergence/divergence points — no winner declared

## Why

When you ask AI for an answer, you get one perspective. When you make two AI experts debate, you see:
- Where strong arguments actually hold up under pressure
- Where confident claims fall apart on rebuttal
- What blind spots emerge only through opposition
- How positions evolve and converge through dialogue

## Install

```bash
claude plugin add Ark-Point/claude-debate-plugin
```

## Usage

```bash
/debate                              # Interactive topic selection
/debate Should startups prioritize growth over profit?
/debate AI 에이전트가 인간 전문가를 대체할 수 있는가
```

### Features

- **Background context injection** — Paste documents, research, or data to ground the debate in your specific situation
- **Adjustable rounds** — 2 (quick), 3 (default), or 4 (deep dive)
- **Perspective control** — Auto-generated contrasting viewpoints, modifiable before start
- **Overtime & side-switch** — Continue on contentious points or swap expert positions
- **Export** — Save full debate transcript as markdown
- **Multi-language** — Responds in whatever language you use

## Example

```
/debate Should we build features or fix infrastructure first?
```

→ Two experts (e.g., "Product-Led PM" vs "Platform Engineer") debate with evidence and counter-arguments across 3 rounds, then a synthesis highlights what they agreed on and where they still diverge.

## How it works

```
[Topic + optional context]
       ↓
  Auto-generate 2 contrasting expert perspectives
       ↓
  User confirms or modifies
       ↓
  Round 1: Expert A opens → Expert B responds
  Round 2: Expert A rebuts → Expert B rebuts
  Round 3: Expert A closes → Expert B closes
       ↓
  Moderator synthesizes: convergence / divergence / strongest arguments
       ↓
  Overtime? Switch sides? Export? New topic?
```

## Debate Rules (enforced per turn)

1. Acknowledge valid opponent points first
2. Present at least 1 new piece of evidence per turn
3. No repeating previous arguments
4. Logic and evidence only — no personal attacks
5. ~300 words per statement
6. End with 1 question to opponent

## License

MIT
