# Sports Analytics Portfolio

Decision memos and reproducible Python notebooks on draft value, pitcher availability risk, and baseball expected wins, written for front-office stakeholders.

I'm Ryan Pugliano, an MSBA student at Fairfield University who has a passion for sports analytics. Each project below starts from a decision a team might face, answers it with data, and states plainly what the analysis can and can't tell us.

## Projects

| Project | Question | Methods | Links |
|---|---|---|---|
| [**Pitcher Availability Risk**](01-pitcher-availability-risk/) | Given the pitcher's workload history and the historical availability patterns of comparable pitchers, how should the club think about the durability risk of a multi-year extension? | Cohort base rates, confidence intervals, sensitivity analysis | [Memo](01-pitcher-availability-risk/memo.pdf) · [Notebook](01-pitcher-availability-risk/notebook.ipynb) |
| [**Draft Value**](02-draft-value/) | Given the roster position, should the GM trade up, trade down, or keep the pick?  | Smoothing curve, exponential decay | [Memo](02-draft-value/memo.pdf) · [Notebook](02-draft-value/notebook.ipynb) |
| [**Expected Wins**](03-expected-wins/) | Based on last year's record, should ownership expect a better or worse season? | Pythagorean framework, linear regression | [Memo](03-expected-wins/memo.pdf) · [Notebook](03-expected-wins/notebook.ipynb) |

## Highlights

- **Pitcher availability:** about 58% of comparable pitchers (95% CI 51–66%) met a 150 IP bar in both of the next two seasons. The result was most sensitive to workload tier and availability threshold, and barely changed with age range.
- **Draft value:** the value to trade down holds as more valuable unless future picks are discounted by 77%
- **Expected wins:** Similar teams averaged 1.25 fewer wins than their expected wins the previous season

## Skills demonstrated

- Python: pandas, NumPy, matplotlib, SciPy
- Statistical analysis: confidence intervals, sensitivity testing
- Analytical writing: decision memos that lead with the answer and state limitations
- Reproducible work: documented data sources, pinned dependencies, notebooks that run top to bottom

## Repository layout

```
├── 01-pitcher-availability-risk/
├── 02-draft-value/
├── 03-expected-wins/
└── README.md
```

Each project folder contains its own README (question, approach, results, limitations, reproduction steps), a memo, a notebook, a `requirements.txt`, and a `data/` folder.

## Reproducing the work

Each project is self-contained. From a project folder:

```bash
pip install -r requirements.txt
jupyter nbconvert --execute notebook.ipynb
```

Data is described, not included. See each project's `data/README.md` for sources, schemas, and how to obtain it.

## Data and licensing

Source data from third-party databases is not included in this repository. The one data file that is included is the fictional subject pitcher in the availability project. Each project's `data/README.md` lists the original source, access date, expected files, and schema.

- **Code:** MIT License (see `LICENSE`).
- **Memos and figures:** © Ryan Pugliano, all rights reserved.
- **Baseball data:** Lahman Baseball Database (Sean Lahman / SABR).
- **Draft data:** public NFL draft data via nflverse (based on Pro-Football-Reference).
- **Subject pitcher:** a fictional composite created by the course instructor, not real player data.

The subject pitcher in the availability case and the trading partner in the draft case are fictional, though both analyses use real historical data. The expected-wins case analyzes real public statistics of the St. Louis Cardinals as a student exercise and is not affiliated with or endorsed by any club.

## Notes

I used Claude to help with sanity checks and debugging, and to draft documentation. I verified all outputs with additional questioning with Claude and against the source data. These projects were completed independently.

## Contact

[LinkedIn](https://www.linkedin.com/in/ryan-pugliano/)
