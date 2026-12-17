# The weekly ad

How the CVS weekly ad gets into Couponeer each week. Back to the [README](../README.md).

![The weekly ad: Flipp's public data, the circular, items become deals, checks, region editions, the page viewer](../assets/diagrams/weekly-ad.png)

## 1. Flipp's public data

Flipp publishes store flyers as public data, looked up by ZIP code. Each week Couponeer fetches the CVS weekly ad for every store area its shoppers use, and for the default area shown to shoppers who have not picked a store. It needs no key and costs nothing.

Flipp receives a ZIP code and public flyer and item ids, nothing else: no user id, e-mail or cookie. Requests are spaced out one at a time, retried after a pause when Flipp is busy, and capped each week.

## 2. The circular

One ad for one week is a **circular**. Flipp gives its pages and the position of every item on them. The app rebuilds a picture of each page from the printed blocks, so the owner can look through the ad page by page.

## 3. Items become deals

Each item, about 280 a week, is read into a deal: its name and brand, its price text, its sale, its reward, its fine print and its dates. A deal can be:

| In the ad | What it is |
|---|---|
| "Buy 2, get $5 ExtraBucks Rewards" | a reward: CVS store cash printed on the receipt |
| "Buy 1, get 1 50% off" | a buy-get sale |
| "25% off" | a percent-off sale |
| "$4.99" or "2 for $8" | a printed price |

Each deal is also given a category (oral care, laundry, vitamins and so on) from the words of the ad, which is how plans can stay in one part of the store.

## 4. Checks before it goes live

A new ad goes live by itself only when all of these hold:

- at least 98% of its items were fetched,
- it has at least 100 deals,
- its dates are a Sunday to Saturday week,
- its deal count is within 70% to 130% of the last ad's.

Otherwise it waits for the owner, with the reason written down. A bad re-fetch never replaces an ad that is already live.

## 5. Region editions

CVS prints different flyers for different regions. An **edition** is one ad for one week. Store areas that get the same flyer share one edition, so it is fetched once. Each shopper sees the edition for their own store, and plans are generated per edition. A shopper's store is private to them; the owner sees only how many shoppers use each area.

## 6. The page viewer

The owner reviews an ad in one place: the page picture, with zoom and pan, and the list of that page's deals beside it. Selecting a deal outlines its block on the page; tapping a block finds its deal in the list. Each deal can be edited in place or marked "Not a deal", a "Needs a look" filter shows the deals the checks flagged, and the whole ad is approved or rejected from the top. This page is on the private address only.

![The weekly ad page viewer](../assets/screenshots/ad-viewer.png)
*The page viewer: one page of the ad with its deals outlined, and the list beside it.*

## What happens next

Many deals in the ad print no price, only a reward. Those prices are found on CVS.com: see [finding prices](finding-prices.md). Deals also arrive from CVS.com itself and from shoppers: see [where deals come from](deals.md).
