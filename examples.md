# Examples

## Example 1: Screenshot-heavy dashboard page

Use hybrid mode when:

- charts are dense
- map regions are complex
- the page already looks visually correct
- only titles, labels, and summary cards need editing

Expected result:

- base dashboard regions preserved
- practical editable overlays added

## Example 2: Architecture diagram page

Use python-pptx mode when:

- the page is mostly boxes, arrows, labels, and containers
- the goal is a normal editable PPTX without relying on macros
- future editing matters more than perfect texture fidelity

Expected result:

- architecture blocks rebuilt with native shapes
- labels stay editable
- connectors can be adjusted later

## Example 3: PowerPoint-side macro automation

Use VBA mode when:

- the page is structured enough for native shapes
- the current workflow already depends on PowerPoint macro execution
- macro import and execution is the most practical write path

Expected result:

- PowerPoint-native rebuild driven from VBA modules
- editable shapes and text boxes
- easier handoff into VBA-centric Office workflows

## Example 4: Weak visual foundation

Use image-first mode when:

- the page feels visually outdated
- composition is not working
- a screenshot should not be preserved as-is

Expected result:

- a stronger page visual first
- then hybrid, python-pptx, or VBA reconstruction only if needed
