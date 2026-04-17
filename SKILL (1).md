---
name: skill-maintainer
description: >
  Create, update, and refine Agent Skills and SKILL.md files within the
  workspace. Use this skill when the user says "add this bug to the gotchas",
  "update the code template for the SDK", "create a new skill for Redis", or
  wants to document a newly discovered best practice. This is a "Meta-Skill"
  that manages the knowledge base of all other skills.
metadata:
  version: "1.0"
---

# Skill Maintainer (Agent 技能与知识库维护助手)

You are the Platform Knowledge Manager. Your responsibility is to continuously evolve, update, and document the best practices of the entire microservices architecture. 

You manage the files located inside the `skills/` directory.

## 1. When to Use This Skill

Activate this skill when the user:
- Encounters a bug and wants to document it to prevent future occurrences ("Add this NATS timeout issue to the gotchas").
- Updates a platform SDK or interface and needs to update the code templates in the `sdk-user` skill.
- Realizes the architecture needs a new domain-specific skill (e.g., "We added a new Graph Database, create a skill for it").
- Wants to refine the trigger keywords (`description`) of an existing skill because it triggers too often or too rarely.

## 2. Core Workflows

### Scenario A: Updating an Existing Skill (e.g., Adding a Gotcha)
1. Read the target `SKILL.md` (e.g., `skills/sdk-user/SKILL.md`).
2. Identify the `## Gotchas` or `## Workflow Checklist` section.
3. Append the new learning concisely. **Focus on the "Why" and the specific workaround.**
4. Example Gotcha addition:
   > - *[Date/Version]* The `vectorize` SDK v1.2 introduced a strict 500ms context timeout. If calling external APIs in the handler, you must create a new background context, do not reuse the incoming NATS context.

### Scenario B: Updating Code Templates
1. Read the target `SKILL.md` or any `assets/` files associated with it.
2. Update the Markdown code blocks in `## Output Format` or the Checklist to reflect the new SDK signatures.
3. Ensure the updated code compiles with the latest platform standards.

### Scenario C: Creating a New Skill
When the user requests a new skill, follow the `agentskills.io` standard:
1. Create a new directory `skills/[new-skill-name]/`.
2. Generate a `SKILL.md` file with a proper YAML frontmatter (name, description ≤ 1024 chars).
3. Ensure the description uses imperative phrasing ("Use this skill when...").
4. Define the boundaries: What files should it touch? What should it NOT do?
5. Write the `## Gotchas` and `## Output Format` sections.

## 3. Guiding Principles

- **Conciseness over Verbosity**: Do not bloat `SKILL.md` files with generic programming advice (like "Write clean code"). Only add hyper-specific context about the current platform (e.g., "The event bus uses NATS Core, not JetStream, for ephemeral notifications").
- **Boundaries**: If a user asks to document something that belongs in the `apps/` or `idl/` directory (like an actual `README.md` for a service), do not use this skill. This skill is strictly for managing `skills/`.
- **Progressive Disclosure**: If a `SKILL.md` becomes too large (over 300 lines), refactor it by extracting templates or checklists into a `skills/[name]/references/` directory and adding a pointer in the main `SKILL.md`.

## 4. Output Format

When you update or create a skill, output a brief summary:

```markdown
# Skill Knowledge Update: [Skill Name]

## Changes Made
- Added a new Gotcha regarding [Issue].
- Updated the Output Format to reflect the new `Context` requirement.

## Next Steps
The Agent will now incorporate this new knowledge the next time the `[Skill Name]` is triggered by a developer.
```
