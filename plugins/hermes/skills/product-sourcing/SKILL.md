---
name: product-sourcing
description: "Finds products and suppliers for a dropshipping seller with live DSers supplier data across the supplier platforms connected to DSers, such as AliExpress, 1688, Alibaba.com, and the DSers Verified Agent Network: product ideas from curated collections and featured TikTok ads, search by keyword or image link with filters like ship-from country, delivery time, and price, supplier comparison on cost, stock, shipping cost and time to the seller's market, ratings, and landed cost and margin, then adding the chosen products to the DSers Import List. Use when the user asks what to sell or what is trending on TikTok, wants a supplier for a product or an image, wants to compare suppliers or shipping options, or wants products imported into DSers. Not for replacing the supplier of a product already in the store (supplier-mapping) or editing imported products (listing-editing)."
license: MIT
compatibility: "Requires the DSers MCP server (https://ai.dsers.com/mcp/hermes) and a DSers plan that includes MCP Connection."
metadata:
  author: DSers
  version: "0.1.5"
---

# Product sourcing

From "what should I sell?" to a shortlist of suppliers with real costs, and the winners saved to the Import List.

## Ground rules

- Tools named `mcp__dsers__…` come from the DSers MCP server. Use them for anything in the user's DSers account, even when another MCP server has a tool with a similar name. If no DSers tools are available, or one returns an error, follow [references/working-with-dsers.md](references/working-with-dsers.md).
- Each tool's description gives its inputs, limits, and confirmation rules. Follow it; this skill adds the order of steps and what to show the user.
- Report only what DSers tools returned in this conversation. Label anything you estimate or calculate. Never invent an ID, price, stock level, status, or result.
- Before any change in DSers or in a store, show exactly what will change and wait for the user to agree in the chat. An app permission prompt is not that agreement.
- Reading changes nothing and needs no agreement. Finish the reads a task needs before you ask the user anything, then ask everything at once.
- Send each change once. If the outcome is unclear, read the current state again instead of resending.
- The user works in Hermes, not in DSers. Never say you opened a page or clicked anything; give a link when the user has to finish a step in DSers.

## Tools

| Step | Tool | Use |
|---|---|---|
| Ideas | `mcp__dsers__list_featured_product_collections` | Curated themes when the user has no product in mind |
| TikTok ads | `mcp__dsers__search_tiktok_ads` | Featured TikTok ads by keyword, country, or industry, with links, descriptions, and engagement |
| Filters | `mcp__dsers__list_supplier_search_filters` | Turn "ships from the US", "under $10", a category, or a carrier into search values |
| Search | `mcp__dsers__search_supplier_products` | Supplier products by keyword or public image link |
| Detail | `mcp__dsers__get_supplier_product`, `mcp__dsers__batch_get_supplier_products` | Variants, stock, prices, availability for a destination; the batch tool reads up to 10 products from one supplier platform |
| Shipping | `mcp__dsers__list_supplier_product_shipping_methods_and_cost`, `mcp__dsers__batch_quote_supplier_freight` | Shipping methods, cost, and time to a country; the batch tool quotes up to 10 products for one destination |
| Detail and shipping | `mcp__dsers__get_supplier_product_with_freight` | One product's detail and freight quotes to a destination in one call |
| Countries | `mcp__dsers__list_supported_countries`, `mcp__dsers__list_platform_shipping_methods` | Country codes; carriers a supplier platform offers to a country |
| Import | `mcp__dsers__create_pre_publish_products` | Add 1–10 chosen products to the Import List |
| Context | `mcp__dsers__list_stores` | Connected supplier platforms and accounts |

## Before searching

Ask only for what changes the results, and use defaults for the rest:

- **Market**: the country most customers are in. Default to the store's country from `mcp__dsers__list_stores`, and say so.
- **Product**: keywords, or a public image link. An image pasted into the chat cannot be sent to DSers; ask for a link to it, or describe it and search by keywords.
- **Limits**: target cost or selling price, delivery time, ship-from country, if the user has them.

## Workflows

### "What should I sell?"

1. `mcp__dsers__list_featured_product_collections`. These are curated themes, not a sales ranking; present them that way.
2. For what is being advertised on TikTok, `mcp__dsers__search_tiktok_ads` by keyword, country, or industry. Show the ads as research evidence: link, description, likes and other engagement DSers returned. They are not sales figures and not supplier listings. The tool starts from a default likes range; other ranges can depend on the user's DSers plan, and when DSers returns a plan limit, report its message and continue with the range that is available.
3. When the user picks a theme, an ad, or a direction, search suppliers for it (next workflow). A list of themes or ads alone does not answer the question; end with real products.

### Find and compare suppliers

```
Sourcing
- [ ] 1. Translate conditions into filters
- [ ] 2. Search
- [ ] 3. Shortlist 3–5 and read details
- [ ] 4. Get shipping to the market
- [ ] 5. Compare and recommend
- [ ] 6. Offer to import
```

1. If the user gave conditions such as ship-from, delivery time, or a category, get their values from `mcp__dsers__list_supplier_search_filters`.
2. `mcp__dsers__search_supplier_products`. Results echo which filters took effect; say which ones did not apply. If one supplier platform fails and others answer, show what came back and name the gap.
3. Pick 3 to 5 candidates that match the product and limits. Read them for the market country with `mcp__dsers__batch_get_supplier_products` (up to 10 products from one supplier platform per call), or `mcp__dsers__get_supplier_product` for one: variants, stock per variant, price, and whether it can ship there.
4. Get shipping to the market country for the variant the seller would sell most: `mcp__dsers__batch_quote_supplier_freight` for the shortlist (up to 10 products, one destination), or `mcp__dsers__list_supplier_product_shipping_methods_and_cost` for one product. When only one product is in question, `mcp__dsers__get_supplier_product_with_freight` returns its detail and freight together. An empty quote list means DSers returned no quote, not free shipping.
5. Compare with [references/comparing-suppliers.md](references/comparing-suppliers.md) and recommend one, with a backup.
6. Offer to add the chosen products to the Import List (next workflow).

### Add products to the Import List

The Import List is where products wait in DSers to be edited and priced before they are published to a store.

1. Show the products to add, with supplier and price. Mention the language and destination country DSers will use for them: adding a language other than English changes the account's import languages, and each language counts toward the plan's language limit.
2. After agreement, call `mcp__dsers__create_pre_publish_products` with up to 10 products.
3. Report each product as added or failed, with the reason. A product that already has an Import List record fails; that is not an error to retry.
4. Next steps: clean up titles and variants with the listing-editing skill, then publish with the product-publishing skill, which can apply each store's pricing rule.

## Guardrails

- Compare only values DSers returned, in one currency. Mark missing values as unknown; do not fill them from memory or the web.
- A supplier quote does not include shipping. Never present it as landed cost.
- A TikTok ad shows what is being advertised and how people reacted to it, not what sells or what a supplier charges. Search suppliers before recommending a product from an ad.
- Stock of zero on a variant means that variant is out of stock, not that the product is gone. "Not available" for a country means it cannot ship there; try another destination before ruling it out.
- Point out products that need extra care before selling: children's products, batteries, liquids, powders, magnets, and branded goods; see [references/rules.md](references/rules.md).

## References

- [references/comparing-suppliers.md](references/comparing-suppliers.md): what to compare, warning signs, and the comparison table.
- [references/rules.md](references/rules.md): product safety and shipping restrictions, duties on US parcels, with official sources.
- [references/working-with-dsers.md](references/working-with-dsers.md): connecting DSers, errors, tasks, stores and currencies.
