# Draft Value: Trade Up, Trade Down, or Hold?

**Question:** Given its roster needs, should a general manager trade up, trade down, or keep the pick?

**Answer:** Trade down from #9 to #26 and take the 2027 second-round pick, provided a first-round EDGE rusher is projected to be available at #26. Trading down beat holding by about 6.8 value points, and trading up cost roughly 21–26.

*This is an illustrative case study. The trading partner and scenario are fictional; the analysis uses real historical draft data.*

## Contents
- [`memo.pdf`](memo.pdf): decision memo for a general manager
- [`notebook.ipynb`](notebook.ipynb): analysis that produces every number in the memo
- [`data/README.md`](data/README.md): data source, schema, and how to obtain it

## Scenario
A team holds pick #9. A rival offers pick #26 plus its 2027 second-round pick (expected around #55). The alternative is to trade up. The team has two roster gaps, QB and EDGE.

## Approach
- **Value measure:** career weighted approximate value (AV) for picks with 10+ seasons since the draft.
- **Value curve:** average value by pick, smoothed with an exponential decay fit. A 9-pick moving average serves as a robustness check.
- **Future picks:** discounted by 50% to reflect a team in a championship window.
- **Decisions compared:** hold, trade down, trade up, each measured against holding.
- **Sensitivity:** discount rate, smoothing method, and the future-pick value.

## Key results

| Decision | Value vs. holding (50% discount) |
|---|---|
| Hold | 0 |
| Trade down | about +6.8 (+3 to +7 across smoothing methods) |
| Trade up | about −21 to −26 |

- Trading down remains better than holding until future picks are discounted by about 77%, well above the 30–50% range I considered reasonable.
- The surplus is smaller under the moving-average check (about +3), so the break-even sits closer to that range.
- The numbers don't account for roster need. If no first-round EDGE is available at #26, the surplus doesn't justify the move.

## Limitations
- AV is an imperfect measure of player performance. It is based on team performance and statistics, so it can overlook good players with minimal counting stats or players on bad teams.
- The value curve ignores position, so it can't say whether a player at a position of need, like EDGE or QB, will be available at a given pick.
- Only picks with 10+ seasons since their draft are included.

## Reproduce
1. Install the dependencies: `pip install -r requirements.txt` (Tested with Python 3.13.18.)
2. Obtain the data as described in [`data/README.md`](data/README.md) and place it in `data/raw/`.
3. Run the notebook from this folder:
   ```bash
   jupyter nbconvert --execute notebook.ipynb
   ```

## Notes
I used Claude to help write the moving-average code and debug other sections. I checked outputs against the source data. This project was completed independently.
