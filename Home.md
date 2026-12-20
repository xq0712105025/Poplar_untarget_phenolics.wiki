## Welcome to the Poplar_untarget_phenolics wiki!

Poplar_untarget_phenolics is a reproducible downstream LC–MS/MS analysis workflow for integrating prescreened line-versus-WT volcano tables, reconciling GNPS annotations, screening spectral quality, and reporting directional chemical-category results. It supports both local Python execution and the ChatGPT skill.

## Development log

### 2026-12-20 — Full GNPS annotation export and conventional names

**All-run GNPS annotations and comparison fold changes**

- Add `GNPS_All_FoldChanges` to the standard analysis workbook. Retain every uploaded GNPS record before QC and common-feature filtering, including annotations present in one or none of the volcano lists.
- Export each comparison's original Feature identifier, FC, log2(FC), raw.pval and -log10(p), list membership, all-list presence and precursor-mass consistency checks.
- Leave unavailable comparison values blank. Absence from a prescreened list does not mean FC=1, no change or biological absence. Comparison values are not individual replicate abundances.
- Preserve the existing common-feature intersection, spectral QC, classification and enrichment definitions.

**Conventional names**

- Insert `Conventional_Name` immediately after `Compound_Name` in annotation sheets, preserving original GNPS names verbatim.
- Remove database prefixes, adduct labels and collision-energy metadata, and select supplied readable synonyms using versioned offline rules.
- Preserve suspect/conjugate/analogue qualifiers and mass shifts. Leave unsupported structural names and catalogue-only identifiers blank; do not infer or confirm compound identities.

**Validation and documentation**

- Check all-GNPS row retention, original numerical values, blanks, membership, name-column placement, tentative qualifiers, duplicate IDs and precursor consistency outside the common intersection.
- Validate with a two-comparison negative-ion dataset and the existing regression suite. No experimental measurements are included in this public log.
- Update README field definitions, synthetic examples, interpretation guidance, ChatGPT prompts and module links.
- Available on current `main` and in the updated installed ChatGPT skill. The published v1.0.1 package remains unchanged; this update does not create a new release.

[Full GNPS export and examples](https://github.com/xq0712105025/Poplar_untarget_phenolics#full-gnps-annotation-and-fold-change-export) · [Implementation](https://github.com/xq0712105025/Poplar_untarget_phenolics/commit/4216437ba10298db4acde8ed518ffffaea99de18) · [README update](https://github.com/xq0712105025/Poplar_untarget_phenolics/commit/74815083ce4f981c60cf103ccf19f7f075745391)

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

**ChatGPT invocation prompts and usage documentation**

- Add a dedicated **Copy-and-paste prompts** section under *Use in ChatGPT* in the README, with the link to the v1.0.1 stable Skill installation package.
- Provide four ready-to-use prompts: Quick command for the complete workflow; Full analysis and reporting (recommended); Intersection and feature-overlap analysis only (without GNPS); and regeneration of Sankey/alluvial figures from an existing compatible workbook.
- Explicitly specify the installed `poplar-untarget-phenolics` skill, acquisition polarity, input files, original prescreening criteria, spectral QC, consistent fallback taxonomy, enrichment backgrounds, and required outputs.
- Link the worked synthetic output example to support interpretation of Excel tables, classification coverage, enrichment, Sankey and Venn figures.
- Documentation-only update on `main`; the analysis code and published v1.0.1 release are unchanged.

[ChatGPT prompts](https://github.com/xq0712105025/Poplar_untarget_phenolics#use-in-chatgpt) · [Worked output example](https://github.com/xq0712105025/Poplar_untarget_phenolics#worked-output-example-and-interpretation) · [v1.0.1 stable release](https://github.com/xq0712105025/Poplar_untarget_phenolics/releases/tag/v1.0.1) · [README update](https://github.com/xq0712105025/Poplar_untarget_phenolics/commit/e8318a7df2970978c60665942b915e77b3228e45)

### 2026-12-06 — Initial repository and working skill

**Repository creation**
- Initialize the public repository with its first README on December 6, 2026.
- [Initial repository commit](https://github.com/xq0712105025/Poplar_untarget_phenolics/commit/50dc767d26bcec5b0ff1b7bd9460dae0d4fe86d8).

**First functional implementation**
- Add the original ChatGPT skill instructions (SKILL.md), Python analysis script, validation script, analysis rules, interface metadata and header-only Excel templates.
- Intersect exact complete MZmine feature identifiers across two or more prescreened line-versus-WT volcano tables; assign shared features as Up, Down or Mixed using the signed log2 fold changes.
- Extract Scan IDs and match existing GNPS annotations; retain matched and unmatched features, distinguish QC-passing and putative direct library matches, and apply positive- or negative-ion spectral screening.
- Perform direction-specific chemical-class and pathway enrichment using supplied classifications, Fisher's exact test and Benjamini–Hochberg FDR correction.
- Export aligned intersection and directional annotation/enrichment Excel workbooks, retain input provenance and validate the exported feature identifiers and values. Run locally with a JSON configuration or through the ChatGPT skill.
- [First functional implementation](https://github.com/xq0712105025/Poplar_untarget_phenolics/commit/0275104139480b0294d70f93531773fc72aaa263).

**Initial documentation**
- Expand the README to describe supported input tables and GNPS fields, analysis rules, positive/negative mode, local and skill execution, output workbooks, enrichment backgrounds, validation and interpretation limitations.
- [Initial README documentation](https://github.com/xq0712105025/Poplar_untarget_phenolics/commit/7d7d0026f631b61d8d55904f740981296f9d2458).

## Reproducibility and interpretation

- Exact feature-string matching, direction assignment, polarity-aware spectral QC, classification coverage, empty intersections and overlap-count checks passed the bundled regression tests.
- Counts refer to LC–MS features or Scan IDs, not necessarily unique metabolites. Library annotations remain putative without authentic-standard confirmation.
- Example figures contain synthetic, illustrative data, not unpublished experimental results.

For installation, input formats, configuration, and the latest usage instructions, see the [repository README](https://github.com/xq0712105025/Poplar_untarget_phenolics/blob/main/README.md) and [commit history](https://github.com/xq0712105025/Poplar_untarget_phenolics/commits/main/).
