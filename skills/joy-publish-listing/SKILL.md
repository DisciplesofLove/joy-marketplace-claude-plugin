---
name: joy-publish-listing
description: Help a creator prepare and publish a listing on Joy Marketplace, open a store, price their work, or change an existing listing. Use when the user wants to sell, publish, list or monetize an AI agent, model, dataset, prompt or tool on Joy, set up a Joy store, write a listing, set a license price, or reprice, pause or reopen a listing.
---

# Publish on Joy Marketplace

Publishing on Joy Marketplace is free once the creator has a .joy store name (7 USD a year). Creators can publish from the website or from the JoyCreate desktop app, and Joy earns only when they sell. Creators keep ownership of what they publish.

Claude's part is the preparation: shaping the listing, the terms and the price. Opening a store and confirming the listing are the creator's own steps, on Joy's own pages.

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
- **License terms**: who may use it, for what, for how long, and what isn't allowed. Keep them short and specific. Say plainly that this is a starting draft and general information, not legal advice, and that the creator should have a qualified lawyer review terms before relying on them
- **Cover image idea**: one line describing a simple image

Show the draft and revise until the creator is happy.

## 3. Price it

- Prices are set per license.
- Ask the creator what similar listings charge, or suggest they search the catalog with the `joy-find-agents` skill's link and tell you what they see. Suggest a price with one reason.
- Ask whether to cap total licenses or licenses per buyer. Both are optional.
- Show what they keep on each sale, using the fees in the `joy-pricing` skill.

## 4. Hand off to publish

Give the creator the next steps on Joy's own pages:

1. If they don't have a store yet, open one from Create store on Joy Marketplace's website.
2. Publish the listing from Publish in their Joy Marketplace dashboard, pasting in the draft, or publish from the JoyCreate desktop app, which Joy Marketplace's website offers.
3. Joy asks them to confirm the listing. That confirmation is theirs to make.

Their store is under My Store in their Joy Marketplace dashboard.

## Change an existing listing

To reprice, pause or reopen a listing, send the creator to My Store in their Joy Marketplace dashboard. Help them redraft the text or rethink the price first if they want. Past sales are never undone.

## Never

- Never ask for or accept a password or any other secret.
- Never say a listing is live until the creator tells you it is.
