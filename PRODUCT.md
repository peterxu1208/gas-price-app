# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

The owner and a small circle of people they share the link with. The app is also
shown in a classroom demo. Some use is on phones, some on desktop. Wider or public
use is not planned; treat it as undecided, not as a goal.

## Product Purpose

A map that shows gas prices. It puts price-tagged pins for nearby stations on screen
fast, so you can tell at a glance what each station charges for your grade and which
one is cheapest. From there you open a station and navigate to it.

Success means that within the first few seconds of opening, the pins are up and
readable. The pins are what make someone understand what the app is.

The starting place depends on the visitor's state:
- with no saved home, the device location (or a Waltham fallback if location is declined);
- once a home is set, the saved home;
- otherwise wherever they search.

So no single default view can be assumed.

## Positioning

A map built only for searching gas prices. Grade and brand filters change the map
as you adjust them, and the results follow your preferences: which grade to show and
which brands to trust. It is also a personal learning project. It makes no claim to
beat GasBuddy or Google Maps on coverage.

## Operating Context

- **Typical use:** deciding where to get gas, nearby or around a searched place.
- **Ways to set the area:** a search bar, a saved home (stored per device), and "stations near me".
- **Filters:** grade (Reg / Mid / Prem), brand (majors, plus Other for independents), and radius (0.5–5 mi).
- **Independents off by default (deliberate, confirmed 2026-12-08):** "Other" starts unchecked because the owner doesn't buy gas at independent stations. "Cheapest" therefore means the cheapest among the brands shown; this is intended behavior, not a data-honesty gap.
- **Station cards:** hover a pin (desktop) or tap it (phone) to see all grades, how fresh the price is, open/closed, and a Navigate link.
- **"Ask the map" chat:** answers in plain text and drives the map (moves it, sets filters, opens cards). It is gated by a passcode and is the centerpiece of the classroom demo.

## Capabilities and Constraints

- **Data:** live from Google (Places API (New) for prices, Geocoding for search) through Vercel serverless functions in `api/`.
- **Results:** capped at 20 per search, ranked by Google rather than by distance.
- **Prices:** only as fresh as Google's data; the card shows how old each price is.
- **Stack:** static HTML/CSS/vanilla JS with no build step. Leaflet draws the map on CARTO Voyager tiles, with Esri as the backup. All network calls go through `services.js`.
- **Deploy:** files are uploaded to GitHub through its web interface, and Vercel deploys them automatically. The local folder is not a git repository.
- **Local preview:** there are no `/api` functions locally, so a plain local server shows the UI without live prices.
- **Chat:** uses OpenAI `gpt-6-luna` on the server side. It needs `CHAT_PASSCODE` so the public URL can't spend the owner's credit.
- **Docs:** `DECISIONS.md` lists the fragile UI behaviors (hover timing, edge chips, pointer events) and the decisions not to reopen without a reason. `DATA-SHAPE.md` records the data shapes.

## Brand Commitments

- The name is **Hope Ave Fuel**, after 60 Hope Ave, Waltham, the fallback location.

## Evidence on Hand

- Live, same-day station prices on the deployed app at https://gas-price-app-nu.vercel.app.
- There are no users, testimonials, metrics or press. Do not invent any.

## Product Principles

1. **Pins first.** Price pins are the product's first impression; nothing should delay or hide them.
2. **The map reflects my preferences.** Grade and brand choices change what you see immediately, with no apply step.
3. **Every view leads to a decision.** The path from seeing a price to navigating there stays short.
4. **Honest data.** Show how fresh a price is and when it is missing. Never imply coverage or accuracy the data doesn't have.
