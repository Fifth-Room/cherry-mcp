---
name: cherry-trip-planner
description: Pick a Cherry eSIM plan for a trip. Use when someone asks which travel eSIM to get for a country or region, how much data or how many days they need, or what a plan costs.
---

# Picking a Cherry eSIM for a trip

1. Find the destination with `search_destinations`. A trip to several countries may fit a regional or global plan: `get_destination` lists the countries it covers.
2. List plans with `search_plans`, passing `days` (at least as long as the trip) and, if known, `min_data_gb` or `max_price_php`.
3. Check the phone with `check_device` before recommending. The phone must support eSIM.
4. Give the price with its currency, PHP or USD, and link the destination page. Prices change with offers, so say the page shows the final price.
5. `list_promotions` shows any offer running now.

## What to say about the plans

- A plan with a data basis of "per day" gives that allowance each day. Work out the total before comparing it with a fixed plan.
- The plan starts when the traveller reaches the destination, or after 30 days if they have not. It runs for the days in the package.
- Cherry eSIMs are data only: no calls or SMS. WhatsApp, Viber and Telegram work as usual.

## What not to do

- This server cannot buy anything. Send the traveller to the destination page to check out.
- Do not invent a plan, price or coverage the tools did not return.
