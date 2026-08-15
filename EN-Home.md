# Busan Index of Multiple Deprivation (IMD) Analysis

**English** | [한국어](https://github.com/codingnanyong/busan-competition-2026/wiki/KO-Home)

This project adapts the UK Index of Multiple Deprivation (IMD) to Busan's administrative-dong level to identify multidimensional deprivation, explain its local drivers, and prioritize place-based policy interventions.

## Operating principles

- Linear issues are the unit of work.
- Every implementation starts from a `feat/<linear-id>-<slug>` branch.
- `feat/*` branches merge into `develop` only through pull requests.
- Release-ready `develop` merges into `main` only through a release pull request.
- A merge to `main` publishes a Git tag and GitHub Release from `VERSION`.
- Evidence, decisions, the data dictionary, and release changes are maintained in both Korean and English.

See the [project plan](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Project-Plan), [Linear issue map](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Linear-Issues), [Git workflow](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Git-Workflow), and [release policy](https://github.com/codingnanyong/busan-competition-2026/wiki/EN-Release-Policy).

## Target deliverables

1. Composite and domain deprivation scores for each administrative dong in Busan
2. Deprivation typology and policy priorities
3. One-page data-visualization PDF
4. Analysis report in HWPX and PDF
5. Reproducible raw/processed data and analysis code

