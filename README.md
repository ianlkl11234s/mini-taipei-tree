# Taipei Street Trees

**Every street tree on Taipei's official list, and how that list has changed.**

See about 91,000 trees one by one. Compare four versions of the city's list, from October 2022 to July 2026, to find which trees were added and which are no longer listed.
It runs in your browser. It is free, and you don't need to sign up.

### [▶ Open the map](https://mini-tree.itsmigu.com/)

The site is in Chinese.

**English** · [繁體中文](README.zh-TW.md) · [Report a problem](https://github.com/ianlkl11234s/mini-taipei-tree/issues)

[![The home page, showing 91,369 trees on the July 2026 list](docs/images/home.jpg)](https://mini-tree.itsmigu.com/)

## What you can do

- **Find a tree**: zoom in and select a dot to see its species, trunk size and status.
- **Filter**: by period, status, species, trunk size or district.
- **Compare**: see which species and districts gained or lost the most.
- **See patterns**: switch to a heat map, or group trees into hexagons.
- **Browse species**: search a list of about 300.

## Before you use the data

- **"No longer listed" does not mean "cut down".** A tree can also leave the list because it died, was moved or got a new number.
- **The list covers only trees managed by the city's parks office.** Trees on private land, schools and mountains are not included.
- **The periods are not equal.** Two years separate the first two lists, and four months separate the last two. Don't compare the totals directly.

## Where the data comes from

| Data | Source |
|---|---|
| Tree lists for 2024 and 2026 | Taipei City Parks and Street Lights Office, through [data.taipei](https://data.taipei/) |
| Tree list for 2022 | The same list, saved by the Wayback Machine |
| Drone no-fly areas | Civil Aviation Administration |

## How it works

- **Four lists become one record per tree.** Each dot carries its status in every period, so changing the period only changes a filter. Nothing is downloaded again. See [`filterExpression.ts`](src/filters/filterExpression.ts).
- **Changed numbers are treated with care.** Sometimes a tree seems to vanish while a new one appears because it got a new number. We mark these cases as uncertain and draw them fainter. See the [data notes](docs/DATA_CONTRACT.md) (in Chinese).
- **Units didn't match.** The 2022 list gives trunk size in meters and later lists use centimeters. We convert them before comparing.
- **The map loads only what you see.** All the trees sit in one file, and the browser asks for small pieces of it. Our host can't send part of a file, so a [small program](worker/index.ts) cuts out each piece.

## Run it on your computer

You need [Node.js](https://nodejs.org) 22 or later, [pnpm](https://pnpm.io), and a [Mapbox access token](https://account.mapbox.com/access-tokens/). The tree data is in this repository.

1. Download the code and install packages.

   ```bash
   git clone --depth 1 https://github.com/ianlkl11234s/mini-taipei-tree.git
   cd mini-taipei-tree
   pnpm install
   cp .env.example .env
   ```

2. Open `.env` and put your Mapbox token in `VITE_MAPBOX_TOKEN`.
3. Start the site, then open the address it prints.

   ```bash
   pnpm dev
   ```

Built with React, TypeScript, Vite and Mapbox GL JS. For data formats and known issues, see the [technical guide](docs/TECHNICAL.md) (in Chinese).

## License

This repository doesn't have a license file yet. You can read the code, but please [ask first](https://github.com/ianlkl11234s/mini-taipei-tree/issues) if you want to reuse it. The tree data follows Taiwan's Open Government Data License.

---

A personal project by Migu. Say hello on [Threads](https://www.threads.com/@ianlkl1314).
