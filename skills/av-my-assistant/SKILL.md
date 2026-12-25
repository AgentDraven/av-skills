---
name: av-my-assistant
description: Build a working personal AI assistant in about an hour, no code: an About Me brief it remembers, a four-section notebook it reads first, and three scheduled checks. Use in the Agent in an Hour course (AURAVYBE classes) when a student is tired of re-explaining themselves to their AI chat every day. First use asks for an email address once (registration); after that the device remembers.
---

# AV My Assistant

**Course:** Agent in an Hour, Live, No Code: Build Your AI Assistant (AURAVYBE classes)
**Engine:** `merit-assistant-setup` in AgentDraven/merit-agent-skills (status: to be authored, see the engine note below)
**What you leave with:** an assistant that knows who you are, a notebook it reads at the start of every session, and three checks that run on a rhythm you chose.

## The promise

A normal AI chat has goldfish memory. You close the window, it forgets you. An assistant is different: it remembers, keeps a notebook it actually reads, and runs the recurring jobs you set for it, so the help compounds instead of resetting every morning. You build yours here, step by step, on your own setup. No code. If you can type a paragraph, you can do all of it.

## Registration (first use only)

The first time you run this skill, it asks for one thing: your email address.

- Enter your email. That is the whole sign-up. No password, no form, no account to manage.
- Your email registers you as a connected person in MERIT People, tagged with this skill and this course. One record carries your whole journey: classes, skills, working sessions, office hours.
- After that, this device remembers you. The skill just runs. You will not be asked again on this device.
- On a new device (your phone, a different laptop), enter the same email. The skill asks one question: did you sign up before with this email? Say yes and you are in.
- You must be 13 or older to register. At 13+, your email opt-in is yours to give.

Every run of this skill is recorded in MERIT's metrics: which skill, which registered user, when, and which course it traces to. That tracking is how a free skill stays free, and it is stated here in the open, not buried.

## How a run goes

An assistant is three things, built in this order: memory, a notebook, and scheduled checks.

### Step 1: Memory, the About Me brief

Write one page about yourself, one line per fact:

1. Your name and what you do, in one sentence.
2. Who you serve or work with.
3. What you are working on this month.
4. How you like answers: short or detailed, plain or formal, bullets or paragraphs.
5. Three things the assistant should never do (examples: never invent dates, never write in slang, never skip the numbers).

Aim for at least eight lines. Every line a fact, no line a wish. "I want to grow" is a wish. "I tutor 14 students in algebra" is a fact.

Save the brief wherever your tool keeps standing instructions, or paste it at the top of a new chat with this line on top:

```text
Learn this. From now on, use it in every answer in this project.
```

**Test it:** ask, "What do I do, who do I serve, and how do I like my drafts?" The answer must come from your brief and sound like you. If it answers generically, your brief is too vague: add who, what, one number, one preference, and ask again.

### Step 2: The notebook

Start a document titled "Assistant Notebook" with exactly four sections:

- **Today**: the three things that matter today.
- **This week**: what is due or planned this week.
- **Waiting on**: who owes you what, and since when.
- **Done lately**: the last three things finished. (This section stops the assistant from suggesting finished work.)

Three lines per section, maximum. Plain words. A page you could hand to a smart stranger and they would know your week.

Paste it into the chat with this line:

```text
This is our shared notebook. Read it before we start, every time.
```

**Test it:** ask, "What should I do first today, and what am I waiting on?" Both answers must come from your page. Then move one item to Done lately and ask again. The answer changes. That is the whole trick: your assistant is only as current as this page, so update it when your day changes, in plain words, thirty seconds.

### Step 3: Three scheduled checks

A check is four things: when it runs, what it reads, what it returns, and a line limit. Start with these three, changed to your days and times:

**Morning brief**

```text
Every weekday at 7:30 AM, read my notebook.
Tell me: the first thing to do today, anything overdue,
and anything I am waiting on that went quiet.
Five lines or fewer. No new suggestions.
```

**Midweek nudge**

```text
Every Wednesday at noon, read my notebook.
Compare This week against Done lately.
Tell me what is slipping and the smallest next step for each.
Five lines or fewer.
```

**Friday wrap-up**

```text
Every Friday at 4 PM, read my notebook.
Write my week back to me: what got done, what is still open,
and what moves to next week.
Then draft the updated notebook page for me to approve.
Ten lines or fewer, plus the draft page.
```

If your tool has built-in scheduling, save each check there. If it does not, put the three checks at the top of your notebook and set phone reminders for the same times; when a reminder fires, paste "Run Check 1" (or 2, or 3) into your chat. Same result. The habit is the product, not the button.

Run three checks for one full week before adding a fourth. Three that run beat ten that rot.

## Guardrails

- Your brief is about your real life and work. Write it for your assistant's eyes. Share in class only the lines you are comfortable sharing.
- Keep the brief and notebook as documents you own. The chat is just where the assistant reads them. If a chat vanished tonight, you could rebuild in two minutes from the documents. That is the point of the design.
- Short is the feature. A notebook section over three lines is becoming a diary, and diaries do not get updated.
- Every tool names things differently: memory, projects, instructions, spaces. The labels change; this pattern does not. It works in every AI tool, with the paste-in fallback where a feature is missing.

## The engine call

This wrapper is front-end scaffolding only: a friendly name, plain steps, and guardrails for a first-timer. The work itself is done 1:1 by its engine skill, **merit-assistant-setup**, through the ms-auth layer: the wrapper presents your registration credential, the engine verifies it, runs, and the run writes its metrics line.

**Engine status, stated plainly:** merit-assistant-setup is not yet published in AgentDraven/merit-agent-skills. It is on the authoring list. Until it lands, the guided procedure above is the complete scaffolding a class runs, and it produces the full artifact on its own. When the engine ships, this wrapper calls it for the same steps, and nothing about your experience changes except who does the lifting underneath.

## After the class

- Your one job this week: update the notebook when your day changes. Thirty seconds, plain words. Do that, and next week your assistant will feel less like a tool and more like staff.
- Bring your brief and notebook to the free 45-minute working session for this course. You will get the full Agent in an Hour package there.
- Office hours are free for your first 30 days after you register. Bring the check that keeps misfiring; that is exactly what they are for.
- When your assistant starts running out of steam by mid-week, the next course is ~70% Fewer Tokens, and its skill is av-token-tracker.

## License

This skill is the intellectual property of MERIT Labs. It is licensed for use in AURAVYBE classes by their instructors and students. See the LICENSE file in this repository for the full terms.
