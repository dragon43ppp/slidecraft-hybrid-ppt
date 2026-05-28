# SlideCraft Hybrid PPT

[中文说明](./README.zh-CN.md)

SlideCraft Hybrid PPT is a practical presentation-production skill for people who need real editable PowerPoint decks, not just pretty mockups.

It combines three routes inside one workflow:

- image-first redesign when a page needs a better visual foundation
- hybrid editable PPT reconstruction when fidelity matters
- VBA reconstruction when a slide is structured enough for shape-native rebuilding

## Why this exists

Most presentation work lives in the messy middle:

- source material is inconsistent
- some pages are screenshots
- some pages are diagrams
- some pages are architecture frameworks or layered capability maps
- some pages need to stay close to the original
- some pages need to become editable for future reuse

A single method does not solve all of that well.

This skill exists to make pragmatic decisions page by page and ship a usable result fast.

## What it does well

- turns rough materials into polished PPT pages
- preserves fidelity where screenshots and dense visuals matter
- makes practical elements editable: titles, text blocks, labels, tables, cards
- helps decide when to redesign versus rebuild
- supports both hybrid and VBA workflows
- supports editable reconstruction of architecture diagrams, frameworks, and structured infographic pages

## Best use cases

- client delivery decks
- internal solution presentations
- complex monitoring / dashboard / enterprise slides
- AI-generated presentation visuals that still need editable overlays
- partial reconstruction of legacy PPT pages
- editable architecture and capability-diagram rebuilds

## Working philosophy

The goal is not maximum editability at any cost.

The goal is:

- the deck looks right
- the important content is editable
- the user can continue working with it tomorrow

## Reconstruction modes

### Hybrid mode

Best for:

- dashboards
- monitoring screens
- screenshot-heavy enterprise slides

Approach:

- preserve complex visual regions as images
- rebuild titles, labels, text blocks, and practical cards as editable objects

### VBA mode

Best for:

- architecture pages
- framework slides
- capability maps
- flow and relationship diagrams
- structured cards and panel layouts

Approach:

- rebuild the page with native shapes, lines, labels, and text boxes
- use PowerPoint objects where future editing matters more than screenshot fidelity

## Included files

- `SKILL.md`
- `references/workflow.md`
- `references/project-setup.md`
- `examples.md`

## Positioning

If you need a production-minded PPT workflow that respects both visual quality and editability, this skill is the operational layer between rough content and a presentable deck.

## Installation

Copy this folder into your Codex skills directory, for example:

```text
$CODEX_HOME/skills/slidecraft-hybrid-ppt
```

## Notes

- This is a workflow skill, not a standalone PPT generator binary.
- It is designed to help an agent decide when to redesign, when to preserve, and when to rebuild.
- You should adapt the referenced working paths and scripts to your own environment.
