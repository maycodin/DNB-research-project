# Data Dictionary

## RQ1 Variables

| Variable | Original name | Description | Coding |
|---|---|---|---|
| physical_health | PH / Phusical / Current physical health issue | Physical health issues | 0 = No, 1 = Yes |
| mental_health | MH / Mental / Current mental health issue | Mental health issues | 0 = No, 1 = Yes |
| belief | Belief | Expected health deterioration | 0 = No, 1 = Yes |
| ongoing_health | Derived variable | Physical or mental health issues | 0 = No, 1 = Yes |

### Recoding

Responses were converted to lowercase and surrounding
whitespace was removed.

- Y, Yes, Yes often and Yes sometimes: 1
- N and No: 0
- Other responses: NA

### Derived Variable

ongoing_health is coded as 1 if either physical_health
or mental_health is 1, and 0 if both are 0.
Otherwise, it is coded as NA.

### Missing Data

No missing values were identified in the three recoded
variables across the 443 observations used for RQ1.

## RQ2 Variables

| Variable | Source | Description | Coding |
|---|---|---|---|
| Current.physical.health.issue | TEAM-DATA | Current physical health issue | Raw responses |
| Current.mental.health.issue | TEAM-DATA | Current mental health issue | Raw responses |

### RQ2 Data Analysis

- Physical and mental health issues were summarised using frequency tables.
- A cross-tabulation was used to examine both health issues together.
- The current analysis uses TEAM-DATA only.
- Regression analysis to adjust for other factors was planned but not completed.

## RQ3 Variables

| Variable | Source | Description | Coding |
|---|---|---|---|
| SES5 | Sample datasets | Socioeconomic status | SES categories |
| SES | POP.rds | Population socioeconomic status | SES categories |
| Gender | Sample and POP.rds | Gender | F, M, GD, PNTS (sample only) |
| Region | Sample and POP.rds | Geographical region | A–R |
| AgeBand | POP.rds | Age group | Age categories |
| Count | POP.rds | Population count for each group | Numeric |

### RQ3 Data Preparation

- Missing SES responses were excluded.
- Missing gender responses and PNTS were excluded from the gender comparison.
- Population percentages were calculated using Count.
- Regional comparisons were restricted to the nine sampled regions.
- Age was not compared because the age-band cut-offs were unknown.

## Data Sources

- A.xlsx
- B.xlsx
- P.xlsx
- SouthEast.xlsx
- TEAM-DATA CSV
- POP.rds

## Notes

- RQ1 includes all five sample datasets.
- RQ2 currently includes TEAM-DATA only.
- RQ3 currently includes A, B, P and SouthEast, compared with POP.rds.
- Further harmonisation and data quality checks may be needed.
