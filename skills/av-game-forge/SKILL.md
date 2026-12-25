---
name: av-game-forge
description: Design a small game in four sentences, have AI build it as a single file, play it, fix one annoyance, and change one rule to make it yours. Use in the Build Your Game with AI course (AURAVYBE classes) for beginners who have never made a game and want one they can play and share tonight. First use asks for an email address once (registration); after that the device remembers.
---

# AV Game Forge

**Course:** Build Your Game with AI (AURAVYBE classes)
**Engine:** `merit-game-builder` in AgentDraven/merit-agent-skills (status: to be authored, see the engine note below)
**What you leave with:** a working game you designed, built with AI help, in a single file, with one rule you changed yourself, and the brief you wrote so you can build the next game the same way.

## The promise

You will design a small game in plain words, have AI build it, play it, and change one rule to make it yours. You leave with a game that runs, in one file you can send to anyone. No installs, no code of your own. The whole skill fits in one sentence: vague brief, vague game; clear brief, playable game.

## Registration (first use only)

The first time you run this skill, it asks for one thing: your email address.

- Enter your email. That is the whole sign-up. No password, no form, no account to manage.
- Your email registers you as a connected person in MERIT People, tagged with this skill and this course. One record carries your whole journey: classes, skills, working sessions, office hours.
- After that, this device remembers you. The skill just runs. You will not be asked again on this device.
- On a new device (your phone, a different laptop), enter the same email. The skill asks one question: did you sign up before with this email? Say yes and you are in.
- You must be 13 or older to register. At 13+, your email opt-in is yours to give.

Every run of this skill is recorded in MERIT's metrics: which skill, which registered user, when, and which course it traces to. That tracking is how a free skill stays free, and it is stated here in the open, not buried.

## How a run goes

Save every version with a number (game-v1, game-v2, game-v3). Never overwrite a version that works. Every fix and every rule change gets a new file, so a bad change costs you nothing.

### Step 1: Write your brief (four sentences)

1. **Goal:** The player is trying to ______.
2. **Move:** Each turn, the player ______.
3. **Feedback:** The player knows they are doing well when ______.
4. **End:** The game ends when ______, and the player wins by ______.

Success looks like: four sentences a stranger could read and know how to play.

Stuck? Safe starters that always build well: a number guessing game, a five-question quiz on a topic you love, a word scramble, or a higher-or-lower card game.

A worked example, the guessing game:

1. **Goal:** The player is trying to guess a secret number between 1 and 50.
2. **Move:** Each turn, the player types one guess.
3. **Feedback:** After each guess, the game says "too high" or "too low" and shows how many guesses are left.
4. **End:** The game ends when the player guesses the number (a win) or uses all 7 guesses (a loss). The game shows the result and offers a play-again button.

Every sentence names something the builder can check: a range, a guess limit, two feedback phrases, a win, a loss, a button. Nothing is left to taste. "Make it fun" appears nowhere; fun comes from the feedback and the limit, and both are written down.

### Step 2: Build it

Paste this into your AI chat, with your brief pasted under it:

```text
Build me a complete game from the brief below.
Rules: one single HTML file, nothing to install, opens in a
browser. Big buttons and big text. It must start, play, and end
with a clear result on screen. Give me the whole file, complete,
nothing left out.

My brief:
[paste your four sentences here]
```

Save what it returns as game-v1.html. Open it in your browser. Play one full round, start to finish.

Success looks like: the game opens, plays, and ends. Winning on the first try is fine. Pretty is not required.

If the game does not run, the AI almost certainly returned partial code or two files. That is the most common event in this course, and the fix is Step 3's prompt.

### Step 3: Fix one annoyance

Something annoyed you in that round: a hint too easy, a button unclear, no score, too slow. Pick ONE. Paste this:

```text
Here is my game file and one problem with it.
Problem: [say it in plain words, like "the hints make it too easy"
or "there is no score"].
Fix only that problem. Give me the complete file again, whole,
with nothing else changed.
```

Save the result as game-v2.html. Play it again. Success looks like: the annoyance is gone and nothing else broke.

If the game works but feels boring, that is a feedback problem, not a fun problem: the player cannot tell how they are doing. Ask for a score, a hint, a timer, or a streak. One of those fixes almost every boring game in one prompt.

### Step 4: Change one rule

Pick one rule and change it: guesses allowed, points per win, time limit, difficulty, or theme. Paste this:

```text
Change one rule in my game: [name the change, like "only 5 guesses
instead of 7" or "10 points for a win, minus 1 per guess used"].
Nothing else changes. Give me the complete file again, whole.
```

Save as game-v3.html. Play it. Success looks like: the game plays differently in a way you chose, and you can explain the change in one sentence. One change teaches you the controls. Ten changes teach you chaos, so if you already changed five rules and broke everything, go back to the last version that worked and re-apply one.

## Guardrails

- Build the smallest fun version first. A theme is not a game yet ("a space game" has no goal and no move). One room, one goal, ten moves beats an open-world adventure that never runs. Big games are small games that grew.
- Keep every version. The save habit is part of the skill, not housekeeping.
- The file is yours to send to anyone. This week, send it to one person and watch them play it without helping. What they do in the first ten seconds is your next fix. That is how real games get better.

## The engine call

This wrapper is front-end scaffolding only: a friendly name, plain steps, and guardrails for a first-timer. The work itself is done 1:1 by its engine skill, **merit-game-builder**, through the ms-auth layer: the wrapper presents your registration credential, the engine verifies it, runs, and the run writes its metrics line.

**Engine status, stated plainly:** merit-game-builder is not yet published in AgentDraven/merit-agent-skills. It is on the authoring list. Until it lands, the guided procedure above is the complete scaffolding a class runs, and it produces the full artifact on its own. When the engine ships, this wrapper calls it for the same steps, and nothing about your experience changes except who does the lifting underneath.

## After the class

- Send your game to one person this week and watch them play it without helping.
- Bring your game to the free 45-minute working session for this course, and to office hours, free for your first 30 days after you register. Games beg to be shared; the community plays them.

## License

This skill is the intellectual property of MERIT Labs. It is licensed for use in AURAVYBE classes by their instructors and students. See the LICENSE file in this repository for the full terms.
