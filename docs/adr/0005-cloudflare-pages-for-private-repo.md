# 5. Host the static site on Cloudflare Pages so the repository can be private

**Status**: Accepted (amends ADR-0004: same static build, different host)

**Context**: ADR-0004 published the static build with GitHub Pages. The owner wants the
repository private; on a free GitHub plan, Pages only serves public repositories, so the
site would go offline.

**Decision**: Keep the GitHub Actions workflow (IGDB export every 6 hours, static build)
and deploy its output to Cloudflare Pages with `wrangler pages deploy`. The workflow
creates the Pages project on its first run and reads the project's `pages.dev` address
from the Cloudflare API for the links inside the calendar feeds (or uses the `SITE_URL`
repository variable once a custom domain is attached). The site is served from the root
path, so the frontend builds with base `/`.

**Why**: Free, works from a private repository, includes HTTPS and custom domains (#6),
and changes only the deploy step. Trade-offs: two secrets to manage (`CLOUDFLARE_API_TOKEN`,
`CLOUDFLARE_ACCOUNT_ID`); the site address moves from `happyspartan.github.io/...` to
`<project>.pages.dev`, so feed subscriptions made against the old address must be
re-added.
