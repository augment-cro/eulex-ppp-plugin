---
name: check-treatments
description: Checks whether the sprays a grower made or plans were allowed under the registered uses of the countries the Treatment API serves - one spray or a whole season - dose, water volume, number of applications, interval, pre-harvest interval, authorisation on the day. Use when a grower lists treatments with products, dates and doses and asks if they were allowed, if the season complies, if the next spray is still possible, or how a check turned out - "Habe ich alles richtig gemacht?", "darf ich noch einmal spritzen", "jesam li prskao u skladu s propisima", "was my spray programme compliant". Ends with one conclusion per spray, what the grower must answer or give, and what stays open. Finding options for a pest and writing the records are other jobs.
---

# Check treatments

1. **Crop.** `resolve_term` (kind crop); its code goes into the request.
2. **Each spray**, in date order, only with what the grower gave: `applied_at` (with the time of day when given), dose and unit, water, growth stage, setting, method, operator category, parcel and area (in every spray they belong to); picking dates in `harvest_dates` with `harvest_kind`.
   - Look up the authorisation number yourself: `find_treatments` for the crop, the name as `product_name`, `status` any; take the product of that name. Ask which one only when several have it (capitals and marks apart) or none does.
   - `target`: the code from `resolve_term` (kind pest), else the grower's words.
3. **Check.** `check_sequence` with the whole season. Read the crop and the warnings first: an unresolved crop goes back to step 1, and nothing of that check is reported. The pre-harvest interval is read from the findings; a picking date the check has not seen goes in and it runs again.
4. **Terms.** For `resolve_term` in `next`, use the register's phrase only when it is the grower's own words or the grower says it names what was sprayed against.
5. **Report**, conclusions first:
   - One line per spray: its `conclusion` as written, never worked out, softened or merged; each ground in `why` when not allowed, with the grower's value and the limit; the count of binding conditions `not_judged`. Sprays of one product with one conclusion and ground may share a line.
   - What the grower must answer: the questions and figures in `why` of `needs_grower` sprays.
   - What stays open, in the register's words beside the grower's value, never "fine" or "probably allowed"; then its questions in one line, as what could still rule the spray out, not pressed. Hide no question, repeat none answered or declined.
   - Unasked, for each spray not allowed or open: the quote and its source in words (register, authorisation number, crop entry); the `address` only when the grower asks for a link, as the register's data address.
   - Record fields missing: one line, as figures to give, never "incomplete".
   - Label texts not judged once per product, and each notice once, in a conversation.
