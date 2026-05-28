---
name: slidecraft-hybrid-ppt
description: Build polished editable PowerPoint decks from messy source material using a practical hybrid workflow: redesign visuals when needed, preserve image-heavy regions where fidelity matters, and convert titles, long text, cards, tables, and key labels into editable PPT objects. Use when the user wants a real presentation delivered fast, not just design advice.
---

# slidecraft-hybrid-ppt

`slidecraft-hybrid-ppt` is an end-to-end PowerPoint production skill for turning rough material into a presentation that is both polished and usable.

It is built for the real world:

- some pages need redesign
- some pages are screenshot-heavy
- some pages need editable text and cards
- some pages are better left partially image-based to preserve fidelity

Instead of forcing one method everywhere, this skill picks the most practical route slide by slide.

## What this skill is for

Use this skill when the user wants to:

- make a PPT from existing content
- refine a rough deck into a client-ready presentation
- turn images or drafts into editable PPT pages
- rebuild selected parts of a slide while preserving the original look
- choose between image-first, hybrid, and VBA reconstruction

## Core value

This skill is valuable because it optimizes for the balance most presentation work actually needs:

- visual fidelity
- editability
- delivery speed

The goal is not maximum theoretical editability.
The goal is a deck the user can actually ship, revise, and present.

## Default workflow

When using this skill:

1. Discuss the slide or deck naturally in Chinese.
2. Identify which pages need redesign versus reconstruction.
3. Use image generation first when the layout still looks weak.
4. Prefer a hybrid editable route for design-heavy or dashboard-like pages.
5. Use VBA only when the page is structured enough for shape-native reconstruction.
6. Deliver a real PPT result, not just suggestions.

## Decision rules

### Use image-first when

- the page still looks ugly
- the structure is unclear
- icons or diagrams need simplification
- the user explicitly wants AI-generated visuals first

### Use hybrid PPT when

- the page is screenshot-like
- dashboards or maps dominate
- high visual fidelity matters more than full shape-native rebuilding

Hybrid means:

- preserve image-heavy regions as images
- make titles editable
- make long text editable
- make labels, tables, and practical cards editable when useful
- avoid covering dense chart areas with inaccurate overlays

### Use VBA when

- the user explicitly asks for the VBA route
- the page is mostly boxes, labels, layout blocks, and structured panels
- native PowerPoint objects matter more than exact visual replication

## Quality rule

If the result becomes more editable but clearly less like the intended visual, step back and preserve more of the source.

This skill favors the best working slide over the most dogmatic reconstruction.

## Typical outputs

- editable hybrid PPT pages
- redesigned slide backgrounds ready for text overlay
- reconstructed structured slides with native shapes
- practical delivery-ready PPT decks

## References

Read these when needed:

- `references/workflow.md`
- `references/project-setup.md`
