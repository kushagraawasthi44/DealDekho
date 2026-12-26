# DealDekho

**Same food. Smaller bill.**

DealDekho is an AI agent that compares **Swiggy** and **Zomato** for the same order and tells you where it's actually cheaper. You type what you're craving, and it builds a real cart on both apps, reads each app's own final bill, and shows you the winner with the offers already applied.

![DealDekho home](screenshots/hero.png)

## Why

The menu price is never the real price. Delivery fees, platform fees, packaging, GST, restaurant discounts and app promos all change the final amount, and every app does it differently. A dish that looks cheaper on one app can end up costing more at checkout.

Checking this by hand means opening two apps, building two carts and comparing two bills. DealDekho does it in one step.

## What it does

1. **Searches both apps** for your dish near your saved delivery address, preferring the same restaurant on both for a like-for-like comparison.
2. **Builds real carts** on Swiggy and Zomato. Nothing is ever ordered.
3. **Reads the final "To pay"** straight from each app's cart, with fees and app offers included.
4. **Shows the winner**: the cheapest option, how much cheaper it is than the other app, the offer already in the bill, and a table of everything it checked.

![Result](screenshots/result.png)

## Verified prices, not AI guesses

Early versions let the AI calculate final prices from menus and coupon lists. That gave wrong answers, because:

- cart prices often differ from menu prices (restaurant discounts only show in the cart)
- most listed coupons don't apply until you add more to the cart
- Zomato applies its best promo automatically, so subtracting it again double counts
- bank offers were being assumed when no app had listed one

So the AI no longer does any price maths. Its only job is to pick the right restaurants and dishes and build the carts. The page code records every cart the agent builds and takes the price from the app's own bill:

| App | Where the price comes from |
|---|---|
| Swiggy | the `TO PAY` line of the cart returned by `update_food_cart`, `get_food_cart` or `apply_food_coupon` |
| Zomato | `final_amount` from the cart returned by `create_cart` (promo already applied) |

Coupons only count when the app marks them as applicable. Coupons that need a bigger order become tips, such as "add ₹179 more to unlock SWIGGYIT". Bank and UPI offers are never subtracted.

## Features

- Natural-language search ("paneer biryani for 2, under 7 km"), with people, budget and veg-only options
- Voice input where the browser supports it
- Craving chips and quick picks (solo meal under ₹200, party for 4, late night, veg thali)
- Best deal, runner-up and a full comparison table
- Tips for unlocking bigger coupons
- History of your last 3 searches, with one tap to see a result again or re-run it for live prices
- Savings tracker (how much cheaper your picks were than the other app), stored only on your device
- If you stop a search halfway, it still shows the carts it already priced
- A burger loader that comes apart into its layers, and a hero burger that gets angry if you tap it

![Loader](screenshots/loader.png) ![Angry burger](screenshots/angry-burger.png)

## Built on official APIs only

DealDekho uses the **official Swiggy MCP server** and the **official Zomato MCP server**, signed in with the user's own account. There is no scraping and no stored passwords.

| App | Tools used |
|---|---|
| Swiggy | `get_addresses`, `search_restaurants`, `search_menu`, `get_restaurant_menu`, `update_food_cart`, `get_food_cart`, `fetch_food_coupons`, `apply_food_coupon` |
| Zomato | `get_saved_addresses_for_user`, `get_restaurants_for_keyword`, `get_menu_items_listing`, `get_restaurant_menu_by_categories`, `create_cart` |

**Safety by design**

- No checkout, ordering or payment tools are requested. You always finish the order in the official app.
- The only writes are carts, used to get an accurate bill.
- Each user signs in with their own account and can disconnect at any time.

## How it's built

DealDekho is a single `index.html` (HTML, CSS and plain JavaScript, no build step). It runs as a **Claude artifact** and uses two capabilities the artifact runtime provides:

- **`mcp`**: calls the viewer's own Swiggy and Zomato connectors from the page
- **`sample`**: runs Claude with page-defined tools, so the agent can search, build carts and check coupons

```
You type a craving
      │
      ▼
Claude agent (sample) ──calls──► Swiggy and Zomato MCP tools (viewer's own accounts)
      │                                   │
      │                                   ▼
      │                         page code records every cart bill
      ▼                                   │
summary and tips ───────────────► code picks the cheapest verified bill ──► result
```

## Running it

Because it uses the Claude artifact runtime, the page only works inside Claude (claude.ai or the Claude app). Opened as a plain file, it shows a notice instead.

1. In claude.ai, go to **Settings → Connectors** and connect:
   - **Zomato** (available in the connector directory)
   - **Swiggy Food** as a custom connector, using `https://mcp.swiggy.com/food`
2. Publish `index.html` as a Claude artifact and declare the `mcp` capability (Swiggy and Zomato tools listed above), plus `sample` and `dictation`.
3. Open the artifact, tap **Load my addresses**, allow both connectors, then search.

> Note: checking Swiggy prices replaces whatever is in your Swiggy cart, because Swiggy only shows the real bill for a cart. If Swiggy wins, the winning items are left in your cart, ready to pay.

## Limitations

- Runs only inside Claude for now. A standalone website needs production access from Swiggy (Builders Club) and Zomato, which has been requested.
- Prices and offers are live at the moment you search and change through the day.
- Bank and UPI offers are not included in the final price.

## Roadmap

- Standalone web app with "Login with Swiggy" and "Login with Zomato" (OAuth 2.1 with PKCE), once access is approved
- Free plain search that needs no AI, with AI search as an optional upgrade
- Cheaper searches by moving more of the work from the AI into code

## Status

Working prototype, used for personal ordering.

Built by Kushagra Awasthi.
