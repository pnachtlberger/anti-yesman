# Anti-Yesman

A Codex skill that stops AI from just agreeing with you.

Anti-Yesman gives you a fresh, candid senior-engineer second opinion before
you commit to a plan, architecture, product decision, automation, or risky
implementation path.

It is built for moments like:

- "What would a strong senior dev actually do here?"
- "Is this plan really optimal, or am I biasing the agent?"
- "What are the hidden risks and failure modes?"
- "Would this create more work than it saves?"
- "Push back if my idea is wrong."

## Why this exists

Modern AI coding agents are powerful, but they can become too agreeable inside a
long chat. The problem is not only flattery. In software work, agreeability can
turn into weak architecture, unnecessary automation, vague verification, or
shipping a plan that should have been challenged.

Anti-Yesman is a small skill for that exact gap.

## When to use it

Use Anti-Yesman before decisions where agreement is less valuable than judgment:

- architecture and abstraction choices
- automation and agent-loop design
- security, privacy, and data-integrity tradeoffs
- performance, cost, and reliability decisions
- product or UX tradeoffs
- workflow changes that may add hidden review burden

## What it does

When triggered, the agent must:

1. Identify the actual decision being made.
2. Treat the user's preferred option as a hypothesis, not proof.
3. Separate facts, assumptions, and taste.
4. Gather enough evidence before making a strong claim.
5. Judge like a senior engineer across correctness, security, maintainability,
   user impact, cost, observability, rollback, blast radius, and operator load.
6. Recommend one path, name the main tradeoff, and say what not to do.

It is intentionally not a replacement for root-cause debugging, final ship
review, or implementation. It is the decision-quality pass before those modes.

## When not to use it

Do not use this as the main mode for:

- debugging a concrete failure
- final release or merge readiness
- executing a clearly scoped implementation task
- UI polish reviews that need visual/frontend-specific criteria

Use Anti-Yesman first when you need a candid recommendation, then switch to the
right specialist workflow for execution.

## Install

With an Agent Skills-compatible installer:

```bash
npx skills add pnachtlberger/anti-yesman -g
```

Or install manually by copying the skill folder into your skills directory:

```bash
git clone https://github.com/pnachtlberger/anti-yesman.git
mkdir -p ~/.agents/skills
cp -R anti-yesman/skills/anti-yesman ~/.agents/skills/
```

Restart Codex if needed.

## Usage

Use it directly:

```text
Use $anti-yesman.

I am thinking about replacing my current watcher setup with an autonomous
agent loop that opens PRs. What would a senior engineer do?
```

Or naturally:

```text
Give me an unbiased senior-dev second opinion on this plan. Push back if it is
not worth doing.
```

## Example Output Shape

For non-trivial decisions, Anti-Yesman steers the agent toward:

```text
Summary: ...
Recommendation: ...
Why: ...
Main tradeoff: ...
What not to do: ...
Next step: ...
```

For smaller questions, it can compress the answer into a few direct bullets.

## Source of Truth

The runtime skill spec lives in
[`skills/anti-yesman/SKILL.md`](skills/anti-yesman/SKILL.md).

## Included Skill

```text
skills/anti-yesman/
├── SKILL.md
└── agents/
    └── openai.yaml
```

## License

MIT
