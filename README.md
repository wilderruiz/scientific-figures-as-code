# Scientific Figures as Code

**From scientific ideas to editable, publication-ready illustrations — with AI-assisted HTML, CSS, SVG and JavaScript.**

**The idea:** A researcher can bring a rough sketch and this repository's existing HTML figure to an AI coding assistant, then ask it to adapt the **illustration**—boxes, arrows, SVG icons, labels and layout—while keeping the **already-built SVG, PNG and PDF export system unchanged**. The result stays editable as code.

**The principle:** *Bring your sketch. Adapt the figure with AI. Keep the exporter. Verify the science. Publish.*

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

> **Project status — early public release:** The published Figure 4 source, vector output, live interactive showcase, case-study guide and licensing information are available now. Additional examples and templates are planned; the [sketch-to-figure adaptation tutorial](docs/adapt-your-sketch-with-ai.md) is now available. This is not yet a ready-to-install library or one-click figure generator.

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

The original requirement was a scientific figure for a collaborative research manuscript—not a software application. Instead of producing a conventional static image, the workflow began in **R** and evolved into a self-contained **HTML5, CSS, SVG and JavaScript** implementation with editable visual elements and built-in export controls.

Making the source code publicly available was a separate initiative, intended to help other researchers inspect the implementation, adapt the approach and develop their own scientific illustrations. The [live demonstration](https://wilderruiz.github.io/scientific-figures-as-code/case-studies/nano-immuno-safety/figure4-publication.html) showcases the result.

**Scientific authorship and software development are distinct:** The published article records the formal scholarly contributions, while this repository documents the technical approach, development history and reusable source code. Sharing the code does not change the paper's authorship or CRediT statement.

**Explore it:** [Open the live Figure 4 with export controls](https://wilderruiz.github.io/scientific-figures-as-code/case-studies/nano-immuno-safety/figure4-publication.html), [inspect the unchanged HTML source](case-studies/nano-immuno-safety/figure4-publication.html), [view the original SVG export](case-studies/nano-immuno-safety/figure4-publication.svg), or [read the case-study guide](case-studies/nano-immuno-safety/README.md). Original software components are licensed under [MIT](LICENSE); published Figure 4 content remains under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [licensing and attribution](LICENSING.md).

## How to adapt your own scientific sketch

**You do not have to build a new figure system.** The [existing Figure 4 HTML file](case-studies/nano-immuno-safety/figure4-publication.html) already contains reusable boxes, arrows, connectors, editable SVG shapes and icons, layouts **and three export controls**. Start from that implementation and change only what the scientific sketch needs.

```text
Your scientific sketch or validated description
                    +
Existing figure4-publication.html (with exporter)
                    ↓
     Give both to an AI coding assistant
                    ↓
  Adapt labels, SVG icons, arrows and layout
                    ↓
   Keep the original export code UNCHANGED
                    ↓
    Open the revised HTML in a browser
                    ↓
      Scientifically review the diagram
                    ↓
  Export using existing SVG / PNG / PDF buttons
                    ↓
   Inspect exports before using in a paper
```

**Do not ask AI to create new export controls.** The source already includes the **SVG (vector)**, **PNG (600 dpi)** and **PDF (vector)** buttons and their underlying JavaScript. Instruct AI to preserve the toolbar, `id="figure"`, the existing `exportSVG()` and `exportPNG()` implementations, associated export helpers, and `window.print()` unchanged. Adapt only the illustration's HTML/CSS/SVG content and necessary layout styling.

### Ready-to-use AI prompt

Provide **both the original HTML source and your sketch** to an AI coding assistant:

```text
Use the attached figure4-publication.html as a working template.
Adapt its scientific illustration to match my attached sketch.

You may change the figure's labels, boxes, arrows, native SVG icons,
scientific components, colours and layout.

DO NOT modify, recreate or replace the existing SVG, PNG or PDF
export buttons, JavaScript exporter functions, print functionality
or the main id="figure" container. Keep the export system intact.

Keep text and graphics editable as HTML/CSS/SVG, not as an image.
Do not invent scientific mechanisms, measurements or connections.
Flag anything scientifically ambiguous for my review.

Return the complete adapted HTML file and explain what changed.
```

**[Read the full sketch-to-figure tutorial](docs/adapt-your-sketch-with-ai.md)** for download instructions, a more detailed reusable prompt, notes on what must remain unchanged, and an export checklist.

**Important:** Keeping the exporter code unchanged avoids rebuilding it, but does not guarantee export compatibility after major layout changes. Open the revised figure and test all three outputs. Verify scientific accuracy, clipping, fonts, dimensions and journal specifications before publication.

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
