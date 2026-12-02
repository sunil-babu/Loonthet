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

## Deploy for free

Any static host works. Pick one.

**GitHub Pages**

1. Make this repository public (Settings, General, Danger Zone, Change visibility). Pages on private repositories needs a paid GitHub plan.
2. Go to Settings, Pages, and set Source to **GitHub Actions**.
3. Push to `main`, or run the "Deploy to GitHub Pages" workflow by hand. The site appears at `https://<your-username>.github.io/loonthet/`.

**Netlify or Cloudflare Pages** (works with a private repository)

1. Sign in with GitHub and import this repository.
2. Leave the build command empty and set the publish directory to `/`.

## Run locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Disclaimer

Results are estimates, not quotes or financial advice. Always check the official subsidy pages before you buy.
