# disc-email-skill

A portable AI skill (`/disc-email`) for people who write their own emails first. Works in Claude Code, Claude.ai, ChatGPT, Gemini, Grok, or any other LLM.

You brain-dump what you actually want to say. Then this skill tightens that draft for the person who will read it, based on their likely DISC communication style.

Built by Connor Patton, Nashville, TN.

## What this solves

Most AI email tools start from a blank prompt and write the whole thing for you. That is how you get generic corporate email, plus the usual giveaways: weird bullets, random bolding, odd indentation, em dashes, or a leftover "written by AI" line.

This skill works the other way around.

1. You write the messy version yourself.
2. You paste the recipient's job title, public LinkedIn text, or a DISC result you already know.
3. The skill gives a short read on how that person likely makes decisions, then edits your draft to fit them.

Your point stays yours. The email just gets shorter and easier for that person to say yes to.

DISC here means Dominance, Influence, Steadiness, and Conscientiousness. It is a practical communication lens, not a personality test you should treat as fact.

## Setup (works with any AI)

### Claude Code (`/disc-email`)

Copy `SKILL.md` into your personal skills folder so `/disc-email` is available everywhere:

```bash
mkdir -p ~/.claude/skills/disc-email
cp SKILL.md ~/.claude/skills/disc-email/SKILL.md
```

Or install it inside a single project:

```bash
mkdir -p .claude/skills/disc-email
cp SKILL.md .claude/skills/disc-email/SKILL.md
```

Then start a session and type `/disc-email` followed by your rough draft and recipient context.

### Claude.ai (Projects)

1. Open a new or existing Project in Claude.
2. Paste the contents of `SKILL.md` into Project Instructions (or upload `SKILL.md` to Project Knowledge).
3. Start a chat in that Project with `/disc-email`, your rough draft, and the recipient info.

### ChatGPT (Projects or Custom GPT)

1. Create a ChatGPT Project or a Custom GPT.
2. Paste the contents of `SKILL.md` into the Project Instructions or Custom GPT Instructions.
3. Send `/disc-email` with your rough draft and recipient info.

### Gemini (Gems)

1. Create a new Gem in Gemini.
2. Paste the contents of `SKILL.md` into the Gem's Instructions and save it.
3. Open that Gem whenever you want to tighten a draft.

### Grok or any other LLM

Paste the contents of `SKILL.md` into a Project's instructions, custom instructions, or the first message of a new chat. Then send your rough draft and recipient context.

## How to use it

Paste two things after `/disc-email`:

1. Your rough draft or brain-dump.
2. Recipient context: a job title, pasted public LinkedIn headline, bio, or posts, or a known DISC assessment.

Example prompt:

```
/disc-email

My draft:
hey, wanted to follow up on the portal thing. we can do the walkthrough next week if that works, or I can send a short writeup first. mainly want to know if they want to move forward on the reporting piece before we build more.

Recipient:
VP of Operations. Pasted headline: Operations leader focused on uptime, cost, and getting decisions made.
```

Paste public profile text yourself. This skill does not scrape LinkedIn.

## Before and after (all 4 DISC styles)

Same messy brain-dump, four different readers.

Brain-dump:

```
hey wanted to follow up on the portal thing. we can do the walkthrough next week if that works, or I can send a short writeup first. mainly want to know if they want to move forward on the reporting piece before we build more. also happy to jump on a call but don't want to waste their time.
```

### High-D: VP of Operations

Likely read: decides fast, wants the outcome and a clear choice, gets impatient with background.

Draft:

```
Subject: Reporting piece, next step

I want to confirm whether you want to move forward on the reporting piece before we build more. I can do a short walkthrough next week, or send a brief writeup first. Which do you prefer?
```

### High-I: VP of Partnerships

Likely read: decides through relationships and momentum, responds best to warm and easy next steps.

Draft:

```
Subject: Quick check-in on the portal

Hope your week is going well. Before we keep building on the portal, I would love to get your take on whether you want to include the reporting piece. Happy to hop on a quick walkthrough next week, or I can send a short writeup first if that is easier. What sounds best to you?
```

### High-S: Operations Manager

Likely read: decides carefully, values clarity and stability, dislikes sudden pressure.

Draft:

```
Subject: Checking in on the reporting piece

Just wanted to check in on the portal work so we stay aligned before building anything further. Whenever you have a moment, let me know if you want to move forward with the reporting piece. No rush at all, and I am happy to send a short writeup first or do a walkthrough next week when it fits your schedule.
```

### High-C: Director of Engineering

Likely read: decides on specifics, wants to know what is being decided and what information they will get.

Draft:

```
Subject: Reporting piece before more build work

Before we build more, I need to know if you want to move forward on the reporting piece. I can walk through it next week, or send a short writeup first so you can review the details on your own. Which would be more useful?
```

Same point. Four different paces and tones. Every version stays short, sounds human, and stays a draft.

## Privacy and guardrails

- Paste-in only. Use a job title, pasted public LinkedIn text, or a DISC result you already have. Do not scrape profiles.
- Drafts only. The skill writes a draft. A person reviews it and clicks send.
- No invented facts. If the brain-dump does not include a detail, the draft should not add one.
- DISC reads are guesses unless you provide a known assessment.

## About

Built by Connor Patton ([@Connorpatton615](https://x.com/Connorpatton615)) in Nashville, TN.

I share practical Applied AI workflows and small tools I actually use, and I am helping grow the Applied AI community in Nashville ahead of a local meetup in May 2027. If you try this skill, have an idea to improve it, or are building in Nashville, send me a DM on X at [@Connorpatton615](https://x.com/Connorpatton615).

## License

MIT. See [LICENSE](LICENSE).
