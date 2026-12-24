# olobase.org

The website of [Olobase](https://github.com/olobase/olobase), an open source knowledge graph database. For now a single "coming soon" page.

Plain HTML and CSS: no build step, no JavaScript, no external requests (fonts and images are in `assets/`).

## Preview

```sh
python3 -m http.server 8090    # http://localhost:8090
```

## Files

| Path | |
|---|---|
| `index.html` | The page, with its styles and the search engine metadata (Open Graph, JSON-LD) |
| `assets/` | Logos, favicons, the link preview image and the Space Grotesk font |
| `robots.txt`, `sitemap.xml` | For search engines |
| `_headers` | Security and cache headers on Cloudflare Pages |
| `CNAME`, `.nojekyll` | For GitHub Pages |
| `apache/olobase.org.conf` | Virtual host for serving it with Apache instead |

## Publishing

On **Cloudflare Pages**: connect this repository, no build command, output directory `/`, then add `olobase.org` and `www.olobase.org` as custom domains. Every push to `main` is published.

Colours, typeface and logo usage follow the brand guide in [olobase-brand](https://github.com/olobase/olobase-brand).
