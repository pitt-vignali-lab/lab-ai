# lab-ai

Stable entry point for the Vignali Lab AI assistant.

The assistant runs on a lab workstation behind a Cloudflare Quick Tunnel, which draws a new
`*.trycloudflare.com` hostname every time it restarts. This repository holds two things:

| File | Role |
| --- | --- |
| `url.json` | The pointer: the current hostname, whether the service is up, and when that was last written. Pushed automatically by `scripts/6_publish_url.ps1` on the workstation. |
| `index.html` | The redirect page. Deployed to **Cloudflare Pages**, not to GitHub Pages. |

## Why the page is not served from here

GitHub Pages builds through a `pages-build-deployment` Actions workflow, and this organisation
disables Actions, so the build never runs (`gh api repos/pitt-vignali-lab/lab-ai/pages` reports
`status: null` with zero builds). Rather than change the organisation's Actions policy for the
sake of one static file, the page is hosted on Cloudflare Pages.

The page does **not** read the `url.json` sitting next to it. It is deployed once and fetches
<https://raw.githubusercontent.com/pitt-vignali-lab/lab-ai/main/url.json> instead, because:

- `raw.githubusercontent.com` serves straight from the repository - no Pages build, no Actions.
- It sends `Access-Control-Allow-Origin: *`, so the cross-origin read is allowed.
- Its 5-minute `Cache-Control` is defeated by a unique query string per load.

So a tunnel restart only has to push `url.json`; the deployed page never needs redeploying.

**Known lag.** Measured on 2026-12-22: a push takes about 30-60 seconds to appear on the raw
endpoint, so for roughly a minute after a tunnel restart this page can still hand out the previous
hostname. Reloading clears it.

## Safety

The page is public and forwards automatically, so it only follows a URL that is `https` and whose
host ends in `.trycloudflare.com` or `.cfargotunnel.com`. Anything else is shown to the visitor
instead of being followed, which keeps an edit to `url.json` from turning this into an open
redirect. A pointer older than 24 hours is flagged as possibly stale rather than followed silently.
