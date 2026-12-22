# lab-ai

Stable entry point for the Vignali Lab AI assistant.

The assistant itself runs on a lab workstation and is exposed through a Cloudflare Quick Tunnel,
which draws a **new random hostname every time it restarts**. This repository hosts a tiny
GitHub Pages redirect so the link published on the lab website never has to change:

- `index.html` — reads `url.json` and forwards the visitor to the current address.
- `url.json` — rewritten and pushed automatically by the workstation each time the tunnel starts.

Entry point: <https://pitt-vignali-lab.github.io/lab-ai/>

Access to the assistant itself requires an account that a lab admin has approved; this page only
forwards, it does not grant access.

> Note: GitHub Pages and the raw file are served through a CDN, so for a few minutes after a
> restart this page can still point at the previous address.
