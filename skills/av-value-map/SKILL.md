---
name: av-value-map
description: Turn one job posting into a value map: the hiring manager's real needs on the left, your proof on the right. Use in the Get Hired with AI course (AURAVYBE classes) when a student has a job posting for a role they want and needs to see what the manager is actually paying to fix. First use asks for an email address once (registration); after that the device remembers.
---

# AV Value Map

**Course:** Get Hired with AI (AURAVYBE classes)
**Engine:** `merit-value-map` in AgentDraven/merit-agent-skills (status: to be authored, see the engine note below)
**What you leave with:** a value map for one real role: three needs the manager is paying to make go away, each matched to proof from your own life, with numbers.

## The promise

Job portals are where applications wait. Hiring managers are where decisions happen. This skill reads a posting the way an insider does and builds the map that gets you seen by the person who decides.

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

### Step 3: Gather your proof

List three things you have done that you are proud of. Jobs, school, family business, volunteering, caregiving: all of it counts. One line each. Facts only. Plain is fine; the next step sharpens them.

### Step 4: Turn duties into proof

For your two strongest items, paste this, once per item:

```text
Here is something I did at work: [describe one thing you did].
Rewrite it as a proof for this need: [paste one need from Step 1].
Keep it to one sentence. Include a number if I gave one.
Do not invent facts I did not give you.
```

Success looks like: two proof sentences, one line each, each tied to a named need. A proof reads "I did X, and Y changed." A duty ("responsible for tickets") is not a proof yet.

### Step 5: Lay out the map

Put it in a table, on paper or in your notes:

| The manager's need | My proof |
|---|---|
| (need 1) | (proof 1) |
| (need 2) | (proof 2) |

Two complete rows is a finished map. That table is the artifact this skill exists to produce. Save it. The course's next skill, av-outreach-note, writes from it.

## Guardrails

- Only use what is in the posting. AI tools invent company facts when they run out of real ones. Distrust any fact you cannot point at in the posting text.
- Never invent facts about yourself either. The map works because every line is true.
- One role at a time. One map, done fully, beats five roles started.
- Your posting, your history, your map: they are yours. Share in class only what you are comfortable sharing.

## The engine call

This wrapper is front-end scaffolding only: a friendly name, plain steps, and guardrails for a first-timer. The work itself is done 1:1 by its engine skill, **merit-value-map**, through the ms-auth layer: the wrapper presents your registration credential, the engine verifies it, runs, and the run writes its metrics line.

**Engine status, stated plainly:** merit-value-map is not yet published in AgentDraven/merit-agent-skills. It is on the authoring list. Until it lands, the guided procedure above is the complete scaffolding a class runs, and it produces the full artifact on its own. When the engine ships, this wrapper calls it for the same steps, and nothing about your experience changes except who does the lifting underneath.

## After the class

- Do this once more this week for your second-choice role, while the steps are fresh. One map per role. That is the whole habit.
- Bring your map to the free 45-minute working session for this course. You will get the full Get Hired package there, not just this one skill.
- Office hours are free for your first 30 days after you register. Bring a map that stalled; that is exactly what they are for.

## License

This skill is the intellectual property of MERIT Labs. It is licensed for use in AURAVYBE classes by their instructors and students. See the LICENSE file in this repository for the full terms.
