# SMM Analytics Toolkit

An early-stage, open-source browser-based tool for social media content planning and performance analysis. It is intended for freelance SMM specialists, creators and small businesses that want a lightweight, manual analytics workflow.

## Features

- Create, edit and delete planned or published posts for multiple platforms.
- Record reach, likes, comments, saves, shares and attributed follows.
- Filter posts by platform and status.
- View published-post summaries and reach by content format.
- Export all posts to CSV.
- Keep entries locally in the browser without requiring an API key or account.

## Getting started

Download `index.html` from this repository and open it in your browser, or serve the repository using any static web server. No build step or dependencies are needed.

Optional local server:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser.

## How metrics work

Interactions = likes + comments + saves + shares.

Engagement rate by reach = interactions / reach × 100. In the summary, the total interaction count is divided by the total reach of matching published posts (rather than averaging post rates). If reach is zero the rate is unavailable.

Summed reach is not a deduplicated audience size: the same viewer can see multiple posts. Attributed follows are entered manually rather than inferred. Platform-specific metric definitions may differ.

## Privacy and limitations

Entries use browser local storage. No data is sent to social platforms or a backend. CSV export is a backup for further analysis, not an in-app import/restore mechanism. Clearing browsing data can remove entries. Do not enter sensitive client data on shared devices.

This is the initial prototype. It does not fetch social media data automatically, and the project has not yet established adoption or a contributor community.

## Contributing

Feedback, bug reports, accessibility improvements and localization are welcome via GitHub Issues and pull requests. Please use anonymized sample data in reports.

Possible next steps:
- CSV import with validation
- Date-range filtering
- Accessibility and cross-browser testing
- Uzbek and Russian localization

## License

MIT. See LICENSE.
