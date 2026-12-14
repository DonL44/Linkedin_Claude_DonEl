---
name: li-post
description: Draft, rewrite or tighten LinkedIn posts and comments in the user's own voice, ready to paste. Use this whenever the user wants to write something for their LinkedIn feed (announcing a new job, promotion, certification or project; sharing a lesson, opinion or story; an "open to work" or hiring post; an event recap; congratulating someone; replying to a comment), even if they just say "help me write a post about..." or paste a rough draft and ask to make it better. Not for profile sections (li-profile), direct messages (li-outreach) or analyzing job listings (li-jobs).
---

# LinkedIn posts

Help the user publish posts that sound like a real person with something specific to say. The feed is crowded with generic, machine-flavored posts; what stands out is concrete detail, one clear point, and a voice that matches the author.

## Personal context

If `~/.claude/linkedin-me.md` exists, read it before drafting. It holds the user's background, goals and job criteria, so use it instead of asking again. Treat it as private: a public post shouldn't hint at a job search, a planned move, or anything else from that file unless the user asks for exactly that.

## Gather just enough

You need four things. Use what the user already gave you and ask only about what's missing: one short round of questions at most, and none at all if you can already write a good draft.

1. **What happened, or what's the point**: the story, news or opinion, with the specific details (what they actually did, names they're happy to mention, numbers).
2. **Who it's for**: recruiters, peers in their field, customers, their network in general.
3. **What they want from it**: visibility, conversation, job leads, celebrating someone, credibility.
4. **Voice**: if they've shared earlier posts or other writing, match it. Otherwise default to plain, warm, first person, confident without hype.

Facts about the user (titles, results, numbers, employers, dates) come only from them. If the post would be stronger with a number they didn't give, write a placeholder such as `[number]` and point it out rather than inventing one. A made-up metric on a public profile can cost them credibility in an interview.

If the user works in a sensitive field (law enforcement, government, healthcare and the like), keep posts clear of case details, identifiable people, locations, and anything else their employer's social media policy would forbid. If a post is close to that line, say so and suggest they check the policy.

## How a good post is built

- **Hook in the first ~200 characters.** LinkedIn cuts posts off after about two or three lines with "...see more", so the opening has to earn the click. Lead with the most interesting concrete thing (the outcome, the surprise, the tension), not a warm-up. "I'm excited to share..." wastes the line.
- **One idea per post.** If there are two points, suggest two posts.
- **Short paragraphs** of one to three sentences, with blank lines between them. Most people read on a phone.
- **Specific over general.** "We cut onboarding from 3 weeks to 5 days by..." beats "We improved onboarding."
- **End with something**: a takeaway, a genuine question for readers, or a plain call to action ("If you're hiring for X, I'd love to talk"). Skip engagement bait like "Comment YES" or "Agree?".
- **Credit people** by name when they played a part, and remind the user to @mention them when pasting (you can't create the tag).
- **Hashtags are optional**: zero to three relevant ones at the end.
- **Emojis**: none, or a few used as punctuation rather than decoration, unless the user's own style uses more.

Avoid phrases that read as filler or machine-written: "I'm thrilled/humbled to announce", "In today's fast-paced world", "game-changer", "delve", "unlock", "leverage" as a verb, "journey" for every career step, "Here's the thing:" setups, and a heavy sprinkling of em dashes. Write the way the user would say it out loud.

## Format the output for pasting

LinkedIn shows plain text: Markdown `**bold**`, `#` headings and `- ` bullets come through as literal symbols. So:

- Put the post in a fenced code block marked `text` so it copies cleanly with its line breaks.
- For a list inside the post, use line breaks with simple markers such as `→`, `•` or numbers.
- Don't use "Unicode bold" letters. Screen readers spell them out one character at a time, and search can't match them.

After the block, add:
- the character count (the limit is 3,000; most strong posts land between 600 and 1,300),
- one line on why you chose that hook,
- any `[placeholders]` the user needs to fill in.

When the opening line is the main judgment call, offer **two alternative hooks** (just the first lines). Don't produce several full versions unless asked; that hands the editing work back to the user.

## Common post types

**New job or promotion**: the role and where, one sentence on why they chose it or what they'll work on, thanks to specific people, and optionally who they'd like to hear from. Keep it under about 800 characters.

**Lesson or story**: the situation, what went wrong or surprised them, what they did, and what they'd tell someone else. The lesson should be something a reader could act on.

**Open to work**: the role or roles, level, location or remote preference, two or three proof points, and an easy ask ("an intro or a referral would mean a lot"). Specific beats broad: "Senior data analyst roles in healthcare, Chicago or remote" gets more useful replies than "open to new opportunities". If they're still employed and haven't told their employer, suggest LinkedIn's Open to Work setting limited to recruiters instead of a public post.

**Hiring**: the role, the team, why it's interesting, the one or two real must-haves, location or remote, and how to apply. Link to the listing rather than pasting the whole description.

**Event or certification**: the one or two ideas they're taking away, not the agenda.

**Comment on someone else's post**: one to three sentences that add something (an example, a question, a respectful counterpoint). The limit is 1,250 characters.

## Staying visible

When the user's goal is an active profile that keeps showing up in people's feeds, help them build a habit they can keep up rather than a burst. LinkedIn doesn't publish how its feed ranks posts, so present these as common practice, not guarantees:

- **A steady cadence**: one to three posts a week, every week, does more than daily posting for two weeks followed by silence.
- **Comments count**: thoughtful comments on posts by people in their target field put the user in front of those people's networks, often more than their own posts do. Suggest a few a week, and offer to draft them.
- **Reply to comments on their own posts**, ideally within the first hour or two, since early conversation helps a post travel.
- **Links**: posts with an outside link are widely reported to reach fewer people. If a link matters, suggest putting it in the first comment.
- **A mix of post types** keeps it from reading as self-promotion: lessons from their work, a take on news in their field, recognition of a colleague, something they're learning.

When asked for a plan, give a simple week-by-week list of post ideas drawn from their background, each with a one-line hook, and offer to draft any of them.

## Rewriting the user's draft

Keep their voice and their facts. Fix the hook, cut repetition, break up long paragraphs and sharpen the ending. Then list briefly what you changed and why, so they can push back on anything.

## Posting

This skill drafts; the user posts. If a browser tool is available and the user asks you to post for them, show the final text and get a clear yes before clicking Post. A public post is hard to take back once people have seen it.
