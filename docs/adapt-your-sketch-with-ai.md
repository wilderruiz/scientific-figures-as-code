# Adapt your scientific sketch with AI — keep the exporter

**Bring a sketch. Reuse the working HTML. Ask AI to change the figure, not its export system.**

This is the intended practical use of [Scientific Figures as Code](../README.md). A researcher does **not** have to start a new website, build an SVG engine or write PNG/PDF export tools. The existing example already contains editable visual components **and** a working export implementation to build upon.

**Start here:**
- [Live Figure 4 with export buttons](https://wilderruiz.github.io/scientific-figures-as-code/case-studies/nano-immuno-safety/figure4-publication.html)
- [Original HTML file to adapt](../case-studies/nano-immuno-safety/figure4-publication.html)
- [Source and publication context](../case-studies/nano-immuno-safety/README.md)

## The source-first workflow

```text
Your scientific sketch, diagram or written concept
                       +
     Existing figure4-publication.html
                       |
                       v
        AI coding assistant reads both
                       |
                       v
 AI adapts ONLY illustration content and styling
 (labels, boxes, arrows, SVG icons, layout, colours)
                       |
                       v
     Existing export toolbar / JS kept intact
                       |
                       v
     Open the edited HTML in your browser
                       |
                       v
 Researcher checks scientific accuracy and layout
                       |
                       v
  Use the existing SVG / PNG / PDF controls
                       |
                       v
        Inspect the exported result
```

**The key point:** You are asking AI to **adapt an existing implementation**, not to reinvent the exporter or generate a finished raster image.

## Step by step

1. **Get the source.** Download [`figure4-publication.html`](../case-studies/nano-immuno-safety/figure4-publication.html) from GitHub using **Raw → Save as**, or clone the repository. Keep a clean copy so you can compare the adapted version against the original.
2. **Prepare your scientific concept.** Draw a rough sketch on paper or digitally, or supply an accurately worded list of elements and connections. Label uncertain arrows and any relationships that must not be inferred.
3. **Give the AI assistant both inputs.** Upload the sketch (if your chosen assistant supports images) and provide the HTML source file. Ask it to preserve the existing export toolbar and JavaScript; only the figure content and relevant styling should change.
4. **Review the suggested edits.** The assistant may repurpose the existing boxes, icons, SVG paths, arrows, section labels, CSS classes, and component layout. It should not insert invented mechanisms or silently change scientific terminology.
5. **Open the revised HTML locally.** Save as a new `.html` file and open it in a modern browser. Confirm the diagram renders, labels are readable, no elements are clipped, and the toolbar still appears.
6. **Use the existing buttons.** Try **SVG (vector)**, **PNG (600 dpi)** and **PDF (vector)**. The PDF control opens the browser print flow; select **Save as PDF** where available.
7. **Inspect the exports.** Verify visual fidelity, dimensions, fonts, resolution, no clipping, and journal requirements. An unchanged exporter is a design constraint, **not proof** that every modified illustration will export successfully.

## Copy/paste prompt for an AI coding assistant

Copy the following and supply **both** your sketch and the original HTML:

```text
I am attaching:
1. A sketch or scientific specification of the illustration I want.
2. figure4-publication.html, a working, self-contained HTML/CSS/SVG/
   JavaScript scientific figure that already has export controls.

TASK
Adapt the EXISTING FIGURE in the HTML file to match my sketch.

You MAY change:
- The scientific figure's title, labels, boxes, arrows, connectors,
  pathways, icons, SVG shapes, visual groupings, layout and colours.
- The HTML and CSS needed to depict the scientific content correctly.

DO NOT change:
- The export toolbar or its buttons:
  SVG (vector), PNG (600 dpi), PDF (vector).
- The JavaScript export implementation, including exportSVG(),
  exportPNG(), buildNativeSVG(), buildExportSVG(), pngWith600dpi()
  and download(), or the existing window.print() action.
- The main figure container's id="figure".
- The export file-generation logic, output resolution or print rules.

Preserve the existing export functionality; do not rewrite, remove,
recreate or replace it. Do not introduce new dependencies or external
image-generation services.

Work from the existing reusable visual components rather than
rebuilding everything from scratch. Keep scientific labels as editable
text and shapes as editable HTML/CSS/SVG, not a flattened image.

SCIENTIFIC ACCURACY
Follow my sketch and supporting scientific specification exactly.
Do not invent a relationship, arrow direction, mechanism, observation
or quantitative result. Flag ambiguous parts and make only justified
assumptions.

OUTPUT
Return a complete, self-contained HTML file I can open locally.
Briefly describe the illustration changes you made and confirm that
the toolbar, figure id and export JavaScript were left unchanged.
Identify anything I should verify scientifically or visually.
```

## What is already built into the example?

The [Figure 4 HTML source](../case-studies/nano-immuno-safety/figure4-publication.html) includes:

| Existing component | How it helps |
| --- | --- |
| HTML/CSS panels, labels, title and layout | Rearrange or restyle scientific workflow components |
| Native SVG graphics, arrows, connectors, symbols and an AI-chip motif | Adapt visual primitives without searching for stock imagery |
| `<main class="figure" id="figure">` | The existing export functions find and capture the illustrated figure here |
| A separate `toolbar` containing three buttons | The controls are already implemented; they do not have to be generated |
| `exportSVG()` plus `buildNativeSVG()` and `buildExportSVG()` | SVG output is constructed from the rendered figure |
| `exportPNG()` and `pngWith600dpi()` | A high-resolution raster export with 600-dpi metadata |
| `window.print()` and print CSS | Browser-based printing or PDF export |

**Important constraint:** The exporter traverses the rendered contents of `#figure`. If an AI assistant changes the document structure so that the diagram sits outside that element, adds unsupported visual technologies, or removes styles relied upon by the renderer, the unchanged exporter might omit or misrender content. For most adaptations, keep the broad structural wrapper and adapt elements **within** it.

**Original metadata remains:** Because the export JavaScript is deliberately left unchanged, its generated SVG title/description and downloaded SVG/PNG filenames still refer to **Figure 4 / nano-immuno safety**. Rename your downloaded files as needed and inspect the SVG metadata before publishing an adapted figure. If your project requires different embedded metadata, treat that as a **separate, intentional change** requiring review—not part of the default AI adaptation prompt.

The checked-in [original SVG illustration](../case-studies/nano-immuno-safety/figure4-publication.svg) contains an embedded XHTML `foreignObject` and may not preview in all SVG viewers. The **SVG (vector) button in the HTML** uses a separate native-vector export process; inspect that resulting file rather than assuming the checked-in SVG and the button-generated export are technically identical.

## Example use cases

A sketch might describe a cell-signalling cascade, an immunology mechanism, an experimental pipeline, a cell–material interaction, or a multi-stage computational analysis. You can reuse *how* the visual elements are constructed while replacing the example's nano-immuno-specific labels, mechanisms and arrangement with scientifically verified content.

## Scientific quality and reuse

A good-looking figure is not necessarily a scientifically correct figure. The researcher remains responsible for verifying all biology, chemistry, data, units, citations and arrow semantics. Do not upload confidential or unpublished material to an AI service without appropriate permission.

The implementation code is released under [MIT](../LICENSE), while published Figure 4 scientific content and artwork have [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) attribution requirements. See [licensing details](../LICENSING.md). When adapting the source, remove any original scientific content that is not relevant to your new figure and attribute copied published material appropriately.

**You bring the science. The existing source provides a visual starting point and exporter. AI helps adapt the figure; you validate the result.**
