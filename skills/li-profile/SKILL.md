---
name: li-profile
description: Write or rewrite LinkedIn profile sections (headline, About summary, experience entries, skills, featured items) and review a whole profile for how it reads to recruiters and how it shows up in search. Use this whenever the user wants to improve, update, audit or "optimize" their LinkedIn profile, turn a resume into LinkedIn content, reposition for a new role or a career change, or asks what their headline or About section should say, even if they only paste a resume and say "make my LinkedIn match this". Not for feed posts (li-post) or messages (li-outreach).
---

# LinkedIn profile

Help the user build a profile that tells a recruiter or hiring manager, within a few seconds, what they do, how well they do it, and what they want next, and that turns up when someone searches for the role they want.

## Personal context

If `~/.claude/linkedin-me.md` exists, read it first. It holds the user's background, goals and job criteria, so use it instead of asking again, and write the profile toward the roles it names. Treat it as private: the profile is public, so don't let it hint at a job search or a planned move unless the user wants that. If they're job hunting while still employed, point out that LinkedIn's Open to Work setting can be limited to recruiters.

## Start from their material

Ask for whatever they have; any one of these is enough to start:
- their current profile text (pasted, or the PDF from **More → Save to PDF** on their profile page),
- a resume,
- the role or roles they're aiming for, ideally one or two job postings they'd love to land.

The target role matters most, because it decides which keywords and achievements to lead with. If they don't have one, ask what they want to be found for. If they're changing careers, bring out the transferable skills and results, and say plainly which gaps a profile can't cover over.

Everything you write about their history must come from what they gave you. Where an achievement would be stronger with a number they didn't supply, write a placeholder such as `[% increase]` and ask for it; don't estimate. Recruiters check, and an inflated profile can end a hiring process.

## Section by section

### Headline (220 characters)
It appears next to their name everywhere (search results, comments, invitations), so it's the most-read line on the profile.
- A pattern that works: **target role or current title | specialty or domain | proof or value**. For example: `Data Analyst | SQL, Python & Tableau | Turning messy healthcare data into decisions that cut costs`.
- Use the words a recruiter would type into search for the target role.
- Skip vague labels ("Passionate professional", "Guru", "Ninja") and a bare "Seeking opportunities"; the Open to Work setting already signals that.
- Offer two or three options with different angles.

### About (2,600 characters)
Only the first few lines show before "...see more", so open with who they are and what they're good at, not a quote or a life story.
A shape that usually works (adapt it rather than forcing it):
1. One or two lines on what they do and for whom.
2. Proof: two or three specific accomplishments.
3. How they work or what they care about, briefly, and only if it's distinctive.
4. Skills and tools in a sentence or a short line, which also helps search.
5. What they're looking for, or how to reach them.

Write in first person, in their natural voice. Aim for 1,200 to 2,000 characters; complete beats maximal.

### Experience (2,000 characters per role)
- Open each role with a one-line summary of scope (team size, budget, product, customers) when that helps.
- Then three to five achievement lines built as **action + what changed + how much**, most impressive first. "Rebuilt the monthly reporting pipeline in Python, cutting prep time from 3 days to 4 hours" beats "Responsible for reporting."
- Older or less relevant roles get one or two lines.
- Use keywords from the target postings wherever they're true.

### Skills
LinkedIn allows up to 100. Put the skills most relevant to the target role first, and prune outdated or generic ones (such as "Microsoft Word") unless target roles ask for them. Suggest which skills to attach to which experience entries.

### Featured, recommendations and extras
Only suggest what's worth the effort: a featured project, article or portfolio link; one or two people to ask for a recommendation (li-outreach can draft the request); a custom profile URL.

## Reviewing a whole profile

When asked to review or audit a profile, lead with the three changes that would matter most for their goal, then give section-by-section notes. Be direct about what's weak; the point is to help them land something.

## Output

LinkedIn profile fields take plain text. Give each section in its own fenced code block marked `text` so it copies cleanly, with the character count and limit underneath (for example `182 / 220`). Use `•` or `→` for bullet lines, not Markdown dashes or bold. After each section, add one or two sentences on why it's written that way, plus any `[placeholders]` to fill in.

This skill drafts; the user pastes the text into LinkedIn. If a browser tool is available and they ask you to edit their profile directly, confirm each section with them before saving, since profile changes can notify their network.
