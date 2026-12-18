# 2-Hour Job Search skills

Two complete sets of four agent skills for running a job search with the method popularised by Steve Dalton's *The 2-Hour Job Search*.

- `junior/` is for early-career and individual contributor roles that are commonly advertised.
- `senior/` is for director, head-of and VP roles where a company has one such seat and rarely advertises it.

Each set covers four stages in sequence: prioritising target employers, drafting short outreach emails, tracking follow-ups, and running informational interviews. Each skill also works on its own.

## Skills

| Skill | Junior (`junior/`) | Senior (`senior/`) |
| --- | --- | --- |
| `lamp-list` | [junior/lamp-list](junior/lamp-list/SKILL.md): ranks 40+ employers by motivation, job postings and alumni, and keeps 5 active. | [senior/lamp-list](senior/lamp-list/SKILL.md): ranks 40+ employers by motivation, recent seat-creating triggers and working connections, and keeps 10 to 15 active. |
| `outreach-email` | [junior/outreach-email](junior/outreach-email/SKILL.md): picks alumni or peer contacts and drafts emails under 100 words. | [senior/outreach-email](senior/outreach-email/SKILL.md): targets former colleagues, the hiring executive or neighbouring leaders, skips the current seat holder, and writes peer to peer under 100 words. |
| `outreach-tracker` | [junior/outreach-tracker](junior/outreach-tracker/SKILL.md): runs the 3B7 follow-up routine in `outreach.csv` and rotates 5 active employers. | [senior/outreach-tracker](senior/outreach-tracker/SKILL.md): adds a `channel` column (`direct`, `search-firm`, `investor`), runs a six-week check-in track for search firms and investors alongside 3B7, and keeps 10 to 15 employers active. |
| `informational-interview` | [junior/informational-interview](junior/informational-interview/SKILL.md): prepares TIARA questions, debriefs calls, and drafts thank-you notes and monthly updates. | [senior/informational-interview](senior/informational-interview/SKILL.md): frames the call between peers, focuses Assignments on current priorities, allows one non-confidential observation, closes by asking who else to speak to, and records any role the contact raises. |

## Installing a set

Install one set, not both, because the four folder names repeat across `junior/` and `senior/`.

Copy the four folders from your chosen set into `~/.claude/skills/` (for all projects) or `.claude/skills/` inside one project. Keep the four folders side by side so the relative links between them resolve.

Then ask, for example, "help me build a LAMP list" or "check what outreach follow-ups are due today".

## Credit

The method comes from Steve Dalton's [*The 2-Hour Job Search*](https://www.penguinrandomhouse.com/books/809100/the-2-hour-job-search-third-edition-by-steve-dalton/). This is an independent project, not affiliated with or endorsed by Steve Dalton or his publisher.

These skills were written from public guides and an interview, not the book's full text. Details may differ from the third edition; buy the book for the full method. The senior adaptations in `senior/` are this project's own, not Steve Dalton's.

## Licence

MIT. See [LICENSE](LICENSE).
