<p align="center">
  <img src="https://artists.stux.music/assets/img/artists/stux-music-status.png" height="100" alt="Stux.Music Status icon">
</p>

# Stux.Music Status

### *Live status of Stux.Music's music sites and services, powered by [GitHup](https://githup.stux.group).*

**Status page:** [status.stux.music](https://status.stux.music)

<!-- A live badge: reads the overall status straight from data/summary.json. -->
[![Stux.Music status](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FStuxMusic%2FStatus%2Fmain%2Fdata%2Fsummary.json&query=%24.status&label=status&style=for-the-badge)](https://status.stux.music)

## Current status

Updated by GitHup whenever the status page is rebuilt (hourly, and when a status changes).

<!-- githup:start -->
<!-- This table is written by GitHup (https://github.com/StuxGroup/GitHup); edits here are overwritten. -->

**All systems operational** · [Live status page](https://status.stux.music/)

| Group | Monitor | Status | Uptime (24 h) | Uptime (7 d) | Uptime (30 d) | Response time (24 h) |
| ----- | ------- | ------ | ------------- | ------------ | ------------- | -------------------- |
| Stux.Music | [Stux.Music](https://stux.music/) | Up | 100.00% | 100.00% | 99.83% | 1079 ms |
| Stux.Music | [Stux.Music Artists](https://artists.stux.music/) | Up | 100.00% | 100.00% | 100.00% | 156 ms |
| Stux.Music | [Stux.Music GitHub Pages Redirect](https://stuxmusic.github.io/) | Up | 100.00% | 100.00% | 100.00% | 104 ms |
| The Kit | [Stux.Music Kit](https://kit.stux.music/) | Up | 100.00% | 100.00% | 100.00% | 1097 ms |
| The Kit | [Stux.Music Link](https://link.stux.music/) | Up | 100.00% | 100.00% | 100.00% | 974 ms |
| The Kit | [Stux.Music Site](https://site.stux.music/) | Up | 100.00% | 100.00% | 100.00% | 1074 ms |
| The Kit | [Stux.Music Mail](https://mail.stux.music/) | Up | 100.00% | 99.53% | 99.55% | 1028 ms |
| The Kit | [Stux.Music Badge](https://badge.stux.music/) | Up | 100.00% | 100.00% | 100.00% | 1112 ms |
| Artists | [Stux Sharp](https://stuxsharp.com/) | Up | 100.00% | 100.00% | 99.83% | 1017 ms |
| Artists | [Sharp.Stux.Music](https://sharp.stux.music/human-enlightenment) | Up | 100.00% | 100.00% | 99.66% | 1002 ms |
| Artists | [Stux Sharp Media CDN](https://sharp.media.stux.music/icon.png) | Up | 100.00% | 100.00% | 100.00% | 187 ms |
| Templates | [Stux.Music Artistpage](https://artistpage.stux.music/) | Up | 100.00% | 100.00% | 100.00% | 110 ms |
| Templates | [Stux.Music Soonpage](https://soonpage.stux.music/) | Up | 100.00% | 100.00% | 100.00% | 115 ms |
| Templates | [Stux.Music Maintenancepage](https://maintenancepage.stux.music/) | Up | 100.00% | 100.00% | 100.00% | 109 ms |
| Shared | [Stux.Music Media CDN](https://global.media.stux.music/icon.png) | Up | 100.00% | 100.00% | 100.00% | 170 ms |
<!-- githup:end -->

## What's monitored

GitHup checks each monitor in [`.githup.yml`](.githup.yml) regularly. The workflow asks GitHub for a run every 5 minutes, but GitHub runs schedules best-effort and often less often (when a run is late it checks up to 4 times, 5 minutes apart, to fill the gap); the status page shows the real check rhythm over the last 24 hours:

- **Stux.Music:** the Stux.Music website, Stux.Music Artists (the artist directory) and the stuxmusic.github.io redirect
- **The Kit:** Stux.Music Kit, Link, Site, Mail and Badge, the tools Stux.Music gives its artists
- **Artists:** Stux Sharp's website, the sharp.stux.music smart-link portal and Stux Sharp's media CDN
- **Templates:** Stux.Music Artistpage, Stux.Music Soonpage and Stux.Music Maintenancepage
- **Shared:** the Stux.Music media CDN

To add a site, add a monitor to the right group there (or a new group). A group can also hold `links:` instead of monitors, for sites that should be listed but not checked.

When a site goes down, GitHup opens an Issue on this repository (labelled `githup`,
`incident`, `status` and the monitor's slug) and closes it with the downtime when it recovers.
To announce planned maintenance, open an Issue yourself with the `githup` and `incident` labels
(plus the monitor's slug to link it); it shows on the status page.

## How it works

- **`.github/workflows/status.yml`** asks GitHub to run a GitHup `check` every 5 minutes, which GitHub treats as best-effort and often runs
  less often (with `fill-gaps`, a late run checks up to 4 times to fill the gap; the page's "Updated" line shows the
  measured rhythm). It commits the
  results to `data/` as `github-actions[bot]`. When a status changes, hourly, and on pushes, it
  builds the GitHup status page into `_site` (with `site-dir`), and deploys it with `actions/deploy-pages`.
- **`legal:` in `.githup.yml`** makes GitHup generate the **Boring Legal Stuff** hub at `/legal/`
  with its six sub-pages, a themed `404.html`, a `/sitemap/` page, `sitemap.xml` and `robots.txt`
  (the base URL is `site.url`). Nothing is hand-made, and the footer shows only
  **Powered by GitHup**. This repo's own `CHANGELOG.md` and `VERSION.md` are for this repo only.
- **`data/`** is the monitoring history, created by the first check. Don't edit it by hand.
- **The status table above** is written by GitHup's `readme` mode between the
  `<!-- githup:start -->` and `<!-- githup:end -->` markers. Don't edit inside them.

## Local development

```bash
./dev-server.sh                 # or dev-server.bat on Windows; add a port as the last argument
./dev-server.sh --no-dev-mode   # production rendering
./dev-server.sh --lan           # also reachable from phones/tablets on your network (prints the addresses)
```

`dev-server` generates 90 days of example data, builds the status page into `.dev/public` with
`DEV_MODE` on, with its legal pages, 404 and sitemap, and serves it at
`http://127.0.0.1:8000`. It uses GitHup from `$GITHUP_PATH`, a sibling `../GitHup` checkout, or
a fresh clone in `.dev/GitHup`.

## Hosting

GitHub Pages, deployed by Actions (**Settings → Pages → Source: GitHub Actions**), with the custom
domain `status.stux.music` set in the Pages settings. DNS: a `CNAME` record for `status` pointing
at `stuxmusic.github.io`. The repository is public, so the page's live refresh can read
`data/summary.json` straight from GitHub.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Versioning

This project uses [Date Versioning](https://datevers.ing): each release is numbered by its UTC release date as `YY.MM.DD` (for example `26.10.23`), with `-1`, `-2`… for later releases the same day. See [CHANGELOG.md](CHANGELOG.md) for what changed in each release.

Work and releases happen on the `test` branch. Changes reach `staging` and then `main` (live) only through pull requests, which Leo reviews and merges: `test` → `staging` → `main`. See [CONTRIBUTING.md](CONTRIBUTING.md#branches-and-going-live).

## License

&copy; 2026 Stux.Music. All rights reserved. This repository is not licensed for reuse or
redistribution, see [LICENSE](LICENSE).

---

*Powering the Stux.Group Ecosystem | Part of the Stux.Group Brand of Companies.*

*Built & Maintained by <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.music/icon-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.music/icon-dark.png"><img src="https://global.media.stux.music/icon-dark.png" height="14" alt="Stux.Music" valign="middle"></picture> [Stux.Music](https://github.com/StuxMusic), powered by [GitHup](https://githup.stux.group).*
