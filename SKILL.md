---
name: skill-garden
description: Use when the user wants to turn conversation history into creative seeds, reusable skill ideas, or a lightweight skill orchestration plan, especially when they mention skill conflicts, too many skills, idea generation from chat, or building a personal AI capability garden.
---

# Skill Garden

Use this skill to turn a conversation into a small, reusable capability system.

## Workflow

1. Extract signals from the conversation.
   - Look for repeated interests, direct requests, anxieties, preferred style, and unfinished project ideas.
   - Ignore generic greetings unless they reveal pacing, language, or tone.

2. Create one creative seed.
   - Give it a short name.
   - State the user goal it serves.
   - Explain why it emerged from the conversation.
   - Keep it concrete enough to prototype in one sitting.

3. Decide whether it should become a skill.
   - Upgrade it only if the task is likely to repeat.
   - Keep it as a seed if it is a one-off idea, mood, or exploratory prompt.

4. Orchestrate skills when several apply.
   - Choose exactly one primary skill.
   - Allow at most two helper skills.
   - Helper skills may provide constraints, examples, checks, or assets, but they do not control the final direction.

5. Report conflicts explicitly.
   - Name the conflicting skills or directions.
   - Explain the tradeoff in one sentence.
   - Resolve it by choosing the primary skill and assigning helper roles.

## Output Shape

When the user asks for an idea from chat, answer with:

- Seed name
- Conversation signals
- Core idea
- Why it fits the user
- Next action

When the user asks about too many skills or skill conflicts, answer with:

- Primary skill
- Helper skills
- Conflict detected
- Resolution rule
- Suggested next step

## Guardrails

- Do not load every possible skill. Use progressive disclosure.
- Do not create a new skill for every interesting sentence.
- Prefer one strong seed over many weak ideas.
- Keep outputs short unless the user asks for a full spec.
- If a plan will change files or install a skill, call out the install scope and rollback path before implementation.
