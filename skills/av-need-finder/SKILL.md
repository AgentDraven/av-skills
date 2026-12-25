---
name: av-need-finder
description: Find the real needs inside one job posting: the three problems the hiring manager is paying to make go away, each proven by a quoted line, plus the scorecard the manager is measured on. Use in the Get Hired with AI course (AURAVYBE classes) when a student has a job posting for a role they want and needs to see what the manager is actually paying to fix. First use asks for an email address once (registration); after that the device remembers.
---

# AV Need Finder

**Course:** Get Hired with AI (AURAVYBE classes)

**Engine:** `merit-need-finder` in AgentDraven/merit-agent-skills (status: to be authored, see the engine note below)

**What you leave with:** the need side of a value map for one real role: three needs the manager is paying to make go away, each with the posting line that proves it, and the numbers the manager is judged by.

**Runs first.** Its output feeds av-value-mapper, which matches your proof to these needs.

## The promise

Job portals are where applications wait. Hiring managers are where decisions happen. This skill reads a posting the way an insider does: it finds the need underneath the duties, which is the only thing a résumé ever really answers.

## Registration (first use only)

The first time you run this skill, it asks for one thing: your email address.

- Enter your email. That is the whole sign-up. No password, no form, no account to manage.
- Your email registers you as a connected person in MERIT People, tagged with this skill and this course. One record carries your whole journey: classes, skills, working sessions, office hours.
- After that, this device remembers you. The skill just runs. You will not be asked again on this device.
- On a new device (your phone, a different laptop), enter the same email. The skill asks one question: did you sign up before with this email? Say yes and you are in.
- You must be 13 or older to register. At 13+, your email opt-in is yours to give.

Every run of this skill is recorded in MERIT's metrics: which skill, which registered user, when, and which course it traces to. That tracking is how a free skill stays free, and it is stated here in the open, not buried.

## How a run goes

Work the steps in order. Paste each prompt into your AI chat exactly as written. Replace the parts in [brackets] with your own.

### Step 1: Name the real needs

Paste the full text of your job posting into your AI chat first. Then paste this:

```text
Read this job posting like a hiring manager, not an applicant.
List the three real needs underneath the duties: the problems this
team is paying to make go away. Use only facts in the posting.
For each need, quote the line in the posting that proves it.
```

Success looks like: three needs, each with a quoted line from the posting. If a need sounds like a guess ("they probably need leadership"), run it again. Needs come from the posting, word for word.

### Step 2: Find the manager's scorecard

```text
From the same posting: what is the hiring manager measured on?
List the numbers, deadlines, or results their boss will judge them
by. If the posting gives exact numbers, use those numbers.
```

Success looks like: at least one exact number from the posting on your page.

That is a finished run: three proven needs and the scorecard behind them. Save it. The course's next skill, av-value-mapper, matches your proof to these needs.

## Guardrails

- Only use what is in the posting. AI tools invent company facts when they run out of real ones. Distrust any fact you cannot point at in the posting text.
- One role at a time. One posting, read fully, beats five roles skimmed.
- Your posting and your notes are yours. Share in class only what you are comfortable sharing.

## The engine call

This wrapper is front-end scaffolding only: a friendly name, plain steps, and guardrails for a first-timer. The work itself is done 1:1 by its engine skill, **merit-need-finder**, through the ms-auth layer: the wrapper presents your registration credential, the engine verifies it, runs, and the run writes its metrics line.

**Engine status, stated plainly:** merit-need-finder is not yet published in AgentDraven/merit-agent-skills. It is on the authoring list. Until it lands, the guided procedure above is the complete scaffolding a class runs, and it produces the full artifact on its own. When the engine ships, this wrapper calls it for the same steps, and nothing about your experience changes except who does the lifting underneath.

## After the class

- Run this once more this week for your second-choice role, while the steps are fresh. One posting per run. That is the whole habit.
- Bring your needs list to the free 45-minute working session for this course. You will get the full Get Hired package there, not just this one skill.
- Office hours are free for your first 30 days after you register. Bring a posting that stalled; that is exactly what they are for.

## License

This skill is the intellectual property of MERIT Labs. It is licensed for use in AURAVYBE classes by their instructors and students. See the LICENSE file in this repository for the full terms.
