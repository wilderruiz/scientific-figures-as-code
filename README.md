# Scientific Figures as Code

**From scientific ideas to editable, publication-ready illustrations — with AI-assisted HTML, CSS, SVG and JavaScript.**

**The idea:** A researcher should be able to describe a scientific concept, work with an AI coding assistant to turn it into a visual design, refine every element, and export an illustration without being locked into a proprietary drawing tool or a flattened AI-generated image.

**The principle:** *Imagine it. Describe it. Code it. Verify it. Publish it.*

> **Project status — early public release:** This repository currently contains the project introduction. Working examples, source files, tutorials, and the published Figure 4 case study will be added in subsequent commits. This is not yet a ready-to-install library or one-click figure generator.

## Why scientific figures as code?

Scientific illustrations communicate mechanisms, workflows, hypotheses and experimental evidence. Yet many are difficult to update because the final artifact is a static image, or the editable source depends on specialised software.

This project explores a different workflow:

| Traditional limitation | Figures-as-code approach |
| --- | --- |
| Text and arrows become flattened pixels | Edit labels, shapes, connectors and layout in source code |
| Revisions are difficult to trace | Version changes alongside the manuscript in Git |
| Proprietary design software can be a barrier | Build with widely available web technologies |
| AI-generated images can be hard to correct precisely | Use AI to help write *editable code*, then review and revise it |
| Export options may be restrictive | Produce SVG, PNG or PDF when supported by the implementation |

**AI helps with implementation; the researcher remains responsible for the science.** This approach makes illustrations more controllable and reproducible, but does not guarantee that every scientific image can be generated automatically or accurately.

## Published research showcase: Figure 4

Our first showcase is **“AI-driven predictive modeling workflow for nano-immuno safety”**, Figure 4 (page 12) of the peer-reviewed, open-access review:

> Rieger, D., Ghosh, S., Antoniou, M., Bobrova, T., Frostegård, E., García-Hevia, L., **Ruiz, W.**, *et al.* (2026). *Models and tools for evaluating the safety and efficacy of emerging CAR-T cell and nanoparticle cancer therapies, with a perspective on societal implications.* **Materials Today Bio, 41**, 103854.  
> **Article:** https://doi.org/10.1016/j.mtbio.2026.103854

The figure illustrates how experimental evidence, RNA sequencing, toxicogenomic features, predictive models, validation and mechanistic interpretation can form a connected scientific workflow.

**Why this example matters:** The publication states that the final illustration was implemented programmatically with **HTML5, CSS, SVG and JavaScript**, with manual graphical refinement. It also discloses that AI-assisted tools supported preliminary R-code refinement; **no AI-generated imagery was incorporated into the final figure**.

Wilder Ruiz is credited in the paper for **Writing – original draft** and is among the authors designated as equal contributors. The published CRediT statement does not separately assign authorship of Figure 4's code.

**Coming soon:** A curated, standalone release of the Figure 4 HTML implementation and vector output, with version history, instructions and appropriate publication attribution. Publication of the source will follow a review of applicable reuse rights and any third-party assets.

## The workflow

```text
Scientific question or mechanism
             ↓
Researcher-defined visual specification
             ↓
AI-assisted HTML / CSS / SVG / JavaScript
             ↓
Scientific review + layout refinement
             ↓
Browser rendering and export
             ↓
Editable, version-controlled research figure
```

The workflow is **human-guided**: an AI coding assistant can propose the implementation, but the researcher decides what each arrow, label, comparison and visual metaphor means.

### A starting prompt

You can begin with a request like this to an AI coding assistant:

```text
Create a self-contained HTML document containing an editable SVG
scientific workflow diagram for [my research question].

Represent the following stages and relationships:
[provide validated scientific steps, labels and connections].

Use clear typography, accessible contrast and consistent spacing.
Keep text and shapes as editable vector elements, not flattened images.
Include a short figure caption and an SVG export option.

Do not invent scientific mechanisms or data.
If any relationship is ambiguous, flag it for researcher review.
```

**Before publication:** Check every label, pathway, arrow direction, unit, claim, input dataset and citation; compare the exported image with the source; and verify the target journal's size, resolution, font and licensing requirements.

## What this repository will contain

- **Templates:** Self-contained HTML/SVG examples that researchers can modify.
- **Case studies:** Source code and exported figures linked to published scientific work.
- **Guides:** AI prompts, figure design, validation, exporting and troubleshooting.
- **Reproducibility notes:** Source files, tools used, version history, and limitations.

The first planned case study is Figure 4. The project can later expand beyond biomedical workflows to other scientific fields, provided examples are accurate, appropriately credited and legally shareable.

## A note on responsible AI and open science

* Do not use AI-generated diagrams as evidence that an experiment was performed.
* Distinguish conceptual schematics from empirical plots and measured results.
* Validate scientific relationships and include uncertainty where appropriate.
* Record AI assistance transparently when a journal or institution requires it.
* Respect authorship, licensing, confidential data and third-party intellectual property.
* Prefer accessible, editable sources over irreversibly flattened graphics.

## Licensing and attribution

This README is an introduction, **not a grant of permission to reuse all future source files**. Code and artwork licences will be specified when the relevant files are released. The associated review article is published open access under **CC BY 4.0**; reuse of its contents requires attribution and compliance with the licence.

## Project creator

**Wilder Ruiz** — industrial doctoral researcher working at the intersection of bioinformatics, toxicogenomics, scientific software and AI-assisted research workflows.

This project is intended to help researchers turn complex scientific ideas into illustrations they can **understand, edit, audit, reproduce and improve**.

**Science first. Code as the medium. Imagination as the starting point.**
