# laisidata.github.io

Marketing site for **laisidata**, a web scraping studio that publishes public [Apify
Actors](https://apify.com/laisidata) — including
[Amazon Reviews Scraper](https://apify.com/laisidata/amazon-reviews-scraper) — and builds custom
scrapers. The site is a static Astro build, deployed to GitHub Pages from the `master` branch.

## Stack

- [Astro](https://astro.build/) (static output, no client framework)
- Plain CSS in `src/styles/global.css`
- `@astrojs/sitemap` for `sitemap-index.xml`
- GitHub Actions → GitHub Pages

## Local development

```bash
npm install
npm run dev       # http://localhost:4321
npm run build     # output in dist/
npm run preview   # preview the production build
```

## Structure

```text
src/
  components/     Header, Footer, CTA, Icon
  data/site.ts    Site name, navigation, contact email, GitHub URL
  layouts/        Base layout, SEO meta, JSON-LD
  pages/          index, products, services, process, about, contact, 404
  styles/         Global design tokens and page styles
public/           favicon.svg, og.png, robots.txt
.github/workflows/pages.yml
```

## Before launch

- Confirm the contact email in `src/data/site.ts` is the address you want to publish.
- Update `site.url` in `src/data/site.ts` and `site` in `astro.config.mjs` if the domain changes.
- Check the Amazon Reviews Scraper and Apify profile URLs in `src/pages/products.astro` before
  launch, and update them if the actor or profile slug changes.
- Review the "Good fit / Probably not a fit" section on the home page and the FAQ on the contact
  page to make sure they match the work you actually want.
- No analytics or tracking is installed. Add a privacy page if you introduce any.

## Content notes

- The site is English-only and positioned for overseas B2B clients.
- The Products page and home product section reference the real Amazon Reviews Scraper listing. No
  user counts, ratings, testimonials, client names, or case-study metrics are invented.
- Dataset and run-summary payloads are illustrative examples and are labelled as such.
- The About page mentions the Apify affiliate program once, as a factual detail rather than a sales
  claim.
- The old Hugo blog posts remain in Git history and were intentionally removed from the working
  tree.

## Deployment

Pushes to `master` trigger `.github/workflows/pages.yml`:

1. `npm ci`
2. `npm run build`
3. Upload `dist/` as a Pages artifact
4. Deploy with `actions/deploy-pages`

In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.
Since this is a user site (`laisidata.github.io`), it is served from the domain root and no
`base` path is configured.
