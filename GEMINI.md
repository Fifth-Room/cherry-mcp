# Cherry eSIM for Gemini CLI

This extension connects Gemini CLI to Cherry eSIM, which sells travel eSIM data plans for 100+ destinations from the Philippines. The MCP server is at https://esim.cherryroam.com.ph/mcp and needs no account.

## Tools

- `search_destinations`: finds the countries, regions and global plans Cherry covers, with plan counts and price ranges.
- `search_plans`: lists the plans for one destination, cheapest first, filtered by days, data or price.
- `get_destination`: one destination in full: plan types, data and day options, the countries a regional plan covers.
- `list_promotions`: the promotions running now.
- `get_install_guide`: how to install and activate an eSIM on an iPhone or Android phone.
- `check_device`: looks a phone model up in Cherry's list of eSIM-compatible devices.
- `get_faq`: Cherry's answers to common questions.
- `get_store_policies`: refunds, payments, terms, privacy and contact.

## How to use them

- Every tool is read-only. Plans are bought on https://esim.cherryroam.com.ph.
- Recommend only plans the tools return, and link the destination page.
- Give a price only as the tools return it, with its currency (PHP or USD). Prices change with offers.
- The eSIMs are data only: no calls or SMS. Check the phone with `check_device` first.
- Answer refund and payment questions from `get_store_policies`.

## Skills

The `skills/` folder holds two `SKILL.md` guides: `cherry-trip-planner` and `cherry-install-and-support`. Read the one that fits the request before calling the tools.

More: https://esim.cherryroam.com.ph/llms.txt
