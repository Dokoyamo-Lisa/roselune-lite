# Rosélune Lite

Rosélune status-page themes for [Monitor（极简探针）](https://github.com/monitor-probe/monitor).

## Stranding

In Monitor, open **Themes → Install from GitHub**, enter `https://github.com/Dokoyamo-Lisa/roselune-lite`, and activate **Rosélune Lite · Stranding**. You can also upload the [theme archive](https://github.com/Dokoyamo-Lisa/roselune-lite/releases/latest/download/theme.tar.gz).

```sh
npm ci
npm run package
MONITOR_HUB=https://monitor.example.com npm run dev
```

The map uses country-level positions and an optional hub country code set in the theme settings. The network chart collects up to 30 minutes of live data, and the log records status changes while the page is open. Each node’s detail view requests its latest hour of stored network readings.

Adapted from [Rosélune](https://github.com/Dokoyamo-Lisa/Meridian) at `73b9abf`. Map outlines and country label points are from [Natural Earth](https://www.naturalearthdata.com/). Licensed under [AGPL-3.0](LICENSE).
