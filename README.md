# Timesheet Analyzer

A simple timesheet reader that runs in your browser. Load a CSV of tracked hours, then type a command or a question to see where the time went.

It is a single HTML file, with nothing to install and no account. Your timesheet is read in your browser and is never uploaded.

## How to use it

1. Drop a CSV onto the page, or click to browse. You can also choose **Paste rows instead**.
2. Type `/summarize` to see hours by project.
3. Ask a question, such as `who logged the most hours`.
4. Press **×** next to the file name to start over with another file.

No timesheet at hand? Press **Try sample data** to load 56 made-up entries.

## Commands

Type `/` to see the list.

| Command | What it does |
| --- | --- |
| `/summarize` | Hours by project, with bars |
| `/summarize by person` | Hours by person. Also works with `task` and `week` |
| `/ask` | Answers a question about the data |
| `/help` | Lists the commands |
| `/clear` | Clears the conversation and keeps the data |

Summaries show the six largest groups, starting with the most hours.

## Questions you can ask

You can leave out `/ask` and just type the question.

| Topic | Example |
| --- | --- |
| A person | `how many hours did Marko log` |
| A project | `how much time went into the Design System` |
| Top person | `who logged the most hours` |
| Top project | `which project has the most time` |
| Totals | `how many hours in total`, `how many entries` |
| Averages | `average per day`, `average hours per person` |
| Busiest time | `busiest day`, `busiest week` |

Answers come from keyword matching, not an AI model, so short and direct questions work best. Each answer covers one person or one project at a time. For hours by task, use `/summarize by task`.

## Preparing your file

The file needs a header row and a column of hours. The other columns are optional, and their order doesn't matter.

| Column | Header names it recognises |
| --- | --- |
| Hours | Hours, Duration, Time spent, Hrs, Time |
| Date | Date, Day |
| Person | Person, User, Member, Name, Employee, Assignee, Who |
| Project | Project, Client |
| Task | Task, Activity, Description |

```csv
Date,Person,Project,Task,Hours
2026-08-03,Ana Petrović,RavenStack Onboarding,Design,3.5
2026-08-03,Marko Ilić,RavenStack Mobile App,Development,6
```

- **Separators**: commas or tabs. Semicolons are not supported.
- **Hours**: `7.5` or `7:30`. Formats like `1h 30m` are not read correctly.
- **Dates**: use `YYYY-MM-DD`. Day-first dates such as `15.08.2026` can be misread or skipped.
- **Skipped rows**: rows without a readable number of hours are left out.
