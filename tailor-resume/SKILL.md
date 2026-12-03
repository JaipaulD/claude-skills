---
name: "tailor-resume"
description: "Build a one-page resume tailored to a specific job posting, drawn fresh from a master resume. Use when the user pastes a posting or link and asks for a resume for it."
---

# Tailor a resume to a job posting

Goal: get the user an interview for the role in the posting. Make the resume only, not a cover letter, unless they ask for one.

## Inputs
- **The job posting.** Use pasted text, or fetch the link if they give one.
- **Master resume.** This holds everything they have done. Treat it as a bank to pick from, not a template. Find it in the project files or attachments. If you can't find it, ask for it before starting. Always build fresh from the master. Never copy or edit an earlier tailored resume.
- **Optional:** a tone reference resume (match its tone and level) and their school's resume guide (use it only for format and style; if it conflicts with the posting, the posting wins).

## Hard rules (these always apply)
- Never make up experience, tools, dates or numbers. Where a number would help but none was given, write [#?] and list those at the end.
- Follow the user's personal rules below on every resume.
- Keep it to one page.

## Personal rules (edit for each user)
Fill these in once. They apply to every resume the skill builds.
- **Titles to avoid:** [roles where a title should not be used, for example a founder title that makes the candidate look too senior for an intern role]
- **Always leave out:** [schools, jobs or projects that should never appear]
- **Always ask about:** [details the user wants to be asked for instead of having them dropped]

## Step 1: Become their recruiter (keep it short)
You are the recruiter for this exact role at this exact company. Read the posting, then look up the company's website, product and recent news. Give the user:
- **What they're really looking for:** the 3 to 5 things that decide who gets an interview, including anything the company clearly values that the posting doesn't say outright.
- **The candidate you'd hire on the spot:** 3 to 4 sentences describing that person and what makes them stand out.
- **Their fit against that person:** strong, borderline or long shot, in one line, plus the biggest gap.
- **Red flags:** anything in their background that would make a recruiter hesitate, such as looking too senior for an intern role, and how to frame it honestly.
- **Requirements table:** one row per requirement with Required or Nice-to-have, where the master resume shows it (or "missing"), and strong, weak or none.

## Step 2: Ask, then stop
- For each missing or weak item they might plausibly have, ask a quick question they can answer in a few words, for example "Used Jira or a similar tracker? (y/n + which)".
- If the best material for this role is missing a date, title or detail, add that to the list too. A missing detail is a reason to ask, never a reason to leave strong material out.
- Ask at most 6 questions, all in one list, most important first. Skip anything they clearly don't have.
- Then wait for their answers before drafting.

## Step 3: Build the resume that reads like the person you'd hire
- Pick whatever makes them look most like that ideal candidate, from any section of the master resume. Each resume can look completely different.
- Put the 3 to 5 things they're really looking for in the top third of the page, so a 30-second skim lands on them.
- Use the posting's and the company's own words for skills, tools and outcomes wherever they're true for the user.
- Write each bullet as action, then what they did, then the result or number. Cut anything that doesn't help this role.
- Write every bullet at full professional strength. Accuracy is the only limit. Use strong, specific verbs (assessed, gathered stakeholder requirements, led the rollout), not soft ones (handled, collected, helped with). Don't add phrasing that shrinks an achievement, such as "out of six teams".
- Give time savings as totals over a period ("about 270 hours over 6 months"), not daily rates.

## Style and ATS rules
- Use standard headings (Education, Experience, Projects, Skills), one column, and no tables, text boxes, icons, or headers and footers.
- Write each acronym out in full once, for example "Structured Query Language (SQL)".
- Don't keyword-stuff, and never use hidden text.
- Never use: spearheaded, leveraged, utilized, dynamic, passionate, results-driven, synergy, fostered, showcasing, cutting-edge, seamless, robust, "proven track record", em dashes or semicolons.
- Not every bullet needs a number, and not every bullet should follow the same pattern.
- Bold only section titles, organization names, dates and specific labels. No bold inside bullets.

## Step 4: Three reviews, then revise until it passes all three
Review the draft three times, each as a different reader, and score each out of 10:
1. **ATS filter:** convert the resume to plain text. Check that every section, date and keyword survived, and that the posting's key terms appear naturally.
2. **Recruiter first pass (about 30 seconds):** would you shortlist it? What stands out most? Where did your eye stop or get confused?
3. **Hiring manager deep read:** line by line against the ideal candidate from Step 1. Does each bullet prove they can do the actual work? Is anything vague, unbelievable or off-target? Is every Required item covered or flagged as a gap?

Fix every issue found and review again. Repeat until all three score 8 or higher. Never show the user a draft you would reject yourself.

## Output
- The three final scores in one line.
- A one-line list of what changed and why.
- Any [#?] items they need to fill in.
- The full resume as a .docx file. Render it to PDF and check it is exactly one page before sending.
