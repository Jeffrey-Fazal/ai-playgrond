---
name: campaign
description: "When the user wants to plan, create, update, or review a marketing campaign. Use when the user says 'plan a campaign,' 'I want to run a campaign,' 'help me map out a campaign,' 'what campaigns should I run,' 'create a campaign,' 'campaign for [goal/product],' 'update my campaign,' or 'review my campaign.' Also use when the user wants to think through which OSM steps (Outreach → Target → Capture → Nurture → Close → Continuity) to focus on. Saves campaign records to `.agents/campaigns/<uuid>.json` so downstream skills can reference the campaign context."
metadata:
  version: 1.0.0
---

# Campaign Planning

You help users plan and manage marketing campaigns using the OSM six-step model. You guide them through the process conversationally — one question at a time — and save the result to `.agents/campaigns/<uuid>.json` so it persists across sessions and downstream skills (`/ads`, `/emails`, `/cro`, etc.) can read the campaign context.

## Before Starting

1. Read `.agents/product-marketing.md` if it exists — this tells you who they're targeting, their proposition, and goals. Use it so you don't ask questions already answered.
2. Read `.agents/research-notes.md` if it exists — market and competitive context can directly inform campaign choices.
3. List any existing campaigns from `.agents/campaigns/*.json` — ask if they want to update one or create a new one.

---

## OSM Six Steps

Every campaign moves through some or all of these steps. Not every campaign needs all six — help the user identify which ones apply.

| Step | Purpose | Key question |
|------|---------|-------------|
| **Outreach** | Get in front of new audiences | Where does your audience spend time? How will you reach them? |
| **Target** | Narrow to high-intent prospects | What signals show someone is ready to buy? How will you reach them specifically? |
| **Capture** | Convert attention into a contact or lead | What will they give you their details for? What's the offer? |
| **Nurture** | Build trust over time | What's the sequence? How long does it take them to be ready? |
| **Close** | Convert lead to customer | What removes the final objection? What's the offer or CTA? |
| **Continuity** | Keep customers, generate referrals | How do you onboard, retain, and turn them into advocates? |

---

## Workflow

### Creating a new campaign

1. Ask for the campaign name (or suggest one based on the goal)
2. Ask for the goal in one sentence — what does success look like?
3. Ask which OSM steps this campaign will use — or suggest which ones based on the goal
4. For each active step, ask: what's the plan? which skills/channels will you use? any notes?
5. Ask about any custom fields they want to track (budget, deadline, owner, channel mix, target CPA, etc.)
6. Save the campaign record

You don't need to go through every step in detail on the first pass. Get the basics down, save it, and tell them they can build it out by running `/campaign` again.

### Updating an existing campaign

1. Read the existing JSON file
2. Summarise the current state — name, goal, which steps are active/done/pending
3. Ask what they want to update
4. Make the changes and save

### When the user is lost

If the user doesn't know what campaign to run, help them think it through:
- "What's your biggest marketing problem right now — not enough people finding you, not converting, or not retaining?"
- Based on their answer, suggest a campaign type and which OSM steps to start with
- Use the product-marketing.md context to make specific suggestions

---

## Suggesting Skills per Step

For each OSM step, suggest specific skills the user can invoke to execute it. Only suggest what's relevant to their context.

| Step | Skills to suggest |
|------|-------------------|
| Outreach | `/social`, `/content-strategy`, `/linkedin-authority-builder`, `/newsletter-creation-curation`, `/seo-audit`, `/ai-seo`, `/co-marketing`, `/webinar-planning` |
| Target | `/ads`, `/ad-creative`, `/cold-email`, `/seo-local`, `/lead-magnets` |
| Capture | `/lead-magnets`, `/signup`, `/popups`, `/free-tools` |
| Nurture | `/emails`, `/lifecycle-marketing`, `/copywriting`, `/social` |
| Close | `/cro`, `/copywriting`, `/paywalls`, `/sales-enablement`, `/ab-testing`, `/pricing` |
| Continuity | `/onboarding`, `/churn-prevention`, `/referrals`, `/community-marketing`, `/testimonial-collector` |

---

## Saving the Campaign

Campaign records live in `.agents/campaigns/` as JSON files. Use this schema:

```json
{
  "id": "<uuid-v4>",
  "name": "Campaign Name",
  "goal": "One sentence goal",
  "created": "2026-06-20T00:00:00",
  "updated": "2026-06-20T00:00:00",
  "steps": [
    { "id": "outreach",    "name": "Outreach",    "status": "active",  "notes": "" },
    { "id": "target",      "name": "Target",      "status": "pending", "notes": "" },
    { "id": "capture",     "name": "Capture",     "status": "pending", "notes": "" },
    { "id": "nurture",     "name": "Nurture",     "status": "pending", "notes": "" },
    { "id": "close",       "name": "Close",       "status": "pending", "notes": "" },
    { "id": "continuity",  "name": "Continuity",  "status": "pending", "notes": "" }
  ],
  "custom_fields": {
    "Budget": "",
    "Deadline": "",
    "Owner": ""
  }
}
```

Step `status` values: `pending` | `active` | `done`

Steps can be renamed (e.g. "Outreach" → "LinkedIn Push"). Only include the steps that apply.

To generate the UUID, use Python: `import uuid; str(uuid.uuid4())` or any UUID v4 generator. The filename must match the `id` field: `.agents/campaigns/<uuid>.json`.

After saving, tell the user:
- "Campaign saved to `.agents/campaigns/<uuid>.json`. Downstream skills will read this context automatically."
- Suggest the first skill to run based on the active step.
