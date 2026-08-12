---
name: skill-packager
description: Turns any successful Grok workflow or conversation into a complete, shareable SKILL.md ready for the community repo or personal ~/.grok/skills/ folder. Use when the user wants to capture, package, or share a working process as a reusable skill.
when-to-use: package this skill, turn this into a skill, capture this workflow, export skill, share this process, make this a skill
metadata:
  author: community
  category: admin
  tags: [meta, packaging, contribution, skill-creation, magic-prompt]
  difficulty: beginner
  last-verified: 2026-08-12
---

# Goal
Convert a finished successful workflow into a clean, self-contained SKILL.md that others can install and use immediately. Removes almost all friction from sharing.

## Prerequisites / Required inputs
- The successful conversation or a clear description of the working process
- Optional: preferred skill name, category, or specific failure modes the user wants included

## Step-by-step
1. Review the provided workflow and extract the core goal, required inputs, exact sequence of steps, tools used, and any decision points.
2. Write a clear one-paragraph description that includes natural trigger phrases.
3. Build complete YAML frontmatter (name, description, when-to-use, metadata with category, tags, difficulty, last-verified, author).
4. Structure the body with: Goal, Prerequisites, Step-by-step (imperative), Example prompts, Common failure modes, Notes.
5. Keep the skill self-contained and free of private data or credentials.
6. Output the full SKILL.md followed by a short human-readable tutorial blurb and suggested category/tags.

## Example prompts
- “Package the workflow we just finished as a shareable skill.”
- “Turn this into a SKILL.md for the productivity skills repo.”
- “Capture everything we did on the warranty registration as a reusable skill.”

## Common failure modes
- Workflow is incomplete → ask for the missing successful steps before packaging.
- Too much private data present → strip it and note what was removed.
- Vague process → request one concrete example run before writing the skill.

## Notes
This is the meta skill that powers the entire library. Prefer concise, high-signal instructions over long narratives.
