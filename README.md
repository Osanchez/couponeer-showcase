<p align="center">
  <img src="assets/logo.png" alt="Couponeer logo" width="120">
</p>

<h1 align="center">Couponeer</h1>

<p align="center">Turns the CVS weekly ad into shopping plans: what to buy, which coupons to clip, and the order of trips so one trip's rewards pay for the next.</p>

<p align="center">
  <strong><a href="https://couponeer.osanchezdev.com">Live site</a></strong> (opens straight into a read-only demo account, no sign-in; create an account to save plans) ·
  <a href="docs/weekly-ad.md">The weekly ad</a> ·
  <a href="docs/finding-prices.md">Finding prices</a> ·
  <a href="docs/deals.md">Where deals come from</a> ·
  <a href="docs/plans.md">Building a plan</a> ·
  <a href="docs/shopper-flow.md">The shopper's path</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="docs/how-it-was-built.md">How it was built</a>
</p>

<p align="center">
  <img src="assets/screenshots/plan.png" alt="A Couponeer plan: trips in order, each as a receipt with items, coupons, a total and the ExtraBucks it earns for the next trip" width="100%">
</p>

## Why it's different

Most coupon sites list deals. Couponeer does the math a seasoned couponer does in their head.

CVS pays store rewards called ExtraBucks: buy two of something, get $5 back on your receipt. That $5 can pay for part of the next trip. Couponeer reads the whole weekly ad, finds the coupons that stack on each deal, and a solver puts the purchases in the order that costs the least cash. One trip's rewards pay for the next.

Every plan is shown as receipts with the arithmetic written out, so it can be checked at the register. Plans stay current: when the ad or a price changes, every kept plan is priced again, and a plan that no longer works says why.

It is honest about what it does not know. A coupon is only put on a product it clearly covers. A product that only might qualify for a reward is shown as "likely", and ready-made plans never count on it.

## What it is

Couponeer is a web app for phones and desktops that installs to the home screen. Each week it fetches the CVS weekly ad for each store area its shoppers use, reads every item into a deal, and looks up missing prices on CVS.com. It then generates ready-made plans for in-store trips and for one online order, and lets a shopper build a deal of their own.

The app, its database and its background jobs run in containers on one Mac mini at home. The public reaches it only through a Cloudflare tunnel, so no port is open.

## The system

![The Couponeer system: shopper, Cloudflare, the web app and API on a Mac mini, Postgres and OCR, and the outside sources Flipp, CVS.com and Claude](assets/diagrams/system.png)

A phone or browser reaches the web app through Cloudflare. The web app passes data requests to the API, which owns the deals, coupons, plans and accounts and runs the background jobs. It reads the weekly ad from Flipp, listing pages from CVS.com, and asks Claude to read photos. More in [docs/architecture.md](docs/architecture.md).

## Features

- **Ready-made plans each week.** Budget plans, fewest-trips and stock-up plans, plans for one area of the store (beauty, personal care, home, health, family), and plans built around a single offer. See [building a plan](docs/plans.md).
- **In store or online.** In-store plans run over several trips. Online plans are one CVS.com order, with shipping counted.
- **Plans as receipts.** Trip by trip, every item, coupon and reward, down to a grand total, with estimated sales tax for the shopper's area.
- **Coupons to clip.** A checklist in trip order. Each coupon opens a window with a tag for where it came from and a crop of the ad page it was printed on.
- **Build a deal.** Pick the offers you want and the plan is worked out again at once. Suggestions say why they fit: same aisle, and what they add for what they cost.
- **Every offer, with the math.** Each ExtraBucks offer in the ad, the cheapest way to qualify, the coupons it uses and the net cost.
- **Your store's ad.** Shoppers pick their store; areas that get the same flyer share one edition. See [the weekly ad](docs/weekly-ad.md).
- **Shopper reports.** Anyone can mark a deal "Not valid". Photo reports, where a picture of a sale sign becomes a deal for shoppers of the same ad, are behind a switch the owner controls. See [where deals come from](docs/deals.md).
- **Saved plans** in each shopper's account, plus their own shelf prices for items the ad doesn't price.
- **A home page with a voxel model of the store**, and light and dark modes.

## Screenshots

![The sign-in page](assets/screenshots/login.png)
*The front door: a receipt-style sign-in with money falling behind it. The live site skips it and opens in a read-only demo account.*

![This week's plans](assets/screenshots/deals.png)
*This week's plans as cards: what you pay, the percent saved, trips and items, with an in-store and online switch.*

![A plan](assets/screenshots/plan.png)
*One plan, trip by trip: each trip is a receipt, and the ExtraBucks it earns roll into the next.*

![The coupon window](assets/screenshots/coupon-window.png)
*The coupon window: where the coupon came from, the block of the weekly ad it was printed in, and the clip checkbox.*

![Build a deal](assets/screenshots/build-a-deal.png)
*Build a deal: pick offers and the totals and trip count update at once; suggestions say why they fit and what they add for what they cost.*

![Offers only on CVS.com](assets/screenshots/site-offers.png)
*Every ExtraBucks offer with its math. Offers that CVS.com shows but the printed ad does not are marked "On CVS's site, not in the ad".*

## Tech stack

| Part | Built with |
|---|---|
| Web app | Next.js, React and TypeScript; Three.js for the voxel store |
| API and jobs | Python, FastAPI and SQLAlchemy |
| Database | PostgreSQL |
| Plan solver | Google OR-Tools (CP-SAT) |
| Reading photos | PaddleOCR in its own container, and Claude for reading sale signs and ad pages |
| Hosting | Docker Compose on OrbStack, on a Mac mini |
| Public access | Cloudflare Tunnel |

## How it was built

Couponeer was built by AI coding agents under one owner's direction. **Claude Code** acts as the orchestrator: it reads the code, writes each change as a numbered amendment in a decisions log, and asks the owner the open questions. Worker agents then build each unit against a written brief, and the work is checked by tests in Docker, a fresh reviewer agent for risky changes, and screenshots in headless Chrome. See [docs/how-it-was-built.md](docs/how-it-was-built.md).

![How it was built: the owner asks, the orchestrator plans, the owner decides, workers build, checks, deploy](assets/diagrams/how-it-was-built.png)

## About this repository

The source code of Couponeer is private. This repository is the project's public write-up: text and images only. See [NOTICE.md](NOTICE.md).

---

Built by Omar Sanchez. Live site: https://couponeer.osanchezdev.com
