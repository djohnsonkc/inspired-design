# Inspired Design: using it without skill support

The skill is a single instruction file, so tools without skill support can use the same instructions directly. There is no separate condensed version to fall out of step.

1. Open [`skills/inspired-design/SKILL.md`](../skills/inspired-design/SKILL.md).
2. Copy everything below the frontmatter (the block between the two `---` lines at the top).
3. Paste it into your tool's standing instructions: project or custom assistant instructions, a repository-level agent instructions file, or the start of a conversation.
4. Optionally, add [`skills/inspired-design/templates/DESIGN-BRIEF.md`](../skills/inspired-design/templates/DESIGN-BRIEF.md) to the project, or fill it in and save it as `DESIGN-BRIEF.md`.

Pasted instructions behave like the skill, with two differences: they load on every conversation rather than only for interface work, and the instruction to use `templates/DESIGN-BRIEF.md` works only if you added the template. This method has not been benchmarked.
