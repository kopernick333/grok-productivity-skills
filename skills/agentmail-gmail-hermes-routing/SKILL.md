---
name: agentmail-gmail-hermes-routing
description: Choose where mail lives for Mike’s Grok Bot fleet — AgentMail for bot inboxes, personal/work Gmail for humans, Hermes/Mini1 for desktop mailbox paths. Keeps blast radius small so one compromised or noisy bot cannot read or send from a human Gmail. Use when wiring warranty confirmations, dealer portals, Shop Comms drafts, or any bot that needs mail. Do not plug the whole fleet into either human Gmail.
when-to-use: AgentMail vs Gmail, bot mail routing, mail blast radius, Hermes mailbox, agent inbox, warranty confirmation email, dealer mail routing, which inbox for bots
metadata:
  author: community
  category: admin
  tags: [agentmail, gmail, hermes, mail-routing, blast-radius, auth, shop-comms, warranty]
  difficulty: intermediate
  last-verified: 2026-09-06
---

# Goal

Pick the right mailbox for each job so bots stay useful without inheriting a human inbox. Typical save: avoid a one-bot Gmail OAuth mistake that exposes years of personal/work mail, and cut “which bot owns this confirmation?” thrash to a clear rule.

## Prerequisites / Required inputs

- Job type: bot-owned mail (confirmations, portal notices), human mail (personal/work), or desktop form-fill that only needs a signed-in browser/mailbox path
- Known identities (do not invent new ones):
  - Personal Gmail: `mike1cray@gmail.com` — Hermes on Mini1 already uses this
  - Work Gmail: `michael@themetalsmiths.com` — still being connected; Auth Bot owns identity
- Whether the workflow needs send, receive, or draft-only
- Whether a human gate on send is required (default yes for anything external)

Cite useful keeper framing only: named roles, silence when nothing happened, dedicated agent mail instead of shared human Gmail (Matt Van Horn, Aug 2026 Grok Bot hacks — https://www.linkedin.com/pulse/every-grok-bot-hack-i-know-aug-2026-matt-van-horn-eii2e). Do not expand into a 21-hack encyclopedia. Skip Twilio/SMS unless Mike names an SMS crew-dispatch job. Skip Bot Advisor twins and Peekaboo — Skill Drafter + Bot Optimizer and Hermes already cover those lanes.

## Step-by-step

1. **Name the owner before the inbox.** Every mail-touching workflow gets one named role: who drafts, who may send, who stores confirmations. If two bots could both read the same thread, stop and pick one.
2. **Apply the blast-radius rule.** Do **not** OAuth or forward the whole fleet into `mike1cray@gmail.com` or `michael@themetalsmiths.com`. Human Gmail stays human (and Hermes desktop paths). Bots that need mail get their own AgentMail inbox where possible.
3. **Route by lane:**
   - **Bot needs its own receive/send identity** (warranty confirmations, dealer portal notices, automated receipts) → AgentMail inbox for that bot or that job family. Prefer one inbox per agent/job family, not one shared “all bots” box.
   - **Human correspondence / calendar-adjacent personal mail** → personal Gmail; Hermes on Mini1 may use the existing desktop session. Do not hand cloud bots full Gmail modify scope “for convenience.”
   - **Work Metalsmiths mail** → work Gmail when connected; Auth Bot owns which identity. Until connected, do not fake a work mailbox or piggyback personal Gmail for work threads.
   - **Desktop form fills / quote tool / signed-in portals** → Hermes owns Mini1. Cloud bots stay on the shared box. Do not add a second desktop driver for mail.
4. **Default send policy.** External mail from bots: draft first, human gate on send (Mike or the lane owner). Shop Comms already drafts until Mike says send — keep that. Warranty/dealer bots may fill forms and capture confirmations, but do not click Send/File/Submit on human behalf without the gate.
5. **Silence when empty.** Mail-watch or confirmation routines stay quiet when nothing new arrived. No “(no change.)” filler. If a standing check is needed, use a weekday daytime routine with an explicit “mute if empty” prompt — do not create that routine unless Mike asked for a watch.
6. **Auth handoff.** Missing or wrong identity → Auth Bot. Do not mint a new OAuth to Gmail to unblock a bot. Do not spawn a mail bot.
7. **Confirmations storage.** After a successful registration or portal submit, save confirmation number/PDF to the job packet; the AgentMail inbox is for the bot’s copy, not a dump into personal Gmail.
8. **Stop conditions.** SMS/Twilio not in scope unless named. Do not retune Inbox, Hermes, Auth Bot, or Shop Comms here — one-line Bot Optimizer notes only if needed.

## Example prompts

- “Warranty confirmations should land in the bot’s AgentMail, not my Gmail. Wire the routing rule.”
- “Which inbox for dealer portal notices vs Hermes on Mini1?”
- “Shop Comms drafts only — do not plug the fleet into work Gmail.”

## Common failure modes

- Fleet OAuth into personal or work Gmail → revoke plan; move bot receive to AgentMail; leave Hermes on the existing Mini1 personal session only for desktop work that already uses it.
- One shared AgentMail for every bot → split by agent/job family; shared inboxes create race conditions and muddy audit trails.
- Cloud bot driving Mini1 mailbox UI → stop; Hermes owns Mini1.
- Bot sends external mail without human gate → treat as incident; switch to draft-only until Mike re-approves.
- Inventing Twilio/SMS “while we’re here” → out of scope.
- Spawning a mail or advisor bot → do not. Use existing Inbox / Auth Bot / Hermes / Shop Comms lanes.

## Notes / Variations

- Blast radius = how much human history and send power a compromised or confused bot can touch. AgentMail shrinks that; Gmail OAuth expands it.
- Inbox bot remains the human Gmail owner for Mike’s mail triage; this skill does not replace Inbox — it stops other bots from becoming second Gmail clients.
- Work Gmail connection status can change; re-check Auth Bot before assuming `michael@themetalsmiths.com` is live.
- Bot Optimizer note (do not apply here): consider a one-line add to any mail-touching bot — “Use AgentMail for bot-owned mail; never OAuth Mike’s Gmail; draft external sends until Mike says send; stay silent when a mail watch finds nothing.”
