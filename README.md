# LoontHet

LoontHet ("is it worth it?") shows Dutch homeowners what an upgrade really costs after subsidies, and how many years it takes to earn back. It covers insulation, glazing, heat pumps and solar panels.

It is one static page (`index.html`) with no build step and no server. The address lookup calls two free public services straight from the browser:

- **PDOK Locatieserver**: turns postcode and house number into an address, gemeente and coordinates.
- **BAG WFS (PDOK)**: gives the build year and living area of the home.

The energy label and gas use are estimated from the build year. WOZ value and the real energy label are entered by hand. Their official lookups (wozwaardeloket.nl, EP-Online) have no free browser API.

## What it covers

- Dutch (default) and English, with a language switch
- Countdown to the 1 January 2027 ISDE and net metering changes
- A home plan that orders upgrades by year within a budget, with a rough label jump
- A quote check against typical prices
- An ISDE application checklist saved in the browser
- National ISDE subsidy rules for purchases in 2026 and in 2027
- Gemeente insulation subsidies for Amsterdam, Utrecht and Haarlemmermeer
- Solar returns after net metering ends on 1 January 2027

Rules were checked on 2 December 2026. Prices, gas saved per m² and the ISDE rates for roof and floor insulation are rough defaults and still need checking.

## Deploy for free (Cloudflare Pages)

The site is hosted on Cloudflare Pages straight from this private repository. Every push to `main` goes live automatically, and pull requests get their own preview link.

One-time setup:

1. Sign up at https://dash.cloudflare.com/sign-up (free plan).
2. Go to **Workers & Pages**, then **Create**, then the **Pages** tab, then **Connect to Git**.
3. Connect GitHub and allow access to `sunil-babu/Loonthet` only.
4. Pick the repository and use these settings:
   - Project name: `loonthet` (the site becomes `https://loonthet.pages.dev`)
   - Production branch: `main`
   - Framework preset: None
   - Build command: leave empty
   - Build output directory: `/`
5. Click **Save and Deploy**.

A custom domain such as loonthet.nl can be added later under the project's **Custom domains** tab.

`_headers` sets basic security headers and caching for Cloudflare.

## Run locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Disclaimer

Results are estimates, not quotes or financial advice. Always check the official subsidy pages before you buy.
