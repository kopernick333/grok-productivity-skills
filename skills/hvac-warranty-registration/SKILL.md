---
name: hvac-warranty-registration
description: Complete multi-step workflow for registering HVAC equipment warranties with major manufacturers. Handles serial number lookup, required documentation, portal navigation, and confirmation capture. Use when the user needs to register a furnace, air conditioner, heat pump, or similar HVAC product warranty.
when-to-use: register warranty, HVAC warranty, furnace warranty registration, AC warranty, warranty registration for HVAC
metadata:
  author: community
  category: trades
  tags: [hvac, warranty, registration, admin, form-filling, time-suck]
  difficulty: intermediate
  last-verified: 2026-08-12
---

# Goal
Turn the classic multi-portal, document-hunting HVAC warranty registration process into a guided, low-error workflow that typically saves 20–45 minutes per unit.

## Prerequisites / Required inputs from user
- Manufacturer and exact model
- Serial number(s)
- Installation date
- Installer / contractor information (if required)
- Proof of purchase or invoice (photo or PDF)
- Homeowner name, address, phone, email
- Any account logins the user already has for the manufacturer portal

## Step-by-step
1. Confirm manufacturer and locate the official warranty registration portal (search or use known URLs for Carrier, Trane, Lennox, Rheem, Goodman, Daikin, etc.).
2. Gather and validate all required fields before starting the form.
3. Create or log into the manufacturer account if needed.
4. Enter equipment details carefully (serial numbers are often case-sensitive or have check digits).
5. Upload or attach proof of purchase and any required installation documents.
6. Submit and capture the confirmation number / email / PDF.
7. Store the confirmation in a durable place (notes, password manager, or project folder) and set any calendar reminders for extended warranty windows if applicable.
8. If the portal rejects the serial or requires dealer registration, fall back to contacting the manufacturer support or dealer with the prepared packet.

## Example starting prompts
- “Help me register the warranty on my new Carrier Infinity furnace. Serial is XXXXXXX, installed on [date].”
- “I have three HVAC units to register. Walk me through the most efficient way.”

## Common failure modes
- Serial number not found → double-check for OCR errors, leading zeros, or that the unit is still within the registration window.
- Portal requires dealer/contractor login → prepare a packet for the installing company.
- Missing installation date or proof → pause and collect before continuing.
- Confirmation email goes to spam → check and save immediately.

## Notes
Different manufacturers have slightly different portals and requirements. This skill prioritizes gathering everything first, then executing cleanly. Customize with manufacturer-specific URLs or quirks as you encounter them and contribute improvements back.
