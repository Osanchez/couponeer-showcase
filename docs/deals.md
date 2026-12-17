# Where deals come from

The three sources of the week's deals, and which plans may use each. Back to the [README](../README.md).

![Where deals come from: the weekly ad, CVS.com, shopper reports, the week's deals, in-store plans and online-order plans](../assets/diagrams/deals.png)

## 1. The weekly ad

Most deals come from the printed CVS weekly ad, fetched each week (see [the weekly ad](weekly-ad.md)).

## 2. CVS.com

CVS.com shows offers the printed ad does not:

- **ExtraBucks offers only on CVS.com.** An offer text seen on CVS.com products that matches nothing in the ad becomes an offer of its own, linked only to the products it was seen on. It is marked "On CVS's site, not in the ad", with a note to check the shelf tag or the CVS app before buying.
- **Sales only on CVS.com.** Products CVS marks with a sale that the ad does not have are grouped by brand and sale into deals of their own.

The owner can switch any of these off. A deal that disappears from CVS.com is hidden, never deleted, and comes back if CVS shows it again.

![Offers only on CVS.com](../assets/screenshots/site-offers.png)
*Offers that CVS.com shows and the printed ad does not are marked "On CVS's site, not in the ad".*

## 3. Shopper reports

A shopper can photograph a sale sign in the store:

1. The photo is re-encoded without its location data and kept in a private folder.
2. A local OCR service reads its text. If the sale is one the app already knows, the report ends there.
3. Claude reads the sign: the product, the price or sale, and the dates.
4. Fixed rules decide whether it goes live, joins a deal that already exists, asks the shopper to pick the product, or waits for the owner. New accounts, large discounts and odd prices or dates always wait.

The photo is deleted once it has been read, whatever the outcome. A reported deal shows only to shoppers who get the same ad edition, and it ends no later than three weeks after it was sent. Photo reports sit behind a switch the owner controls, with daily and monthly limits on readings.

## 4. The week's deals

Every deal carries its source, and the plans and offer pages show it. Two rules apply to all of them:

- **"Not valid."** Any shopper can mark a deal as not valid (ended, wrong price, not at this store). Votes count only from accounts that are a few days old and not voting in bulk, and nobody can see a count. Enough of them take the deal out of that edition. The owner's decision always wins.
- **Coupons only where they fit.** A coupon is put on a product only when its brand, words and size clearly cover it. When the fit is unsure, the coupon is left off: the worst case is a missed saving, never a coupon that fails at the register.

## 5. In-store plans

In-store plans use the weekly ad and shopper reports, never a deal that only CVS.com shows. They can run over several trips, so ExtraBucks earned on one trip pay for a later one.

## 6. Online-order plans

Online plans use the weekly ad plus CVS.com's own offers and sales, never a shopper report or a deal the ad marks in-store only. Each is one CVS.com order with digital coupons only, and shipping counted. How both kinds are built: [building a plan](plans.md).
