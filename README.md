# MYH7 variant characterisation in hypertrophic cardiomyopathy
An exploratory, descriptive analysis of expert panel reviewed ClinVar variant records associated with hypertrophic cardiomyopathy, using Python, Pandas, SQLite and Matplotlib.
## Dataset
ClinVar export downloaded 30 October 2026. Initial records: 157, HCM specific records retained- 137.
## Main findings
Germline classifications: benign 47, likely benign 6, uncertain significance 39, likely pathogenic 18 and pathogenic 27. Single nucleotide variants: 131/137. Missense consequence annotations: 89. Eligible VUS amino acid substitutions: 34, of which 22 changed broad biochemical group.
## Explore the project

Start with the `report/` folder for the complete scientific report and `notebooks/` for the Python analysis.

The `docs/stages/` folder provides a stage-by-stage explanation of the computational workflow, while `sql/` contains the database queries and `figures/` contains the five final visualisations.

For readers who want to understand the biological background, `docs/genetics_background.md` provides introductory notes on ClinVar, MYH7, MHRT, genetic variants and their clinical classifications.
## Interpretation
The findings are descriptive and do not independently determine pathogenicity or reclassify VUS.
## Data and code availability
The source data, notebook, SQL queries and figures are included in this repository when uploaded. Source: NCBI ClinVar.
## AI assistance
AI assistance was used for learning, code explanation and manuscript editing. The computational findings and interpretation should be checked against the accompanying source data and notebook.

