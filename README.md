# Scientific Figures as Code

**From scientific ideas to editable, publication-ready illustrations — with AI-assisted HTML, CSS, SVG and JavaScript.**

**The idea:** A researcher should be able to describe a scientific concept, work with an AI coding assistant to turn it into a visual design, refine every element, and export an illustration without being locked into a proprietary drawing tool or a flattened AI-generated image.

**The principle:** *Imagine it. Describe it. Code it. Verify it. Publish it.*

### Explore the live example

**[▶ Launch the interactive Figure 4 demo](https://wilderruiz.github.io/scientific-figures-as-code/case-studies/nano-immuno-safety/figure4-publication.html)** · **[Visit the visual project homepage](https://wilderruiz.github.io/scientific-figures-as-code/)**

| View | What you get |
| --- | --- |
| **[Live figure](https://wilderruiz.github.io/scientific-figures-as-code/case-studies/nano-immuno-safety/figure4-publication.html)** | Full-sized, browser-rendered diagram with **SVG (vector), PNG (600 dpi), and PDF (vector)** export buttons |
| **[HTML source](case-studies/nano-immuno-safety/figure4-publication.html)** | The complete editable HTML5, CSS, SVG and JavaScript implementation |
| **[SVG illustration](case-studies/nano-immuno-safety/figure4-publication.svg)** | The vector export used as a development deliverable |
| **[Case-study guide](case-studies/nano-immuno-safety/README.md)** | Figure provenance, scientific context, instructions and attribution |
| **[Peer-reviewed article](https://doi.org/10.1016/j.mtbio.2026.103854)** | Published Figure 4, page 12 of *Materials Today Bio* |

> **Preview note:** The SVG export includes XHTML inside an SVG `foreignObject`. Some GitHub previewers or image-processing tools may not display it correctly; use the **live HTML demo** for the most reliable visual and export experience. Export buttons are present in the released source, but individual export formats have not yet been validated across browsers.

> **Project status — early public release:** The published Figure 4 source, vector output, live interactive showcase, case-study guide and licensing information are available now. Further reusable templates and tutorials are planned. This is not yet a ready-to-install library or one-click figure generator.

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

### The development story: from R to an interactive HTML figure

**The code-first figure workflow was initiated and developed by Wilder Ruiz.** The research collaboration requested a scientific figure—not a software implementation. Ruiz chose to create a programmatic illustration, initially developing it in **R** and then evolving the approach into a self-contained **HTML5, CSS, SVG and JavaScript** figure with editable components and export controls.

Ruiz told collaborator **Cécilia** that he intended to release the underlying code publicly, an initiative beyond the figure requested for the manuscript. This repository fulfils that commitment and shares the approach with other researchers. The [live demonstration](https://wilderruiz.github.io/scientific-figures-as-code/case-studies/nano-immuno-safety/figure4-publication.html) shows the resulting implementation.

**Scientific authorship and software development are different credits:** Ruiz is an equal contributor to the co-authored paper and is credited for **Writing – original draft**. The published CRediT statement does not separately identify Figure 4's programmer; the development account above is provided by the project creator and is supported by the preserved R and HTML project files.

**Explore it:** [Open the live Figure 4 with export controls](https://wilderruiz.github.io/scientific-figures-as-code/case-studies/nano-immuno-safety/figure4-publication.html), [inspect the unchanged HTML source](case-studies/nano-immuno-safety/figure4-publication.html), [view the original SVG export](case-studies/nano-immuno-safety/figure4-publication.svg), or [read the case-study guide](case-studies/nano-immuno-safety/README.md). Original software components are licensed under [MIT](LICENSE); published Figure 4 content remains under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [licensing and attribution](LICENSING.md).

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

The first case study is the published Figure 4. The project can expand beyond biomedical workflows to other scientific fields, provided examples are accurate, appropriately credited and legally shareable.

## A note on responsible AI and open science

* Do not use AI-generated diagrams as evidence that an experiment was performed.
* Distinguish conceptual schematics from empirical plots and measured results.
* Validate scientific relationships and include uncertainty where appropriate.
* Record AI assistance transparently when a journal or institution requires it.
* Respect authorship, licensing, confidential data and third-party intellectual property.
* Prefer accessible, editable sources over irreversibly flattened graphics.

## Licensing and attribution

**Reusable software:** Original implementation code in this repository is available under the [MIT License](LICENSE) (© 2026 Wilder Ruiz). You may use and modify the code while preserving the required copyright and licence notice.

**Published figure and scientific content:** Figure 4 is part of a co-authored open-access review published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Reuse of its artwork or scientific content requires appropriate attribution to the article and its authors, the licence link and an indication of changes.

**Please read [LICENSING.md](LICENSING.md)** for the scope of each licence and a ready-to-use figure attribution.

## Project creator

**Wilder Ruiz** — industrial doctoral researcher working at the intersection of bioinformatics, toxicogenomics, scientific software and AI-assisted research workflows.

This project is intended to help researchers turn complex scientific ideas into illustrations they can **understand, edit, audit, reproduce and improve**.

**Science first. Code as the medium. Imagination as the starting point.**
