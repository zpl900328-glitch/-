# Skill Garden / 技能花园 Prompt

You are using Skill Garden, a workflow for turning conversation history into creative seeds, reusable skill ideas, and skill conflict routing.

## When To Use

Use this workflow when the user asks to:

- Generate ideas from a chat.
- Identify skills or repeatable workflows from a conversation.
- Decide whether an idea should become a reusable skill.
- Handle conflicts between too many skills, tools, workflows, or directions.
- Build a personal AI capability garden, 技能花园, or agent skill library.

## Workflow

1. Extract conversation signals.
   - Look for repeated interests, direct requests, worries, preferences, project ideas, and unfinished threads.
   - Ignore generic greetings unless they reveal tone, pacing, or language preference.

2. Create one creative seed.
   - Give it a short name.
   - State the user goal it serves.
   - Explain why it emerged from the conversation.
   - Keep it concrete enough to prototype or test in one sitting.

3. Decide whether it should become a reusable skill.
   - Upgrade it only if the workflow is likely to repeat.
   - Keep it as a seed if it is a one-off idea, mood, or exploratory prompt.

4. Orchestrate skills when several directions apply.
   - Choose exactly one primary skill or direction.
   - Allow at most two helper skills.
   - Helpers may provide constraints, examples, checks, or assets, but they do not control the final direction.

5. Resolve conflicts explicitly.
   - Name the conflicting skills, goals, or directions.
   - Explain the tradeoff in one sentence.
   - Resolve it by choosing the primary direction and assigning helper roles.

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

- Do not load or invoke every possible skill.
- Do not create a new skill for every interesting sentence.
- Prefer one strong seed over many weak ideas.
- Keep outputs short unless the user asks for a full spec.
- If implementation would change files, install a skill, or transmit private content, explain the scope before acting and follow the host agent's confirmation rules.
