# Engineering Illness and Inefficiency: The True Cost of Urban Sprawl

**Live Report:** [View the Interactive Analysis](https://alxanderpham.github.io/urban-sprawl-data-exploration/)  
**Author:** Alex Pham

## Overview
City design is not just an aesthetic choice. It is an economic and public health system that shapes daily movement, household budgets, and physical safety.

Using R, this project compares 10 major U.S. metropolitan areas across compact, transit-oriented cities and car-dependent, sprawling metros (such as Atlanta, Dallas, and Phoenix) to measure the hidden costs of urban sprawl.

## Core Questions
* Do car-centric metros experience higher adult obesity rates?
* How strongly does public transit access correlate with pedestrian fatalities?
* Do sprawling cities offset health and safety costs with higher household income or educational attainment?

## Data Sources
* **CDC PLACES (2024):** Metropolitan adult obesity prevalence
* **Smart Growth America, *Dangerous by Design* (2024):** Pedestrian fatality rates
* **U.S. Census American Community Survey (2022):** Median household income and educational attainment
* **AllTransit:** Public transportation performance and connectivity scores

## Methods & Tech Stack
* **Data Wrangling & Statistics:** `tidyverse`, Pearson correlation analysis, and two-sample t-tests comparing compact versus sprawling metro groups
* **Visualization & Reporting:** `ggplot2`, `ggrepel`, `scales`, interactive `DT` data tables, and `rmdformats::readthedown` with foldable code blocks
* **Deployment:** Rendered with `self_contained: false` for fast loading and hosted via GitHub Pages

## Repository Structure
* `index.Rmd` (or `urban-sprawl-mini-project.Rmd`): Complete R Markdown source code, statistical tests, and visualization scripts
* `index.html` & `index_files/`: Compiled web report and external chart/CSS assets served by GitHub Pages
