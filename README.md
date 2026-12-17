# 2-Hour Job Search skills

Four agent skills for running a job search with the method popularised by Steve Dalton's *The 2-Hour Job Search*.

Each skill covers one stage of the process: prioritising target employers, drafting short outreach emails, tracking follow-ups, and running informational interviews. They link together in sequence, and each one works on its own.

## Skills

| Skill | What it does |
| --- | --- |
| [lamp-list](skills/lamp-list/SKILL.md) | Builds and ranks a LAMP list of at least 40 target employers in `lamp-list.csv` and picks the top five active employers. |
| [outreach-email](skills/outreach-email/SKILL.md) | Picks one or two starter contacts per active employer and drafts outreach emails under 100 words. |
| [outreach-tracker](skills/outreach-tracker/SKILL.md) | Runs the 3B7 follow-up routine in `outreach.csv`, lists what is due today, and rotates in the next employer. |
| [informational-interview](skills/informational-interview/SKILL.md) | Prepares fresh TIARA questions for a call, debriefs your notes, and drafts thank-you notes and monthly updates. |

## Using a skill

Each skill is a folder under `skills/` containing a `SKILL.md`. To use them with an AI assistant that supports agent skills, copy the four folders into the assistant's skills folder (for Claude Code, `~/.claude/skills/`, or `.claude/skills/` inside one project). Keep the folders side by side so the relative links between them resolve.

Then ask, for example, "help me build a LAMP list" or "check what outreach follow-ups are due today".

## Credit

The method comes from Steve Dalton's [*The 2-Hour Job Search*](https://www.penguinrandomhouse.com/books/809100/the-2-hour-job-search-third-edition-by-steve-dalton/). This is an independent project, not affiliated with or endorsed by Steve Dalton or his publisher.

These skills were written from public guides and an interview, not the book's full text. Details may differ from the third edition; buy the book for the full method.

## Licence

MIT. See [LICENSE](LICENSE).
