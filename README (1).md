# SMM Analytics Toolkit — v2.0

A lightweight, open-source browser dashboard for social media content planning and performance analysis. Designed for independent creators, freelance SMM specialists and small businesses.

**Live demo:** https://zurabekovazebo.github.io/smm-analytics-toolkit/

## What is included

- Content calendar with month navigation, individual day selection and planned/published posts.
- Content library with editable notes, search and platform/status filters.
- Analytics dashboard with period and platform filters, reach, attributed follows, interactions, engagement rate and time-series charts.
- Rule-based insights explaining the next useful action based on recorded metrics and sample size.
- English, Russian and Uzbek (Latin) interface.
- CSV export of filtered or all posts, plus JSON backup and restore.
- Responsive interface, keyboard-accessible controls and local browser storage.

## Getting started

Open the live demo or download `index.html` and open it in a modern browser. No build step, external libraries, API keys or account are required. For a local HTTP server:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser.

1. Add a planned post in the calendar.
2. After publication, edit the post and enter metrics from the relevant social media platform.
3. Use the dashboard to compare periods and formats.
4. Back up data through Data & settings. CSV is for spreadsheet analysis; JSON is for restoring the app.

Existing v1 data is read from the same browser storage key. V1 posts receive an empty notes field by default. Data from a different URL, browser or browser profile must be transferred manually.

## Metric definitions

- Interactions = likes + comments + saves + shares.
- Engagement rate by reach = interactions / reach × 100. Dashboard ER uses aggregated interactions divided by aggregated reach, not the mean of individual rates. Zero reach yields an unavailable ER.
- Total post reach is a sum, not a deduplicated audience. Attributed follows are entered manually (not the total follower count).
- Dashboard excludes planned posts and future dates. Weekly or monthly charts show up to 12 most recent time buckets; large all-time totals may include earlier buckets.
- Format recommendations require at least five measured posts and two formats with at least two measured posts each. These are descriptive suggestions, not causal claims or AI predictions.

## Privacy and limitations

All entries are stored in local storage in the current browser. There is no server, account connection or live fetching from social media. Clearing browser data may erase entries; JSON backups can restore them. Do not enter sensitive client information on shared devices. CSV export escapes formula-like strings for safer spreadsheet handling.

This project is an early-stage open-source tool, not a commercial analytics platform. It does not claim an established user base.

## Contributing

Feedback, accessibility fixes, localization corrections and feature ideas are welcome via GitHub Issues and pull requests. Please use anonymized examples. Upcoming goals include more cross-browser testing, optional CSV import, campaign grouping and more detailed date filters.

## License

MIT. See LICENSE.
