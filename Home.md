## Welcome to the Poplar_untarget_phenolics wiki!

Poplar_untarget_phenolics is a reproducible downstream LC–MS/MS analysis workflow for integrating prescreened line-versus-WT volcano tables, reconciling GNPS annotations, screening spectral quality, and reporting directional chemical-category results. It supports both local Python execution and the ChatGPT skill.

## Development log

### 2026-12-19 — Classification, visualization and documentation updates

**Automatic fallback chemical classification**
- When NPClassifier pathway or class information is incomplete, select a consistent offline, name-based taxonomy for the eligible direct-library annotations in the entire run.
- Support phenolic classes including hydroxycinnamic acids and derivatives, flavonols, flavones, flavanones, dihydroflavonols, salicinoids, benzenoids, phenylalanine derivatives, organic acids, and lipids and lipid derivatives.
- Preserve supplied NPClassifier fields and record the selected classification, source, basis and confidence. Unsupported or ambiguous features remain Unclassified.
- Apply the same classification rules to foreground and background; report classification coverage and exclude Unclassified entries from enrichment denominators. Empty eligible tests are reported as not calculable.

[Classification documentation](https://github.com/xq0712105025/Poplar_untarget_phenolics/blob/main/references/fallback-classification.md)

**Sankey / alluvial classification diagrams**
- Generate separate Up and Down panels and a combined figure showing Pathway → Superclass → Class.
- Count eligible, QC-passing putative direct-library features once; retain unresolved classifications explicitly. Ribbon width represents feature counts, not abundance, fold change or metabolic flux.
- Export 300-dpi PNG and editable SVG figures, with traceable feature and path-count tables in the analysis workbook.
- Add the diagram principle and an illustrative synthetic figure to the README.

[Classification flow and example](https://github.com/xq0712105025/Poplar_untarget_phenolics#sankey--alluvial-diagrams)

**Venn / UpSet feature overlap**
- Compare the complete prescreened volcano tables by exact full MZmine feature identifiers, independently of GNPS annotation availability.
- Generate separate All, Up and Down diagrams. Up and Down membership is determined per line using the signed log2 fold change.
- Use Venn diagrams for two to four comparisons and UpSet diagrams for five or more comparisons. Report exclusive-region counts and membership tables, including per-line unique and shared features.
- Export PNG, editable SVG and TSV tables; add Venn_Membership, Venn_Region_Counts and Venn_Line_Summary worksheets to the GNPS-enabled analysis workbook.
- Refine the four-line Venn style with interleaved broad ellipses, translucent pastel blue, orange, gray and green fills, and fine dark outlines. Preserve all 15 exclusive region counts. Diagram areas are schematic, not proportional to counts.

[Feature-overlap documentation and example](https://github.com/xq0712105025/Poplar_untarget_phenolics#venn--upset-feature-overlap-diagrams) · [Venn/UpSet module update](https://github.com/xq0712105025/Poplar_untarget_phenolics/commit/4752b39710dd08ed59ef33e7eb9391a1aff72419) · [Venn style update](https://github.com/xq0712105025/Poplar_untarget_phenolics/commit/206ef5d080017660fabecab486dcede87f79d9e4)

**Integrated untargeted metabolomics workflow**
- Add an end-to-end overview from experimental design and LC–MS/MS acquisition through MZmine processing, parallel MetaboAnalyst and GNPS2 workflows, and downstream Poplar_untarget_phenolics analysis.
- Replace the automatically arranged workflow diagram with a fixed-proportion SVG, using aligned branches and a highlighted downstream analysis module.
- Explicitly distinguish upstream software from functions executed by this repository.

[Integrated workflow](https://github.com/xq0712105025/Poplar_untarget_phenolics#integrated-untargeted-metabolomics-workflow) · [SVG layout update](https://github.com/xq0712105025/Poplar_untarget_phenolics/commit/adfe7a17012d74ac3e002cf19d3862e60747e80f)

## Reproducibility and interpretation

- Exact feature-string matching, direction assignment, polarity-aware spectral QC, classification coverage, empty intersections and overlap-count checks passed the bundled regression tests.
- Counts refer to LC–MS features or Scan IDs, not necessarily unique metabolites. Library annotations remain putative without authentic-standard confirmation.
- Example figures contain synthetic, illustrative data, not unpublished experimental results.

For installation, input formats, configuration, and the latest usage instructions, see the [repository README](https://github.com/xq0712105025/Poplar_untarget_phenolics/blob/main/README.md) and [commit history](https://github.com/xq0712105025/Poplar_untarget_phenolics/commits/main/).
