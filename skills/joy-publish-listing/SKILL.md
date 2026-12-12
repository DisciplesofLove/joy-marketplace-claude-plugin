---
name: joy-publish-listing
description: Help a creator prepare and publish a listing on Joy Marketplace, open a store, price their work, or change an existing listing. Use when the user wants to sell, publish, list or monetize an AI agent, model, dataset, prompt or tool on Joy, set up a Joy store, write a listing, set a license price, or reprice, pause or reopen a listing.
---

# Publish on Joy Marketplace

Publishing on Joy Marketplace is free. Creators can publish from the website or from the JoyCreate desktop app, and Joy earns only when they sell. Creators keep ownership of what they publish.

Claude's part is the preparation: shaping the listing, the terms and the price. The steps that need the creator's wallet or account, such as opening a store and confirming the listing, are theirs, on Joy's own pages.

## 1. Learn what they're selling

Ask only what you can't tell from the conversation:

- What it is (agent, model, dataset, prompt set, LoRA, MCP tool, or other) and what problem it solves for a buyer
- Who it's for
- What a buyer gets: files, access, an endpoint, updates
- Any limits: commercial use, resale, attribution, how many seats

## 2. Draft the listing

Write it for buyers, in plain words:

- **Title**: what it does, in under 60 characters
- **Short description**: one or two sentences on the result a buyer gets
- **Full description**: what it does, how to use it, what's included, what it needs to run
- **Category and tags**: from the categories in the `joy-find-agents` skill's `references/categories.md`
- **License terms**: who may use it, for what, for how long, and what isn't allowed. Keep them short and specific. Suggest the creator has terms with legal weight checked by someone qualified
- **Cover image idea**: one line describing a simple image

Show the draft and revise until the creator is happy.

## 3. Price it

- Prices are set per license in USDC.
- Use `search_marketplace` and `get_asset` to show what similar listings charge, and suggest a price with one reason.
- Ask whether to cap total licenses or licenses per buyer. Both are optional.
- Show what they keep on each sale, using the fees in the `joy-pricing` skill.

## 4. Hand off to publish

Give the creator the next steps on Joy's own pages:

1. If they don't have a store yet, open one at `https://joymarketplace.io/#/store/create`.
2. Publish the listing at `https://joymarketplace.io/#/dashboard/publish`, pasting in the draft, or publish from the JoyCreate desktop app, available at `https://joymarketplace.io/#/create`.
3. Their wallet asks them to confirm. That confirmation is theirs to make.

To check their store afterwards, call `whoami`, then `list_my_stores` if they're signed in through the connector, or look the store up with `get_store`. Their store page is `https://joymarketplace.io/#/dashboard/my-store`.

## Change an existing listing

To reprice, pause (delist) or reopen (relist) a listing, send the creator to `https://joymarketplace.io/#/dashboard/my-store`. For a developer who wants the raw transaction for their own wallet, `prepare_update_listing` builds it unsigned, and `prepare_publish` does the same for a new listing whose files are already uploaded. Their own wallet signs and sends it. Past sales are never undone.

## Never

- Never ask for or accept a private key, seed phrase, recovery phrase or password.
- Never say a listing is live until the creator confirms it or `get_store` / `search_marketplace` shows it.
