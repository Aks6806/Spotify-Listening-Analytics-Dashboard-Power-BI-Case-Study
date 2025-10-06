# Spotify-Listening-Analytics-Dashboard-Power-BI-Case-Study
This repository contains a Power BI solution that models raw Spotify streaming history into an analysis-ready star schema and delivers interactive insights on albums, artists, tracks, listening time, and behavior patterns. It includes data preparation logic, a semantic model with measures, and report pages for consumption.

Key features
Trend tiles for total tracks, artists, and albums with YoY deltas and weekday/weekend segmentation.

Listening Hours vs Days heatmap to reveal temporal habits by hour and weekday.

Engagement scatter that filters high‑attention tracks by average listening time and play frequency thresholds.

Album detail matrix aggregating artists, track counts, total duration, and computed average listening time per album.

Data sources
Spotify “Extended Streaming History” JSON exports (multiple files) from the account’s privacy download. Files include per‑play events with timestamps, track/artist/album identifiers, and playback duration in ms.

Data model
Fact table: StreamPlays (one row per play with timestamp, platform, shuffle/skip flags, ms played).

Dimensions: Date, Track, Album, Artist, Platform, Flags (isShuffled, isSkipped).

Relationships: Track→Album→Artist snowflake; Date is a role-playing dimension for play date; Platform as a slicer dimension.

Transformations (Power Query)
Normalize multi-file JSON to a single fact StreamPlays table; enforce types (datetime, int, bool).

Derive hour, day of week, year, month; compute SessionId via gap-of-N-min logic if sessionization is needed.

De-duplicate plays by composite key (timestamp, track, msPlayed) to avoid double-counting.

Core DAX measures
Tracks Played = COUNTROWS(StreamPlays).

Artists Played = DISTINCTCOUNT(Artist[ArtistId]).

Albums Played = DISTINCTCOUNT(Album[AlbumId]).

Total Listening Time (min) = DIVIDE(SUM(StreamPlays[msPlayed]), 60000).

Avg Listening Time per Track (min) = AVERAGEX(VALUES(Track[TrackId]), [Total Listening Time (min)]).

YoY Variants using CALCULATE with DATEADD on the Date dimension for Tracks/Artists/Albums and delta % cards.

Weekend/Weekday share via SUMX over a Boolean DayType column in Date.

Visuals
Albums, Artists, Tracks trend pages with YoY cards, donut shares for weekday vs weekend, and Top 5 bars.

Heatmap: hour on rows, weekday on columns, color by plays; right-side bar aggregates totals by hour.

Engagement scatter: X = Avg Listening Time (min), Y = Track Frequency; interactive sliders for thresholds surface outliers.

Album matrix: album name, artist count, track count, total ms, and average listening time per album.

Business questions answered
When are listening peaks across the week and day?

Which tracks show high engagement (long average time and frequent plays)?

How do the latest year’s albums, artists, and tracks compare to the previous year?

Which albums dominate total listening time and sessions?

Results highlights
13,665 tracks, 7,907 albums, and 3,835 artists modeled over the history.

Latest year: 3,508 tracks, 1,802 albums, 1,058 artists with weekend share ≈62% across entities.

Peak listening windows around late evening (20:00–23:00) and just after midnight.

Outlier tracks identified above 4‑minute average time and 30+ plays for playlist curation.
