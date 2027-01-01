# Which districts should a payments company visit first?

A payments company has a limited field sales team and more than 700 districts. This project ranks districts for signing up new merchants, using public data.

**MBA group project, Business Analytics, IIM Jammu (Term II).**

## What we did
1. Combined PhonePe Pulse, NFHS-5, Census 2011 and RBI income data into a panel of 636 districts.
2. Grouped similar districts into six types (k-means clustering).
3. Studied what goes with higher spend per user (regression).
4. Tried to predict next year's fastest-growing districts, testing on later periods.
5. Ranked districts into *Go now*, *Nurture* and *Watch*, with an interactive dashboard.

## What we found
- The state a district is in explains a large part of spend per user.
- **The machine learning models did not beat a simple rule** (rank by recent growth): ROC-AUC 0.54-0.67 against 0.68-0.69.
- 49 districts came out as *Go now*, 54 as *Nurture* and 533 as *Watch*.

## Limits
Revenue, cost and staffing figures are placeholder assumptions. PhonePe data describes one company's network, not the whole market. Census 2011 is old. Findings are associations, not causes.

## Run it
`pip install -r requirements.txt`, then open `district_prioritisation.ipynb` and run all cells. Open `dashboard.html` in a browser for the dashboard.

## Data credits
- [PhonePe Pulse](https://github.com/PhonePe/pulse), CDLA-Permissive-2.0
- NFHS-5 (2019-21) district factsheets, through a third-party CSV
- Census 2011, through the `indiaset/census-2011` dataset on Hugging Face
- RBI Handbook of Statistics on Indian States

The data files keep their original owners' terms. AI assistance (Claude) was used for code and analysis.
