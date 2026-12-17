# The shopper's path

What a shopper does, screen by screen. Back to the [README](../README.md).

![The shopper's path: open, this week's plans, a plan's steps, clip coupons, save, build a deal](../assets/diagrams/shopper-flow.png)

## 1. Open

The [live site](https://couponeer.osanchezdev.com) opens straight into a shared demo account, with no sign-in, so anyone can try it. Normally the front door is a sign-in page drawn as a paper receipt, with pixel-art bills and coins falling behind it. The site installs to a phone's home screen and opens full screen, with a tab bar at the bottom.

![The sign-in page](../assets/screenshots/login.png)
*The sign-in page.*

After signing in, the home page is a voxel model of the shopper's store that builds itself block by block, with the ad's dates and the number of plans ready. A shopper picks their store once, so they see their own region's ad.

## 2. This week's plans

The plans page shows this week's ready-made plans as cards: the items, what you pay and what you save. A switch shows in-store plans or online-order plans. A category control narrows the list to plans for one part of the store; it can pick several at once.

![This week's plans](../assets/screenshots/deals.png)
*This week's plans.*

## 3. A plan's steps

A plan opens to its trips in order. Each trip is a receipt: the items, the coupons and ExtraBucks taken off, what you pay, and the ExtraBucks you earn for the next trip. Each item links to its page on CVS.com. The plan ends with a grand total. If the ad has changed since the plan was made, the plan says what changed.

![A plan](../assets/screenshots/plan.png)
*One plan, trip by trip.*

## 4. Clip coupons

Above the trips, two tabs: "Coupons to clip" and "Items you get". Each coupon has a checkbox to mark it clipped in the CVS app, remembered for that ad. Tapping a coupon opens its window: where it came from, the block of the weekly ad it was printed in, its dates, and the items it is used on. The list can be copied as text.

![The coupon window](../assets/screenshots/coupon-window.png)
*The coupon window.*

Couponeer never signs in to a store account and never clips coupons for the shopper. The "Open CVS deals" button takes them to CVS to do it.

## 5. Save

"Save plan" keeps the plan in the shopper's account, to open at the store.

## 6. Build a deal

"Build a deal" is for shoppers who know what they want. Search or browse the reward offers, tap + on the ones you want, and the trips are worked out again at once. A bar stays visible with what you picked, what you pay and what you save. Suggestions below say why they fit. The deal can be saved, copied as text, or printed.

![Build a deal](../assets/screenshots/build-a-deal.png)
*Build a deal.*

How plans are made behind these screens: [building a plan](plans.md).
