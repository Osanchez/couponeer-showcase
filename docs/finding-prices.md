# Finding prices

How Couponeer finds prices and products for deals the ad does not price. Back to the [README](../README.md).

![Finding prices: deals that need a price, read CVS.com listing pages, match products to deals, try again later, report coverage](../assets/diagrams/finding-prices.png)

A weekly ad often prints a reward and no price: "Buy 2 Crest, get $5 ExtraBucks". To plan with it, the app needs to know which Crest products count and what they cost. A weekly program finds out on CVS.com.

## 1. Deals that need a price

Each ad week the program lists what is missing: reward offers with no printed price, and sales that name no product ("Buy 1, get 1 50% off all vitamins"). Deals with a printed price come last.

## 2. Read CVS.com listing pages

The program reads CVS.com's category and brand listing pages, within a fixed weekly budget of pages. It never signs in. The most useful pages go first, so if the budget runs short, what is left out is what mattered least.

Only a few fields are kept per product: name, brand, size, online price and regular price, the sale text, and the ExtraBucks offer text CVS shows on it. The pages themselves are thrown away.

## 3. Match products to deals

Each product found is tied to the deals it fits, in two strengths:

- **Confirmed.** CVS's own offer text on the product names the same reward as the ad, with a shared brand. Ready-made plans use only confirmed products.
- **Guessed.** The product's brand, words and size fit the ad item, for example "any L'Oreal cosmetics" takes lipstick and mascara but not shampoo. Guesses are shown as "likely eligible", and a shopper can include them when building a deal of their own.

The same pass finds what the ad leaves out: one CVS promotion printed as several ad items becomes one offer whose reward is paid once, and ExtraBucks offers or sales that only CVS.com shows become deals of their own (see [where deals come from](deals.md)).

## 4. Try again later

CVS.com sometimes turns a page away. Those pages are set aside and get another turn later, inside the same weekly budget. A run that finds nothing new ends the week's work for that edition.

## 5. Report coverage

Each run reports its coverage for every kind of deal (rewards, sales, printed prices): how many are priced, how many have only guessed products, and how many still have none. The owner sees at a glance what the week's plans can rely on.

## Which price a plan uses

1. The shopper's own shelf price, when they entered one.
2. The price printed in the ad.
3. CVS.com's online price. On in-store plans it carries a small "CVS.com price" mark, because shelf prices may differ.

Fetched prices are used as they come; if one looks wrong, the owner corrects it next to the product's CVS.com link. New prices change the plans' inputs, so plans are generated again by themselves (see [building a plan](plans.md)).
