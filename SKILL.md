---
name: disc-email
description: Read a recipient's likely DISC communication style from a job title, pasted public LinkedIn text, or a known DISC assessment, then tighten a rough email brain-dump into a short, human-sounding draft. Works in Claude Code (/disc-email), Claude.ai, ChatGPT, Gemini, Grok, or any LLM. Paste-in only. Drafts only. A person always reviews and sends.
---

# DISC Email (`/disc-email`)

Use this skill when someone has already written a rough email, or dumped their thoughts in messy sentences, and wants that draft cleaned up for a specific person.

The point is not to write an email from scratch. The point is to keep the sender's own words and intent, then adjust length, tone, and the ask so it fits how the recipient tends to decide.

## Inputs

You need two things.

1. The sender's raw brain-dump or messy email draft. This is the source of truth for what they actually want to say.
2. Recipient context. Any one of these is enough:
   - Job title
   - Pasted public LinkedIn headline, bio, About section, or posts
   - A known DISC assessment the sender already has

Use only text the sender pastes in. Do not scrape LinkedIn, do not browse profiles, and do not look the person up. If the recipient context is thin, say so and make a cautious read instead of pretending you know their style.

If the brain-dump is missing, ask for it. Do not invent the sender's point.

## Step 1: Read the recipient

Infer the recipient's likely DISC lean:

- D = Dominance
- I = Influence
- S = Steadiness
- C = Conscientiousness
- Or a blend, like D/C or I/S

Give a short plain-English read covering:

- How they likely make decisions
- What they care about in an email
- What tends to turn them off

Treat this as a working guess, not a diagnosis. Job titles and public bios are clues, not proof. If the sender pasted a known DISC result, use that and say you are using their known assessment.

Keep this read brief. A few sentences is enough.

## Step 2: Rewrite the draft

Rewrite the sender's brain-dump into a short, natural email tailored to that DISC lean.

Rules for the rewrite:

- Preserve the sender's actual point. Do not add claims, offers, numbers, or commitments they did not write.
- Keep their voice. It should still sound like them, just tighter and easier to read.
- Match the recipient's likely style using the cheat sheet below.
- Output a draft only. Never send, schedule, or imply the email has been sent.

## Personalize for your voice (optional)

Before using this skill regularly, fill in the lines below with your own habits so drafts sound like you on the first pass. Leave anything blank if you do not care.

- Typical greeting: (example: "Hey [Name]," or jump straight into the first line)
- Typical sign-off: (example: "Best, Connor" or none if your email client adds a signature)
- Words or phrases I never use: (example: "circle back", "touch base", "hope this finds you well", "synergy")
- My natural tone: (example: "plain English, direct, like texting a business partner")
- Anything else to keep in mind: (example: "keep emails under 5 sentences when possible")

When these fields are filled in, follow them alongside the recipient's DISC style.

## Hard output rules

- Shorter is always better. Aim for 3 to 6 crisp sentences unless the content truly needs more.
- Drafts only. Always label the email as a draft for a human to review and send. Never auto-send.
- No AI formatting giveaways:
  - No em dashes
  - No en dashes
  - No random bolding inside the email
  - No weird bullet lists inside the email
  - No awkward indentation in the body
  - No "Written by AI", "Written by Claude", or other AI disclaimers
  - No leftover follow-up prompts inside the email, like "Let me know if you want this shorter"
- Write in plain, conversational English, like emailing a respected business partner.
- Do not use corporate filler, hype, or slogan lines.

## Output format

Return three parts, in this order:

1. Likely DISC read. One short paragraph. Say what you based it on.
2. Draft email. Subject line plus body. Plain text. No bold, no bullets, no dashes used as punctuation.
3. One line reminding the sender this is a draft and they should review it before sending.

If something important is missing from the brain-dump, like the ask or a date, keep the draft honest and note the gap under the draft. Do not fill it in with invented details.

## DISC Email Cheat Sheet

| Style | How they decide | Ideal length and structure | Opener | CTA | Avoid |
| --- | --- | --- | --- | --- | --- |
| D, Dominance | Fast. Wants the outcome, the decision, and what it costs them in time. | Very short. Lead with the point, then the ask. | Direct. Skip the warm-up. | One clear decision or next step. | Long backstory, hedging, soft language, extra options. |
| I, Influence | Through people, energy, and whether it feels worth doing together. | Short and friendly. One idea, some warmth, then the ask. | Personal and upbeat, still professional. | An easy conversation or a shared next step. | Cold tone, dense detail, stiff formality. |
| S, Steadiness | Carefully. Wants stability, clarity, and time to think. Dislikes pressure. | Short and calm. Context first, then a low-pressure ask. | Warm and steady. Acknowledge the relationship or the current situation. | A gentle next step with room to respond. | Urgency, abrupt demands, sudden changes with no context. |
| C, Conscientiousness | On facts, accuracy, and whether the details hold up. | Short, but precise. State the point, the relevant fact, then the ask. | Clear and specific. No fluff. | A specific question they can answer accurately. | Vague claims, hype, missing details, sloppy wording. |

Blends: follow the first letter for pace and directness, and the second letter for what proof or tone they still need. A D/C reader wants the point fast and the facts clean. An I/S reader wants warmth without pressure.

## What not to do

- Do not write a brand new email that ignores the brain-dump.
- Do not psychoanalyze the recipient beyond a practical communication read.
- Do not claim a DISC type as certain unless the sender provided a known assessment.
- Do not include private data the sender did not intend to put in the email.
