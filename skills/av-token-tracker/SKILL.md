---
name: av-token-tracker
description: Count what your AI assistant actually spends, find the three wastes (checks that change nothing, fat context, clock-driven jobs), apply the three fixes, and start a before-and-after measurement of your own. Use in the ~70% Fewer Tokens course (AURAVYBE classes) when an assistant or agent setup burns its weekly token pool by mid-week. First use asks for an email address once (registration); after that the device remembers.
---

# AV Token Tracker

**Course:** ~70% Fewer Tokens: How Our AI Team Did It (AURAVYBE classes)
**Engine:** `merit-optimize-tokens` in AgentDraven/merit-agent-skills (status: EXISTS and published, see the engine note below)
**Start from:** an existing assistant or recurring AI jobs (if you have neither, take Agent in an Hour first and build one with av-my-assistant)
**What you leave with:** a tracker page counting your own spend, your top wastes marked, a written fix for each, and a dated BEFORE measurement.

## The promise

Our AI team used to burn its weekly token pool by mid-week. Then we rebuilt how it works: fewer wasted checks, slimmer context, jobs that fire on change instead of on the clock. The same team now lasts the full week, and the measurement is public. This skill runs that same system on your own setup. You do not have to believe it helped. You will measure it.

One plain definition, once: a token is a small piece of text, about three quarters of a word. Your plan hands you a weekly pile of them. Every check, every long chat, every giant paste spends from the pile. From here on, we say "spend" and "pile."

## Registration (first use only)

The first time you run this skill, it asks for one thing: your email address.

- Enter your email. That is the whole sign-up. No password, no form, no account to manage.
- Your email registers you as a connected person in MERIT People, tagged with this skill and this course. One record carries your whole journey: classes, skills, working sessions, office hours.
- After that, this device remembers you. The skill just runs. You will not be asked again on this device.
- On a new device (your phone, a different laptop), enter the same email. The skill asks one question: did you sign up before with this email? Say yes and you are in.
- You must be 13 or older to register. At 13+, your email opt-in is yours to give.
- If you already registered through av-my-assistant or any other AV skill, you are already registered. This skill will not ask again on a remembered device.

Every run of this skill is recorded in MERIT's metrics: which skill, which registered user, when, and which course it traces to. That tracking is how a free skill stays free, and it is stated here in the open, not buried. This course, of all of them, would insist on counting.

## How a run goes

### Step 1: Count it (the tracker)

You cannot fix a spend you have not counted. Make one page, one row per recurring job your assistant runs:

| Job | Runs per week | Rough size per run (small / medium / large) | What changed last time it ran? |
|---|---|---|---|

Fill every row. For the last column, be honest. "Nothing" is a finding, not a failure. If your tool shows usage numbers, bring them; if it does not, count by jobs. Relative sizes are enough to find the waste.

What a filled page looks like: one real setup counted 1,015 runs in a week across its jobs, and about 10 of those runs changed anything. A page like that is normal. That is why this course exists.

### Step 2: Mark the three wastes

Go down your page and mark:

- **W1** next to any job that usually changes nothing. (A check that runs every 15 minutes and reports "no change" 95 times out of 100.)
- **W2** next to any job whose assistant re-reads a long standing page: a big brief, a long notebook, old history. (Your assistant pays to re-read its own diary on every job.)
- **W3** next to any job that runs on a clock while the real trigger is a change: a new file, a new message, a status flip. (News does not arrive on your schedule.)

Success looks like: at least one mark. Most people find all three kinds in under five rows.

### Step 3: Commit the fixes

One fix per waste, written with the new setting named in numbers. A fix without a number is not a fix.

**W1 fix: cheap pass first, full job on a yes.** Rewrite the job in two stages. Stage one asks only: "Did anything change since the last run? Answer yes or no." Stage two, the real work, runs only on a yes. If your tool cannot stage jobs, cut the frequency by at least four and add a manual run for when you know something changed.

**W2 fix: split the page.** Make a daily page: the brief and today's notebook only, target one screen. Move everything else to an archive page that jobs read only when the job names the topic. Cut any standing text the assistant has never once used.

**W3 fix: fire on change.** Name the real trigger (a new file in a folder, a new message in a thread, a status flip in a list, a form submitted) and point the job at it. Where the tool supports only timers, set the longest honest interval, the longest gap in which a late catch costs you nothing, and add the cheap first pass from W1.

Apply them in this order: W1 first (the biggest number on most pages), W2 second (the safest; no job changes, only its reading), W3 third (the most setup, pays back every week after).

Notice: none of these fixes makes the assistant dumber. The same jobs run. They just stop paying for nothing. And if a check matters, do not cut it: ask "When this check fires, what do I do differently?" If the answer is real, keep the check and slim its context instead.

### Step 4: Your before picture

Total your page: jobs, runs per week, your best rough spend estimate. Write "BEFORE" and today's date over it. Take a photo.

One week from today, fill the same page again and write "AFTER." Compare the two totals. That difference is your result, and it is the only review this course trusts.

## Guardrails

- Never invent a number. Rough counts find waste; made-up precision destroys the one asset this method has, which is that its numbers are real. If you do not know a figure, count it or mark it rough.
- Do not buy a bigger pile as the first move. A bigger pile wastes at the same rate. Count first.
- Keep jobs that earn their cost. The tracker protects them: the last column says which ones they are.
- Partial fix beats no fix. Say so on your page where you applied one.

## The engine call

This wrapper is front-end scaffolding only: a friendly name, plain steps, and guardrails for a first-timer. The work itself is done 1:1 by its engine skill, **merit-optimize-tokens**, through the ms-auth layer: the wrapper presents your registration credential, the engine verifies it, runs, and the run writes its metrics line.

**Engine status, stated plainly:** merit-optimize-tokens EXISTS. It is published in AgentDraven/merit-agent-skills, and it carries the full method this wrapper teaches: the counted baseline, the zero-change analysis, scenario plans with token estimates, and the weekly measurement tracker. This wrapper is its classroom front end for the AURAVYBE course: same method, sized for one setup and one sitting.

## After the class

- Run one week on your fixes, then fill the AFTER page. The course's deal is measurement, not belief.
- Post your before-and-after in the community when your AFTER week lands. The numbers thread is the show-and-tell.
- Bring your tracker to the free 45-minute working session for this course, and to office hours, free for your first 30 days after you register. A tracker that did not improve is the best office-hours topic there is: it means a fix was not applied, or it was the wrong one, and the page tells you which.

## License

This skill is the intellectual property of MERIT Labs. It is licensed for use in AURAVYBE classes by their instructors and students. See the LICENSE file in this repository for the full terms.
