# Collection Route Planner

Part of the PromptWars x ZeroTheory Jabalpur challenge.

- **Problem:** Project Swachh - Waste Management & Sustainability
- **Feature:** Waste collection route optimization

## What it does

Starts at a depot and visits 8 sample stops using a simple nearest-next-stop rule. It draws the path and compares its distance with the order the stops are listed in.

## How to run

1. Open the `index.html` file in any modern web browser (double-click it).
2. No install, no internet connection and no account is needed.

## Deploy on Vercel

This is a static site with no build step. Import this folder as a Vercel project and leave the build command empty. The `index.html` file is served as the home page.

## Data and safety

- Stops and the map scale are sample values. The rule is a quick heuristic, not the best possible route.
- Built with plain HTML, CSS and JavaScript only. No paid services or government systems are used.
- This page does not save anything. Refreshing the page starts it again.
