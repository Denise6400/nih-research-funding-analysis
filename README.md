# NIH Research Funding Analysis | FY2024

**Denise Young** · Python · pandas · NumPy · Matplotlib · Jupyter

Who receives research funding, and how much of the difference between organizations comes from the number of grants they receive versus the size of each award?

This project uses [NIH RePORTER ExPORTER](https://reporter.nih.gov/exporter) data to examine funding concentration and explore how diabetes research overlaps with nutrition, prevention and remission.

## Who received the most NIH funding?

The National Institutes of Health (NIH) administered **$26.97 billion across 47,194 research project grant records** in the FY2024 analysis. The three largest recipients were universities.

| Recipient | Grant records | FY2024 funding |
| --- | ---: | ---: |
| Johns Hopkins University | 986 | $637.4 million |
| University of California, San Francisco | 959 | $634.6 million |
| Washington University | 841 | $584.5 million |

## What accounts for funding concentration?

For this comparison, the analysis expands to **all participating agencies** in ExPORTER, including NIH. Together they reported $27.47 billion in research project grants.

The top 100 recipients represented 3.94% of recipient names and received **74.28% of funding**. Grant volume accounted for most of the difference. These recipients averaged 347 grant records each, compared with 5.5 for other recipients. Their average funding per record was 12.4% higher.

Across all participating agencies, non-competing continuations accounted for 68.41% of funding. The data describe how funding accumulated across recipients. They cannot establish why agencies selected particular applications.

## Diabetes case study

The NIH-administered subset included **1,539 diabetes grant records totaling $858.6 million**. How often did these grants also address prevention, nutrition, obesity or physical activity?

| Research category | Grant records | Associated funding | Share of diabetes funding |
| --- | ---: | ---: | ---: |
| Prevention | 660 | $396.7 million | 46.21% |
| Nutrition | 620 | $360.2 million | 41.95% |
| Obesity | 493 | $277.4 million | 32.31% |
| Physical activity | 86 | $57.8 million | 6.73% |

Categories overlap. For example, 328 records covering $199.2 million fell under both nutrition and prevention.

### Did any projects test plant-based diets for type 2 diabetes remission?

Three diabetes grant records mentioned plant-based approaches. A separate keyword search flagged 46 records for remission review. Three projects met the review criteria for type 2 diabetes remission or its underlying mechanisms. Two examined bariatric surgery and one studied rodents.

**None of the 46 reviewed abstracts explicitly described testing a plant-based diet to induce type 2 diabetes remission.** Keyword searches can miss relevant studies, and 11 diabetes records lacked abstract text. The review cannot rule out other NIH-funded work on this question.

## Methods and data quality

- Excluded subprojects to reduce double counting and distinguished grant records from unique projects.
- Grouped awards by recipient name and compared grant counts, award sizes and funding shares.
- Checked institute contributions against reported award totals. Of 47,194 records, 47,191 reconciled, two lacked usable contribution data and one had an unresolved $1 million discrepancy.
- Joined projects and abstracts by application ID, verified that the join preserved the record count and searched titles, public health statements, research terms and abstracts.

Funding figures represent full award amounts. The data do not identify spending on individual research aims within each award.

## Run the analysis

1. Download the FY2024 **Projects** and **Abstracts** ZIP files from [ExPORTER](https://reporter.nih.gov/exporter).
2. Place both archives in `data/raw/` at the repository root. Keep the filenames `RePORTER_PRJ_C_FY2024.zip` and `RePORTER_PRJABS_C_FY2024.zip`.
3. From the repository root, install the dependencies and launch JupyterLab.

   ```bash
   python -m pip install jupyterlab pandas numpy matplotlib
   python -m jupyter lab
   ```

4. Open the analysis notebook in `notebooks/` and run the cells in order.

## Project status

The FY2024 analysis and diabetes case study are complete. Future work could compare geographic regions, track changes across fiscal years and examine how award sizes vary by grant type. Potential tools for that phase include SQL, Snowflake, dbt and Power BI.
