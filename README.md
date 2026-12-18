# Louis Blanc: CV

One page and one PDF, for recruiters. Lives at https://louis.maplecalcs.org.

- `index.html`: the CV. All styles are inside the file; there is no build step.
- `Louis-Blanc-Resume.pdf`: the same content as a 2-page Letter PDF. It is made by printing `index.html` to PDF (the print styles are in the file), so regenerate it after every edit to the page.
- `wrangler.jsonc`: Cloudflare Workers config. Every push to `main` deploys the site and keeps `louis.maplecalcs.org` attached.

## Rules for the content

- Facts follow Louis's LinkedIn profile (titles, dates, employment type). Change LinkedIn and this page together.
- This page is separate from the company site (blancautomata.com) on purpose: no "hire my company" pitch here, and no CV there.
- `<meta name="robots" content="noindex">` keeps the page out of search engines while it is a draft. Remove that line once the CV is in use.
- The contact email is blanc@blancautomata.com, by Louis's choice: it is also his business address.

## History

The earlier consultant site that used to be in this repository is kept on the branch `archive/consultant-site`.
