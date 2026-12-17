# Mario's Mexican Restaurant: demo website

Concept site for **Mario's Mexican Restaurant**, 209 East St, Hutto, TX 78634, (512) 846-1778.
Live: https://corbancarroll-1.github.io/marios-mexican-hutto-demo/

## The pitch
645 Google reviews and 4.4★, but no website: Google shows "Add website", and searchers only find stale allmenus/Uber Eats copies (Uber Eats closed the listing in 2022). This site gives them the real numbered menu with prices, one hours block with live open/closed, a "beat the rush" chart from Google's popular times, and tap-to-call.

## Real vs. guessed
| Item | Source |
|---|---|
| Name, address, phone, 4.4★ / 645 reviews, daily 7 AM–3 PM, no website | Google Maps (Dec 2026) |
| Breakfast, breakfast tacos, kids and drink prices | Mario's printed menu (customer photo on Google Maps) |
| Lunch items (tacos, enchiladas, BBQ plates, starters) | Old Uber Eats menu: **no prices, confirm list** |
| Since 2004 | Lead research, **confirm** |
| Busiest 10–11 AM | Google popular times |
| Photos | Customer photos on Google Maps |
| Holiday closures | **Guess** |

Look: Alfa Slab One + Public Sans, awning green / chile red / mustard, scalloped awning edge.

## Stack & standards
- Plain HTML/CSS/JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
- Fonts self-hosted from Fontsource (SIL OFL, see `assets/fonts/OFL-LICENSE.txt`).
- Security: strict CSP (no inline JS/CSS, no third-party hosts), HSTS, nosniff, frame-deny, referrer and permissions policy in `_headers` and `vercel.json`. JSON data is validated before use and rendered with `textContent` only. Demo forms validate on the client, have a honeypot, and send nothing.
- Accessibility: semantic landmarks, skip link, visible focus, keyboard tabs and menu (Escape closes), labelled fields with inline errors, count-ups announce the final number only, pausable ticker, all motion off under `prefers-reduced-motion`. axe-core (WCAG 2.1 A/AA): 0 violations, desktop and 390px mobile, no horizontal scroll.
- Live open/closed status in Central Time from `data/hours.json` (where present): the owner edits one file.

## Before going live
- Confirm everything marked Confirm / Demo / Prices to add on the page.
- Swap Google Maps customer photos (or illustrations) for the business's own.
- Wire any form to a real endpoint and add its host to `connect-src` / `form-action`.
