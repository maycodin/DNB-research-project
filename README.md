# Team DNB: Conducting Research using R, team activity

Analysis of a three-part health survey (regions A, B, P, SouthEast) plus team-entered data, answering three research questions.

## Research questions
| File | Question | Owner |
|---|---|---|
| `01_load_clean.Rmd` | Load, combine and clean all data sources | Person A |
| `02_RQ1_binomial.Rmd` | RQ1: do people with ongoing health issues believe their condition will worsen while waiting? (logistic regression) | Person B |
| `03_RQ2_prevalence.Rmd` | RQ2: prevalence of health issues, adjusted for other factors | Person A |
| `04_RQ3_representative.Rmd` | RQ3: how representative is the sample of the population? | Basit |
| `data_dictionary.Rmd` | Every variable: meaning, type, allowed values, cleaning decisions | Person B |

## Data (not included in this repository)
Data files are excluded by `.gitignore` to protect participant data. To run the analysis:
1. Create a folder called `data/` in the project folder.
2. Put these files in it, with these exact names:
   - `A.xlsx`, `B.xlsx`, `P.xlsx`, `SouthEast.xlsx` (survey data)
   - `final-r dataset - Blocks data.csv` (team-entered data, 36 rows)
   - `POP.rds` (population counts by Region, Gender, AgeBand, SES)

## Requirements
- R 4.x and RStudio
- Packages: `install.packages(c("here", "openxlsx", "rmarkdown"))`

## How to run
1. Open `Final-team-activity.Rproj` (this makes `here()` find the files).
2. Knit `01_load_clean.Rmd` first. It creates `data/TEAM_clean.rds`.
3. Knit the RQ files in any order. Each produces an HTML report.

## Key decisions
- Raw data files are never edited; all cleaning is done in code.
- "No response" is treated as missing (NA), as agreed by the team.
- Region B recorded age bands (1–8) instead of ages; see the data dictionary.

## Version info
Each report ends with `sessionInfo()`, listing the R and package versions used.