# Data

## Source

Kaggle: [Spotify Charts Daily Updated](https://www.kaggle.com/datasets/gonzalopezgil/spotify-charts-daily-updated) by gonzalopezgil, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Daily Spotify listener counts for artists with
at least about 500,000 listeners, plus artist, album, song and chart tables.
This analysis uses the version downloaded in August 2026 (data to 10 August
2026). The dataset paused around then and is now updated daily again.

The raw files are **not stored in this repository** because of their size. To
run the notebook, download the dataset and place the CSV files in the
`notebooks/` folder, next to the notebook.

## Files used

| File | Rows | Purpose |
|---|---|---|
| `artists.csv` | one per artist | Artist name for each Spotify URI |
| `artist_listeners_daily.csv` | about 881,000 | First pass: daily listeners, 8 June to 13 July 2026 |
| `artist_listeners_daily_0816.csv` | about 1.43 million | Updated daily listeners, 8 June to 10 August 2026 (the dataset's later version of `artist_listeners_daily.csv`, saved under a new name) |

The findings use the updated file.

The notebook also loads `albums.csv`, `songs.csv`, `artwork.csv`,
`charts_albums_weekly.csv` and `charts_artists_daily.csv` to review them; they
are not used in the analysis.

## Data dictionary (columns used)

**artist_listeners_daily.csv**

| Column | Description |
|---|---|
| `artist_id` | Spotify artist ID without the `spotify:artist:` prefix |
| `date` | Observation date (YYYY-MM-DD) |
| `listeners` | Spotify listener count for the artist on that date |

**artists.csv**

| Column | Description |
|---|---|
| `artist_uri` | Full Spotify URI, `spotify:artist:<id>` |
| `artist_name` | Artist name |

Join: `'spotify:artist:' + artist_id` = `artist_uri`.

## Data issues found

| Issue | Count (updated file) | Handling |
|---|---|---|
| Daily rows whose artist ID has no match in `artists.csv` | 16,380 rows with no name | Removed |
| Same artist name twice on the same date | see notebook output | All rows of each duplicated pair removed |
| Calendar days with no data | 7 (3 Jul, 21 Jul, 4–6 Aug, 8–9 Aug) | Left as gaps; 57 observed days |
| Artists with only one observation | many small artists | No volatility possible; does not affect the top 10 |

After cleaning: 1,400,793 rows, 25,487 artists, 57 dates.

## Outputs (not committed)

Running the notebook writes `spotify_clean_data.csv`, `artist_statistics.csv`
and `artist_statistics.xlsx` next to the notebook. The two CSV files feed the
Power BI report.
