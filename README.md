# FCScoutDB

**Every player in EA SPORTS FC 27 Career Mode. Search, filter, compare and shortlist.**

**Live site: [fcscoutdb.com](https://fcscoutdb.com)**

> The source code is private. This repository shows what the site does and how it is built.

![FCScoutDB home page](screenshots/home.png)

---

## What it is

A free database of every player in FC 27 Career Mode. It covers **19,389 men and 2,267 women** across **684 clubs, 38 leagues and 169 nations**, and every number on the site is read from the game itself.

## Features

- **Player database**: search plus filters on everything: nationality, league, club, positions, PlayStyles, roles, all 34 attributes, face stats, age, potential, contract, wage, value and release clause. Every filter lives in the URL, so any search can be bookmarked or shared.
- **Player pages**: ratings, the rating at every position on a pitch, a face-stat radar, all attributes, PlayStyles, roles, contract, value and similar players.
- **Compare**: two to four players or goalkeepers side by side, with every row scored so the better value stands out.
- **Clubs, leagues and nations**: squads, best XI, team ratings, loans, top players and young talents.
- **Shortlists**: named lists, saved per account.
- **Accounts**: sign-up, log-in and password reset, each user with their own theme, currency (€ $ £) and table columns.
- **Separate men's and women's sections**, light and dark themes, and a dedicated phone layout.

![Player database](screenshots/database.png)

## How it is built

### Data straight from the game

The game has no public data source, so the data pipeline starts inside FC 27 itself:

1. **Export**: my own Lua scripts, run in the game through FC 27 Live Editor, read every player, club, league and contract from the game's database.
2. **Import**: a TypeScript importer decodes the export into typed JSON. It runs integrity checks first and **writes nothing if any check fails**, so a bad export can never reach the site.
3. **Images**: about 36,500 player, club and flag images are converted to optimised WebP, and only new or changed files are rebuilt.

### Market values: a model of my own

FC 27 stores no market value for players. FCScoutDB estimates one for every player with its own **value model**: an additive model in log10(EUR), one per section, built from the game's own fields (rating, potential, age, position, league, club and contract). It is calibrated with **ridge regression** (Python, NumPy), and a test makes sure the TypeScript in the site returns exactly the same estimate as the Python model for every calibration player.

![Player page](screenshots/player.png)

### Application

| Layer | Technology |
|---|---|
| Framework | Next.js 16, React 19, TypeScript |
| Data access | Server-only layer over the generated JSON, about 1,150 pages prerendered at build time |
| Accounts | Supabase Auth and Postgres with row-level security, own-rows-only on every table |
| Bot protection | Cloudflare Turnstile on sign-up, log-in and password reset |
| Email | Resend for account emails, from the site's own domain |
| Validation | Zod on every API route; a strict, clamped parser for every database filter |
| Testing | Vitest (unit and data tests), Playwright (layout and end-to-end tests) |

### Hosting and deployment

- **Server:** a Linux VM on Oracle Cloud running the Next.js server under systemd, behind nginx.
- **Network:** Cloudflare Tunnel. The VM has **no open web port**; all traffic arrives through Cloudflare, with TLS, caching and DNS handled there.
- **Deploys with no downtime:** two app instances run side by side. A new release starts on the idle one and traffic switches over to it. Any earlier release still on the server can be restored with one command, and the Cloudflare cache is purged after each switch.
- **Security headers:** Content-Security-Policy, HSTS, frame and referrer policies on every page.
- **Cost:** free tiers only.

![Compare page](screenshots/compare.png)

## About

Designed and built by **Abdullah Alnimah**.

FCScoutDB is not affiliated with or endorsed by EA SPORTS. FIFA and EA SPORTS FC assets are property of EA SPORTS.

© 2026 Quiet0wl. All rights reserved.
