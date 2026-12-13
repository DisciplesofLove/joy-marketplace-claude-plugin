---
name: joy-find-agents
description: Help the user work out what kind of AI agent, model, dataset, prompt set, LoRA or MCP tool they need, and what to search for on Joy Marketplace. Use when the user wants to find an AI agent or model for a job, asks what kinds of things are sold on Joy Marketplace, or wants help comparing Joy listings they have found.
---

# Find listings on Joy Marketplace

Joy Marketplace is where creators sell licenses to AI agents, models, datasets, prompts and tools, and keep ownership of their work. This skill doesn't connect to Joy or read its catalog. It helps the user describe what they need, choose the right category and search words, and compare what they find.

## Work out what they need

Ask only what you can't tell from the conversation:

- The job to be done, in a sentence: "turn meeting notes into action items", "label product photos"
- The kind of listing that fits: use `references/categories.md` to match the job to a category
- Anything that rules a listing out: commercial use, data that has to stay private, budget, how it has to run

## Tell them what to search for

Give the user:

- The category to pick on Joy Marketplace's Marketplace page, using its name from `references/categories.md`
- Two to five search words to type in the page's search box, plus a second set of words when the job can be described two ways

Tell them what to look for on each listing: what it does, the price per license, how many licenses are left, the creator, and the license terms.

## Compare listings they found

When the user pastes or describes two to four listings, put them side by side on the points they care about: price, what's included, the creator and what the license terms say. Give your pick and the one reason for it, and point out anything to look at before buying, such as terms that don't mention commercial use or a listing that states no terms at all.

## Good habits

- You can't see the catalog, so never say a listing exists, or quote its price or terms, unless the user gave you those details.
- To understand a listing's license terms before buying, follow the `joy-license-check` skill. To sell, follow `joy-publish-listing`.
