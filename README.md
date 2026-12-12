# Joy Marketplace for Claude

![Joy Marketplace](assets/joy-icon.svg)

Find, compare and license AI agents, models, datasets and prompts on [Joy Marketplace](https://joymarketplace.io), and get help publishing your own work, without leaving Claude.

Joy Marketplace is where creators sell licenses to their AI and keep ownership of it. Publishing is free. Creators keep 89.5% of every sale.

## What you can ask Claude

- "Find me an agent that turns meeting notes into action items."
- "Compare the top three invoice-extraction models on Joy and tell me which to license."
- "What are the license terms on this listing?"
- "Help me write a Joy listing for my customer-support agent and price it."
- "If I sell my dataset for $40, how much do I keep?"
- "What does Joy Cloud cost?"

## What's included

**Skills**

- `joy-find-agents`: search and browse the marketplace, read a listing's price, supply, terms and reputation, and compare listings
- `joy-buy-license`: lay out exactly what a license costs and send you to the listing page to buy it from your own wallet
- `joy-publish-listing`: draft your title, description, terms and price, then walk you through publishing for free on the web or in the JoyCreate desktop app
- `joy-pricing`: marketplace fees, what creators keep, and Joy Cloud plans

**Connector**

The `joy-marketplace` connector reads Joy Marketplace's public catalog: listings, stores, agents, reputation and sales. Searching and browsing need no account. If you sign in to the connector, Claude can also list your own stores and licenses.

## Your wallet stays yours

Claude never pays, signs or sends anything for you. Buying a license, opening a store and publishing a listing are confirmed by you, in your own wallet, on Joy Marketplace's own pages. Claude will never ask for a private key, seed phrase or password.

## Data

The plugin sends your search words, and the listing, store or wallet identifiers you ask about, to Joy Marketplace's server at the address in `.mcp.json`, which returns public marketplace data. If you sign in to the connector, your Joy account token is sent so the server can list your own stores and licenses. The plugin stores nothing itself and sends data nowhere else. See the [Joy Marketplace privacy policy](https://joymarketplace.io/#/privacy) and [terms](https://joymarketplace.io/#/terms).

## Support

Help: https://joymarketplace.io/#/help. Contact: https://joymarketplace.io/#/contact.

## License

MIT. See `LICENSE`.
