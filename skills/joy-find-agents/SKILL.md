---
name: joy-find-agents
description: Search and browse Joy Marketplace for AI agents, models, datasets, prompts, LoRAs and MCP tools, and show a listing's price and license terms. Use when the user wants to find an AI agent or model for a job, asks what is on Joy Marketplace, names a Joy store or a .joy name, asks about a specific listing, or wants to compare listings before licensing one.
---

# Find and compare listings on Joy Marketplace

Joy Marketplace is where creators sell licenses to AI agents, models, datasets, prompts and tools, and keep ownership of their work. This skill uses the `joy-marketplace` connector, which reads the public catalog. Searching and browsing need no sign-in.

## Find what the user needs

1. Turn the user's need into a short search, such as "invoice extraction agent" or "medical imaging dataset". Call `search_marketplace` with it. Use `kind` to narrow to `assets`, `stores` or `agents` when the user is clear about which they want.
2. If the search is thin, try one or two other wordings, then `search_joy` for named listings, and `list_editions` for the newest listings.
3. When the user names a store, call `get_store` with its handle or .joy name. When they give an exact .joy name such as `alice.joy` or `report-writer.alice.joy`, call `resolve_joy`. To see everything a store offers, call `walk_joy` on the store's name.
4. Leave the network argument unset so every call uses the connector's default, and keep the same network for the whole task.

## Show a listing

For any listing the user is interested in, call `get_asset` with its token id and, when you have it, its contract (token ids can repeat across stores), and give, in plain words:

- What it is and who made it
- Price per license, and the currency
- How many licenses are left, and any per-buyer limit
- The license and usage terms from the listing's own description or metadata. If the listing states no terms, say so plainly rather than guessing
- Its reputation score, if it has one (`get_reputation`), and how many times it has sold (`list_purchases` filtered by token id)
- The link to buy or read more: `https://joymarketplace.io/#/market/<contract>-<tokenId>`, using the listing contract and token id from `get_asset`

Link a store as `https://joymarketplace.io/#/store/<store handle>`.

## Compare

When comparing, put two to four listings side by side on the points the user cares about: price, terms, sales, reputation and creator. Give your pick and the one reason for it, and point out anything a buyer should check, such as terms that limit commercial use.

## Good habits

- Report only what the connector returned. Don't invent features, terms, prices or ratings.
- Prices and supply change. Say they come from the marketplace as of now.
- If the connector is not connected or a call fails, say so and send the user to `https://joymarketplace.io/#/marketplace` to browse there.
- To license something, follow the `joy-buy-license` skill. To sell, follow `joy-publish-listing`.

The category list in `references/categories.md` helps match a request to the right kind of listing.
