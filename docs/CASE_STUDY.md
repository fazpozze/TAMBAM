# Case study: TAMBAM, a control tower for a recruiter's day

> **Summary.** A recruiter's day is spread across an ATS, a calendar, an inbox and Slack. TAMBAM is an AI-assisted assistant I built to collect that into one private dashboard, with a few well-timed nudges. It is read-only: it informs, a human decides.
>
> *PT:* TAMBAM junta ATS, agenda, e-mail e Slack em um painel privado e em alguns avisos no momento certo. Só lê dados, nunca altera nada: quem decide é sempre uma pessoa.

## The problem

A full-cycle recruiter owns many open jobs at once. On any given day they need to know:

- which interviews are today and what to ask in each;
- which scorecards are still owed;
- which candidates have been sitting in the same stage for too long;
- which strong applicants arrived overnight;
- which candidates are waiting for an email reply.

That information lives in several tools. The manual round to check them takes time every day, and the cost of missing something is a candidate who waits too long, a late scorecard, or a strong applicant nobody noticed.

## Approach

I wanted something closer to a **control tower** than a report: always current, quiet when nothing is wrong, and impossible to break anything in the source system. Four design decisions follow from that:

1. **Read-only by design.** TAMBAM reads from the recruiting platform and never advances, rejects or edits a candidate. The personal board inside the dashboard only changes the recruiter's own copy.
2. **Routines, not a one-off report.** Scheduled routines pull only what changed. The dashboard stays fresh without anyone asking.
3. **Interrupt only when it matters.** Alerts have explicit rules. If no rule fires, no message is sent.
4. **Official data and agent opinion are labeled differently.** Anything the assistant suggests is marked as a suggestion. Anything missing is shown as "Not available", never guessed.

## Workflow

| When | What TAMBAM does |
|---|---|
| Weekdays, 8 a.m. to 7 p.m. | Hourly refresh of the Control Tower. The first run of the day also sends a daily summary on Slack. |
| Between refreshes | Scorecard sync picks up feedback that was just submitted. |
| 20–45 minutes before an interview | Prep brief on Slack: official score, strengths, risks and questions to ask. |
| When a rule fires | One alert message. Rules: stuck for more than 14 days, scorecard more than 48 hours late, new candidate scoring 7 or higher. |
| Every Friday | Weekly comparison, this week against last, job by job: new, advanced, rejected, stalled. |

**The Control Tower** has a Home screen (today's interviews, scorecards to submit, stuck candidates, strong new applicants, emails to answer) and a sidebar: *My day*, *Candidates*, *Jobs*, *Reports*, *Help*. A personal board lets the recruiter drag, star and annotate cards, and an update history shows what changed in each refresh.

See the [explainer video](../TAMBAM_explainer.mp4) for a walkthrough.

## Guardrails

- Read-only access to the recruiting platform.
- The dashboard is private, and messages go only to the recruiter, never to a channel or another person.
- Missing data is displayed as "Not available" instead of being filled in.
- No sensitive personal attributes are used or inferred. Hiring decisions stay with people.
- All data shown publicly (video, README) is illustrative sample data, not real candidates.

## Results

I have deliberately not published numbers I have not measured. Fill these in with your own measurements before sharing.

| Measure | Before TAMBAM | With TAMBAM | Source |
|---|---|---|---|
| Daily time spent checking ATS, calendar and inbox | ⚠️ minutes/day, to be confirmed | ⚠️ minutes/day, to be confirmed | ⚠️ how measured |
| Scorecards submitted late (more than 48 h) | ⚠️ % or count, to be confirmed | ⚠️ % or count, to be confirmed | ⚠️ period |
| Candidates stuck in a stage for more than 14 days | ⚠️ count, to be confirmed | ⚠️ count, to be confirmed | ⚠️ period |
| Time from application to first review of strong applicants | ⚠️ hours, to be confirmed | ⚠️ hours, to be confirmed | ⚠️ period |

## What I learned

- A dashboard nobody opens is worthless, so the push side (Slack) matters as much as the pull side (dashboard). Alerts need hard thresholds or they become noise.
- Trust comes from labeling: "official", "suggestion" and "Not available" are three different things and should look different.
- Read-only access is what made this safe to build quickly. It also made it easy to explain to stakeholders.

## Rebuild it for your team

[`prompts/TAMBAM_blueprint_prompt.md`](../prompts/TAMBAM_blueprint_prompt.md) is a generic, company-neutral prompt that describes this assistant: routines, alert rules, dashboard layout and guardrails. Replace the placeholders for your own ATS, calendar and chat tool.

*Built by [Lucas Pozzetti](https://github.com/fazpozze).*
