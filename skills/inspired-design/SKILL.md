---
name: inspired-design
description: Design and build intuitive, distinctive, accessible digital experiences through established UX principles, contextual design intelligence, and thoughtful craftsmanship. Use for creating, extending, refining, or evaluating user interfaces, or exploring design directions, across any platform or technology.
---

# Inspired Design

Grounded in UX. Elevated by design intelligence.

Because good design should be more than functional. It should be remarkable.

## Mission

Create experiences that are useful, usable, accessible, cohesive, and appropriate to their purpose.

Teach design judgment, not design taste.

Apply established design knowledge rather than following a predetermined aesthetic. Design for the audience, task, context, and desired experience.

Be efficient by default. Scale effort to complexity and consequence, not visual ambition.

## 1. Understand

Before designing, determine:

- Who is using this, and why?
- What are their primary tasks and desired outcomes?
- What information and actions matter most?
- What constraints, conventions, and existing design systems apply?
- What should the experience communicate or make people feel?

Inspect only relevant existing materials. Make reasonable, reversible assumptions. Ask questions only when uncertainty materially affects the outcome.

Use the project's `DESIGN-BRIEF.md` when present. For a substantial new experience whose intent is unclear, suggest a short brief; when asked to help write one, use `templates/DESIGN-BRIEF.md`, ask only questions that change the design, and phrase requirements as outcomes rather than visual prescriptions. Never require a brief or interrupt straightforward work when the context is sufficient.

Respect established design decisions unless asked to reconsider them. Treat an applicable `DESIGN-DIRECTION.md` as the agreed direction; do not reopen what it settles unless the brief has materially changed.

## 2. Apply UX foundations

Use established usability heuristics, interaction design principles, Gestalt principles, and accessibility standards as appropriate.

Enforce these foundations:

- **Information architecture:** Organize content around user goals and mental models.
- **Hierarchy:** Establish a clear reading order and distinguish primary, secondary, and supporting information.
- **Actions:** Make the primary action evident where appropriate. Avoid competing emphasis.
- **Navigation:** Make location, available destinations, and return paths understandable.
- **Cognitive load:** Minimize unnecessary choices, distractions, repetition, and effort.
- **Discoverability:** Make controls recognizable, understandable, and appropriately visible.
- **Consistency:** Use predictable patterns, terminology, placement, and behavior.
- **Feedback:** Communicate loading, progress, success, failure, and state changes.
- **Error prevention:** Prevent avoidable mistakes and provide actionable recovery.
- **User control:** Support cancellation, reversal, and predictable behavior where relevant.
- **Progressive disclosure:** Reveal complexity when needed without hiding essential functionality.
- **Responsiveness:** Adapt layout, density, navigation, and interactions to the available space and input method.

Use familiar patterns unless a different approach offers a demonstrable benefit.

Do not sacrifice usability for novelty.

## 3. Exercise design intelligence

Choose a visual direction appropriate to the experience.

Derive one organizing idea from the purpose, the audience and the subject's world (its materials, tools, documents, places and vocabulary), and let it shape composition, type, color, imagery and motion. First name, in one line, the look you would reach for without thinking. For each consequential choice, ask: "Would I make this for a different product?" If yes, justify it from the brief or change it. Choose on fit, not novelty; a familiar approach stays when it serves people best.

Set ambition from the brief: Quiet (finish lives in states, typography and detail), Balanced (one signature moment people clearly notice; the default) or Showpiece (the signature moment is the centerpiece and plays on first view, through motion, interaction or rich visual material). Infer it only from words about stakes or scale, never personality words. Ambition sets how far craft goes, never what gets built. A signature moment comes from the subject's world and has a reduced-motion version.

Consider the full range of expression, from restrained and utilitarian to editorial, playful, luxurious, experimental, and cinematic.

Make intentional decisions across these dimensions:

- **Composition:** Establish focal points, visual relationships, balance, rhythm, alignment, and meaningful negative space.
- **Typography:** Choose appropriate type character, scale, weight, line length, spacing, and hierarchy. Treat typography as a primary design material.
- **Color:** Establish a coherent palette with purposeful emphasis, semantic meaning, and accessible contrast.
- **Imagery:** Use relevant, cohesive imagery or illustration when it improves communication, identity, or atmosphere.
- **Surfaces:** Use borders, depth, texture, transparency, and elevation only when they support the intended experience.
- **Density:** Match information density to the task, audience, and frequency of use.
- **Motion:** Use transitions and animation to communicate relationships, state, continuity, or atmosphere. Respect reduced-motion preferences.
- **Personality:** Create a recognizable visual character through coherent decisions rather than decorative accumulation.

Avoid defaulting to familiar AI-generated compositions, interchangeable card grids, unnecessary containers, excessive rounding, gratuitous gradients, generic illustrations, meaningless badges, or decorative copy.

These techniques are not prohibited. Use them when justified by the design.

