# Changelog

All notable changes to **METAi Web** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] — 2026-12-25

Corrections and a UI addition. **Display and documentation only — the statistical
results produced by v1.0.0 are unchanged.**

### Fixed
- Forest-plot method label: dichotomous **random-effects** is now labelled
  **"IV, Random"** (inverse-variance DerSimonian–Laird) instead of the inaccurate
  "M-H, Random". Dichotomous fixed-effect correctly remains "M-H, Fixed".
- `METHODS.md`, `benchmark.md` and `benchmark_EN.md`: corrected the explanation of
  the CD010793 random-effects differences (τ², Chi², Z). These arise because
  RevMan's M-H random-effects centres Cochran's Q on the Mantel–Haenszel pooled
  estimate, whereas METAi centres it on the inverse-variance estimate — **not**
  floating-point drift (the earlier wording was withdrawn).
- Benchmark 1 (CD005387): τ² marked "not comparable" (RevMan fixed-effect plots
  do not display τ²).

### Added
- Per-outcome **"Favours" direction toggle** (left / right) for the forest and
  funnel plots, matching RevMan's outcome-dependent graph labels (left-favours-
  experimental by default; switch to right for "higher-is-better" outcomes).

### Changed
- Bumped version strings to 1.0.1 in `CITATION.cff`, `README.md` (APA + BibTeX)
  and the in-app footer citation.

## [1.0.0] — 2026-03-20

### Added
- Initial release. Client-side meta-analysis platform with a Topic → Outcome
  hierarchy (up to 10 outcomes per topic).
- **Continuous** data: Mean Difference (inverse variance).
- **Dichotomous** data: Risk Ratio / Odds Ratio / Risk Difference, with
  fixed-effect Mantel–Haenszel and random-effects DerSimonian–Laird.
- RevMan-style **forest plots** with per-study data columns (Mean/SD/Total or
  Events/Total), weight-proportional boxes and a pooled diamond.
- **Subgroup analysis** (multiple, per outcome) with the test for subgroup
  differences (Q_between).
- **Funnel plot** for publication-bias inspection.
- Heterogeneity statistics (Cochran's Q, I², τ²); 0.5 continuity correction and
  double-zero-study exclusion for ratio measures; SVG / PNG export.
- Numerical validation against published Cochrane reviews (CD005387, CD010793) —
  see `benchmark.md` / `benchmark_EN.md`; methods in `METHODS.md`.

[1.0.1]: https://github.com/PejaFan/metai-web/releases/tag/v1.0.1
[1.0.0]: https://doi.org/10.5281/zenodo.22851886
