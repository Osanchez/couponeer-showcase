# Architecture

A high-level view of how Couponeer is put together, where it runs, and how it is kept safe. Back to the [README](../README.md).

![The Couponeer system](../assets/diagrams/system.png)

## The parts

| Part | What it does |
|---|---|
| Web app | Next.js, React and TypeScript. Every page the shopper sees. It passes data requests on to the API, so the browser only ever talks to one address. |
| API | Python and FastAPI. Deals, coupons, accounts, saved plans and the plan solver. |
| Background jobs | Threads and processes inside the API: the weekly ad import, the price lookups, the plan generator, and product photos. Heavy work runs in its own process, so shoppers are not slowed down. |
| Postgres | Every deal, plan, account and price. |
| OCR service | PaddleOCR in its own container. Reads the text in photos of sale signs. |
| Flipp | The weekly ad, as public data by ZIP code. |
| CVS.com | Category and brand listing pages, for prices and offers (see [finding prices](finding-prices.md)). |
| Claude | Reads photos of sale signs, and ad pages uploaded by the owner. |

## How a request flows

1. A phone or browser opens the site.
2. Cloudflare answers over HTTPS and carries the request down a tunnel.
3. The web app renders the page and asks the API for data.
4. The API reads the stored plans from Postgres. Shopper requests never wait for the solver to generate plans; those are made ahead of time in the background.
5. Building a deal of one's own runs the solver at once, within per-user limits.

## Plans stay current by themselves

Every minute, the API compares a fingerprint of everything plans depend on (the date, the ad's deals, coupons, product links and prices) with the one stored with the plans. When it differs, the plan generator runs as a separate, low-priority process. So a new ad, a price lookup or a price edit leads to new plans without anyone doing anything.

## Deployment: where it runs

![Deployment](../assets/diagrams/deployment.png)

Everything runs on one Mac mini at home, as a Docker Compose project in OrbStack: the web app, the API, Postgres, the OCR service, and the Cloudflare tunnel. Deploying is a database backup, then the Mac mini pulls the code and rebuilds.

## Safety

- **No open ports.** The Cloudflare tunnel is a container that dials out to Cloudflare. It shares a network with the web app only, and cannot reach the API, the database or the OCR service. The API and the database publish no port on the host.
- **Two doors, one app.** The public address and the private network reach the same web app. On the public address, every admin page and admin API route answers "not found", even for the owner. Admin work, uploads included, is done on the private network.
- **Sign-in everywhere.** Every page and API route needs a session, apart from the sign-in and sign-up pages.
- **Limits.** Failed sign-ins, sign-ups, plan building and other reads are rate-limited per address or per user. Request bodies are capped in size.
- **Cloudflare.** HTTPS always, bot protection on, and the tunnel serves exactly one hostname.
- **Secrets.** Only in the server's own settings file. Never in git, logs, or anything sent to the browser.
- **Backups.** A nightly database dump is checked (it must unzip and be large enough) and the last 14 are kept, beside the ones made before each deploy.
- **Privacy.** A shopper's store is private to them. Flipp only ever receives a ZIP code. Photos of sale signs lose their location data and are deleted once read.

## The live demo

The public site opens straight into a demo account, with no sign-in, so a visitor can try the planner on this week's real ad. Admin pages stay closed on the public address.
