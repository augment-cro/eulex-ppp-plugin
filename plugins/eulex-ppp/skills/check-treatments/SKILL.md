---
name: check-treatments
description: Checks whether the sprays a grower made or plans were allowed under the registered uses in Germany or Croatia - one spray or a whole season - dose, water volume, number of applications, interval, pre-harvest interval, authorisation on the day. Use when a grower lists treatments with products, dates and doses and asks if they were allowed, if the season complies, if the next spray is still possible, or how a check turned out - "Habe ich alles richtig gemacht?", "darf ich noch einmal spritzen", "jesam li prskao u skladu s propisima", "was my spray programme compliant". Ends with a report of what is decided, what the grower must answer or give, and what stays open. Finding options for a pest and writing the records are other jobs.
---

# Check treatments

1. **Crop.** `resolve_term` (kind crop) for the crop; its code goes into the request.
2. **Each spray**, in date order, only with what the grower gave:
   - `applied_at` with the time of day when the grower gave it, dose and unit, and the authorisation number.
   - `target` as the code from `resolve_term` (kind pest); when it is ambiguous or does not resolve, the grower's words as written.
   - the parcel and the area, whenever the grower gave them: the record rule needs both and the time of day, so they go into every spray they belong to.
   - water, growth stage, setting, method, operator category.
   - the picking dates in `harvest_dates` with `harvest_kind` `actual` or `planned`.
3. **Check.** `check_sequence` with the whole season in one request. Read the crop and the warnings first; a crop that did not resolve goes back to step 1 and no verdicts are reported from that check.
4. **Open findings.** For a `resolve_term` action in `next`, use the register's phrase only when it is the grower's own words or the grower says it names what was sprayed against.
5. **Picking dates.** The pre-harvest interval is read from the findings. A picking date the check has not seen goes into `harvest_dates` and the check runs again.
6. **Report** by who acts: what is decided per rule group, with the value and the limit it breaks; what the grower still owes; the label's own texts. A record finding the grower can settle with a figure (parcel, area, time of day) is a figure to give, never "the record is incomplete". Pass on every notice the check returns.
