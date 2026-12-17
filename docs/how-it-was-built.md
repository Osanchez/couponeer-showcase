# How it was built

Back to the [README](../README.md).

![How it was built: the owner asks, the orchestrator plans, the owner decides, workers build, checks, deploy](../assets/diagrams/how-it-was-built.png)

## Built by AI agents, under one owner's direction

Couponeer is built by AI coding agents. **Claude Code** acts as an orchestrator that plans the work, writes the designs, and hands parts of the work to worker agents. The owner, Omar Sanchez, directs it: he asks for changes in plain words, answers the open questions, approves designs before they are built, and judges the results on the live site.

The first commit was on December 7, 2026. A week later the decisions log held 68 numbered amendments.

## 1. The owner asks

A request is a wish ("give me a nice looking sign-in page"), a report from using the live site ("I don't see anywhere I can save it"), or a correction after seeing a change ("just remove the barcode at the bottom").

## 2. The orchestrator plans

The orchestrator reads the code first and writes what it found, with file paths and line numbers. It then writes the change as a numbered amendment: the goal, what is in and out of scope, the contracts between parts, the acceptance checks, and the work split into units.

## 3. The owner decides

Choices the request does not settle are asked as questions, often with the options laid out. The answers are written into the amendment in the owner's own words, with the date.

## 4. Workers build

Each unit goes to a worker agent with a brief: the files it owns, the contract it must meet, and the checks it must pass. Units that do not depend on each other run at the same time. Writing units run on Claude Sonnet.

## 5. Checks

- **Tests.** About 2,200 automated tests cover the API: the planner and its register rules, the ad import, the price lookups, coupon fit, reports and the safety rules. They run in Docker.
- **A fresh reviewer.** Risky changes, such as a new image route or work across threads, get a review from a fresh agent on Claude Opus that did not write the code.
- **The browser.** Pages are built and checked in headless Chrome, with screenshots at phone and desktop sizes in light and dark mode.
- **Real data.** Rule changes are compared read-only against the live ad before they ship. One early version of the page choice passed its tests but would have looked for "adult Tylenol" in the wrong CVS.com aisle; the comparison caught it before it shipped.

## 6. Deploy

A database backup, then the Mac mini pulls the code and rebuilds its containers.

## The decisions log

Every design change is written down in one file, with the owner's words, the facts found in the code, the reasons, and what was ruled out. It makes it possible to see why the app does what it does, and to pick up the work in a new session without losing anything. A few of its entries:

| Amendment | What it decided |
|---|---|
| 38 | The sign-in page is the front door, drawn as a receipt |
| 52 | Every shopper's own store; ads from Flipp each week |
| 58 | A coupon is used only on products it covers |
| 63 | In-store plans and online-order plans |
| 67 | The coupon window on plans |
