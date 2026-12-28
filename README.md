# Spotify Artist Listener Trends: Top 10 Artists, June–August 2026

Exploratory analysis of daily Spotify listener counts for the 10 most-listened
artists, using **Python (pandas, Plotly)** for cleaning and analysis and
**Power BI** for the visuals in a stakeholder briefing deck.

![Title slide](presentation/img/slide-01.png)

## The question

> How has listener engagement evolved among Spotify's most popular artists, and
> what can an artist management team learn from recent audience trends?

The audience is a (hypothetical) artist management team: label
representatives, marketing and PR, and tour management. Sub-questions:

- Which artists have the largest audience in the period?
- Who is gaining or losing momentum?
- Who has the most stable audience, and who the most volatile?
- Who is currently above or below their own average?

Full charter: [`docs/project-charter.md`](docs/project-charter.md).

## Key findings

| # | Finding |
|---|---|
| 1 | **Bruno Mars has the largest audience** (about 132.9 M average daily listeners), followed by Justin Bieber (127.2 M) and The Weeknd (113.6 M). |
| 2 | **Popularity is not growth.** Shakira, 8th by average listeners, grew the most: **+19.4%** from first to last date. Seven of the top 10 declined. |
| 3 | **Michael Jackson declined the most** (−13.1%) and ended 7.8% below his period average. Justin Bieber (−8.9%) and Drake (−7.9%) follow. |
| 4 | **The Weeknd has the steadiest audience** (relative volatility 0.31%), followed by Rihanna (0.53%), Taylor Swift (0.70%) and Bad Bunny (0.78%). |
| 5 | **Shakira is furthest above her average** (+7.6%); Rihanna, The Weeknd and Bad Bunny are slightly above theirs. |

Full table (the figures from slide 7 as a CSV): [`results/top10_artist_statistics.csv`](results/top10_artist_statistics.csv).

| | |
|---|---|
| ![Top 10 by average listeners](presentation/img/slide-03.png) | ![Audience growth](presentation/img/slide-04.png) |
| ![Stability vs volatility](presentation/img/slide-05.png) | ![Current vs average](presentation/img/slide-06.png) |

Full deck: [PDF](presentation/Spotify_Artist_Listener_Analysis.pdf) ·
[PowerPoint](presentation/Spotify_Artist_Listener_Analysis.pptx)

## Approach

1. **Explore the dataset.** Reviewed all seven files (artists, daily listeners,
   albums, songs, artwork, weekly album charts, daily artist charts) and chose
   the two needed for the question.
2. **Join.** The daily listener file holds a bare artist ID; the artist file
   holds the full `spotify:artist:<id>` URI. Built the full URI to join names
   to daily counts.
3. **Clean.** Removed rows with no matching artist name, then removed every
   row of any artist-date pair that appeared more than once (the correct row
   could not be identified). Checked date coverage: 57 of 64 calendar days
   have data.
4. **Profile each artist.** Average, minimum, maximum, first and last value,
   standard deviation, relative volatility (% of average), growth from first
   to last date, average of the last 10 observations, and latest value vs
   average.
5. **Focus on the top 10** by average daily listeners and visualize in Plotly
   (exploration) and Power BI (final visuals and deck).

Decisions and the reasoning behind them: [`docs/analysis-log.md`](docs/analysis-log.md).

## Tools

| Tool | Used for |
|---|---|
| Python, pandas | Joining, cleaning, artist statistics |
| Plotly | Exploratory charts in the notebook |
| Jupyter | Analysis notebook |
| Power BI Desktop | Final visuals |
| PowerPoint | Stakeholder briefing deck |

## Repository structure

```
├── data/
│   └── README.md            # source, files used, data dictionary, data issues
├── notebooks/
│   └── spotify_artist_analysis.ipynb   # CSVs go in this folder (not committed)
├── results/
│   └── top10_artist_statistics.csv
├── powerbi/                 # Power BI report and notes
├── presentation/            # deck (.pptx, .pdf) and slide images
└── docs/                    # charter and analysis log
```

## Reproduce the results

```bash
git clone https://github.com/<your-username>/spotify-artist-listener-trends.git
cd spotify-artist-listener-trends
pip install pandas plotly jupyter
```

The notebook is saved with its outputs, so every step and result can be read
on GitHub without running it. To run it, download [Spotify Charts Daily Updated](https://www.kaggle.com/datasets/gonzalopezgil/spotify-charts-daily-updated)
from Kaggle, put the CSV files (names in [`data/README.md`](data/README.md)) in
the `notebooks/` folder, next to the notebook, and run it from top to bottom.
A current download covers more dates than the August 2026 version, so the
numbers will differ from the slides.

## Limitations

- **Short window.** 57 observed days (8 June to 10 August 2026), with 7 days
  missing. Growth compares one first and one last value, so a single unusual
  day at either end changes it.
- **Listener counts only.** The data has no information on releases, tours,
  campaigns or media appearances, so the analysis shows patterns, not causes.
- **Volatility includes trend.** Standard deviation also rises when an artist
  grows or declines steadily. Shakira's high volatility is mostly her steady
  growth, not day-to-day swings.
- **Duplicates matched by name.** Two different artists who share a name are
  treated as duplicates and both removed.

## What I would do differently

- **Deduplicate on artist ID, not name,** so two artists with the same name
  are not dropped together.
- **Measure growth more robustly,** for example the average of the first 7 days
  vs the last 7 days, or a trend line slope.
- **Separate trend from noise.** Measure volatility as the standard deviation
  of the daily % change, not of listener levels, so a steady grower like
  Shakira is not labelled "volatile".
- **Add event data** (release dates, tour dates) to test explanations, for
  example whether Shakira's growth follows a release.
- **Write the notebook for a reader from the start.** The notebook repeats
  the cleaning steps for the first and the updated file; a single cleaning
  function would avoid that. Two cells that failed and one that added no rows
  were removed before publishing.
- **Polish the deliverables.** Slide 7 shows the raw Power BI table with
  column names like `latest_vs_avg_pct`; a formatted table with plain labels
  and rounded figures would read better. Two Power BI titles contain typos
  ("Listneners", "Abive").

## Data source and licence

- **Data:** [Spotify Charts Daily Updated](https://www.kaggle.com/datasets/gonzalopezgil/spotify-charts-daily-updated)
  by gonzalopezgil on Kaggle, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The analysis uses the
  version downloaded in August 2026; the dataset is updated daily, so current
  downloads cover a longer period. The raw CSV files are not redistributed here.
- **Derived data:** the cleaned listener counts inside the Power BI file and
  `results/top10_artist_statistics.csv` are adapted from that dataset (cleaned,
  filtered and aggregated) and are shared under the same [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) licence.
- **Code:** the notebook is released under the [MIT License](LICENSE).

## Author

Martina Cervenakova · HR data and analytics (Python, SQL, Power BI)

Mentored portfolio project, 2026.
