# Project charter: Spotify Artist Listener Trend Analysis

## Background

This project analyzes daily Spotify listener data for leading artists to find
patterns in popularity, audience growth and listener stability. It takes the
view of a hypothetical **artist management team**: artist representatives,
record label stakeholders, marketing specialists, touring managers and the
artist.

## Main question

How has listener engagement evolved among Spotify's most popular artists, and
what insights can artist management teams draw from recent audience trends?

### Sub-questions

- Which artists have the highest average listener counts in the observed period?
- Which artists are currently above or below their historical average?
- Which artists have the most stable listener bases, and which the most volatile?

## Data

- Files: `artists.csv`, `artist_listeners_daily.csv` (updated version)
- Period: 8 June to 10 August 2026, 57 observed dates after cleaning
- Derived: cleaned listener data and artist statistics

## Data preparation

- Removed records with missing artist names
- Removed duplicate artist-date observations
- Removed non-essential columns
- Verified date consistency and coverage
- Calculated artist-level metrics: averages, volatility, growth, recent performance

## Planned outputs

**Table:** top 10 artists with average listeners, standard deviation, minimum,
maximum, latest value, average of the last 10 days, and latest vs average
(absolute and %).

**Charts:** top 10 by average listeners; growth %; relative volatility; current
performance vs average; listener trends for the top 10.

**Written analysis:** popularity, growth and decline, stable vs volatile
audiences, current performance vs average, possible explanations.

## Why it matters

Management teams monitor audience engagement to judge commercial performance,
assess marketing activity, and spot growth opportunities. Insights can support
decisions on marketing spend, promotion, touring, audience retention and artist
development.

Listener trends can be driven by tours, releases, media appearances and
campaigns, but the dataset has none of this information. The analysis
therefore identifies patterns, not causes.
