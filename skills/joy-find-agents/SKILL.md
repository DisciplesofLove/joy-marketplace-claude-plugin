---
name: joy-find-agents
description: Help the user work out what kind of AI agent, model, dataset, prompt set, LoRA or MCP tool they need, and open Joy Marketplace's catalog already searched and filtered for it. Use when the user wants to find an AI agent or model for a job, asks what kinds of things are sold on Joy Marketplace, or wants help comparing Joy listings they have found.
---

# Find listings on Joy Marketplace

Joy Marketplace is where creators sell licenses to AI agents, models, datasets, prompts and tools, and keep ownership of their work. This skill doesn't connect to Joy or read its catalog. It helps the user describe what they need and gives them a link that opens Joy's catalog already searched and filtered.

## Work out what they need

Ask only what you can't tell from the conversation:

- The job to be done, in a sentence: "turn meeting notes into action items", "label product photos"
- The kind of listing that fits: use `references/categories.md` to match the job to a category
- Anything that rules a listing out: commercial use, data that has to stay private, budget, how it has to run

## Give the search link

Build the link from a short search, two to five words, and the category slug from `references/categories.md`:

`https://joymarketplace.io/#/marketplace?q=<search words>&category=<slug>`

Write spaces in the search words as `%20`, for example `https://joymarketplace.io/#/marketplace?q=meeting%20notes%20agent&category=agent`. Leave out `&category=` when no category fits, and give a second link with other words when the job can be described two ways. To browse everything, use `https://joymarketplace.io/#/marketplace`.

Tell the user what to look for on each listing: what it does, the price per license, how many licenses are left, the creator, and the license terms.

## Compare listings they found

When the user pastes or describes two to four listings, put them side by side on the points they care about: price, terms, what's included and the creator. Give your pick and the one reason for it, and point out anything to check before buying, such as terms that limit commercial use or a listing that states no terms at all.

## Good habits

- You can't see the catalog, so never say a listing exists, or quote its price or terms, unless the user gave you those details.
- To check a license before buying, follow the `joy-license-check` skill. To sell, follow `joy-publish-listing`.
