# rmb 0.1.0

- Initial CRAN release.
- Provides 26 datasets from the [UCSF companion website](https://regression.ucsf.edu/second-edition/data-examples-and-problems) for *Regression Methods in Biostatistics* (2nd edition), with full variable labels and documentation.
- Each dataset includes a vignette structured as a mini-journal article following the RMB2e workflow (research question, EDA, model specification, estimation, adequacy checks, inference, conclusions).
- Causal DAGs rendered via [`{ggdag}`](https://r-causal.github.io/ggdag/) in all dataset vignettes.
- Swimmer plots for longitudinal datasets (`leuk`, `actg019`, `mira_hsv`, `sof2`, `hers_nodm_longitudinal`, `fecfat`) via [`{swimplot}`](https://github.com/biostatsPMH/swimplot).
- Kaplan-Meier and linear-model diagnostic plots via `survminer::ggsurvplot()` and `ggplot2::autoplot()` (with `{ggfortify}`).
- Helper functions: `is_binary()`, `is_count()`, `format_scientific_conclusions()`.
- Documentation website built with [`{altdoc}`](https://altdoc.etiennebacher.com/) and Quarto.

* Added `AGENTS.md` and `.claude/settings.json`
  so AI coding agents load the shared lab rules from
  [`Morrison-Lab/ai-config`](https://github.com/Morrison-Lab/ai-config);
  both are excluded from the package build.

* The docs workflow installs the R package from `quarto-dev/quarto-r`,
  because `quarto-dev/quarto` has no R package and failed dependency
  resolution ([`gha#1137`](https://github.com/Morrison-Lab/gha/issues/1137)).

* The documentation check no longer fails when a newer `roxygen2` only rewrites
  the `Config/roxygen2/version` or `RoxygenNote` field in `DESCRIPTION`.
  It still fails on any other change to `DESCRIPTION`, `NAMESPACE`, or `man/`.

- Corrected `needle_sharing` dataset metadata in `data-raw/process_data.R`:
  The `study_design` field incorrectly described the dataset as a
  "Longitudinal panel study"; the Stata label "Age at 1st interview"
  indicates the distributed data are a cross-sectional baseline extract.
  The `primary_article` and `primary_article_url` fields are updated to
  reflect that the original study is undocumented in the textbook or
  companion materials.
