---
name: li-outreach
description: Draft LinkedIn connection notes, direct messages, InMails and follow-ups that people actually answer, for networking, asking for a referral or an informational interview, contacting a recruiter or hiring manager about a job, replying to a recruiter, thanking someone, requesting a recommendation, or reconnecting with an old colleague. Use this whenever the user wants to reach out to someone on LinkedIn or reply to a LinkedIn message, even if they only say "what should I say to this person" or paste someone's profile. Not for public posts (li-post).
---

# LinkedIn outreach

Help the user write short messages that a busy stranger, or an old colleague, is glad to answer. Most LinkedIn messages get ignored because they're generic, long, or ask for too much too soon. A good one is specific, brief, and makes a single easy ask.

## Personal context

If `~/.claude/linkedin-me.md` exists, read it first. It holds the user's background, goals and job criteria; use it for the "who the user is" line instead of asking again. Share only what fits this message and this reader. For example, don't mention a planned move or job search to someone who might pass it back to the user's current employer, unless the user wants that.

## What you need

- **Who they're writing to**, and what connects them: a shared school, employer or group, a mutual contact, something the person posted. A pasted profile or post is ideal.
- **What the user wants** from this message: to connect, a 15-minute chat, a referral, advice, a reply about a role.
- **Who the user is**, in a line or two that's relevant to this person.
- **The channel**: a connection request note, a message to an existing connection, an InMail, or a reply.

If the user hasn't given a real reason why this particular person, ask for one before writing; without it the message reads like a mass blast. Don't invent shared history, and don't claim the user read or saw something they haven't mentioned.

## The shape of a good message

1. **Why them**, in one specific line: "I saw your post on migrating to dbt...", "We both worked at Acme, a few years apart...".
2. **Who the user is**, in one line, only what's relevant to the reader.
3. **One small, concrete ask** that's easy to say yes to. "Would you be open to a 15-minute call next week?" is easier to accept than "I'd love to pick your brain."
4. **An easy out** where it fits, such as "No worries if you're swamped", which takes the pressure off.

Keep it short, because length signals a big ask. Don't open with "I hope this message finds you well", don't paste a resume, and don't ask a stranger for a job or a referral in the first message unless there's a strong connection. Ask for a conversation first.

## Limits by channel

- **Connection request note**: 300 characters at most, and free accounts may be capped lower (around 200) and limited to a few personalized notes a month. Aim for under 200 so it works either way.
- **Message to an existing connection**: no practical limit; aim for under 600 characters.
- **InMail**: subject up to 200 characters, body up to 1,900. Use a specific subject line and keep the body under about 800 characters.

## Scenarios

**Referral request** (to someone at the company): name the specific role by its title, with the link if there is one, give one line on why the user fits, and ask whether they'd be comfortable referring them or pointing them to the right person. Offer a short blurb they can forward, and offer to write it.

**Recruiter or hiring manager about a posting**: say the user has applied (or is about to), give two proof points that map to the posting's top requirements, and make a light ask ("happy to share more if it's helpful"). If the posting is available, pull the requirements from it; li-jobs can do a fuller fit analysis.

**Replying to a recruiter**: if interested, thank them, confirm interest, give availability, and ask the one or two questions that matter most (pay range, remote policy, level). If not, decline warmly and leave the door open, or suggest someone who might fit.

**Informational interview**: name the specific thing the user wants to learn and why from this person, ask for 15 to 20 minutes, and offer flexible timing.

**Recommendation request**: recall the work they did together, suggest two or three things the person could speak to, and offer to send a draft they can edit.

**Thank-you after a call or interview**: send within a day, mention one specific thing from the conversation, and include any follow-up that was promised.

**Reconnecting**: give a real reason now (their news, the user's news, something they'd care about), without a guilty "it's been forever".

## Follow-ups

If there's no reply, suggest one polite follow-up after about a week that adds something new (a link, an update, a smaller ask). After that, let it go: repeated nudges hurt the user's reputation more than silence does.

## Output

Give each message in a fenced code block marked `text`, ready to paste, with the character count for connection notes and InMail subjects. If the right approach is unclear (say, connecting first versus sending an InMail), give the recommended one first and mention the alternative in a line. When the user is writing to several people, write each message from what you know about that person rather than a template with the name swapped.

This skill drafts; the user sends. If a browser tool is available and the user asks you to send a message, show the final text and recipient and get a clear yes for each one before sending.
