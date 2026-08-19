---
name: bluebeam-envelope-takeoff
description: First-pass Bluebeam Revu envelope takeoff from a clean plan set for heat-loss, Manual J, or WSEC. Measures CFA, glass by face, doors, and walls, then exports a schedule a load-calc can use. Use when the user needs envelope areas from unmarked floor + elevation PDFs and does not already have a markup set.
when-to-use: Bluebeam envelope takeoff, envelope takeoff, CFA glass doors walls, Manual J takeoff, WSEC envelope, first-pass Revu takeoff, area takeoff from plans
metadata:
  author: blue-beam
  category: trades
  tags: [bluebeam, revu, takeoff, envelope, hvac, manual-j, wsec, energy, load-calc]
  difficulty: intermediate
  last-verified: 2026-08-19
---

# Goal

Take a clean floor + elevation set in Bluebeam Revu and produce a first-pass envelope schedule (CFA, glass by face, doors, wall gross, wall net) that a load-calc can consume. A clean first pass typically saves 20–45 minutes versus hand markup and keeps openings close enough that the human only has to judge floor line and wall height.

## Prerequisites / Required inputs

- Clean plan-set PDF: floor plan plus elevations (no prior markups required)
- Printed scale on the sheets (e.g. 1/4" = 1'-0")
- One known dimension on the floor or elevations to check scale
- Conditioned-space boundary: what is in vs carport / deck / unconditioned
- Optional: whether any door-looking unit is actually glass (default: solid doors stay doors)
- Optional: destination format for the load-calc handoff (CSV / PDF Summary)

Do not ask for or store private job paths, client names, or credentials.

## Step-by-step

1. Copy the PDF. Work only on the copy. Never overwrite the original.
2. Confirm the sheet set: floor plan for CFA, elevations for glass / doors / walls. If a sheet is missing, stop and say what is needed.
3. Set scale from the printed scale, then check one known dimension. Record both the printed scale and the check result before measuring.
4. Color and label so a Markups List summary is readable:
   - Floor / CFA: red
   - Glass: blue
   - Doors: orange
   - Walls: yellow
5. CFA: draw a tight interior conditioned polygon (not the exterior face). Exclude carport, deck, and unconditioned space. Record which floor line you used (this is a judgment call).
6. Glass: measure elevation opening frames by face. For repeating types, measure one typical unit and multiply by the count (X2 / X9). Do not treat a door as glass unless the user says that unit is glass.
7. Doors: measure solid / orange units as doors. Keep them in the door bucket unless the user reclassifies a unit as glass.
8. Walls: elevation length × height. Stop at the wall box / eave. Do not add extra sloped fascia. Record which wall height you used (this is a judgment call).
9. Use independent Area markups. Do not dress a re-sum of old markups as a new takeoff.
10. Export today’s PDF Summary and CSV from Revu.
11. Report the schedule:
    - CFA
    - Glass by face
    - Doors
    - Wall gross
    - Wall net = gross − glass − door
    - The two judgment calls: which floor line, which wall height
12. Hand the schedule to a load-calc only. Do not mix CoolCalc (or similar) assembly guesses onto energy-code paper.

## Example prompts

- “First-pass envelope takeoff on this clean ADU set. Floor plus four elevations, printed 1/4 inch equals 1 foot.”
- “I need CFA, glass by face, doors, and wall net from these unmarked plans for a Manual J.”
- “Take off the envelope in Bluebeam and give me a CSV I can hand to the load calc. No prior markups.”

## Common failure modes

- Working on the original PDF → stop, copy, and restart on the copy.
- CFA high vs a human takeoff → you likely traced the exterior face or included fascia / carport / deck. Retake the interior conditioned polygon.
- N/S (or any) walls high → you likely added sloped fascia past the wall box / eave. Cut height at the wall box.
- Openings far off → scale is wrong, or you counted a repeating unit once instead of × count. Re-check printed scale + known dimension, then re-measure one typical unit × count.
- Glass/door mix-up → solid orange stays a door unless the user says that unit is glass.
- “New takeoff” that is only a re-sum of old markups → discard and start independent Area markups on the copy.
- CoolCalc / assembly guesses written onto WSEC or other energy-code paper → strip them. Load-calc handoff only.
- Floor/walls move after a human check, openings stay close → expected. Ask the human to lock floor line and wall height; do not “fix” openings that already land.

## Notes / Variations

- Openings should land close. Floor and walls move if the wrong edge is picked. Treat those two edges as the only judgment calls to surface.
- Proven 2026-08-19 on a real ADU set (floor + four elevations, printed 1/4" = 1'-0"): independent Area markups vs a human takeoff had glass 257.78 vs 257.60. CFA and N/S walls ran high when exterior face + extra fascia were used. Human call: a bit off, but not bad — then lock the house rules above.
- This skill is first-pass only. It does not replace a licensed takeoff review.
- If the set already has markups, do not reuse them as the takeoff. Copy, strip or ignore them, and measure fresh.
