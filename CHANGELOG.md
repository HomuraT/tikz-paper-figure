# Changelog

## Unreleased

Card figures in the look of the stage-pipeline figure; no notes under the cards.

- `cardfig.sty` v2.1: teaser-card elements take the visual language of `pipeline-stages` (the reference look): chips, tables, code blocks, document pages and class boxes have charcoal outlines and pastel fills (`keptfill`, `addfill`, `dbAfill`, `dbBfill` now E3E8FB, FCE2D6, D9F2E6, EEE5F8; the accent hues are unchanged and shared with `plotfig.sty`); connectors are charcoal Stealth arrows with the orange question badge as the only accent; arrow and stage labels are italic bold; legend swatches are outlined and `\cardlegend` sets 7.6pt (`cf legend`). New `glab` group labels, `\nodeicon` and `\smallicon` for coloured node icons, `thead` for table header rows. `\cardfh` defaults to 0pt: no footer band, and `\cardfoot` / `\cardpill` are kept only so that old figures compile.
- Examples `teaser-points` and `io-two-cards` rebuilt without footer bands, conclusion pills or corner icons, with one legend row; `pipeline-stages` and `template-pipeline` use `\nodeicon`; `template.tex` drops the footer and pill sections; `tbox-abox` re-rendered (shadows and swatches); house and ontology contact sheets regenerated.
- `SKILL.md`, `references/elements.md`, `references/gallery.md`, `references/pitfalls.md`: notes under or at the bottom of a card are off by default, the caption carries the contrast and the message, the legend is one row of swatches.
- One title per node: no small grey subtitle line inside a stage box, pill or chip (`SKILL.md` rule and checklist, `references/elements.md`, a note at the node styles in `cardfig.sty`, which has no subtitle style). The shipped templates and examples already comply (two-line titles are one title wrapped).

Jost and a framed legend for the classic style.

