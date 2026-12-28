# Analysis log

Decisions made during the analysis, in the order they came up.

## 1. Choosing the files

The Kaggle dataset has seven files. The question is about listener counts over
time, so only `artist_listeners_daily.csv` (counts) and `artists.csv` (names)
are needed. Albums, songs, artwork and chart files were reviewed and set aside.

## 2. Joining IDs to names

`artist_listeners_daily.csv` stores `artist_id` without the `spotify:artist:`
prefix used everywhere else. I built `full_artist_uri` by adding the prefix,
then left-joined to `artists.csv`.

## 3. Missing names

About 16,000 daily rows had no matching artist. Without a name they cannot be
reported, so they were removed.

## 4. Duplicate artist-date rows

Some artist names appear twice on the same date with different counts. There
was no way to tell which value is correct or whether one already includes the
other. Adding them would inflate the count; keeping one would be a guess. I
removed **all** rows of each duplicated pair.

*Later note:* matching on name means two different artists who share a name
are also removed. Matching on `artist_id` would be more precise.

## 5. Extending the period

The first pass used a file covering 8 June to 13 July 2026 (35 dates). When
the dataset was updated to 10 August, I repeated the same cleaning steps on the
new file. I checked whether a missing date (3 July) could be filled from the
first file, but it was missing there too.

## 6. Date gaps

64 calendar days, 57 with data. Missing: 3 July, 21 July, 4, 5, 6, 8 and 9
August. Gaps were left as they are; no values were filled in. "Last 10 days"
therefore means the last 10 **observations**, which cover a longer calendar span.

## 7. Metrics

- **Growth** = last value minus first value, as a % of the first value.
- **Volatility** = standard deviation of daily listeners.
- **Relative volatility** = volatility as a % of average listeners, so artists
  of different sizes can be compared.
- **Latest vs average** = last value minus the period average, absolute and %.

## 8. Focus on the top 10

The full table covers 25,487 artists. The analysis focuses on the 10 artists
with the highest average listeners. (The fastest growers across all artists
are small artists, for example Fat Papi going from about 0.8 M to 8.4 M
listeners.)

## 9. Visuals

Plotly was used to explore trends in the notebook (raw counts, indexed to
first day = 100, and change from first day). Final visuals were built in Power
BI from the exported cleaned data and artist statistics, then placed in a
9-slide deck.
