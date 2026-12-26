# disc-email-skill

A Claude skill for people who write their own emails first.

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

## Install

For Claude Code, copy the skill into your project or user skills folder:

```bash
mkdir -p .claude/skills/disc-email-tactics
cp SKILL.md .claude/skills/disc-email-tactics/SKILL.md
```

Or put it in your personal skills folder:

```bash
mkdir -p ~/.claude/skills/disc-email-tactics
cp SKILL.md ~/.claude/skills/disc-email-tactics/SKILL.md
```

Then start a session and ask Claude to use the disc-email-tactics skill.

## How to use it

Paste two things:

1. Your rough draft or brain-dump.
2. Recipient context: a job title, pasted public LinkedIn headline, bio, or posts, or a known DISC assessment.

Example prompt:

```
Use the disc-email-tactics skill.

My draft:
hey, wanted to follow up on the portal thing. we can do the walkthrough next week if that works, or I can send a short writeup first. mainly want to know if they want to move forward on the reporting piece before we build more.

Recipient:
VP of Operations. Pasted headline: Operations leader focused on uptime, cost, and getting decisions made.
```

Paste public profile text yourself. This skill does not scrape LinkedIn.

## Before and after

Same messy brain-dump, two different readers.

Brain-dump:

```
hey wanted to follow up on the portal thing. we can do the walkthrough next week if that works, or I can send a short writeup first. mainly want to know if they want to move forward on the reporting piece before we build more. also happy to jump on a call but don't want to waste their time.
```

### High-D VP of Operations

Likely read: decides fast, wants the outcome and a clear choice, gets impatient with background.

Draft:

```
Subject: Reporting piece, next step

I want to confirm whether you want to move forward on the reporting piece before we build more. I can do a short walkthrough next week, or send a brief writeup first. Which do you prefer?
```

### High-C Director of Engineering

Likely read: decides on specifics, wants to know what is being decided and what information they will get.

Draft:

```
Subject: Reporting piece before more build work

Before we build more, I need to know if you want to move forward on the reporting piece. I can walk through it next week, or send a short writeup first so you can review the details on your own. Which would be more useful?
```

Same point. Different pace and emphasis. Both stay short, and both are drafts.

## Privacy and guardrails

- Paste-in only. Use a job title, pasted public LinkedIn text, or a DISC result you already have. Do not scrape profiles.
- Drafts only. The skill writes a draft. A person reviews it and clicks send.
- No invented facts. If the brain-dump does not include a detail, the draft should not add one.
- DISC reads are guesses unless you provide a known assessment.

## License

MIT. See [LICENSE](LICENSE).
