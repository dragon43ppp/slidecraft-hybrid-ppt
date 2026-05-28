---
name: slidecraft-hybrid-ppt
description: Build polished editable PowerPoint decks from messy source material using a practical slide-by-slide workflow: redesign weak visuals when needed, preserve image-heavy regions where fidelity matters, reconstruct structured slides with editable PPT objects, use python-pptx for native shape rebuilding when possible, and use VBA when PowerPoint-native automation is the better write path. Use when the user wants a real presentation delivered fast, not just design advice.
---

# slidecraft-hybrid-ppt

`slidecraft-hybrid-ppt` is an end-to-end PowerPoint production skill for turning rough material into a presentation that is both polished and usable.

It is built for the real world:

- some pages need redesign
- some pages are screenshot-heavy
- some pages need editable text and cards
- some pages need native editable diagrams or architecture blocks
- some pages are better left partially image-based to preserve fidelity

Instead of forcing one method everywhere, this skill picks the most practical route slide by slide.

## What this skill is for

Use this skill when the user wants to:

- make a PPT from existing content
- refine a rough deck into a client-ready presentation
- turn images or drafts into editable PPT pages
- rebuild selected parts of a slide while preserving the original look
- choose between image-first, hybrid, python-pptx reconstruction, and VBA reconstruction
- reconstruct architecture diagrams and structured infographic pages into editable objects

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
5. Prefer python-pptx native object rebuilding for structured slides when direct PPT object output is practical.
6. Use VBA when the page is structured enough for shape-native reconstruction and PowerPoint-side macro automation is the better write path.
7. Deliver a real PPT result, not just suggestions.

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
- the page is an architecture diagram, relationship map, framework page, or infographic that benefits from real editable shapes

### Use python-pptx native reconstruction when

- the page is structured enough to be rebuilt with text boxes, rounded rectangles, connectors, labels, and native layout objects
- the user wants a normal editable PPTX without requiring macro execution
- the target is an architecture diagram, attachment page, capability map, or structured infographic
- programmatic slide generation is more stable than VBA in the current environment

### Use diagram reconstruction when

- the source is a framework diagram, architecture overview, capability map, flowchart, or card-based infographic
- text should remain editable
- arrows, containers, labels, and regions are more valuable as native objects than as a flat image
- the user wants future reuse instead of one-time visual fidelity

## Quality rule

If the result becomes more editable but clearly less like the intended visual, step back and preserve more of the source.

This skill favors the best working slide over the most dogmatic reconstruction.

## Typical outputs

- editable hybrid PPT pages
- redesigned slide backgrounds ready for text overlay
- reconstructed structured slides with native shapes
- python-pptx rebuilt editable architecture and framework pages
- editable architecture diagrams and framework slides
- VBA-based rebuild modules for structured pages
- practical delivery-ready PPT decks

## References

Read these when needed:

- `references/workflow.md`
- `references/project-setup.md`
