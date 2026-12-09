# autokiss_co

Static site for autokiss.co.

- `/` — `index.html` ("Happy World!")
- `/rates/` — `rates/index.html`: tap-through quiz lander. CTA `https://trk.viewapproval.com/cf/click/1` (ClickFlare tag inlined), Meta Pixel `1811129596764541` (PageView only). Edit `RATES_PAGE_CONFIG` near the bottom of the page.
- `/privacy-policy.html`, `/terms.html` — policy pages (`legal.css`, `privacy.css`). Their back links return to the page the visitor came from, falling back to `/rates/`.

Serve the repo root as the site root (e.g. Coolify static site, base directory `/`).
