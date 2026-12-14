---
name: li-jobs
description: Break down a job listing for a job seeker (what the role really is, must-haves versus nice-to-haves, how well the user fits, gaps, red flags, keywords to mirror in their resume and LinkedIn profile, questions to ask) or compare several listings side by side to decide which to apply to. Use this whenever the user pastes or links a job posting, from LinkedIn or anywhere else, and asks "should I apply", "am I qualified", "what are they looking for", "how do I tailor my resume for this", or wants to rank postings. For job seekers only; not for writing or posting a job ad as an employer.
---

# LinkedIn job listings

Help the user decide quickly whether a posting is worth their time and, if it is, what to emphasize when they apply. Be honest about fit: an encouraging but accurate read saves them hours applying to the wrong roles and helps them sell themselves harder for the right ones.

## Personal context

If `~/.claude/linkedin-me.md` exists, read it first. It holds the user's background, goals and job criteria; use it as their background for the fit check and as their deal-breakers for screening, instead of asking again.

## Getting the posting

Work from the full text of the listing. LinkedIn job pages usually need a login to show in full, so if you can't read a link, ask the user to paste the description. Use only what's in the posting: if the salary, location or level isn't stated, say "not listed" rather than guessing.

For the fit analysis you need the user's background: a resume, their LinkedIn profile text, or a few lines about their experience. If it isn't already in the conversation, give the breakdown first and offer the fit check once they share it.

## Screen against their criteria first

If the user has deal-breakers (from the personal context file or the conversation), such as fully remote, a salary floor, or a pension, check them before anything else and put one line at the top of the breakdown, for example `Your criteria: remote ✔ · $100k+ ✘ (listed $85–95k) · experience match ✔`. If a posting fails one, say so plainly and keep the rest of the breakdown short unless the user wants more. When the posting doesn't say (salary is often missing), mark that criterion `?` and add it to the questions to ask.

For public-sector and law enforcement roles, also look for: which retirement or pension system the role is in and how long it takes to vest, whether officers certified in another state can transfer through a lateral or reciprocity process, academy requirements, residency rules, and starting pay for lateral hires. Mark anything the posting doesn't cover as not listed and turn it into a question.

## Breakdown

Use this structure, keeping each part tight.

**Role at a glance**: title, company, location and workplace type (on-site, hybrid or remote), employment type, seniority as you read it, salary if listed, and one plain-English sentence on what the job actually is day to day.

**Must-haves vs nice-to-haves**: split the requirements using the posting's own signals ("required", "preferred", "bonus", what's repeated or listed first). Postings are often wish lists, so someone who meets most of the must-haves and some of the nice-to-haves is usually a reasonable applicant.

**Fit** (when you have their background): a table with each key requirement, the user's matching evidence from what they gave you, and a rating of strong, partial or gap. Then a one-line verdict (*Strong fit*, *Worth applying*, *Stretch* or *Not a fit*) with the reason. Don't credit experience the user hasn't mentioned; turn it into a question instead ("Have you used Airflow?").

**Keywords to mirror**: the 8 to 15 skills, tools and phrases from the posting that their resume and LinkedIn profile should contain *if true*, so applicant tracking systems and recruiter searches find them. Note which ones they already cover.

**Red flags and unknowns**: only real ones, for example a very wide scope for the stated level, a senior title with an entry-level salary, vague responsibilities, or no pay range in a place that requires one in postings (several US states and cities, among others). Don't pad this section.

**Questions to ask**: two to four questions for the recruiter or the interview that would resolve the unknowns.

**Next steps**: the two or three most useful actions, such as specific resume bullets to rewrite (suggest the rewrites), a headline update (li-profile), or a message to the hiring manager or a contact at the company (li-outreach).

## Comparing several listings

Give a table with one row per posting: role, company, location and workplace type, salary, fit verdict, biggest strength and biggest gap. Then rank them, with a sentence of reasoning each, and say which to apply to first.

## Tailoring a resume or cover letter

Rewrite the user's existing bullets so the most relevant achievements come first and use the posting's language where it truthfully applies. Don't add skills, tools or results they haven't told you about: a tailored resume that can't survive the interview isn't help.

This skill analyzes; it doesn't apply. If a browser tool is available and the user wants help filling in an application, show them what you're about to submit and get a clear yes before submitting.
