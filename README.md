<div align="center">

<img src="assets/logo.png" alt="Skadi logo" width="128">

# Skadi

**Subscription tracking that rides a PocketBase instance you already run.**

[**Install →**](#install)

[![CI](https://img.shields.io/github/actions/workflow/status/burakboduroglu/skadi/build.yml?branch=main&label=ci&style=flat-square)](https://github.com/burakboduroglu/skadi/actions/workflows/build.yml)
[![npm](https://img.shields.io/npm/v/%40burakboduroglu%2Fskadi?style=flat-square&logo=npm&label=npm)](https://www.npmjs.com/package/@burakboduroglu/skadi)
[![Release](https://img.shields.io/github/v/release/burakboduroglu/skadi?style=flat-square)](https://github.com/burakboduroglu/skadi/releases)
[![License](https://img.shields.io/github/license/burakboduroglu/skadi?style=flat-square)](https://github.com/burakboduroglu/skadi/blob/main/LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/burakboduroglu/skadi?style=flat-square)](https://github.com/burakboduroglu/skadi/commits)

![PocketBase](https://img.shields.io/badge/PocketBase-backend-000?style=flat-square&logo=pocketbase)
![SolidJS](https://img.shields.io/badge/SolidJS-1-000?style=flat-square&logo=solid)
![Vite](https://img.shields.io/badge/Vite-8-000?style=flat-square&logo=vite)
![TypeScript](https://img.shields.io/badge/TypeScript-6-000?style=flat-square&logo=typescript)
![Node.js](https://img.shields.io/badge/Node.js-18+-000?style=flat-square&logo=node.js)
![Bun](https://img.shields.io/badge/Bun-package_manager-000?style=flat-square&logo=bun)

</div>

---

Skadi is not an application you deploy. It is three migrations, two hook files
and one static page, copied into a PocketBase directory you already have. The
database, auth, HTTP server, admin UI and backups are already running — a
dedicated subscription tracker would duplicate all of them.

<div align="center">

<img src="assets/screenshot-list.png" alt="The list: totals, live rates, and every subscription with its own logo" width="620">

<img src="assets/screenshot-dialog.png" alt="Adding a subscription: paste a link, the name and logo resolve server-side" width="305">
<img src="assets/screenshot-menu.png" alt="Language and display currency, both stored per browser" width="305">

</div>

## What it is

Add a subscription by pasting a **link**. Google Play, a Wikipedia article, or a
direct image URL: the server resolves it to a name and a logo, so a full entry is
usually a link, an amount and a date.

Charge dates **advance on their own**, clamped to the day a subscription actually
bills on, so one charged on the 31st does not sink to the 28th after a February.
Amounts can be **TRY, USD, EUR or GBP**, with totals quoted in whichever you pick
and rates cached six hours. A stale rate is labelled as stale, never passed off
as today's, and anything unconvertible is counted rather than silently zeroed.

**Cashback is one number per subscription**, in its own currency. No campaign
windows, no expiry alerting — when a deal changes you edit the number.

## Highlights

| Feature | How it works |
| ------- | ------------ |
| **No infrastructure of its own** | Files copied into an existing PocketBase. No container, no second database, no extra port. |
| **Paste a link, get a name and a logo** | Play `og:image`/`og:title`, Wikimedia `File:` via the MediaWiki API, or any direct image by content type. |
| **Dates that move themselves** | Passed charges roll forward by cycle, clamped to an anchor day. |
| **Four currencies, one honest total** | Stale rates labelled, unconvertible rows counted, never zeroed. |
| **Superuser-only by default** | Null API rules: anonymous and ordinary tokens get 403 before any proxy. |
| **Turkish and English** | Two dictionaries and a lookup. No i18n runtime. |
| **No telemetry** | Two outbound requests exist: the FX quote, and the link you asked it to resolve. |
| **Dashboard optional** | A Glance widget is included; plain JSON for anything else; nothing at all is fine. |

## Footprint

Measured on a 2 vCPU / 3.7 GiB Debian box running PocketBase 0.40:

| | |
| --- | --- |
| Installed files | **96 KB** — migrations 12 KB, hooks 24 KB, page 60 KB |
| Database growth | **~45 KB** for the three collections plus a handful of subscriptions |
| Resident memory | **~22 MB**, and that is the whole PocketBase process |
| Extra processes | none |
| Extra ports | none |

The memory figure is PocketBase serving Skadi and nothing else, so it is an
upper bound rather than Skadi's own cost — the hooks run inside PocketBase's own
JS runtime and add no process of their own. If PocketBase is already running,
the marginal cost of Skadi is closer to the file sizes than to the memory line.

## Install

```bash
bunx @burakboduroglu/skadi install /path/to/pocketbase
```

Writes `pb_migrations/`, `pb_hooks/` and `pb_public/subs/`. It never touches
`pb_data/`, and refuses a directory holding neither a `pocketbase` binary nor a
`pb_data`.

Then restart PocketBase so the migrations run. **If it was already running, stop
it before copying and start it afterwards** — PocketBase watches `pb_hooks` and
restarts itself when those change, which races a service manager doing the same.

The page is served at `/subs/`. Two config snippets are yours to place:

```bash
skadi caddy                                    # required
skadi glance --url https://your.host/subs/     # optional, --lang en|tr
```

## Requirements and stack

- A PocketBase directory, holding the `pocketbase` binary or a `pb_data/`.
- Node.js 18 or later for the `skadi` CLI.

PocketBase for storage, auth, HTTP and backups. JavaScript in PocketBase's hook
runtime, and a SolidJS + Vite UI compiled to static files under
`pb_public/subs/` — no CSS library, no UI server. Bun as the package manager.

The name is Skaði, the Norse goddess of winter and the mountains, who chose a
husband by looking only at the feet. Apt for something that makes you look at
what you are actually paying.

## How it works

```
browser ──▶ /subs/                            static page, superuser login
        └─▶ /api/collections/subscriptions    superuser-only CRUD
        └─▶ /api/subs/rates                   superuser-only, FX for the totals

dashboard ─▶ 127.0.0.1:8090/api/subs/summary  no auth, unreachable from outside
```

`subscriptions` holds the contracts, `cards` the payment methods you pick from,
and `fx_rates` a single cached row updated in place.

## Security

Two layers, either sufficient alone:

1. **PocketBase rules** — both collections are superuser-only, enforced with no
   proxy involved.
2. **Whatever you put in front** — `/subs/` is a login form anyone can reach
   until you gate it. Skadi does not ship an auth layer.

`GET /api/subs/summary` takes no token, because a dashboard reads it over
loopback rather than through your proxy. The line `skadi caddy` prints is what
removes the only path in from outside. **Drop it and the endpoint is public.**

The page authenticates as a superuser and keeps that token in `localStorage` — a
deliberate trade for a single-operator tool, and why every rendered field is
escaped. Details in [SECURITY.md](SECURITY.md).

## What it deliberately does not do

No reminders. No campaign expiry tracking. No scheduled job — rates refresh when
something asks. No multi-user. No import.

## Project layout

```
bin/skadi.js       installer CLI: install, glance, caddy
pb_migrations/     PocketBase collections
pb_hooks/          server routes and logo resolution
web/               SolidJS + Vite source of the page
glance/            Glance widget, English and Turkish
assets/            logo and screenshots
deploy/            Caddy block and patch scripts
.github/workflows/ build checks and the release pipeline
```

## Development

Source lives in `web/` (SolidJS + Vite, visual language shared with Nors).
The shipped page is built output — `pb_public/subs/` is not committed; `prepack`
builds it into the npm tarball, and CI builds it and runs the tests on every push.

```bash
bun install --cwd web
bun run build      # root script — emits pb_public/subs/
bun run dev        # local UI; /api proxied to :8090 (SKADI_PB_PORT to move it)
bun run test       # unit tests (bun test)
bun run lint       # Biome, lint only; fetched by bunx, nothing to install
```

To update the page on an existing install by hand, run `bun run build` and copy
the contents of `pb_public/subs/` into the `pb_public/subs/` directory of your
PocketBase host.

## Contributing

Bug reports, logo-resolution failures and translation fixes are welcome; the
features listed under *What it deliberately does not do* are not. Security
problems go through [a private advisory](https://github.com/burakboduroglu/skadi/security/advisories/new),
never a public issue.

- [**Contributing guide**](CONTRIBUTING.md)
- [**Code of Conduct**](CODE_OF_CONDUCT.md)
- [**Security policy**](SECURITY.md)
- [**Changelog**](CHANGELOG.md)

## License

Released under the [MIT License](LICENSE).

<div align="center">
<sub>Built by <a href="https://github.com/burakboduroglu">Burak Boduroğlu</a></sub>
</div>
