# xmr-sec.lol

Source of [xmr-sec.lol](https://xmr-sec.lol/), my personal site about network engineering, server hardening and monitoring. The lab case studies behind it are at [cases.xmr-sec.lol](https://cases.xmr-sec.lol/) (source: [Ximer8/cases](https://github.com/Ximer8/cases)).

## Contents

| Path | Purpose |
|---|---|
| `index.html` | The whole site: markup, CSS and JavaScript in one file |
| `favicon.ico`, `favicon.svg`, `apple-touch-icon.png` | Icons |
| `CNAME` | Custom domain for GitHub Pages |
| `robots.txt`, `sitemap.xml` | Crawler hints for `https://xmr-sec.lol/` |
| `site/` | Redirects from the old `/site/` and `/site/ua/` addresses to the main page |

The page has two views and two languages. They switch in the browser without a reload:

- **Standard**: overview of services and contact options.
- **Advanced**: select individual services, then copy the request text or open it in Telegram or email.
- **EN / UA**: the strings are in the `i18n` and `skillI18n` objects in `index.html`. `?lang=ua` opens the Ukrainian version.

Contact links are set in the `CONTACTS` object in `index.html`. The `<head>` has the canonical URL and Open Graph tags for link previews. `og:title` and `og:description` repeat the `<title>` and meta description, so change them together. There is no preview image. There is no build step and no backend. The only external resource is the Bootstrap Icons stylesheet (1.11.3) from jsDelivr.

## Run locally

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000/>, or <http://localhost:8000/?lang=ua> for Ukrainian.

## Deployment

GitHub Pages publishes the root of the `main` branch on every push. The custom domain comes from `CNAME`, and HTTPS is enforced in the Pages settings.
