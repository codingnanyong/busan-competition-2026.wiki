# Busan Index of Multiple Deprivation (IMD) Analysis

**English** | [한국어](https://github.com/codingnanyong/busan-competition-2026/wiki/KO-Home)

This project adapts the UK Index of Multiple Deprivation (IMD) to Busan's administrative-dong level to identify multidimensional deprivation, explain its local drivers, and prioritize place-based policy interventions.

## Operating principles

- One-to-one mirrored Linear/GitHub issue pairs are the unit of work.
- Every implementation starts from a `feat/<linear-id>-<slug>` branch.
- `feat/*` branches merge into `develop` only through pull requests.
- Release-ready `develop` merges into `main` only through a release pull request.
- A merge to `main` publishes a Git tag and GitHub Release from `VERSION`.
- Evidence, decisions, the data dictionary, and release changes are maintained in both Korean and English.

See the [project plan](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Project-Plan), [competition submission requirements and official template](https://github.com/codingnanyong/busan-competition-2026/blob/f90d7883a92a41d0668d42badcbe5ca7856e5669/docs/eng/COMPETITION_REQUIREMENTS.md), [Docker-based analysis environment](https://github.com/codingnanyong/busan-competition-2026/blob/f90d7883a92a41d0668d42badcbe5ca7856e5669/docs/eng/DEVELOPMENT_ENVIRONMENT.md), [macOS setup](https://github.com/codingnanyong/busan-competition-2026/blob/f90d7883a92a41d0668d42badcbe5ca7856e5669/docs/kor/MACOS_SETUP.md), [project structure](https://github.com/codingnanyong/busan-competition-2026/blob/f90d7883a92a41d0668d42badcbe5ca7856e5669/docs/eng/PROJECT_STRUCTURE.md), and [Linear/GitHub issue map](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Linear-Issues). Current feasibility and future expansion requirements are maintained in the [data availability matrix](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Data-Availability) and [B-IMD expansion model](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Expansion-Model); candidate decisions are documented in the [2025 EDA](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-EDA-2025), normalization and domain scoring in the [2025 domain-score method](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Domain-Scores-2025), composite scores, ranks, and deciles in the [2025 B-IMD composite method](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Composite-Index-2025), result stability in the [2025 sensitivity analysis](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Sensitivity-Analysis-2025), priority-area drivers in the [2025 contribution analysis](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Priority-Areas-2025), the typology decision in the [2025 clustering review](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Cluster-Analysis-2025), ambient-air double burden in the [2025 environmental overlay](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Environmental-Overlay-2025), action candidates in the [2025 policy-priority matrix](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Policy-Matrix-2025), the submission visual draft in the [2025 one-page infographic](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Infographic-2025), the contest-archive draft in the [2025 submission draft](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Submission-Draft-2025), and the package review in the [2025 reproducibility review](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Reproducibility-QA-2025).

Evidence and row-level confidence for three major and eight child policy categories, including
estimated, proxy, and interpolated inputs, are maintained in the
[2025 category assessment](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Category-Assessment-2025).

## Target deliverables

1. Composite and domain deprivation scores for each administrative dong in Busan
2. Deprivation typology and policy priorities
3. One-page data-visualization PDF
4. Analysis report in HWPX and PDF
5. Reproducible raw/processed data and analysis code
6. A documented open-data boundary and institutional data-request roadmap

## Analytical status

B-IMD is an experimental composite for exploring relative living-condition deprivation across Busan administrative dongs. It is not an official statistic, an individual deprivation assessment, or a statutory funding formula. Results disclose direct and proxy measures and data confidence.

## Contributing and license

Code and project documentation are under the [MIT License](https://github.com/codingnanyong/busan-competition-2026/blob/f90d7883a92a41d0668d42badcbe5ca7856e5669/LICENSE). Source open-data
terms stay with their providers. See [CONTRIBUTING.md](https://github.com/codingnanyong/busan-competition-2026/blob/f90d7883a92a41d0668d42badcbe5ca7856e5669/CONTRIBUTING.md),
[CODE_OF_CONDUCT.md](https://github.com/codingnanyong/busan-competition-2026/blob/f90d7883a92a41d0668d42badcbe5ca7856e5669/CODE_OF_CONDUCT.md), and [SECURITY.md](https://github.com/codingnanyong/busan-competition-2026/blob/f90d7883a92a41d0668d42badcbe5ca7856e5669/SECURITY.md).
