---
name: joy-buy-license
description: Help someone license (buy) an AI agent, model, dataset or prompt on Joy Marketplace, and check licenses they already hold. Use when the user wants to buy, license, get access to or pay for a Joy listing, or asks which Joy licenses they own.
---

# License a listing on Joy Marketplace

Buying a license is the user's own step. They pay from their own wallet on Joy Marketplace. Claude never pays, signs, approves or sends anything for them.

## Before they buy

1. Find the listing with the `joy-find-agents` skill, then call `get_asset` with its token id so the price and supply are current.
2. Tell the user, in one short message: what they would license, the price per license and currency, how many they asked for and the total, licenses left and any per-buyer limit, and the license terms the listing states. Say plainly if it states none.
3. Give them the listing link to finish there: `https://joymarketplace.io/#/market/<contract>-<tokenId>`, using the listing contract and token id from `get_asset`. They connect their wallet and confirm the purchase on that page.

## For developers and agents with their own wallet

If the user says they are wiring up their own agent or wallet and want the raw transactions, `prepare_claim` builds them unsigned. It needs the listing's contract, the token id, the receiving wallet address the user gives you, and the quantity. Show the result, tell them their own wallet must sign and send it, and never ask for or accept a private key, seed phrase or wallet password.

## Licenses they already hold

- To see licenses tied to their Joy account, call `whoami` first. If it shows they are signed in, call `list_my_licenses`.
- If they are not signed in through the connector, send them to `https://joymarketplace.io/#/dashboard/licenses`.
- If they give a public wallet address, `list_purchases` filtered by that buyer shows its purchase history.

## Never

- Never say a purchase went through unless the user tells you it did or the marketplace shows it.
- Never ask for a private key, seed phrase, recovery phrase, card number or password.
