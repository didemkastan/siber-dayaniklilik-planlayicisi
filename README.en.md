# Cyber Resilience Investment and Improvement Planner

[Türkçe](README.md)

When an organization identifies gaps in its security, managers face three questions:

- Which work should we do first?
- What can we afford with the budget we have?
- How much time will our teams need?

I developed a decision-support prototype that helps answer these questions on a single screen.

## How it works

Choose an organization type: telecommunications, private hospital, or e-commerce. Each has six fictional improvement tasks.

Rate the potential impact and likelihood of each issue from 1 to 5. Multiplying those ratings helps identify which tasks should come first. Enter the available budget and the time the teams can set aside.

The tool compares three options:

| Option | What it shows |
| --- | --- |
| Most important work first | The money and time needed for high-risk tasks |
| Work that fits the budget | Tasks that fit within the available budget, in priority order |
| All tasks | The resources needed to complete all outstanding work |

If a high-risk task is left out, the reason is recorded. Tasks already completed or with recorded spending cannot be accidentally removed from the list.

## An example

Suppose each organization has a budget of TRY 850,000. These are the results of my tests using fictional data:

| Organization | Tasks planned | Planned cost | Working days |
| --- | ---: | ---: | ---: |
| Telecommunications | 4 / 6 | TRY 825,000 | 72 |
| Private hospital | 5 / 6 | TRY 820,000 | 82 |
| E-commerce | 5 / 6 | TRY 780,000 | 70 |

A manager can see which tasks fit the plan, which must wait, and how much additional money or team time is needed. Money already spent, expected payments, and new planned spending are shown separately.

## What it offers

- Turns security needs into an understandable investment plan.
- Makes it easier to compare options during budget discussions.
- Makes decisions, their reasons, and task progress visible.
- Produces a two-page management report and a detailed table for further review.

## Sample management report

The application generates a two-page report using the fictional telecommunications example (in Turkish):

![Management report, budget and options](rapor-1.jpg)

[View the task list and timeline](rapor-2.jpg).

## Project scope

This is an independent business development project. The example data is fictional. It does not measure the security of a real organization, issue an official document, or guarantee security. References to regulation are based on a draft released for public consultation.

The working prototype is private; this page is for the project overview only. The source code has not been released as open source.

**Didem Kaştan** · Business development, business analysis, data analytics, and software testing
