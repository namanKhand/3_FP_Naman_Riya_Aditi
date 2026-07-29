# COVID-19 Case Analysis

Team final project for STAT 184, analysing the COVID-19 case and death dataset published by *The New York Times*. The goal is to practise a full data-science workflow in R: sourcing raw public data, reshaping it into tidy form, visualising it, and drawing conclusions we can defend.

**Status:** scaffolding stage. This repository currently holds the project setup (linting rules and citation styles) and the assignment brief. The R Markdown analysis has not been committed yet.

## Questions we set out to answer

How did the shape of the case curve differ between states, and how closely did death counts track cases over time? Which counties saw the sharpest per-capita spikes, and when? And do rolling averages tell a materially different story than raw daily counts?

## Data source

All data comes from the [NYT COVID-19 data repository](https://github.com/nytimes/covid-19-data), which publishes cumulative case and death counts at the US, state, and county level. The dataset is released by The New York Times under its own terms; we use it here for coursework only and claim no ownership of it.

## Repository structure

| Path | Purpose |
| --- | --- |
| `Project_Guidelines.md` | The assignment brief and grading criteria |
| `.lintr` | Lint configuration enforcing a consistent R style |
| `apa7.csl`, `MLA9.csl` | Citation style definitions for the written report |
| `README.md` | This file |

## Tooling

R, R Markdown, and the tidyverse (`dplyr`, `tidyr`, `ggplot2`, `readr`).

## Authors

Naman, Riya, and Aditi. Open an issue on this repository with any questions about the project.
