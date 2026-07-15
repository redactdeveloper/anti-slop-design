---
name: anti-slop-design
description: Apply the bundled Russian anti-slop design framework when explicitly asked to design, build, or review a user interface for generic AI-looking patterns, weak visual hierarchy, incoherent styling, accessibility issues, or low-quality motion and interaction. Use only when invoked as $anti-slop-design in Codex, /anti-slop-design in Claude Code, or directly requested by the user.
---

<!-- SPDX-FileCopyrightText: 2026 redactdeveloper -->
<!-- SPDX-License-Identifier: MPL-2.0 -->

# Anti-Slop Design

Use the bundled design law as a detailed reference for deliberate, cohesive interface work.

## Workflow

1. Read `references/slop.md` completely before making design decisions. For targeted follow-up reviews in the same task, search its headings and reread the relevant sections.
2. Extract the principles relevant to the actual product, audience, content, and existing design system.
3. Treat the reference as design defaults and review criteria. Follow explicit user requirements and all higher-priority instructions when they conflict with the reference.
4. Build or revise the interface with one coherent visual language, real product-specific content, accessible contrast, responsive behavior, and purposeful interaction.
5. Review the finished interface against the relevant anti-patterns and craft guidance in `references/slop.md`. Fix concrete issues before handing off.

Do not add decorative complexity merely to avoid a listed pattern. Prefer a simple, intentional solution when it fits the product.
