# R Statistics & Data Visualization

A collection of statistics and data visualization exercises and a final project, developed in R using base R, `dplyr`, and `ggplot2`.

## Context

These projects were developed as coursework for a Statistics / Data Visualization course. They progress from foundational statistics concepts to a full exploratory analysis, showing how core R skills build up toward a complete project.

## 📂 Contents

### `Proyecto-final-Fany-Baltodano` — Final Project (main piece)
Exploratory statistical analysis of the `mtcars` dataset (vehicle performance data).
- Dataset structure: observations and variable count
- Variable classification: continuous numeric, discrete numeric, and coded categorical
- Basic data visualization
- Discussion of what business/engineering decisions the analysis could inform

### `Laboratorio-1` — Descriptive Statistics
- Creating data frames in R
- Summary statistics (`summary()`, mean, median, standard deviation)
- Frequency tables
- Basic histograms and scatter plots

### `Laboratorio-2` — Data Visualization with ggplot2
- Data wrangling with `dplyr`
- Histograms with `ggplot2` on the Star Wars characters dataset
- Interpreting distribution shape and outliers

### `Laboratorio-3` — Sampling Techniques
- Sample size calculation for a given confidence level and margin of error
- Simple random sampling
- Systematic sampling
- Convenience sampling
- Boxplots for comparing sample distributions
- Dataset: `palmerpenguins`

## 🛠️ Technologies and Libraries

- **R**
- `dplyr` — data manipulation
- `ggplot2` — data visualization
- `palmerpenguins`, Star Wars dataset (`dplyr::starwars`), `mtcars` — datasets used across exercises

## 📁 Repository Structure

```
r-statistics-data-visualization/
│
├── Proyecto-final-Fany-Baltodano.Rmd    # Final project source code
├── Proyecto-final-Fany-Baltodano.html   # Final project rendered report
├── Laboratorio-1.Rmd                    # Lab 1 source code
├── Laboratorio-1.html                   # Lab 1 rendered report
├── Laboratorio-2.Rmd                    # Lab 2 source code
├── Laboratorio-2.html                   # Lab 2 rendered report
├── Laboratorio-3.Rmd                    # Lab 3 source code
├── Laboratorio-3.html                   # Lab 3 rendered report
└── README.md                            # This file
```

> **Note:** the `.html` files are the final rendered reports (open them directly in any browser to view the full analysis with charts). The `.Rmd` files contain the underlying R Markdown source code and can be reopened/edited in RStudio.
>
> All text, headers, code, and comments are in English. The chart **images** themselves were generated in the original run and were not re-rendered, so a few in-chart titles/axis labels may still appear in Spanish. To get fully English charts, open the `.Rmd` files in RStudio and click **Knit** — this re-runs the code and regenerates the HTML with English chart labels.

## 🚀 How to Run

```r
install.packages(c("dplyr", "ggplot2", "palmerpenguins"))
rmarkdown::render("Proyecto-final-Fany-Baltodano.Rmd")
```

Or simply open any `.html` file in a browser to view the report directly — no installation needed.

## 👥 Authorship

Individual coursework developed for a Statistics / Data Visualization course.
