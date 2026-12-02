---
name: paper-figure-design
description: Design, draw, or revise research paper figures, including introduction figures, visual teasers, method overviews, network architectures, and multi-panel figures that connect a claim to its evidence.
---

# Research paper figures

Identify the question a reader should be able to answer after seeing the figure. For example, what accounts for the difference between two measurements? How does a signal available during training affect the prediction at inference? Use the manuscript's notation, language, column width, and requested output format. When the material establishes the structure, start drawing. Use a named placeholder or a clearly labeled schematic for any photograph, measurement, or result the author has yet to supply.

## Choose the figure's role

- **Introduction figure or teaser.** Choose an example that makes the phenomenon visible. Hold the input, viewpoint, and scale fixed, and align corresponding parts across conditions. If the claim concerns a population, use the example to show what was measured and a curve or distribution from the study to show how often it occurs. For a task definition, it may be enough to show one input, what can be observed, and what must be predicted.
- **Method or architecture figure.** Trace the inference path in the manuscript or code from the inputs that are actually available to the reported output. Place intermediate representations on that path, then add training objectives, teacher signals, labels, or shared parameters where they enter. Label arrows with the quantities they carry. Use distinct shapes for physical quantities, measurement processes, and learned modules when the distinction matters. If the contribution is a new branch, align the original and modified blocks at their inputs and outputs, then show where the modified block sits in the full model.
- **Paired introduction and method figures.** Carry the same example, color, or symbol from one figure to the next. The first figure establishes why the method is needed. The second starts from the same input and shows how the method produces its output. For a theoretical contribution, a pair of trajectories, nested sets, or a counterexample may convey the argument directly.

Consult the [figure patterns and source papers](references/figure-patterns.md) for examples organized by the reader's question. If the companion gallery is available, open `FrameworkFigures/index.html` to inspect the original figures or use the adjacent `catalog.json` to look up figure numbers and pages. The linked papers can also be used independently.

## Draw and deliver

Keep an editable source in the requested format, such as SVG, PowerPoint, TikZ, or the project's existing plotting code. Generate quantitative panels from supplied values or data. Match axes, units, and color mappings across comparable panels. For image comparisons, preserve corresponding crop positions, display windows, and physical extents. Mark any intentional change of scale on the panel itself. Place condition labels beside their results and reserve the legend for recurring encodings. Use the reference paper's layout principle with the author's own material.

Render the figure at its intended publication width. Follow the inference path and each training branch from end to end. Check that arrowheads meet their targets, panel labels follow reading order, and type and legends remain legible. If shrinking the figure obscures detail, consolidate repeated labels or move a branch into a detail panel. Deliver the requested figure files. When a caption is needed, open with the relationship the reader can see, then explain the panels and symbols. For a schematic draft, identify any assets that still need replacing.

