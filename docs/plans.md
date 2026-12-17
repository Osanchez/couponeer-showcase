# Building a plan

How deals, coupons and rewards become ordered trips. Back to the [README](../README.md).

![Building a plan: deals, coupons and ExtraBucks go into the solver, which produces trips in order and kept plans](../assets/diagrams/plans.png)

## The inputs

1. **Deals,** with the best price known for each product (the shopper's own, the ad's, or CVS.com's; see [finding prices](finding-prices.md)).
2. **Manufacturer coupons,** each put only on the products it covers.
3. **ExtraBucks rewards:** "buy two, get $5" or "spend $30, get $10", paid on the receipt as store cash for a later trip.

## The solver

Google OR-Tools' CP-SAT solver chooses which items to buy and in which trip, so the shopper pays the least cash. It follows the register's rules:

- A spend target counts the sale price, before coupons and rewards.
- Rewards earned on a trip can only be spent on a later trip, and never more than that trip costs.
- Each reward pays once per household per week.
- Each coupon is used once, and never takes off more than the item costs.
- One CVS promotion printed as several ad items pays its reward once.

A plan can also have a cash budget, a number of trips, and a limit per trip. The solver gives each try a few seconds, and stops early once it has proved the best answer.

## Trips in order

A plan reads as a stack of receipts: each trip's items, the coupons and rewards taken off, what you pay, and the ExtraBucks it earns for the next. The page ends with a grand total, an items list grouped by category, and a list of coupons to clip in trip order. Sales tax is estimated from the shopper's ZIP code, item by item, under that state's rules.

![A plan](../assets/screenshots/plan.png)
*A plan, trip by trip.*

## Ready-made plans

Each edition of the ad gets its own plans, generated in the background whenever the ad, a price, a coupon or a link changes. The generator tries many recipes:

- **Presets:** a cheap start, fewest trips, balanced and stock-up, plus several cash budgets and "most items" plans.
- **One part of the store:** beauty, personal care, home, health, family, food and so on, at a few budgets, using only items from that part.
- **Built around one offer**, for offers no other plan uses.
- **Earn, then get:** for parts of the store with no rewards this week (food, often), one or two cheap reward offers pay for sale items there.

A plan is kept when it saves enough (most need 30%) and fits its limits.

## Kept plans

A plan is its items and amounts; the same items are the same plan, whoever finds it. Plans are never deleted:

- When the ad changes, every kept plan is priced again with exactly its items. Same money: nothing changes. Different money: it shows the change.
- A plan that can no longer be bought is marked ended, with a plain reason: "Colgate Total is no longer in the ad." It is tried again at every generation and comes back if it can.
- Shoppers save plans to their account, and can open a saved plan later.

## In store and online

| | In-store plans | Online-order plans |
|---|---|---|
| Deals | the weekly ad and shopper reports | the weekly ad plus CVS.com's own offers and sales |
| Trips | up to 14 | one CVS.com order |
| Coupons | digital, and printable ones on request | digital only |
| Shipping | none | counted; ready-made online plans always reach free shipping |
| Rewards earned | spent on later trips | shown apart, for a later store trip |

Online plans are judged by what the order saves plus the ExtraBucks it earns for a later store trip, because weekly-ad ExtraBucks are spent in store.

## The coupon window

Each coupon in a plan has a checkbox to mark it clipped, and opens a window with:

- a tag for where it came from: weekly ad, CVS digital coupon, paper coupon or CVS store coupon;
- a crop of the ad page where it was printed, or the product's photo when there is none;
- the line the ad printed, the clip-by and end dates, what it takes off in this plan, and the items it is used on.

![The coupon window](../assets/screenshots/coupon-window.png)
*The coupon window, with its source tag and the ad crop.*

## Build a deal

A shopper can also build a deal of their own: pick the offers they want, and the plan holds only those, worked out again with every tap. Up to four suggestions follow, each with its reason: "Same aisle as your picks" or "Nearby aisle", what it costs more and what it gets, and the ExtraBucks the plan would otherwise leave unspent. Limits, printable coupons and likely-eligible products are behind Options.

![Build a deal](../assets/screenshots/build-a-deal.png)
*Build a deal: picks, the totals and trip count, and suggestions that say why.*
