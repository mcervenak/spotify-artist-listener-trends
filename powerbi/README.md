# Power BI report

`Spotify_Listener_Analysis.pbix` was built in Power BI Desktop from the two
files the notebook writes to the `notebooks/` folder.

## Tables

| Table | Source file | Content |
|---|---|---|
| `Artist_stats` | `artist_statistics.csv` | One row per artist with all metrics |
| `Spotify_Clean_Data` | `spotify_clean_data.csv` | Cleaned daily listeners (date, artist, listeners) |

## Report pages

| Page | Visuals |
|---|---|
| Top 10 Artists | Top 10 profile table; top 10 by average listeners (bar) |
| Listener Trend Chart | Daily listeners per artist (line) |
| Stability | Relative volatility in % (column) |
| Growth | Growth table; audience growth in % (bar) |
| Above/Below Historical AVG | Latest listeners vs period average in % (column) |
| Executive Summary | Summary page |

## Opening the file

The file points to CSV files in a local folder. To refresh it on another
computer, run the notebook first, then go to **Transform data > Data source
settings > Change Source** and point each table to the matching file in
`notebooks/`.