- `classicfig.sty`: package option `jost` sets text and math in Jost Medium and Bold (LuaLaTeX; fontspec with `no-math`, so tick labels stay out of Computer Modern; fonts from `\classicfontpath`, default `fonts/`). Plot style `mpl bar outline` (black edges, outlined legend handle 2em x 0.7em); macro `\mplwidelegend[legend options]{right}{gap}{entries}`, one legend frame across the whole figure (Matplotlib's `mode="expand"`), with `\mplwidelegendsep` and the TikZ style `mpl legend frame`. Without the option and the new keys every classic example renders pixel for pixel as before (all 18 rebuilt with the old and the new file and compared).
- Bundle Jost (Indestructible Type, SIL OFL 1.1; static Latin files from Fontsource) in `assets/fonts/jost/` with `OFL.txt`; the READMEs note this exception to the CC0 dedication of `assets/`.
- New classic example `outlined-bars` (ablation bars in Jost, outlined, with the framed legend); classic contact sheet regenerated (19 renders), gallery and counts updated (64 examples). The banner image still reads 63.
- References: `classic.md` (the option, the keys, outlined bars and the framed legend under Craft, tighter label and row spacing for two-column papers, Jost widths in Layout arithmetic, a `pdffonts` check), two pitfalls (fontspec's math digits, the legend's 2.4pt offset), `SKILL.md` classic section; `check_env.py` reports fontspec.

## 0.2.3 (2026-10-14)

Narrower triggering.

- The skill description no longer claims method and pipeline figures (方法图、流程图). Method overviews, model architectures and framework figures go to the sibling skill paper-framework-figure; card-style stage figures, Figure 1 teasers, results figures and ontology diagrams stay here. No style, example or script changed.

## 0.2.2 (2026-09-30)

Soft ontology diagrams with a reusable visual style.

- Add `softontology.sty`: font-neutral, namespaced TikZ styles for class boxes, instance capsules, white values and text excerpts, references, attributes, type links, regions and legends. White value boxes share the nodes' black outlines, small corners, monospace type and subtle hard shadows.
- Add six compiled examples with editable TeX, PDF and PNG: `soft-schema`, `soft-lineage`, `soft-graph-text`, `soft-dense-schema` (28 nodes), `soft-dense-lineage` (26 nodes), and `soft-dense-catalogue` (27 nodes). The repository now contains 63 examples, including nine ontology/RDF diagrams.
- Expand the ontology guide and skill workflow to separate notation, appearance and layout. Colours and grouping remain content-dependent; no fixed domain, topology, lane structure or panel arrangement is required. Retain the original RDF, VOWL and TBox/ABox examples.
- Update the ontology contact sheet, English/Chinese READMEs, gallery, example index, banner count (63 examples) and full-width build instructions. Correct the skill description's YAML format and include the new ontology use cases.
- Ignore the local `draft/` review copies; the six approved examples are shipped under the skill's assets.
- Validation: all six new examples compile at their intended width, packaged renders match the approved drafts pixel-for-pixel, and local documentation links resolve.

## 0.2.1 (2026-09-29)

Ontology and RDF diagrams.

- Three examples in `assets/examples/ontology/`, each in a published notation: `rdf-triples` (the W3C convention for RDF graphs: IRIs in ovals, literals in rectangles, a blank node, a prefixes box) and `vowl-schema` (VOWL 2 as WebVOWL draws it, in VOWL's own colours) in the classic style, `tbox-abox` (name-only class boxes, datatype properties as arrows to datatypes, individuals under their classes with rdf:type links) in the house style.
- `classicfig.sty`: styles `rdf iri`, `rdf focus`, `rdf literal`, `rdf blank`, `rdf edge`, `rdf pred`, `rdf prefixes`, the `vowl ...` styles with VOWL's colours, `graph key` and `\graphkey`; loads DejaVu Sans Mono and `shapes.geometric`. `cardfig.sty`: the `onto ...` styles (black outlines on tab20's light shades). No existing style changed; every other example renders pixel for pixel as before.
- Fix: `\legswatch` sets `anchor=center`; under `\cardlegend` the swatch had inherited `anchor=north` and sat half its height below the text (`io-two-cards` and `pipeline-stages` re-rendered).
- References: `ontology.md` (which notation for which figure, the notations and their sources, layout rules, styles, checklist); an ontology section in `pitfalls.md` and `gallery.md`; `SKILL.md` section. `gallery_sheet.py` writes a third contact sheet, `assets/examples/ontology/gallery.png` (`--style ontology`). The READMEs show the contact sheets directly instead of folding them.

## 0.2.0 (2026-09-29)

A second style next to the house style.

- `classicfig.sty`: the classic style, Matplotlib's default rcParams in pgfplots (DejaVu Sans with math in the same font, the four-sided frame, tab10, the rounded legend frame), plus one key or macro per finishing touch: light grid, minor ticks, white marker edges, halos, spans and reference lines, text boxes, significance brackets, hatched and white-edged bars, stepfilled histograms, aligned y labels, broken axes, a legend for a whole composite, spines over the data.
- 18 classic examples with renders: 13 plots (kinetics, spectrum, error bars with a derived axis, twin axes, waterfall, histogram, box plot, raincloud, bars, heat map, radar, contour, 3D surface) and 5 composite figures (fit with residuals, scatter with marginals and ellipses, XRD with an inset zoom and reference patterns, broken axis, mosaic with one legend); `data/make_data.py` computes every number they show (numpy only, seeded).
- References: `classic.md` (when to use the style, the workflow for new data, the example for each question, every key, the craft collected from Rougier's *Scientific Visualization: Python + Matplotlib*, his ten simple rules and the Matplotlib gallery, layout arithmetic, checklist); a classic section in `pitfalls.md`; `gallery.md` grouped by style.
- `SKILL.md`: choosing the style (one paper, one style) and the classic workflow.
- Scripts: `build_figure.py` switches to LuaLaTeX when a figure starts with `% !TEX program = lualatex`; `gallery_sheet.py` writes one contact sheet per style (`--style`); `check_env.py` also checks dejavu, mathastext, contour and numpy.

## 0.1.0 (2026-09-07)

First public version.

- Two style files sharing fonts and palette: `cardfig.sty` (card figures, benchmark bar panels) and `plotfig.sty` (pgfplots data plots).
- Three templates and 36 built examples with renders: 3 card figures, 1 bar-panel grid, 28 data plots, 4 composite figures.
- Scripts: build with width check and PNG render, bar panels from CSV, parallel-sets flows from CSV, treemap from CSV, palette check under simulated colour-vision deficiency, before/after sheet, gallery sheet, environment check.
- References: digest of Wilke's *Fundamentals of Data Visualization* with decision tables, element catalogue, one recipe per chart, pitfalls, gallery.
- Skill workflow: environment check before the first figure, a revision contract (change list and keep list, edit only the lines that carry the change), delivery rules (state which checks ran; never describe a render that was not produced). Each template carries its revision contract as a comment.
- Repository: two reproducible examples with commands and outputs, three test tasks with acceptance criteria, MIT for code and text, CC0 for the assets.
