# Figure 4 — AI-driven predictive modeling for nano-immuno safety

**Case study:** An editable, code-built scientific illustration from a peer-reviewed, open-access research article.

**[▶ View the live interactive figure](https://wilderruiz.github.io/scientific-figures-as-code/case-studies/nano-immuno-safety/figure4-publication.html)** · **[Inspect the HTML source](figure4-publication.html)** · **[Open the original SVG export](figure4-publication.svg)** · **[Read the publication](https://doi.org/10.1016/j.mtbio.2026.103854)**

## What is this figure?

This conceptual workflow connects three stages of nano-immuno safety evaluation:

1. **Experimental evidence:** biological and nanomaterial studies, RNA extraction, sequencing and transcriptomic readouts.
2. **Toxicogenomics + AI:** data harmonisation, molecular and pathway signatures, benchmark-dose analysis, QSAR / machine-learning methods and model validation.
3. **Translation and decision support:** mechanistic interpretation, tissue and immune contexts, safety assessment, safer material design and therapy optimisation.

An iterative feedback loop links model validation, experimental refinement and model retraining. The figure is a **conceptual synthesis**, not a claim that one computational system has experimentally validated every stage.

## Development history: from R to HTML/SVG

The initial task was to create a scientific figure for a research manuscript, not to build a software tool. The illustration was first developed programmatically in **R**, then refined through successive iterations into a standalone **HTML5, CSS, SVG and JavaScript** document with editable elements and built-in export controls.

The decision to publish the source code was an additional initiative intended to share the workflow with the research community. The development workspace contains an R figure specification (`figure_pipeline/R/01_figure4_spec.R`) and successive HTML versions leading to the released v6 implementation. These files provide a technical record of the R-to-HTML evolution.

This case study documents **how the figure was implemented**, without asserting sole authorship of the paper's scientific content or changing its published authorship and CRediT roles.

## Source and provenance

- **Published figure:** Figure 4, page 12, of the article linked below.
- **Source file:** [`figure4-publication.html`](figure4-publication.html).
- **Vector output:** [`figure4-publication.svg`](figure4-publication.svg), an unchanged copy of the original v6 SVG export. This SVG uses an embedded XHTML `foreignObject`, which may not display in all SVG previewers; the interactive HTML is the recommended showcase.
- **Release method:** This file is an **unchanged copy** of `data/revision_project/figure_pipeline_html/Figure4_mockup_v6_publication_clean.html` in the maintainer's original private development workspace.
- **Implementation:** Standalone HTML5 with embedded CSS, SVG and JavaScript.
- **External dependencies:** None found during source inspection; no build process or package installation is needed to open the HTML.
- **Export controls present in the original code:** SVG, PNG (including a high-resolution export implementation) and browser print/PDF. Exports can be browser-dependent and have not yet been cross-browser tested as part of this public release.

The paper describes initial AI assistance for refining and validating R code during figure development, followed by a programmatic HTML5/CSS/SVG/JavaScript implementation and manual graphical refinement. **No AI-generated imagery was included in the final published figure.**

## Open and experiment

1. [Open the live Figure 4](https://wilderruiz.github.io/scientific-figures-as-code/case-studies/nano-immuno-safety/figure4-publication.html) to try the browser-rendered illustration and its export buttons. Download `figure4-publication.html` from GitHub (select **Raw**, then save the file) to experiment locally.
2. Open the downloaded `.html` file in a modern desktop browser.
3. Study the HTML, CSS, SVG and JavaScript in a code editor.
4. Change a label, colour, shape or workflow component; save and refresh the browser to inspect the result.
5. Try the built-in export controls. Verify dimensions, fonts, layout and scientific accuracy before using any export in a manuscript.

The visual design is editable because its geometry, styling and content are represented as code. It is **not** an automated scientific-discovery system, an AI image generator, or a validated predictive toxicology model.

## Publication and credit

> Rieger, D., Ghosh, S., Antoniou, M., Bobrova, T., Frostegård, E., García-Hevia, L., Ruiz, W., *et al.* (2026). Models and tools for evaluating the safety and efficacy of emerging CAR-T cell and nanoparticle cancer therapies, with a perspective on societal implications. *Materials Today Bio*, **41**, 103854. https://doi.org/10.1016/j.mtbio.2026.103854

The paper identifies Wilder Ruiz as an **equal contributor** and assigns the CRediT role **Writing – original draft**. The publication does **not** separately identify the individual programmer of Figure 4. This public code copy is released from Wilder Ruiz's version-controlled development workspace.

The published article is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); when sharing the published figure, credit the article and its authors, link the licence, and indicate any modifications.

**Licensing for researchers:** The original software implementation is provided under the repository's [MIT License](../../LICENSE); the scientific artwork and content of the published Figure 4 are subject to the article's [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) terms. See [Licensing and attribution](../../LICENSING.md) for scope, reuse instructions and a ready-to-use citation. Preserving the MIT notice does not replace the requirement to credit the published article if you adapt its scientific content.

## Why share the source?

A researcher can inspect how the visual was constructed, change individual components, compare versions and reuse the *approach* for different scientific questions—while remaining responsible for scientific correctness, authorship and rights.

**The ambition is not to replace scientific judgement with AI; it is to make scientific visualisation as editable as scientific code.**
