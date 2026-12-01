# 177POD

The website for 177POD, the podcast by Florin Duroiu and Simon Redfern: plain HTML and CSS, no build step, hosted on GitHub Pages at 177pod.com. It replaces the earlier Notion / Super site.

## Files

| File | What it is |
| --- | --- |
| `docs/index.html` | The whole site: intro, links and the episode list |
| `docs/styles.css` | All styling; colours and fonts are at the top |
| `docs/favicon.svg` | Browser tab icon |
| `docs/CNAME` | Tells GitHub Pages to serve `177pod.com` |
| `docs/robots.txt`, `docs/sitemap.xml` | For search engines |

## Adding an episode

In `docs/index.html`, copy an `<article class="episode">` block, paste it above the newest episode, and change the number, title, text and YouTube video id (the part after `embed/`).

## Previewing

Open `docs/index.html` in a browser, or run `python3 -m http.server -d docs` and visit http://localhost:8000.

## Going live (one-time setup)

### 1. Turn on GitHub Pages

Repo → **Settings → Pages** → *Build and deployment* → Source: **Deploy from a branch**, Branch: **main**, folder: **/docs** → Save.

### 2. Point the domain

177pod.com currently points at Super (`cname.super.so`). At the domain registrar, remove those records and add:

| Type | Host | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | simonredfern.github.io |

### 3. Set the custom domain

Repo → **Settings → Pages → Custom domain** → enter `177pod.com` → Save. Wait for the DNS check to pass (minutes to a few hours), then tick **Enforce HTTPS**.

The `docs/CNAME` file already holds the domain, so Pages keeps the setting across pushes. Once the site is live on GitHub Pages, cancel the Super subscription.

## Licence

GNU Affero General Public License v3.0. See [LICENSE](LICENSE).
