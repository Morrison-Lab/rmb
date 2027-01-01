# rmb (development version)

* The documentation of the development version is now at <https://morrison-lab.github.io/rmb/dev/>.
  The old addresses redirect there.
  A later release will get a copy of its own, and a menu lists the versions.
  The site is now built by the shared `altdoc-multiversion-docs.yml` workflow
  in [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha):
  one job builds it with a token that can only read, and a second job deploys it.

* The workflows now ask for only the permissions that they need.
  Apart from the Copilot setup, the checkout steps in this repository's own workflow files
  no longer store the job's token.
  The documentation workflow no longer pastes the tag typed for a manual run
  into a shell command.
  The `/document` and `/style` commands now mark the right folder as safe for `git`.
  A new check, `lint-workflows.yml`, fails a pull request that brings such a problem back.

* The `/document` and `/style` comment commands no longer run a pull request's code with a token that can write.
  One job runs the code with a token that can only read, and a second job pushes the changed files.
  The commands refuse a pull request from a fork, since the workflow's token cannot push there,
  and stop when the branch changes while they run
  or when the patch changes a file that the command should not write.

* The workflows now name each action from outside the lab by its full commit,
  with the version in a comment, so an action's owner cannot change the code that they run.
  Dependabot now proposes updates of both each week,
  and its pull requests skip the version and `NEWS.md` checks.

* The documentation check (`R-check-docs.yml`) now calls the shared `check-extra.yml` workflow
  in [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha) instead of carrying its own copy.
  It checks the same files as before.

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
- Bumped development version to `0.0.0.9020`.
- Replaced hand-built Kaplan-Meier and linear-model diagnostic plots
  with package helpers (`survminer::ggsurvplot()` and
  `ggplot2::autoplot()`, with `{ggfortify}` supplying the S3 method)
  where available, while retaining consistent `ggplot2` styling across
  dataset vignettes.
- Replaced all 26 `{mermaid}` causal DAGs in dataset vignettes with R-rendered [`{ggdag}`](https://r-causal.github.io/ggdag/) plots for consistent, reproducible visualization. Added `ggdag` to `DESCRIPTION Suggests`.
- Bumped development version to `0.0.0.9018`.
- Added swimmer plots to all longitudinal dataset vignettes (`dataset-leuk.qmd`, `dataset-actg019.qmd`, `dataset-mira_hsv.qmd`, `dataset-sof2.qmd`, `dataset-hers_nodm_longitudinal.qmd`, `dataset-fecfat.qmd`) using the [`{swimplot}`](https://github.com/biostatsPMH/swimplot) package. Large cohorts are subsetted for legibility.
- Bumped development version to `0.0.0.9016`.
- Restructured all 26 dataset vignettes as mini-journal articles with four standard sections: Introduction, Methods, Results, and Discussion. Each article includes a dataset-specific causal DAG, targeted statistical analysis, and scientific interpretation anchored to the relevant RMB2e chapter.
- Corrected invalid DOI links in dataset metadata and dataset documentation for WCGS, MIRA, and SOF/SOF2.
- Bumped development version to `0.0.0.9015`.
- Expanded all dataset vignettes from a single generic model to an RMB2e workflow with interleaved prose and stepwise modeling sections (research question, EDA, specification, estimation, adequacy checks, inference, conclusions), organized by dataset.
- Added conceptual DAGs and updated tests to verify the new workflow structure across dataset vignettes.
- Bumped development version to `0.0.0.9014`.
- Added all dataset vignettes to the documentation website navigation and removed placeholder Quarto vignette/article files.
- Bumped development version to `0.0.0.9013`.
- Added dataset roxygen `Study design` blurbs for all packaged datasets and regenerated dataset Rd files.
- Bumped development version to `0.0.0.9012`.
- Updated documentation check workflow to configure Git safe.directory using `$GITHUB_WORKSPACE`.
- Updated spellcheck wordlist with dataset-domain terms used across Rd and vignette sources.
- Switched from pkgdown to altdoc for documentation generation. Now using Quarto Website for documentation with native math equation support via MathJax.
- Removed pkgdown-specific configurations and workflows.
- Retained RevealJS multi-format support for Quarto vignettes and articles.
- Fixed index page rendering by switching from `index.md` to `index.qmd` to properly process Quarto include directive (#58)
- Switched from `pkgdown` to `altdoc` (#45)
- Updated lintr configuration to match serodynamics reference with enhanced linter rules
- PR preview comments now use `recreate: true` to ensure they always appear at the bottom of the PR conversation, preventing them from being hidden in collapsed sections (#31)
- Added RevealJS presentation format for Quarto vignettes and articles in pkgdown documentation. HTML pages now display an "Other Formats" section with links to slide versions (#29)

# rmb 0.0.0.9000

- Initial development version
