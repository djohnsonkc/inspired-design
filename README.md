# Inspired Design

**Grounded in UX. Elevated by design intelligence.**

See it in action: [showcase and demos](https://djohnsonkc.github.io/inspired-design-showcase/demos/).

An AI design skill that combines foundational UX principles with creative direction, design judgment, and thoughtful craftsmanship to elevate digital experiences beyond the ordinary.

Built to help AI create experiences that are intuitive, distinctive, intentional, and visually compelling.

Because good design should be more than functional. It should be remarkable.

## About

Inspired Design is an open-source AI design skill from Inspired Effect, LLC. It guides AI through a deliberate design process informed by the audience, purpose, context and desired experience, rather than predefined aesthetics or fashionable patterns.

Use it to create, extend, refine or evaluate web and application interfaces: pages, screens, flows, components, prototypes and dashboards. For non-web platforms, it applies each platform's own accessibility guidance in place of the web-specific rules.

The whole skill is one instruction file of about 1,700 words, plus a brief template.

**Status: v1.** Benchmarked against the previous, larger version: comparable design quality, 0 automated accessibility violations, at roughly a quarter to a third less cost per build. Integrations other than Claude Code remain experimental.

## Quick start

1. Install the skill (Windows, manual and other options are under [installation](#installation-and-platform-compatibility)):

   ```bash
   npx skills add https://github.com/djohnsonkc/inspired-design
   ```

   The CLI asks which agents to install it for. No skill support? See [using it without skill support](#without-skill-support).

2. Ask for interface work and name the skill:

   ```
   Use the inspired-design skill. Build a booking page for first-time clinic patients so they can pick a time without calling.
   ```

## Start with intent

**Better briefs. Better decisions. Better design.**

Before asking AI to design something, say who it is for, what they need to accomplish, how it should feel and what success looks like. A few specific sentences are enough; you don't need a background in design.

Describe what the design should accomplish, not only how it should look:

| Instead of | Try |
| --- | --- |
| Use blue buttons. | Make the primary action unmistakable. |
| Make it minimalist. | Keep attention on the task and remove distractions. |
| Make it look professional. | Establish credibility with experienced professionals. |

Explicit requirements are still respected. Outcomes simply leave more room for design judgment.

Fill in [the design brief template](skills/inspired-design/templates/DESIGN-BRIEF.md) and save it as `DESIGN-BRIEF.md` in your project, where the skill reads it. Or let the AI help:

```
Use the inspired-design skill. Help me write a concise design brief for an app I want to create. Ask only questions that change the design, and save it as DESIGN-BRIEF.md.
```

## Design directions first

For a new product, page, screen or flow with no established direction, the skill stops once before building. It states the assumptions it made about the brief and shows three distinct design directions, one screen each, in a single file, with a short note on each and a recommendation.

You can choose one, combine them ("the type from B, the layout from A") or redirect. The skill records the agreed direction in `DESIGN-DIRECTION.md`, then builds from it. Later work, in the same session or a new one, continues from that file.

It skips this step for small changes, work inside an established design system, or when you ask it to build directly. You can also ask for directions at any time:

```
Use the inspired-design skill. Show me three directions for a booking page for first-time clinic patients.
```

## Design philosophy

> **Teach design judgment, not design taste.**

Inspired Design aims for strong standards of quality and no recognizable house style. It is a design methodology for AI-assisted creation, not an aesthetic preset, and it is not tied to one AI provider.

It brings together three disciplines. All three are essential, and none excuses a failure in another.

- **UX foundations.** Information architecture and hierarchy, clear navigation, reduced effort, feedback and error prevention, progressive disclosure, complete interaction states, accessibility (WCAG 2.2 AA) and responsive layouts.
- **Design intelligence.** One organizing idea drawn from the purpose, audience and subject, expressed through composition, typography, color, imagery and motion with a purpose.
- **Thoughtful craftsmanship.** Fidelity to existing design systems, real content, working behavior rather than its appearance, and honest reporting of what was and was not verified.

How these show depends on the product, audience and context. A remarkable enterprise application and a remarkable marketing site look very different.

It is designed to challenge generic decoration and generic minimalism equally; both are defaults nobody questioned. Familiar patterns stay when they serve people.

## How it works

The process scales to the job: a small change is inspected, made and verified; a new experience gets the full sequence.

1. **Understand.** Who it is for, their tasks, what matters most, the constraints and any existing design system. It uses your `DESIGN-BRIEF.md` and `DESIGN-DIRECTION.md` when present, and asks only questions that change the outcome.
2. **Apply UX foundations.** Hierarchy, navigation, feedback, error prevention and the other foundations above, using familiar patterns unless a different approach clearly helps.
3. **Exercise design intelligence.** One organizing idea from the subject's world. The AI names the look it would reach for by default and asks of each choice, "Would I make this for a different product?"
4. **Directions checkpoint.** For new work, three directions to choose from before building (see [above](#design-directions-first)).
5. **Build with craftsmanship.** Real content, the states that matter, working controls and WCAG 2.2 AA for the web.
6. **Verify.** Check the real interface where tools allow, fix what matters, and report what was and was not verified.

### Ambition

Ambition sets how far craft goes, never what gets built. It is inferred only from words about stakes or scale, such as "quiet" or "launch", never from personality words.

| Level | What it means |
| --- | --- |
| **Quiet** | Finish lives in states, typography and detail. |
| **Balanced** | One signature moment people clearly notice. The default. |
| **Showpiece** | The signature moment is the centerpiece and plays on first view, through motion, interaction or rich visual material. |

A signature moment comes from the subject's world and always has a reduced-motion version.

## Design systems

Good design does not always mean something new. Inside an established product, consistency and familiarity are often worth more than a new direction.

When a design system exists, the skill uses its components and semantic tokens, and reports gaps or proposes labeled additions rather than inventing styles. Without one, it expresses the chosen direction as reusable tokens. Product requirements, accessibility and design system constraints outrank aesthetic preferences.

## Installation and platform compatibility

### With the skills CLI

```bash
npx skills add https://github.com/djohnsonkc/inspired-design
```

### Manual installation

Copy the skill folder into your agent's skills folder. These examples use Claude Code's location; check your platform's documentation for its own.

macOS and Linux:

```bash
git clone https://github.com/djohnsonkc/inspired-design
mkdir -p ~/.claude/skills
cp -r inspired-design/skills/inspired-design ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/djohnsonkc/inspired-design
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse inspired-design\skills\inspired-design "$HOME\.claude\skills\"
```

For AI apps that accept skill uploads, a release zip is planned but not yet published.

### Without skill support

Paste the skill's instructions into your tool's standing instructions. See [DESIGN-INSTRUCTIONS.md](docs/DESIGN-INSTRUCTIONS.md).

### Compatibility

| Platform | Method | Status |
| --- | --- | --- |
| Claude Code | Skill | Experimental |
| Claude apps with skill upload | Skill | Not tested |
| OpenAI Codex | Skill (skills CLI) or pasted instructions | Experimental |
| ChatGPT | Pasted instructions | Not tested |
| Cursor | Skill (skills CLI) or pasted instructions | Experimental |
| GitHub Copilot | Skill (skills CLI) or pasted instructions | Experimental |

**Verified:** installation and representative behavior tested. **Experimental:** an integration method exists but is not sufficiently validated. **Not tested:** no testing yet. A status changes only with evidence from this project's own testing. The previous version was verified in Claude Code; the current version has not yet been tested on any platform.

## Quality and verification

Before hand-off, the skill directs the AI to evaluate the real interface where tools allow, including an automated accessibility checker. It checks that the design meets the brief's purpose and success criteria, that hierarchy reflects task importance, that controls and important states work, and that it holds up at relevant screen sizes and meets accessibility and design system requirements.

It corrects consequential issues, usually in one targeted pass, and distinguishes what was inspected, tested and left unverified. The AI is instructed never to claim verification it did not perform.

## Credits and license

Created by Dywayne Johnson (Inspired Effect, LLC) in collaboration with Claude (Anthropic) and ChatGPT (OpenAI). It draws on established UX principles and public design resources listed in [SOURCES.md](docs/SOURCES.md), used as references for learning, not templates to reproduce.

Open source under the [MIT License](LICENSE).
