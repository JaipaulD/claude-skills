# Claude skills

Reusable skills I use in my own work with Claude. A skill is a folder with a `SKILL.md` file: instructions Claude loads when a task matches the skill's description, so the same process runs the same way every time instead of being re-explained in each chat.

| Skill | What it does |
|---|---|
| [`tailor-resume`](tailor-resume/SKILL.md) | Builds a one-page resume for a specific job posting from a master resume, with a human check-in before drafting and a three-reader review loop before anything is shown. |

## tailor-resume

I was tailoring each application in a long one-off chat and re-explaining the same rules every time. I turned the process into a skill so every resume starts from the master resume and follows the same steps, and so each correction I make becomes a rule for the next one.

### How it works

| Step | What happens | Why it's there |
|---|---|---|
| 1. Become the recruiter | Reads the posting and researches the company, then names the 3 to 5 things that decide who gets an interview, the ideal candidate, the fit and any red flags. | The resume is built against a clear target, not a list of keywords. |
| 2. Ask, then stop | Asks up to 6 short questions about missing or weak items, then waits. | A person fills the gaps. The model never guesses at experience. |
| 3. Build | Picks material from the master resume to match the ideal candidate and puts the deciding items in the top third of the page. | Every resume starts fresh, so mistakes in one version don't carry into the next. |
| 4. Review | Scores the draft as an applicant tracking system, a recruiter skimming for 30 seconds, and a hiring manager reading line by line. Revises until all three score 8 or higher. | The model checks its own work against fixed criteria before a person sees it. |

### Guardrails

- **No invented facts.** If a number would help and none exists, the skill writes `[#?]` and lists it for the user to fill in or delete.
- **Personal rules.** Each user sets titles to avoid, things to always leave out, and details they want to be asked about. These apply to every resume.
- **One page, checked.** The final .docx is rendered to PDF and checked for length before it's sent.

### Rules that came from real use

| What I noticed | Rule I added |
|---|---|
| "Placed first of six teams" made a win sound smaller than it was. | Never add phrasing that shrinks an achievement. |
| Time savings were written as daily rates ("1 hour a day"). | Give time savings as totals over a period. |
| Strong material was left out when a date or detail was missing. | A missing detail is a reason to ask, never a reason to drop it. |

### Use it

Copy the `tailor-resume` folder into your Claude skills, fill in the personal rules, and add your master resume to the project. Then paste a job posting and ask for a resume.

Jaipaul Dhaliwal
