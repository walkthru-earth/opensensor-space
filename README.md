# OpenSensor Space

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/walkthru-earth/opensensor-space)

A decentralized, serverless dashboard for the OpenSensor Network. Visualizing real-time environmental data from independent stations syncing to public cloud storage (AWS, GCS, R2, etc.).

> [!NOTE]
> **Station contributions through the admin page are paused since 2026-12-25.** The sign in of the admin page and the workflow that checked station pull requests are switched off. New sensors are registered in [walkthru-earth/opensensor-registry](https://github.com/walkthru-earth/opensensor-registry), one small file per Thing. The dashboard itself keeps working.

## Development

The steps are the same on macOS and Linux. You need Node.js 22 or newer and Bun 1.4.5. The Bun version is set by `packageManager` in `package.json`, and the GitHub workflows read it from there.

Install Bun with one of these:

```bash
curl -fsSL https://bun.sh/install | bash -s "bun-v1.4.5"
pixi global install "bun=1.4.5"
```

Homebrew only offers the newest Bun, which can differ from this version. Bun 1.3 cannot read `bun.lock`.

```bash
bun install --frozen-lockfile
bun run sources
bun dev
```

`bun dev` opens `http://localhost:3000` in your browser. On a machine without a desktop, run `BROWSER=none bun dev` and open the address yourself.

After you change a dependency, run `bun install` with Bun 1.4.5 and commit `bun.lock` together with `package.json`.
