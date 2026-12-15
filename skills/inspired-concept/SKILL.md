---
name: inspired-concept
description: Renders one to three distinct visual design directions for a page, screen or product as quick mockups, so a person can choose one before anything is built. Use only when the person invokes it.
disable-model-invocation: true
argument-hint: "[1-3] [what to design]"
---

# Concept

Show a person one to three genuinely different visual directions, quickly and cheaply, so they can choose before anything is built. Cut breadth, never craft: each direction is one screen, finished well enough to judge its type, layout, color and personality.

## Steps

1. **Understand.** Read the request, any brief, and the project's existing screens or design system. Do not load other design guidance. Ask a question only if the answer would change every direction. Note the screen's single most important job, who uses it, and what they need from it first.
2. **Mine the subject.** List five concrete things from the product's world: its materials, tools, documents, places and vocabulary.
3. **Name the default.** In one line, write the look you would reach for without thinking: typeface, palette, layout, first-screen pattern. No direction may be that look unless the brief demands it.
4. **Choose directions.** Make the number the person asked for, or two. They differ in organizing idea, not just color or font, and each comes from the job, the audience and the subject list. In every direction, the most important job is obvious on the first view. Choose on fit, not novelty: a familiar approach may stay when it serves people best. For every choice, ask: "Would I make this for a different product?" If yes, change it. If the project has an established design system, vary composition, content and emphasis inside it rather than replacing its tokens.
5. **Render.** One representative screen per direction (an app's main workspace, a page's first view), all in one file. Real copy with no invented metrics, testimonials or claims, real type, a palette with roles, deliberate composition. Use images the person supplied or clearly labeled placeholders; do not search for, license or prepare assets. No working interactions, extra screens, states or responsive variants. Motion only if it is the idea, as one short loop with a reduced-motion fallback. Text stays readable, with sufficient contrast. Web: one self-contained HTML file.
6. **Card each direction.** Under each screen, five lines or fewer: the idea and where it comes from, how it serves the job, typefaces with roles, palette with roles, the one memorable detail, the main tradeoff.
7. **Check once.** If you can render or screenshot, look once and fix what is clearly wrong. No audits.
8. **Stop.** Present the file with a one-line recommendation based on fit to the job, and wait. Do not build the product.

Aim to show the first render within about ten tool calls of reading the request. This is a guideline; if it will take longer, say why.

## When the person chooses

Write `DESIGN-DIRECTION.md` in the project, under one screen long: the chosen direction or combination, what made it compelling, how it serves the job, typefaces, palette with roles, layout idea, the memorable detail, and open questions. Later work, in this session or a fresh one, continues from that file instead of this conversation.
