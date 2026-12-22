# nicer-portal 🏰

A dead simple — but nice — tile portal webpage, rebuilt with [Lit](https://lit.dev/)
and **no runtime fetches to the network**. Its two dependencies — Lit and
[js-yaml](https://github.com/nodeca/js-yaml) — are vendored locally in
[vendor/](vendor/), so the whole site can be hosted fully **air-gapped** — just
static files, no CDN, no build step, no network.

Inspired by [hobbyquaker/nice-portal](https://github.com/hobbyquaker/nice-portal).

## Features

- Tile-based layout grouped into named pages (categories).
- Light / dark theme switch in the toolbar that cycles **Auto → Light → Dark**.
  Defaults to following the OS preference (`prefers-color-scheme`) and reacts to
  system changes live; an explicit choice is remembered in `localStorage` and
  applied before first paint (no flash).
- Instant tag-based search (matches every space-separated term against a tile's
  tags and title).
- Full keyboard navigation:
  - **Arrow keys** — move between tiles in the grid.
  - **Enter / Space** — open the focused tile.
  - **Enter** — when the search narrows results to a single tile, opens it.
  - **Escape** — clear the search.
  - **Any character** — starts searching immediately, from anywhere.

## Installation

The portal is just static files, so installing it means putting them in a
directory your web server serves. Pick one of these:

**With git** (easiest to keep up to date):

```sh
git clone --depth 1 https://github.com/dersimn/nicer-portal.git
cd nicer-portal
```

To update later, run `git pull` in that directory. This works in the shallow
clone too: it fetches just the new commits. Your config files are git-ignored,
so they're never touched. Neither is `img/`, the place for your own images: the
portal ships no files there.

> **Upgrading from v1.1.0 or older:** these versions shipped sample logos in
> `img/`. They are gone now, so `git pull` (or checking out a newer tag) deletes
> the ones you didn't change, and refuses to run if you replaced any. Back up
> `img/` once and restore it afterwards:
>
> ```sh
> cp -R img img-backup
> git checkout -- img
> git pull
> mkdir -p img && cp -R img-backup/. img/
> ```

To stay on a fixed release instead of following `master`, clone its tag:

```sh
git clone --depth 1 --branch v1.2.0 https://github.com/dersimn/nicer-portal.git
cd nicer-portal
```

Git reports a "detached HEAD" here, which is expected for a tag. `git pull`
doesn't apply to a tag checkout. To move to a newer release, list the available
versions, then fetch and check out the one you want:

```sh
git ls-remote --tags --refs origin
git fetch --depth 1 origin tag v1.2.0
git checkout v1.2.0
```

**Without git** (download and unpack a release with `curl`):

```sh
mkdir nicer-portal && cd nicer-portal
curl -L https://github.com/dersimn/nicer-portal/archive/refs/tags/v1.2.0.tar.gz | tar xz --strip-components=1
```

To get the latest development state instead of a release, use
`https://github.com/dersimn/nicer-portal/archive/refs/heads/master.tar.gz`.
Available versions are listed under
[Tags](https://github.com/dersimn/nicer-portal/tags).

To update, run the `curl` line again in the same directory, with the new
version number. Unpacking over an existing install works like this:

- Every file in the archive is written again, changed or not. That includes
  the sample images in `test-img/`, so don't edit those in place. Put your own
  images in `img/` instead; the archive contains no such directory.
- Files that are new in the release are added.
- Files you added yourself, such as your config and your own images, are left
  alone.
- Files that a newer release *removed* are **not** deleted; they stay behind.

Leftovers are usually harmless. For a clean update, delete the portal's own
files first (this keeps your config and `img/`):

```sh
rm -rf index.html manifest.json src vendor icons test-img
curl -L https://github.com/dersimn/nicer-portal/archive/refs/tags/v1.2.0.tar.gz | tar xz --strip-components=1
```

For an air-gapped host, run either one on a machine with network access and
copy the directory over.

The files the portal needs are `index.html`, `manifest.json`, `src/`, `vendor/`
and `icons/`, plus your config. The download archive also contains this README,
the `LICENSE` and the sample images in `test-img/` used by the example config
(the logos have [their own licenses](test-img/logos/README.md)). Delete what you
don't need.

Then create your config as described below, and serve the directory (see
[Running it](#running-it)).

## Usage

Copy the example config and edit it to suit your needs — that's all:

```sh
cp config.example.yaml config.yaml
```

The app loads the first file it finds next to `index.html`, in this order:

1. `config.yaml`
2. `config.yml`
3. `config.json`

So you can write the config in either YAML or JSON. Your own config files are
git-ignored, so `git pull` updates the portal without touching them. If none of
them can be loaded, or the one found can't be parsed, the page shows a notice
with a link back to this documentation.

[config.example.yaml](config.example.yaml) demonstrates every option. The
top-level `title` is shown in the toolbar, used as the browser tab title, and
suggested as the name when adding the portal to the iOS home screen. Without it,
`nicer-portal` is used. Each tile takes:

| field   | required | description                                            |
| ------- | -------- | ------------------------------------------------------ |
| `href`  | yes      | link target                                            |
| `img`   | no       | icon path (e.g. `img/grafana.png`); omit it to render a text-only tile |
| `tags`  | no       | space-separated keywords used for search               |
| `title` | no       | label shown under the icon (also searched)             |
| `halo`  | no       | `true` adds a theme-aware halo around the logo so single-color (all-white or all-black) transparent PNGs stay visible. Defaults to `false`. |

### Dynamic hrefs

`href` may contain JavaScript **template expressions** (`${...}`), evaluated
against the page's current location. This is useful when the host/IP isn't known
ahead of time — e.g. the portal is reached by IP and links to other ports on the
same host:

```yaml
- href: "http://${hostname}:${port + 1000}/foo"   # quote it in YAML
```

Available variables (from `window.location`): `protocol` (`"https:"`),
`hostname`, `port` (a **number**, defaulting to 80/443), `host`, `origin`,
`href`, `pathname`, `hash`, `search`. Any valid JS expression works, so
`${port + 1000}` etc. are fine. An `href` with no `${` is used verbatim.

> Expressions are evaluated as JavaScript (via `new Function`), which is safe
> because the config is your own static file — but a strict `unsafe-eval`
> Content-Security-Policy would block it.

```yaml
# config.yaml
title: portal
pages:
  - title: Services
    tiles:
      - href: https://grafana
        tags: grafana charts
        img: img/grafana.png
```

```json
// config.json
{
    "title": "portal",
    "pages": [
        {"title": "Services", "tiles": [
            {"href": "https://grafana", "tags": "grafana charts", "img": "img/grafana.png"}
        ]}
    ]
}
```

## Running it

It's just static files — serve the directory with any web server, then open the
printed URL in a browser.

A server is needed only because the app `fetch`es its config file; opening
`index.html` via `file://` is blocked by browser CORS rules.

**Python** (if you have it on hand):

```sh
python3 -m http.server 8080
# open http://localhost:8080
```

**Docker only** (no Python / Node needed) — serve this directory with nginx:

```sh
docker run --rm -p 8080:80 -v "$PWD":/usr/share/nginx/html:ro nginx:alpine
# open http://localhost:8080
```

Either way the container/server only reads static files; nothing reaches out to
the network, so it works the same air-gapped.

## App icon

The portal can be added to a phone's home screen or installed as an app. The
icon source is [icons/icon.svg](icons/icon.svg) (also used as the favicon). iOS
only accepts PNG for home-screen icons, and Android needs PNG for maskable
icons, so PNG renders with a full-bleed background sit next to it. After
changing the SVG, regenerate them (needs `rsvg-convert`, e.g.
`brew install librsvg`):

```sh
sed 's/ rx="96"//' icons/icon.svg > /tmp/icon-fullbleed.svg
rsvg-convert -w 180 -h 180 /tmp/icon-fullbleed.svg -o icons/apple-touch-icon.png
rsvg-convert -w 192 -h 192 /tmp/icon-fullbleed.svg -o icons/icon-192.png
rsvg-convert -w 512 -h 512 /tmp/icon-fullbleed.svg -o icons/icon-512.png
```

## Updating the vendored libraries

The only third-party code is two pinned, self-contained ES-module bundles in
[vendor/](vendor/). Refresh them on a machine with network access (then copy
into the air-gapped host):

```sh
# Lit (web components)
curl -L -o vendor/lit-all.min.js \
  "https://cdn.jsdelivr.net/gh/lit/dist@3/all/lit-all.min.js"

# js-yaml (YAML config parsing)
curl -L -o vendor/js-yaml.min.js \
  "https://cdn.jsdelivr.net/npm/js-yaml@4.1.0/+esm"
```
