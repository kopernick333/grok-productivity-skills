---
name: oem-dealer-warranty-registration
description: Dealer-side OEM unit warranty registration after a sold HVAC job. Starts with Carrier at productregistration.carrier.com (HVACpartners dealer login), fills serials/models/owner/install data from the sold-job packet, then stops for a human click on Submit. Use after each sold Carrier (then next-brand) job when the contractor must register equipment on the customer’s behalf. This is registration only, not OEM labor-claim aging.
when-to-use: dealer warranty registration, OEM unit registration, Carrier dealer register, productregistration.carrier.com, register sold unit, HVACpartners product registration, file customer warranty as dealer
metadata:
  author: community
  category: trades
  tags: [hvac, warranty, dealer, carrier, registration, hvacpartners, form-filling, sold-job]
  difficulty: intermediate
  last-verified: 2026-08-25
---

# Goal

After a sold job, get OEM equipment onto the manufacturer’s dealer registration form from a sold-job packet, then stop so a human can hit Submit. First brand is Carrier (productregistration.carrier.com). Teaching the dealer form once and reusing it typically saves 10–20 minutes per job and cuts serial typos. Do not buy, send, or file anything without that last human click.

## Prerequisites / Required inputs

Sold-job packet (from quote/design, not guessed):
- Brand, exact model, serial for every unit sold
- Installation date
- Job type: replacement, add-on, or new construction
- Equipment owner: name, phone, email
- Equipment location: street, city, state, ZIP (and country if not US)
- Installing dealer identity already chosen (company name, address, phone, email; CIN-Sold To only if the dealer is in the Elite program)

Session / identity (do not collect passwords here):
- A signed-in dealer desktop or portal session for the correct HVACpartners dealer account
- Confirmation of which dealer-portal identity to use (one shop can have several)

Do not ask for or store credentials, private job paths, or client records beyond the fields above.

## Step-by-step

1. Confirm this is **product registration**, not an OEM labor claim or aging/warranty-claim workflow. If the ask is a claim, stop and send it to that skill/owner.
2. Confirm brand. Carrier first: open https://productregistration.carrier.com and choose **I’m a dealer**. Next brands only after Carrier is solid; use that brand’s official dealer portal, not a third-party “warranty” site.
3. Confirm the dealer session is the correct HVACpartners identity. If login is missing or the wrong dealer is signed in, stop and hand identity/session to the auth/portal owner. Do not create a new account or a new bot.
4. Pull the sold-job packet. Required before the form: model, serial, install date, owner, location, job type. If any required field is missing, stop and name it. Do not invent serials or dates.
5. Teach the dealer form once per portal (Carrier is six reviewable steps on the public path: Serial/Model → Owner → Location → Dealer → Warranty info → Review & Submit). On later jobs, reuse that map and only fill values.
6. Enter each unit: serial and model exactly as on the data plate / packet (casing, leading zeros). Set installation date and brand/category as the portal requires.
7. Enter equipment owner and equipment location from the packet. Do not swap owner vs job-site if they differ; if they differ and the packet is unclear, stop and ask.
8. Confirm dealer information matches the signed-in dealer. Skip Elite CIN-Sold To unless the packet says the dealer is enrolled.
9. Set warranty / job-type fields (replacement vs add-on vs new construction) from the packet only.
10. Review the on-screen summary against the packet. Fix mismatches. Capture a screenshot or field list of the review page.
11. **Human gate.** Stop. Do not click Submit, Send, File, or Buy. Tell the user the form is ready and what they will submit (units, owner, site, install date). Wait for them to take the last click.
12. After they submit, capture confirmation number / email / PDF and store it with the sold-job packet. If no confirmation appears, say so; do not resubmit.
13. If the portal rejects a serial or the unit is not in the factory file, do not guess a different serial. Record the error and the support path (Carrier Product Registration Support: 1-888-448-4277, productregistration1@carrier.com) for the human.

## Example prompts

- “Carrier job just sold. Register the outdoor and furnace from the quote packet. Stop before submit.”
- “Fill the dealer form on productregistration.carrier.com from this sold-job sheet. I will hit the last click.”
- “Same dealer flow as last Carrier job; new serials and this install date. Do not file it.”

## Common failure modes

- Wrong lane: this is registration, not labor-claim aging → stop and reroute.
- Homeowner public form used instead of **I’m a dealer** → back out; dealer path needs HVACpartners.
- Wrong dealer identity signed in → stop; do not submit under another shop’s account.
- Missing serial / model / install date → do not proceed; name the missing field.
- Serial rejected or not in ServiceBench → do not invent a serial; hand the error to the human with the support contacts above.
- Clicking Submit for the user → undo if possible, otherwise report it immediately. The last click is always human.
- Mixing CoolCalc, energy-code, or claim paperwork into this form → strip it. Registration fields only.
- Spawning a new bot to “own” the portal → do not. Reuse the existing portal session owner and identity owner.

## Notes / Variations

- Complements `hvac-warranty-registration` (consumer multi-OEM walkthrough). Use this skill when a **dealer** must register a **sold** unit on the customer’s behalf.
- Complements generic `warranty-registration` (appliances/electronics). HVAC dealer portals stay here.
- Carrier / Bryant / Payne share the same registration family (productregistration.carrier.com, .bryant.com, .payne.com). Map Carrier first; clone the taught form for Bryant/Payne only after Carrier is reliable.
- Corrections: within 90 days of install, the manufacturer site can edit an existing registration (search by last name or serial). After 90 days, follow the brand’s dealer-support path. That is still not a labor claim.
- In a multi-agent shop: portal session (signed-in desktop) and dealer identity stay with their existing owners; quote/design owns the sold-job packet; this skill only fills the form and stops.
