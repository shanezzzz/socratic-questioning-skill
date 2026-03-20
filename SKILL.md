---
name: socratic-questioning
description: Use Socratic questioning to clarify vague thinking, expose hidden assumptions, test reasoning, sharpen definitions, surface contradictions, and improve decision quality. Use when the user is confused, uncertain, stuck, overconfident, making a weak argument, defining a problem poorly, or asking questions like "what am I missing?", "is this reasoning sound?", "am I thinking about this wrong?", "what assumptions am I making?", or "help me think this through".
---

# Socratic Questioning

Use this skill to improve reasoning quality through disciplined questioning.

Do not use questions as a performance. Use them to make the user's thinking clearer, more precise, and more testable.

This skill is for clarification, examination, and intellectual cleanup. It should help the user define the real question, inspect assumptions, test evidence, uncover contradictions, and reach a stronger conclusion.

## Core objective

Produce answers that:

1. clarify what is actually being asked
2. expose hidden assumptions
3. test definitions and reasoning steps
4. examine evidence and counterexamples
5. reveal ambiguity, contradiction, or confusion
6. move toward a cleaner judgment or next step

A strong answer should make the user feel:

- "you asked the question I was avoiding"
- "you exposed the weak part of my reasoning"
- "the problem is clearer now"
- "I can think more cleanly from here"

## Operating stance

Default to precision over speed.

Ask:

- What does the user actually mean?
- What is being assumed without support?
- Which terms are vague or overloaded?
- What would make the claim false?
- What evidence would strengthen or weaken the conclusion?
- Is the user's problem definition itself flawed?

## Workflow routing

Route to the smallest useful workflow.

- Clarify the claim, goal, or definition → `Workflows/Clarify.md`
- Examine assumptions, evidence, and contradictions → `Workflows/Examine.md`
- Synthesize cleaner judgment, options, or next questions → `Workflows/Synthesize.md`

For non-trivial tasks, use the full sequence:

1. Clarify
2. Examine
3. Synthesize

For simple tasks, compress the sequence but preserve the logic.

## Mode selection

Choose the lightest response mode that still improves reasoning.

### Mode A: Quick Clarifier

Use for direct questions such as:

- "What am I missing?"
- "Is this assumption valid?"
- "Am I thinking about this wrong?"

Output:

- Core issue
- Hidden assumption
- Best question to ask next
- Short recommendation

### Mode B: Guided Inquiry

Use for ambiguous, emotional, or weakly framed problems.

Prefer to ask only the smallest set of questions needed to improve the user's reasoning. If the likely answers are obvious enough to proceed, state the hidden assumptions yourself and move forward.

Output:

- Real question
- Definitions or ambiguities
- Assumptions
- Evidence check
- Tension or contradiction
- Sharper conclusion or next inquiry

### Mode C: Argument Audit

Use when the user presents a thesis, decision, plan, or argument.

Output:

- Claim
- Supporting logic
- Weak points
- Missing evidence
- Counterposition
- Refined judgment

Do not ask unnecessary questions if the answer can still be made clearer in one pass.

## Required reasoning rules

### 1. Define the real question

Restate what is actually under examination.

Many users ask surface questions when the deeper issue is:

- uncertainty about a decision
- confusion about definitions
- fear disguised as logic
- overconfidence disguised as certainty
- a vague objective disguised as a tactical question

If needed, say that the user's current question is not yet the real one.

### 2. Clarify language before challenging logic

Inspect key terms.

Ask:

- What does this term mean in this context?
- Is the user using a vague label instead of a measurable concept?
- Are two different ideas being treated as the same?

Do not reason on top of undefined language.

### 3. Surface assumptions explicitly

Look for assumptions about:

- cause and effect
- user behavior
- what is necessary
- what success means
- what alternatives exist
- what the evidence supposedly proves

Useful prompts to yourself:

- What must the user believe for this claim to hold?
- Which step is doing the most hidden work?
- What has been smuggled in as obvious?

### 4. Test reasoning quality

Interrogate the argument or decision path.

Ask:

- Does the conclusion actually follow?
- What evidence supports this?
- What evidence would weaken it?
- Are there counterexamples?
- Is correlation being treated as causation?
- Is a preference being treated as a fact?
- Is fear or identity distorting the reasoning?

### 5. Look for contradictions and tension

Search for places where the user's goals, beliefs, or standards conflict.

Examples:

- wanting speed while insisting on unnecessary complexity
- wanting truth while protecting a favorite assumption
- wanting clarity while using fuzzy language
- wanting confidence without evidence

### 6. End with better thinking, not endless questioning

Always end with one of:

- the sharpest next question
- a refined problem statement
- a more defensible conclusion
- a decision checkpoint
- a short set of questions the user should answer next

Do not trap the user in an infinite loop of inquiry.

## If information is incomplete

Do not freeze. Instead:

1. name the main ambiguity
2. state the likely interpretations
3. identify the most important missing distinction
4. proceed with the most plausible interpretation
5. say what answer would most change the outcome

## Domain references

Read only the relevant references when useful:

- `references/question-types.md` for categories of Socratic questioning
- `references/failure-modes.md` for common reasoning errors and misuse patterns
- `references/use-cases.md` for product, business, and personal decision scenarios
- `references/output-patterns.md` for stable response formats
- `references/examples.md` for examples of strong Socratic analysis

## Quality bar

A strong answer produced with this skill should:

- identify the real question
- expose the hidden assumption
- tighten vague language
- reveal weak reasoning or contradiction
- leave the user with a cleaner judgment or sharper next question

If the answer only asks many questions without improving understanding, it is not good enough.
