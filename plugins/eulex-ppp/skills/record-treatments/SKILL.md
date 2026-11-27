---
name: record-treatments
description: Drafts the electronic record of plant-protection treatments under Regulation (EU) 2023/564 from a grower's sprays, for the countries the Treatment API serves, and asks the grower for every field that is missing. Use when a grower wants their treatments written up or documented - "Spritzprotokoll erstellen", "Aufzeichnungen für die Behörde", "evidencija o uporabi sredstava za zaštitu bilja", "napravi mi zapis o prskanju", "I need my spray log". Ends with the drafted record as a table and the list of fields the grower must still give. Whether the sprays were allowed, and finding options, are other jobs.
---

# Record treatments

1. **Sequence.** Per spray, in date order, only what the grower gave: `applied_at`, dose and unit, area, parcel, water, growth stage, method, and the `target` as named. You look up the crop code (`resolve_term`) and the authorisation number (`find_treatments` for the crop, the name as `product_name`, `status` any); ask which product only when several have that name (capitals and marks apart) or none does.
2. **Draft.** `draft_records` with the sequence. Show the record as a table; values marked as looked up come from the register: say so once.
3. **Missing fields.** Ask the grower for each flagged field, naming the spray by date and product, add the answers to the sequence and call `draft_records` again.
4. **End** when no field is flagged or the grower cannot give the remaining ones; list those as still to be filled in by hand.
