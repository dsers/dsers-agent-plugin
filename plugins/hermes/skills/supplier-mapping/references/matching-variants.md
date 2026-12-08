# Matching variants

A wrong link makes the supplier ship the wrong item, and nobody notices until a buyer complains. Match every store variant from the complete option lists on both sides: the store product from `mcp__dsers__get_managed_store_product`, the supplier product from `mcp__dsers__get_supplier_product`.

## Choosing the supplier product

- Look-alike candidates come from `mcp__dsers__search_ai_mapping_candidates` (looking is free; only starting AI Mapping uses AI Credits) or from `mcp__dsers__search_supplier_products` by keyword or image link.
- Check that a candidate is the same product before matching its variants: compare the main images and the title with the store product. Identical option names ("Black / S") do not make it the same product; a different cut, pattern, or material is a different product. Say what differs.
- Rank the candidates that are the same product by how many store variants they can cover, then by cost with shipping to the store's main countries, stock, delivery time, and rating. Name the store variants a candidate cannot cover.

## Pairing the options

- Pair options by their values, not their names. "Color" may pair with "Color Name", "Size" with "Shoe Size", and a store "Color" option whose values are phone models with the supplier's "Compatibility by Model".
- Options that only say where an item ships from (Ships From, warehouse) are not part of the product. Pick the value with stock that ships best to the store's main countries, and say which one you picked.
- A store option with the same value on every variant (Material: Polyester) needs no supplier counterpart.
- A supplier option the store does not have, with more than one value (Plug: US / EU / UK), must still be fixed to one value. Decide from the store product's title, description, and images; ask the user if they do not settle it.

## Same value

- Differences only in case, spaces, hyphens, or joined words: SkyBlue, Sky Blue, SKY BLUE, and sky-blue; Navyblue and navy blue.
- A word or code that every value of the option carries on one side: "For iPhone 15" and "iPhone 15"; "A25010904Coffee" and "Coffee"; "RGB 400x900x4" and "400x900x4mm".
- The same measurement in another unit: 45 cm and 450 mm; 2 kg and 2000 g.
- Size spellings: 2XL and XXL, 3XL and XXXL.
- A single size inside a supplier range: 37 and 38 both map to 37-38. Several store variants may link to the same supplier variant.
- Common color names: Grey and Gray; Coffee and Brown; Creamy White, Milky White, and Cream White.

## Different value

- Any difference in a number, size, model, or model word: iPhone 14 is not iPhone 14 Pro, and 14 Pro is not 14 Pro Max; L is not XL; 18W is not 24W.
- A different quantity: a store variant of 4 pcs does not map to a supplier variant of 1 pc. Advanced mapping can link it with quantity 4 ([mapping-types.md](mapping-types.md)); say so instead of linking it in Basic.
- A different shade when the supplier sells more than one: if the supplier has Navy Blue and Blue, the store's Dark Navy Blue is Navy Blue, not Blue.

## Not clear

A pair is not clear when:

- two supplier values fit equally well: store Red with supplier Wine Red and Rubber Red; Coffee with Light Coffee and Dark Coffee;
- the values are codes or bare numbers (Color: 1, 2, 3; "060-BlackDragon");
- the only reason for the pair is that everything else is taken (store SQ and CI, supplier Square and Rotundity: SQ is Square, so CI is probably Rotundity).

Compare the variant images on both sides when DSers returned them. If the images do not settle it, list the store variant as "to confirm" with every supplier variant that could fit, each with its variant ID, and what tells them apart (store Red: supplier Wine Red or Rubber Red). Let the user choose; do not pick one for them. Do not save a pair the user has not confirmed.

## Checks before the preview

- Every store variant appears once: matched, to confirm, or no match.
- Every supplier variant in the preview comes from the variant list `mcp__dsers__get_supplier_product` returned, with its variant ID. An option can list a value (14 Pro) that no variant has in the combination the store needs; then that store variant has no match. Never build a variant name or ID from option values.
- Compare each new cost with the current cost of the same store variant. A cost several times higher or lower usually means a different quantity, size, or pack; recheck the pair.
- A matched supplier variant with no stock cannot fill orders. Say so, and offer another candidate or a backup supplier for that variant.
- Store variants with no match keep their current link when the mapping is saved; say which ones.

Start the preview with the counts (matched, to confirm, no match), then the table. Put the variants to confirm and those with no match first.
