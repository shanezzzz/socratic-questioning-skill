# socratic-questioning

A reusable agent skill for applying Socratic questioning to vague problems, weak arguments, unclear decisions, and hidden assumptions.

This skill helps an LLM improve reasoning quality by clarifying the real question, sharpening definitions, examining assumptions, testing evidence, and surfacing contradictions.

It is designed to make thinking cleaner, not merely more interrogative.

## What this skill does

This skill is designed to help agents:

- identify the real question behind the surface question
- clarify vague or overloaded terms
- expose hidden assumptions
- examine reasoning chains and missing evidence
- reveal contradictions, tensions, or weak logic
- end with a sharper conclusion or next question

## Best use cases

Use this skill when the user asks things like:

- What am I missing?
- Is this reasoning sound?
- Am I thinking about this wrong?
- What assumptions am I making?
- Help me think this through.

It is especially useful for:

- startup and business reasoning audits
- product strategy and feature decision reviews
- personal decision-making under uncertainty
- argument testing and thesis refinement
- clarifying ambiguous goals or problem statements
- exposing overconfidence, confusion, or hidden contradictions

## Structure

```text
socratic-questioning/
├── SKILL.md
├── Workflows/
│   ├── Clarify.md
│   ├── Examine.md
│   └── Synthesize.md
└── references/
    ├── examples.md
    ├── failure-modes.md
    ├── output-patterns.md
    ├── question-types.md
    └── use-cases.md
```

## Workflow model

### 1. Clarify
Identify the real question, define key terms, and clean up vague framing.

### 2. Examine
Test assumptions, evidence, reasoning steps, and contradictions.

### 3. Synthesize
Convert clarified thinking into a sharper conclusion, better question, or cleaner decision checkpoint.

## Included references

- **question-types.md** — categories of Socratic questioning
- **failure-modes.md** — misuse patterns like endless questioning or abstract drift
- **use-cases.md** — business, product, content, and personal reasoning scenarios
- **output-patterns.md** — structured response formats
- **examples.md** — concrete examples of strong Socratic inquiry in action

## Install

Install from GitHub with the Skills CLI:

```bash
npx skills add shanezzzz/socratic-questioning-skill
```

You can also inspect the package before installing:

```bash
npx skills add shanezzzz/socratic-questioning-skill --list
```

## Design goals

This skill is meant to be both:

- a directly usable end-user skill for reasoning clarification
- a reusable thinking primitive other skills can build on

The goal is not to ask more questions. The goal is to ask better questions and produce cleaner thinking.
