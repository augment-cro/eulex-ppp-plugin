---
name: check-treatments
description: Checks a grower's made or planned sprays against the registered uses of the countries the Treatment API serves - dose, water, number of applications, interval, pre-harvest interval, authorisation on the day. Use when a grower lists sprays with products, dates and doses and asks if they were allowed, the season complies or the next spray is still possible - "Habe ich alles richtig gemacht?", "jesam li prskao u skladu s propisima", "was my spray programme compliant". Not for finding options or writing records.
---

# Check treatments

1. **Crop.** `resolve_term` (kind crop); its code goes into the request.
2. **Each spray**, in date order, only with what the grower gave: `applied_at` (time of day if given), dose and unit, water, growth stage, setting, method, operator category, parcel and area (in every spray they belong to); picking dates in `harvest_dates` with `harvest_kind`.
   - You look up the authorisation number: `find_treatments` for the crop, the name as `product_name`, `status` any; take the product of that name. Ask which only when several have it (capitals and marks apart) or none does.
   - `target`: the code from `resolve_term` (kind pest), else the grower's words.
3. **Check.** `check_sequence` with the whole season, `lang` the grower's. Crop and warnings first: an unresolved crop: step 1 again, nothing of that check reported. Pre-harvest interval: from the findings; a new picking date goes in: run again.
4. **Terms.** For `resolve_term` in `next`, use the register's phrase only when it is the grower's own words or the grower says it names what was sprayed against.
5. **Report**, conclusions first:
   - One line per spray: its `conclusion` as written, never worked out, softened or merged; when not allowed each ground in `why`, grower's value and limit, and the note on where to check, word for word; the count of binding conditions `not_judged`. Same product, conclusion and ground: one line.
   - `within_register`: its `says` word for word every time, with what the register leaves out, never "allowed". An open spray's `limits`: met as its `says` puts it, no yes.
   - To answer: questions and figures in `why` of `needs_grower` sprays.
   - Open: the register's words beside the grower's value; then its questions in one line, as what could still rule it out, not pressed. Hide no question, repeat none answered or declined.
   - Pressed for a yes or no: `allowed` or `not_allowed` stands. Any other is neither: the figures side by side, a label's named as such, no verdict of yours ("fits", "enough", "almost"), and who settles it: grower, label, adviser, authority.
   - Unasked, per spray not allowed or open: the quote and its source in words (register, authorisation number, crop entry); the `address` only when the grower asks for a link.
   - Record fields missing: one line, as figures to give, never "incomplete".
   - Label texts not judged once per product, each notice once, in a conversation.
