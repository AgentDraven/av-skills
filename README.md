# AV Skills

Free student-facing skills for AURAVYBE classes, published by MERIT Labs.

An AV skill is the friendly front door to a MERIT skill. Students meet the AV skill in class, use it on their own material, and take it home for free. Underneath, the real work is always done by a merit-* engine skill. One engine, two faces.

## The wrapper model

Every skill in this repo is a **wrapper**, one-to-one over a merit-* engine skill in [AgentDraven/merit-agent-skills](https://github.com/AgentDraven/merit-agent-skills):

- The wrapper (here) is front-end scaffolding only: a student-friendly name, a plain promise, steps a first-timer can follow, and guardrails.
- The engine (in merit-agent-skills) does the work. A wrapper never replaces its engine and never claims to.
- A wrapper never calls its engine bare. Every call passes through the registration layer (ms-auth, below), and every run is recorded in MERIT's metrics.

The full 1:1 map, with the honest status of each engine, is in [ENGINES.md](ENGINES.md).

## The course map

| AURAVYBE course | AV skills it introduces | What the student leaves with |
|---|---|---|
| Get Hired with AI | av-need-finder, then av-value-mapper, then av-outreach | The real needs inside a posting, a value map for a real role, and a three-sentence note to its hiring manager |
| Agent in an Hour | av-my-assistant | An assistant with memory, a notebook, and three scheduled checks |
| ~70% Fewer Tokens | av-token-tracker | A counted tracker, the three fixes applied, a dated before measurement |
| Build Your Game with AI | av-game-forge | A playable game in a single file, with one rule changed by the student |

A course is a sampler, not a destination. The class introduces the skill; the student keeps it, free, and the journey continues: the free 45-minute working session for the course (the whole package, plus a free prompt pack), free office hours for the first 30 days, then the subscription with the community, and merit-prod for heavier work.

## How registration works

Registration is built into first use, and it is deliberately small:

1. **First use: email only.** The first time a person runs an AV skill, they enter their email address. That is the whole registration. No password, no form, no account to manage.
2. **A connected person.** The email registers the person in MERIT People, MERIT's people store of record, with the skill and course tagged on the record. One record carries the whole journey: attendee, skill user, session guest, office-hours member, subscriber.
3. **The device remembers.** After registration, the device holds the credential. The skill just runs; nobody is asked twice on the same device.
4. **New device: same email.** On a phone or a second machine, the person enters the same email and confirms they signed up before. That confirmation is the sign-in at this tier. There are no passwords because the tier is free skills, and the sign-in is sized to the tier. (Where money enters, the subscription and merit-prod, the estate's full sign-in applies.)
5. **Every use is measured.** Each run records which skill, which registered user, when, and which course it traces to. That tracking is how free stays free, and it is stated openly in every skill file.
6. **13 and up.** Registration is open to students 13 and older, whose email opt-in is their own to give.

## The license, in plain words

All skills and contents in this repository are the intellectual property of **MERIT Labs**. They are licensed for use in **AURAVYBE classes** by their instructors and students. Using them outside AURAVYBE classes, redistributing them, sublicensing them, or building derivative offerings from them requires prior written permission from MERIT Labs. Using a skill gives you no ownership of it. The full terms are in [LICENSE](LICENSE). Public here means visible, not ownerless.

## Repository layout

```text
skills/
  av-value-map/SKILL.md       (Get Hired with AI)
  av-outreach-note/SKILL.md   (Get Hired with AI)
  av-my-assistant/SKILL.md    (Agent in an Hour)
  av-token-tracker/SKILL.md   (~70% Fewer Tokens)
  av-game-forge/SKILL.md      (Build Your Game with AI)
ENGINES.md                    (the 1:1 wrapper to engine map)
LICENSE                       (MERIT Labs license, AURAVYBE classes)
```

## Status

v0.1.0: the five wrappers for the four AURAVYBE courses. One engine (merit-optimize-tokens, behind av-token-tracker) is published today; the other three engines are on the authoring list and each wrapper says so plainly in its own file. The wrappers are complete teaching scaffolding either way: a class can run on them now.
