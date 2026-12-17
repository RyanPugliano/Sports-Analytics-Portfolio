# Pitcher Availability Risk

**Question:** Given a pitcher's workload history and the availability of comparable pitchers, how should a club think about the durability risk of a multi-year extension?

**Answer:** Players that pitched over 200+ innings the previous season should be offered an extension, after consultation of medical professionals, since they have the highest rate of being available in the future.

*This is an illustrative case study. The subject pitcher, Marcus Steele, is a fictional player.*

## Contents
- [`memo.pdf`](memo.pdf): decision memo for a club front office
- [`notebook.ipynb`](notebook.ipynb): analysis that produces every number in the memo
- [`data/README.md`](data/README.md): data sources, schema, and how to obtain the files

## Approach
- **Outcome:** a pitcher-season counts as "available" if the pitcher threw at least 150 IP in each of the next two seasons. Any shortfall counts as unavailable, whatever the reason.
- **Cohorts:** pitcher-seasons at ages 29–33, split by prior-season workload: 150–174.99, 175–199.99, and 200+ IP. The subject pitcher (31, 217.2 IP) falls in the 200+ cohort.
- **Uncertainty:** 95% confidence intervals for each cohort's availability rate.
- **Sensitivity checks:** workload tier, availability threshold (130–170 IP), and age range (30–32 up to 27–35).
- **Period:** 2005–2017 seasons. 2018–2019 are excluded because their two-year windows overlap the shortened 2020 season.

## Key results

| Cohort (prior-season IP) | Pitcher-seasons | Unique pitchers | Availability | 95% CI |
|---|---|---|---|---|
| 200+ | 154 | 79 | 58.4% | 50.7%–66.2% |
| 175–199.99 | 125 | 95 | 32.8% | 24.6%–41.0% |
| 150–174.99 | 107 | 84 | 20.6% | 12.9%–28.2% |

- Workload tier had the largest effect (21%–58%).
- The availability threshold mattered next (49%–65% across 130–170 IP).
- Age range barely moved the result (58%–59%).
- The memo recommends guaranteeing the first two years, using team options for later years, tying incentives to workload, and consulting medical staff.

## Limitations
- Intervals are approximate because pitchers can appear more than once within a cohort.
- Pitchers whose careers ended before age 29 are excluded (survivorship).
- The data has no injury history or absence causes, so the analysis makes no medical judgment and can't explain why pitchers became unavailable.

## Reproduce
1. Install Python 3.x and the dependencies: `pip install -r requirements.txt`
2. Obtain the data as described in [`data/README.md`](data/README.md) and place the two CSVs in `data/raw/`.
3. Run the notebook from this folder:
   ```bash
   jupyter nbconvert --execute notebook.ipynb
   ```

The notebook stops with a python error message if the data files are missing.

## Notes
I used Claude to help with sanity checks and debugging. I checked outputs against the source data. This project was completed independently.
