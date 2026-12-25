---
name: av-outreach
description: Write the three-sentence outreach note to a hiring manager from a finished value map: their problem first, your proof second, a 15-minute ask third. Use in the Get Hired with AI course (AURAVYBE classes) after av-value-mapper, when a student has a value map for a role and is ready to be seen by the manager. First use asks for an email address once (registration); after that the device remembers.
---

# AV Outreach

**Course:** Get Hired with AI (AURAVYBE classes)

**Engine:** `merit-outreach` in AgentDraven/merit-agent-skills (status: to be authored, see the engine note below)

**Start from:** a finished value map (build one first with av-need-finder and av-value-mapper)

**What you leave with:** one short note to a hiring manager, ready to send: three sentences, under 60 words.

**Runs third.** It is the delivery step: the map, carried to the person who decides.

## The promise

Applications wait in portals. A short note to the manager, written in their language, starts a conversation instead. This skill writes that note from your value map, in the only order that works: problem, proof, small ask.

## Registration (first use only)

The first time you run this skill, it asks for one thing: your email address.

- Enter your email. That is the whole sign-up. No password, no form, no account to manage.
- Your email registers you as a connected person in MERIT People, tagged with this skill and this course. One record carries your whole journey: classes, skills, working sessions, office hours.
- After that, this device remembers you. The skill just runs. You will not be asked again on this device.
- On a new device (your phone, a different laptop), enter the same email. The skill asks one question: did you sign up before with this email? Say yes and you are in.
- You must be 13 or older to register. At 13+, your email opt-in is yours to give.
- If you already registered through av-need-finder, av-value-mapper, or any other AV skill, you are already registered. This skill will not ask again on a remembered device.

Every run of this skill is recorded in MERIT's metrics: which skill, which registered user, when, and which course it traces to. That tracking is how a free skill stays free, and it is stated here in the open, not buried.

## How a run goes

### Step 1: Pick your best row

Open your value map. Choose the row where the manager's need and your proof line up tightest: the need with the sharpest number, the proof with the clearest result. One row writes the whole note.

### Step 2: Draft the note

Paste this into your AI chat, with your value map row pasted above it:

```text
Using this value map row: [paste one row, need plus proof],
write a three-sentence note to the hiring manager for this role.
Sentence 1: name their problem, from the posting, in their words.
Sentence 2: my proof, one line, with a number.
Sentence 3: ask for a 15-minute call this week.
Friendly, plain, no buzzwords. Under 60 words total.
```

### Step 3: Check it against the three rules

Read the draft out loud and check, in order:

1. **Problem first.** Sentence 1 uses the manager's own numbers or words from the posting. It proves you read the company, not just the title.
2. **Proof second.** One line, true, with a number. No adjectives doing the work.
3. **Small ask third.** Fifteen minutes, this week. A manager can say yes to that in one breath.

Count the words. Under 60. Count the sentences. Three. Long notes are the most common miss.

### Step 4: Make it sound like you

Edit one word so the note sounds like a person you recognize. Then address it to a named person or a named role. A note you could send today is the finish line.

## What the note never does

- It never says "I am applying for the position." The portal is for that.
- It never lists skills. Skills are claims. The proof already showed them.
- It never asks for a job. It asks for a short call. Meetings lead to jobs.

## Guardrails

- No invented facts, about the company or about you. Every number in the note must already be true and already in your map.
- No course can promise you a job, and this skill does not. It gives you a better way to be seen by the person who decides. Sending it is in your hands.
- Send one note per role, to the manager for that role. Spraying the same note at a whole company undoes the point of writing it.

## The engine call

This wrapper is front-end scaffolding only: a friendly name, plain steps, and guardrails for a first-timer. The work itself is done 1:1 by its engine skill, **merit-outreach**, through the ms-auth layer: the wrapper presents your registration credential, the engine verifies it, runs, and the run writes its metrics line.

**Engine status, stated plainly:** merit-outreach is not yet published in AgentDraven/merit-agent-skills. It is on the authoring list. Until it lands, the guided procedure above is the complete scaffolding a class runs, and it produces the full artifact on its own. When the engine ships, this wrapper calls it for the same steps, and nothing about your experience changes except who does the lifting underneath.

## After the class

- Send the note this week, while the posting is live and the steps are fresh.
- Bring the note, sent or unsent, to the free 45-minute working session for this course. You will get the full Get Hired package there.
- Office hours are free for your first 30 days after you register. A note that got no reply is a perfect office-hours topic.

## License

This skill is the intellectual property of MERIT Labs. It is licensed for use in AURAVYBE classes by their instructors and students. See the LICENSE file in this repository for the full terms.
