# NYC Pulse

A one-page dashboard of New York City's 311 service requests from the last seven days. I built it to show real data work: a live API call, aggregation done in the browser, and charts drawn by hand, no chart library involved.

Open `index.html` and that's the whole product. One file, nothing to install.

## What it shows

- Total 311 requests citywide over the last 7 days
- The busiest borough and the top complaint type, each with its share of the total
- Day-over-day change (yesterday versus the day before, so a half-finished "today" never gets compared against a full day)
- The 8 most common complaint types, as a bar chart
- The 5-borough split, as a proportional bar plus a legend
- Requests per day for the last 7 days, as a line and area chart, with the most recent day emphasized
- One line of automatically generated insight: which borough leads the city in noise complaints this week

Every number and every sentence under a chart is computed from whatever data loaded, live or sample. None of it is typed in by hand.

## Data source

[NYC Open Data's 311 Service Requests dataset](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9), queried live through its Socrata API. The page runs three small aggregate queries against `created_date` covering the last 7 days:

1. A total count for the window.
2. Complaint type and borough, grouped together and counted, in one query. That single grouped result gets summed three different ways in JavaScript: by complaint type (the bar chart), by borough (the borough chart), and by borough for just the noise-related complaint types (the insight line).
3. Requests grouped by calendar day, for the trend chart.

No raw rows get downloaded, Socrata does the counting server-side. No app token is used since this is light, occasional traffic; the code has a comment showing where one would go if this ran on a schedule instead.

One real thing I learned building this: NYC Open Data doesn't publish same-day records instantly. The most recent day or two in the live feed can be thin or missing entirely. The page checks whether its most recent data point is actually today before it says so. If the feed's still catching up, it says that instead of guessing.

## How the charts are drawn

Everything is `<canvas>`, plain 2D drawing calls, no library. Each chart:

- Sizes its canvas backing store to the element's real pixel size times `devicePixelRatio`, so it stays sharp on high-DPI screens instead of blurring.
- Draws its own gridlines, axis labels, bars, and points with plain `fillRect`/`arc`/`lineTo` calls (there's a small hand-rolled `roundRect` helper for the rounded bar ends, since not every engine has it built in).
- Recomputes and redraws on window resize, debounced by 150ms so it doesn't redraw on every pixel while you drag.
- Skips its entrance animation if you have reduced motion turned on at the OS level.

Every chart also has an `aria-label` describing what it shows, and a normal HTML `<table>` with the same numbers sitting right next to it, visually hidden but fully readable by a screen reader. The canvas isn't the only way to get the data.

## What happens when the fetch fails

If the live request fails for any reason (offline, blocked, rate-limited, a bad response), the page falls back to a built-in sample dataset shaped exactly like the real thing, and still renders every stat, chart, and takeaway sentence. Nothing goes blank.

The chip in the top right always tells you which one you're looking at: "live data, fetched HH:MM" or "sample data, live fetch unavailable." It never claims to be live when it isn't.

I tested both paths directly: the live path against the real API, and the fallback path by pointing the fetch at a domain that doesn't exist and confirming the page still renders completely with the sample numbers and the correct chip.

## Design

The direction is a transit map: a cool white paper background, near-black ink text, and a 5-color line palette, one hue per borough, chosen and checked for color-vision-deficiency separation rather than picked by eye. The bar and line charts that aren't borough-specific use one dedicated dark slate accent instead, kept apart from the borough colors on purpose, so it never gets misread as a sixth borough. All of it is named in a CSS custom-property block at the top of the stylesheet.

## How to run it

Double-click `index.html`, or open it in any browser. That's it.

If your browser blocks the live fetch when opening a file directly from disk (some do, as a security default), the page just falls back to sample data automatically, no error, no blank screen. To see the live path for sure, serve the folder with anything simple, for example:

```
cd nyc-pulse
python -m http.server 8000
```

and open `http://localhost:8000`.

## Files

- `index.html`: the whole dashboard, HTML, CSS, and JavaScript in one file
- `README.md`: this file

## Known limitations

- The "last 7 days" cutoff is computed from the viewer's own system clock, not NYC time specifically. For most viewers on the US East Coast this doesn't matter; for anyone far off in another time zone, the exact cutoff hour could shift by a few hours.
- As noted above, the live feed can lag by a day or two on its most recent entries. The page never hides this, but it does mean the last point or two on the trend chart is sometimes lower than the surrounding days simply because the data isn't fully in yet, not because requests actually dropped.
- No auto-refresh. The page fetches once on load. Reload it for a newer snapshot.

Built by Don Florencio with AI agents.
