# TAMBAM — Talent Assistant + Kambam

**TAMBAM** is a Talent Acquisition assistant that takes the "did I miss something?" out of a recruiter's day. It reads the recruiting platform in **read-only** mode, runs scheduled routines to keep a private dashboard fresh, and nudges the recruiter on Slack only when something needs attention.

[![TAMBAM preview: click to watch the 1:56 explainer](docs/tambam_preview.gif)](TAMBAM_explainer.mp4)

▶️ **[Watch the explainer video (1:56)](TAMBAM_explainer.mp4)**

### How it works

1. **Source:** TAMBAM reads from the recruiting platform (ATS) the team already uses, read-only. It never advances, rejects or edits a candidate.
2. **Routines:** scheduled routines pull only what changed since the last run.
3. **Outputs:** a private **Control Tower** dashboard, **Slack alerts**, and **interview prep briefs**.

The **Control Tower** is a private, app-style dashboard. Its Home screen shows today's interviews, scorecards to submit, stuck candidates, strong new applicants, and emails to answer. A sidebar organizes the rest into *My day*, *Candidates*, *Jobs*, *Reports* and *Help* (including an update history of every refresh).

### Features

- **Control Tower dashboard**: a private, app-style page with a Home screen of daily numbers and a sidebar (My day, Candidates, Jobs, Reports, Help).
- **Hourly refresh**: on weekdays, from 8 a.m. to 7 p.m. The first run of the day also sends a daily summary on Slack.
- **Scorecard sync**: between refreshes, picks up feedback that has just been submitted.
- **Pre-interview prep briefs**: sent on Slack 20–45 minutes before each interview, with the official score, strengths, risks and questions to ask. Suggestions are labeled as suggestions.
- **Alerts, only when they matter**: a candidate stuck for more than 14 days, a scorecard more than 48 hours late, or a strong new candidate scoring 7 or higher. If nothing fires, nothing is sent.
- **Weekly comparison**: every Friday, this week against last, job by job (new, advanced, rejected, stalled).
- **Personal board**: drag, star and annotate cards. It only changes your own copy, never the source system.
- **Emails to answer**: a list of candidates waiting for a reply.
- **Update history**: what changed in each automatic refresh.

### Guardrails

- **Read-only** access to the recruiting platform.
- **Private**: the dashboard is private and messages go only to the recruiter.
- **No guessing**: missing data is shown as "Not available" instead of being invented.
- **Humans decide**: no sensitive personal attributes are inferred, and hiring decisions always stay human.

### More

- **[Case study](docs/CASE_STUDY.md)**: the problem, the approach, the daily workflow and the guardrails.
- **[Blueprint prompt](prompts/TAMBAM_blueprint_prompt.md)**: a generic, company-neutral prompt to rebuild a TAMBAM-style assistant for your own team.

*Built by [Lucas Pozzetti](https://github.com/fazpozze), Talent Acquisition. All data shown in the video and in this README is illustrative sample data, not real candidates.*
