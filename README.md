# Does Spring Forward Make America's Roads Deadlier?

**Author:** Bryce Crawford

This project tests whether the spring daylight saving time (DST) transition increases fatal traffic crashes in the United States. It compares the four weeks before and after each spring clock change from 2000 to 2024, both nationally and in a difference-in-differences design that uses Arizona and Hawaii (which do not observe DST) as a comparison group.

The finished write-up is `DoesSpringForwardMakesRoadsDeadlier.pdf`. All results in it can be reproduced with `Blog_Post_Markdown.Rmd`.

## Repository contents

| File | Description |
|---|---|
| `Blog_Post_Markdown.Rmd` | All code: data cleaning, models, and figures |
| `DoesSpringForwardMakesRoadsDeadlier.pdf` | The final paper |
| `README.md` | This file |

The raw FARS data is **not** included because of its size. Follow the steps below to download it.

## Data

All data come from the **Fatality Analysis Reporting System (FARS)**, a census of every fatal motor vehicle crash on U.S. public roads, published by the National Highway Traffic Safety Administration (NHTSA).

- **Source:** <https://www.nhtsa.gov/file-downloads?p=nhtsa/downloads/FARS/>
- **Years:** 2000–2024
- **Files used from each year:** `accident.csv` (one row per crash) and `person.csv` (one row per person, used to identify police-reported driver alcohol and drug involvement)
- **Note:** The 2024 file is NHTSA's preliminary Annual Report File and may be revised in later releases. All other years are final. Data were downloaded in November 2026.

### Downloading the data

1. Go to the FARS download page above.
2. For each year from 2000 to 2024, open the year's folder, then `National`, and download `FARSYYYYNationalCSV.zip` (e.g. `FARS2019NationalCSV.zip`).
3. Create a folder called `Data` inside the project folder, and unzip each file into it so each year has its own folder named `FARSYYYYNationalCSV`.

The folder names matter: the code reads the year from the folder name.

```
Blog_Post_Markdown.Rmd
Data/
  FARS2000NationalCSV/
  FARS2001NationalCSV/
  ...
  FARS2024NationalCSV/
```

## Software

- **R** (4.3 or later) and **RStudio**
- **R packages:** `pacman`, `tidyverse`, `lubridate`, `fixest`, `timeDate`, `fpp3`. The code loads packages with `pacman::p_load()`, which installs any that are missing. Install `pacman` first with `install.packages("pacman")`.

## How to replicate

1. Download the data as described above.
2. Open `Blog_Post_Markdown.Rmd` in RStudio, set the working directory to the project folder (**Session → Set Working Directory → To Source File Location**), and choose **Run → Run All**.

This cleans the raw data, estimates every model in the paper, and produces the figures. Reading 25 years of files takes several minutes. It also saves the cleaned daily datasets to `Data/clean/`.

**Matching the output to the paper:**

| Paper | Code object |
|---|---|
| Table 1, columns 1–2 | `m_nat1`, `m_nat2` |
| Table 2, columns 1–3 | `m_did1`, `m_did2`, `m_did3` |
| Figure 3 (event study) | `iplot` |

The coefficients printed by `etable()` match the paper's tables exactly. The significance stars differ only in labeling: `etable()` in the console uses \* p<0.05, \*\* p<0.01, \*\*\* p<0.001, while the paper uses the economics convention \* p<0.10, \*\* p<0.05, \*\*\* p<0.01. The paper's tables also omit the coefficients on the trend and holiday controls, which are noted below each table.

## Main sample restrictions

- Crashes in which police reported that a driver had been drinking or using drugs are excluded.
- Crashes are counted per day, nationally and for each state, with zero-crash days included.
- The analysis window is 28 days before through 27 days after each year's spring transition (the first Sunday in April before 2007, and the second Sunday in March from 2007 on).
- Arizona and Hawaii are excluded from the national analysis and used as the comparison group in the state analysis.
- Indiana is excluded before 2006, when most of the state did not observe DST.
- Standard errors are heteroskedasticity-robust for the national models and clustered by state-year for the state models.