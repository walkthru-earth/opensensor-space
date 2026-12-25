# OpenSensor Space

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/walkthru-earth/opensensor-space)

A decentralized, serverless dashboard for the OpenSensor Network. Visualizing real-time environmental data from independent stations syncing to public cloud storage (AWS, GCS, R2, etc.).

> [!NOTE]
> **Station contributions through the admin page are paused since 2026-12-25.** The sign in of the admin page and the workflow that checked station pull requests are switched off. New sensors are registered in [walkthru-earth/opensensor-registry](https://github.com/walkthru-earth/opensensor-registry), one small file per Thing. The dashboard itself keeps working.

## Development

```bash
bun install
bun run sources
bun dev
```

Visit `http://localhost:3000` to see the dashboard.
