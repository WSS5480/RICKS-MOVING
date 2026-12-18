# HANDOFF — Rick's Moving & Storage "Move Desk" (sales demo)

## Start here (next AI session)
- Owner: Steve Smith. Terse, phone-first. Wants results, links at the end of every reply, Dev Billing link (https://dev-billing.onrender.com) at the end of conversations.
- Rules: every app gets pull-down-to-refresh on phones (standing rule, Dec 17 2026); wrapped cards/dropdowns on phones (no sideways tables); headers aligned with their data (numbers right); every summary tile drills down with a Back button; Render env vars by exact name; give clickable Render links; don't attach raw code in chat — deploy, save a copy to his PC, send the link + what changed. Never go idle after giving an ETA.
- Update this file in the same commit as every change.

## What it is
Sales demo for Rick's Moving & Storage LLC, 4005 W US Hwy 83, McAllen TX (DOT 1082164, (956) 631-5764). Steve is selling it to them. Sample data only, stored in the browser (localStorage key `ricks_demo_v1`). "Reset demo data" link in the footer.

## Modules
1. Office dashboard — tiles (today, upcoming, quotes, booked revenue, units rented, past due, avg review) all drill down.
2. Get a Quote — customer instant estimate (size, miles, extras) → book with $100 deposit → texts confirmation.
3. Dispatch — day board by crew/truck, unassigned jobs flagged.
4. Crew Phone — crew's job list, maps links, one-tap status (texts customer each step).
5. Storage — 48 units (S/M/L/Climate), paid/due/open, rent/move-out/payment, text all past-due.
6. Updates & Reviews — text log, star ratings; 4–5★ → Google review link, 1–3★ → routed to Rick.

Pricing lives in the `RATES` object at the top of the script (crew hourly by crew size, truck fee, mileage over 25 mi, extras).

## Build / run / ship
- Single file: `index.html`. No build step. Open it in a browser to run.
- Render: static site, publish path `./`, build command `echo ok`.

## Change log
- 2026-12-17: v1 demo built (all six screens), tested headless at phone width, no JS errors.
- 2026-12-17: Personalized for Rick's — their logo (logo.png, from ricksmovingandstorage.com), brand red #C8222A + Texas blue, Playfair Display/Open Sans, tagline "Striving for Excellence", "Trusted Texas Movers Since 1991", their real service list, phone/email/DOT in footer.
- 2026-12-17: Live at https://ricks-moving.onrender.com (Render static site in the Karaoke workspace — MY APPS hit the 25-service cap; Steve deleted oddable-preview to free the slot).
- 2026-12-17: Professional redesign — sidebar nav (desktop) + bottom tab bar (phone), SVG icons instead of emoji, Source Sans 3 + Playfair Display, ink/blue with Rick's red only for actions and alerts, aligned job table (wraps to cards on phone), plain-language copy. Added pull-down-to-refresh. Fixed 'today' using UTC (after 6 PM Central it showed tomorrow) — now local date; storage key bumped to ricks_demo_v2.

## Decisions
- 2026-12-17: Steve asked to make it more professional, and for pull-down refresh on this and every build going forward.
- 2026-12-17: Steve asked to add Rick's logos and personalize the demo.
- 2026-12-17: Scope = quotes & booking, crew/truck dispatch, storage units, customer updates & reviews (Steve picked all four).
- 2026-12-17: Rick is a client to sell to → demo + estimate in Dev Billing.
- 2026-12-17: Demo is client-side only (no backend) so it can be shown today; the production version needs a database, real SMS (e.g. Twilio), card deposits (Stripe), and logins.

## Open items
- Dev Billing estimate for Rick's.
- Production: Postgres backend, Twilio SMS, Stripe deposits/storage autopay, Google review link, staff logins.
