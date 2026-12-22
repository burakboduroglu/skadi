# Contributing

Thanks for looking at this repository.

Skadi is a small, finished tool rather than a platform, and it is deliberately
narrow: it tracks subscriptions on a PocketBase instance you already run. That
shapes what fits here.

- **Welcome:** bug reports, a link that resolves to the wrong logo or none at
  all, a currency or locale that formats badly, security issues, install
  problems on a PocketBase version I have not tried, documentation that is wrong
  or unclear, translation fixes.
- **Case by case:** a new field, a new dashboard target, another FX source. Open
  an issue first and say what it makes possible that is not possible now.
- **Not accepted:** reminders, notifications, campaign-expiry tracking,
  multi-user support, and imports. These are listed under *What it deliberately
  does not do* in the README because leaving them out is the design, not an
  oversight.

## Getting started

The page is a SolidJS + Vite app in `web/`. The build writes it to
`pb_public/subs/`, which is not committed. The rest is the PocketBase
migrations and hooks and the installer CLI in `bin/`.

```bash
git clone https://github.com/burakboduroglu/skadi.git
cd skadi
bun install --cwd web
bun run build      # emits pb_public/subs/
bun run test       # unit tests (bun test)
bun run lint       # Biome, lint only
```

`bun run dev` starts a local UI that proxies `/api` to a PocketBase on port 8090
(set `SKADI_PB_PORT` to change it).

To try a change, build first, then install it into a throwaway PocketBase:

```bash
mkdir /tmp/pb && cd /tmp/pb
# download a pocketbase binary for your platform, then:
bun ~/path/to/skadi/bin/skadi.js install .
./pocketbase superuser create demo@local.test <a-password>
./pocketbase serve --http=127.0.0.1:8099
```

The page is at `http://127.0.0.1:8099/subs/`. Migrations run on start, so a
schema change means restarting.

**Stop PocketBase before copying hook files into a running instance.**
PocketBase watches `pb_hooks` and restarts itself when those files change, which
races a service manager doing the same and can hang the stop until it times out.

## The shape of a change

- **Commits follow [Conventional Commits](https://www.conventionalcommits.org):**
  `feat:`, `fix:`, `docs:`, `refactor:`, `style:`, `chore:`. Imperative mood,
  subject under ~72 characters, reasoning in the body when the change is not
  self-evident. No emoji.
- **English** in code, comments, commit messages and documentation. The UI
  itself ships in Turkish and English; both dictionaries live in
  `web/src/lib/i18n.ts` and a new string belongs in both.
- **Few dependencies.** The page uses Solid; the hooks and the CLI use no
  packages. If a change needs a new library, it probably belongs outside this
  project.
- **Do not bypass JSX escaping** with `innerHTML`. A subscription name can arrive
  from a Google Play listing rather than from a keyboard, and the page holds a
  superuser token.

## Reporting a bug

Include the PocketBase version, how you installed Skadi, and what
`GET /api/subs/summary` returns — it carries `fx_currencies`, `fx_stale` and
`unconverted`, which answer most "the total looks wrong" reports on their own.

Never open a public issue for a security problem; see [SECURITY.md](SECURITY.md).

## Releases

Releases are automated by release-please (`.github/workflows/release-please.yml`).
Conventional Commits on `main` keep a release pull request up to date; merging it
tags the version, writes `CHANGELOG.md`, creates the GitHub release and publishes
`@burakboduroglu/skadi` to npm. Do not bump the version or edit the changelog by
hand.

Publishing uses npm trusted publishing, so there is no npm token. The trusted
publisher on npmjs.com must be: GitHub Actions, user `burakboduroglu`, repository
`skadi`, workflow `release-please.yml`.

To publish an existing tag again after a failed publish, run the workflow
manually with that tag as input.
