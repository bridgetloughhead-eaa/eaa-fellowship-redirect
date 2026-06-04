# eaa-fellowship-redirect

Static GitHub Pages site whose only job is to redirect the old
`fellowship.eaa.org.au` domain to the current Intro Course landing page at
<https://introcourse.eaa.org.au/>.

GitHub Pages allows only one custom domain per repo, so the introcourse repo
(`eaa-fellowship-landingpage`) holds `introcourse.eaa.org.au` and this repo
holds the old `fellowship.eaa.org.au` and bounces visitors across.

- `index.html` — meta-refresh + JS redirect to introcourse.eaa.org.au
- `404.html` — same redirect, so any old sub-path also bounces
- `CNAME` — claims the `fellowship.eaa.org.au` custom domain

DNS for `fellowship.eaa.org.au` is managed by Nathan Sherburn.
