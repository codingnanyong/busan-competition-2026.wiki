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

See the [project plan](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Project-Plan), [competition submission requirements and official template](https://github.com/codingnanyong/busan-competition-2026/blob/b60c0e93e3bb029691792c44916938acd7be4893/docs/en/COMPETITION_REQUIREMENTS.md), [Docker-based analysis environment](https://github.com/codingnanyong/busan-competition-2026/blob/b60c0e93e3bb029691792c44916938acd7be4893/docs/en/DEVELOPMENT_ENVIRONMENT.md), [macOS setup](https://github.com/codingnanyong/busan-competition-2026/blob/b60c0e93e3bb029691792c44916938acd7be4893/docs/MACOS_SETUP.md), [project structure](https://github.com/codingnanyong/busan-competition-2026/blob/b60c0e93e3bb029691792c44916938acd7be4893/docs/PROJECT_STRUCTURE.md), and [Linear/GitHub issue map](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Linear-Issues). Current feasibility and future expansion requirements are maintained in the [data availability matrix](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Data-Availability) and [B-IMD expansion model](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Expansion-Model); candidate decisions are documented in the [2025 EDA](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-EDA-2025), normalization and domain scoring in the [2025 domain-score method](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Domain-Scores-2025), composite scores, ranks, and deciles in the [2025 B-IMD composite method](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Composite-Index-2025), result stability in the [2025 sensitivity analysis](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Sensitivity-Analysis-2025), and priority-area drivers in the [2025 contribution analysis](https://github.com/codingnanyong/busan-competition-2026/blob/b60c0e93e3bb029691792c44916938acd7be4893/docs/en/methodology/PRIORITY_AREAS_2025.md).

## Target deliverables

1. Composite and domain deprivation scores for each administrative dong in Busan
2. Deprivation typology and policy priorities
3. One-page data-visualization PDF
4. Analysis report in HWPX and PDF
5. Reproducible raw/processed data and analysis code
6. A documented open-data boundary and institutional data-request roadmap

## Analytical status

B-IMD is an experimental composite for exploring relative living-condition deprivation across Busan administrative dongs. It is not an official statistic, an individual deprivation assessment, or a statutory funding formula. Results disclose direct and proxy measures and data confidence.
