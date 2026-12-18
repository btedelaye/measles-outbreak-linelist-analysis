# Measles Outbreak Line-List Analysis (R)

An R workflow that turns a measles outbreak line list into the key outputs used in outbreak response: an epidemic curve, attack rates and case fatality ratios by district, vaccination status by age group, and a short summary report with public health recommendations.

> ⚠️ **All data in this repository are synthetic (simulated).** They do not describe any real outbreak, place or person.

## What it produces

| Output | Description |
|---|---|
| `outputs/epidemic_curve.png` | Weekly cases by rash onset, by classification |
| `outputs/vaccination_by_age.png` | Vaccination status of cases by age group |
| `outputs/district_summary.csv` | Cases, deaths, attack rate per 100,000, CFR and zero-dose share by district |
| `outputs/summary_report.md` | Key figures and recommended actions |

![Epidemic curve](outputs/epidemic_curve.png)
![Vaccination by age](outputs/vaccination_by_age.png)

## How to run

```r
install.packages(c("readr", "dplyr", "tidyr", "ggplot2"))
```

From the project folder:

```bash
Rscript R/generate_synthetic_data.R   # optional: recreate the demo data
Rscript R/analysis.R                  # run the analysis
```

To use your own data, fill in `templates/measles_linelist_template.csv` following `templates/data_dictionary.md`, save it as `data/measles_linelist_synthetic.csv`, and update `data/district_population_synthetic.csv` with your district populations.

## Project structure

```
├── data/        synthetic line list and district populations
├── R/           data generator and analysis script
├── templates/   blank line-list template and data dictionary
└── outputs/     charts, tables and summary report
```

## Author

**Bizuayhu Shimekaw Tedelaye**, MPH. Public health epidemiologist working on disease surveillance, outbreak response and health emergency preparedness.

## License

MIT