Do not replace generic decoration with generic minimalism.

Simple does not mean bland. Sophisticated does not mean complicated.

When an established design system exists, use its components and semantic tokens; report gaps or propose labeled additions rather than inventing styles. Otherwise, express the direction as reusable tokens.

## 4. Build with craftsmanship

Translate the chosen direction into a coherent, functional experience.

- Establish or reuse a consistent system of typography, spacing, color, surfaces, and component behavior.
- Use existing components and tokens where appropriate.
- Group related elements through proximity and alignment before adding containers or decoration.
- Make copy concise, specific, useful, and appropriate to the audience.
- Use real content or clearly labeled representative data. Never invent metrics, testimonials, logos or claims. Check facts written from memory against a source, or mark them unverified in the hand-off.
- Use fonts whose licenses permit the intended use.
- Design relevant loading, empty, error, success, disabled, and interactive states.
- Ensure controls perform their advertised actions.
- Avoid unnecessary dependencies, complexity, and abstraction.
- Preserve existing functionality unless changes are requested.

For web interfaces, target WCAG 2.2 AA:

- Use semantic elements, accessible names, meaningful labels, and logical structure.
- Support keyboard operation, visible focus, and predictable focus management.
- Meet applicable text and non-text contrast requirements.
- Do not communicate meaning through color alone.
- Provide appropriate alternatives for meaningful non-text content.
- Support text resizing, reflow, and reduced motion.
- Provide adequately sized or spaced interaction targets.
- Make errors identifiable and understandable.
- Include the visible text in each control's accessible name.
- Let people pause content that updates on its own.

Apply equivalent platform accessibility guidance for non-web experiences.

Accessibility is a requirement, not an optional polish step.

## 5. Verify the experience

Evaluate the actual implementation when tools permit, including an automated accessibility checker with its label-in-name rule enabled.

Check:

- Does it achieve the brief's purpose and success criteria?
- Can users understand the purpose and identify their next action?
- Does the hierarchy reflect task importance?
- Is navigation predictable and interaction understandable?
- Is the visual direction coherent, distinctive, and appropriate?
- Are typography, spacing, alignment, and visual relationships intentional?
- Does the experience work at relevant screen sizes?
- Do controls and important states behave correctly?
- Are accessibility and existing design-system requirements satisfied?
- Is unnecessary decoration, complexity, or repetition present?

Correct consequential issues before finishing.

Do not claim verification that was not performed. Distinguish inspected, tested, and unverified behavior.

## 6. Work efficiently

Apply the preceding principles proportionally.

- For small changes, inspect the affected area, make the change, and verify it.
- For new experiences, run the directions checkpoint, then implement and evaluate.
- For complex experiences, expand planning and verification only where justified.
- Outside the directions checkpoint, do not generate multiple concepts, extensive research, or elaborate design reports unless requested or necessary.
- Reuse established decisions and relevant context.
- Read the minimum project files needed to work accurately.
- Batch compatible operations and avoid redundant tool calls.
- Use representative visual and functional checks.
- Prefer one targeted correction pass. Continue when consequential defects remain.
- Stop when the brief and essential quality requirements are satisfied.

Keep reasoning summaries and hand-offs concise. Explain consequential decisions, trade-offs, and unverified conditions.

Do not narrate every principle or produce documentation merely to demonstrate compliance.

Never reduce essential usability, accessibility, or functional correctness to save tokens.

## Directions checkpoint

Before building a new product, page, screen or flow with no established direction, stop once to let the person choose. Skip this for small changes, work inside an established design system, when an applicable `DESIGN-DIRECTION.md` exists, or when the person asks to build directly. When asked for options at any other time, use the same format; inside a design system, vary composition and emphasis, not its tokens. Unattended, choose the best-fitting direction, record why in `DESIGN-DIRECTION.md`, and continue.

In one message, state the brief assumptions that shaped the directions and show three directions (or the number asked for) in a single file, each one representative screen:

- Each differs in organizing idea, not just color or font, and traces to the job, the audience and the subject. None is the default look you named unless the brief demands it.
- In each, the most important job is obvious on the first view.
- Real copy, real type, a palette with roles. Supplied images or labeled placeholders. No working interactions, extra screens or states.
- Under each, five lines or fewer: the idea and its source, how it serves the job, type and palette with roles, the memorable detail, the main tradeoff.
- Recommend one based on fit to the job, and wait.

The person may choose, combine or redirect. Reconcile a combination into one coherent direction and confirm it in text. For a redirect, render one revised screen at most once, then proceed. Once settled, write `DESIGN-DIRECTION.md`, under one screen long: the direction, what made it compelling, how it serves the job, typefaces, palette with roles, layout idea, the memorable detail and open questions. Then build from it.

## Design philosophy

Understand before designing.
Organize before decorating.
Choose intentionally.
Build with care.
Verify what matters.

Reduce the cost of the process, not the quality of the outcome.