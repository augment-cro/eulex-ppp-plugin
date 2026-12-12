---
name: find-treatment-options
description: Finds which plant-protection products are registered for a crop and a pest, disease or weed in the countries the Treatment API serves, with dose, water volume, pre-harvest interval, number of applications and interval. Use when a grower asks what they can spray against something, which product works on their crop, or how a product is used - "Was kann ich gegen Grauschimmel in Heidelbeeren spritzen?", "čime mogu prskati borovnicu protiv lisnih uši", "what is registered against botrytis on blueberry", "wie viel Wartezeit hat Switch". Ends with the options and the one or two the grower will act on, in full. Whether sprays already made were allowed, and the record of treatments, are other jobs.
---

# Find treatment options

1. **Names to codes.** `resolve_term` for the crop (the fullest name given) and for the pest. A pest that does not resolve to one code goes to `find_treatments` as the grower wrote it; Latin names only when that finds no use.
2. **The uses.** `find_treatments` for the crop and the target. A trade name the grower gives is a `product_name` filter and a substance an `active_substance` filter; never guess a substance for a trade name.
3. **The options.** Per product: dose, water volume, interval before picking, number of applications, interval between them, growth stage, valid until, and whether it is a minor use or an emergency authorisation (`minor_use`, `emergency_use`). Where a row has `number_note`, give its words in place of a registration number. When the find opens with `crop_judged`, pass that line on once and write "found under the register's entry …" with the entry each row names (`crop` or `route`), never "registered for your crop".
4. **The uses to act on.** `get_use` for the one or two uses the grower will act on; pass on each condition and notice that bears on the grower's crop and stage (bees and bloom, nozzles, buffer zones, waiting times, place of use) in the register's words. For the other uses say how many each has (`counts`) and open them when asked.
