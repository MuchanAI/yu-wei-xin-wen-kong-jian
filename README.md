# Yuwei News: 1 Story a Day That Actually Matters

**In one sentence (an 8-year-old can get it): this is a little news helper. It reads the news for you several times a day, keeps only the few stories that actually matter to you, and ends every single story with one sentence telling you one concrete thing you can do today.**

> Plain-language promise: every step in this guide tells you **why you are doing it, where to click, what to type, and what "done right" looks like**. No jargon. When a technical word shows up, it gets explained in plain words right there. Follow the steps and you can build this yourself.

---

## What It Does for You

1. **It stops the news from drowning you.** Thousands of stories come out every day. This helper filters them several times a day and keeps only the ones that touch your money, your job, your daily life, or your health. Fillers, repeats, and stories that change nothing get dropped.
2. **Every story ends with one "do this today."** You don't just read and forget. Every story lands on one small, concrete action you can take today, right now — like "check the price on the official site before you buy" instead of a pile of big ideas.
3. **Real news and rumors are kept clearly apart.** Confirmed facts are written as facts. Unconfirmed rumors are labeled, in plain words, "rumor, not confirmed" — never dressed up as fact.
4. **Guesses are kept separate from facts.** Each edition has a small "My Guess for What Happens Next" section. A guess is labeled a guess. When there isn't enough evidence, it honestly says "can't tell yet" instead of pretending to know.
5. **It reads comfortably.** A plain-text version with no distracting pictures. Big titles, generous line spacing, swipe up and down on your phone like a short-video feed.

---

## How We Built It (7 Steps, Like Stacking Blocks)

This section explains only the method — no real news, no real data. Every example uses **simulated data**, clearly labeled as fake, just so you can see what it looks like.

**Step 1: Write down one rule for filtering the news.**
Before anything else, write one sentence as your standard: only keep stories with real substance. What counts as "substance"? At least one of these four: it affects ordinary people's money, work, daily life, or health; it shows where big companies or big money are moving; it signals a turning point for an industry; or it changes what you should decide next. If a story hits none of the four, skip it, no matter how loud it is.

**Step 2: Set a "ledger-style" way of writing.**
Don't repeat headlines and don't copy press releases. Write the news the way you would write down spending in a wallet ledger: what happened, how much money is involved, who is affected, and what might happen next. Every sentence needs a source. If you can't find one, don't write it.

**Step 3: Give every story one "do this today."**
This is the most important step. After writing a story, you must add one sentence: one concrete little thing the reader can do today, now, in the next second. If you can't come up with a real action, drop the story. Example (**simulated data**): "A phone model drops in price by $80 (simulated data) → Do this today: if you were already planning to switch phones, check the price on the official site today before deciding."

**Step 4: Keep facts, rumors, and guesses in separate boxes.**
Unconfirmed news always carries the label "rumor, not confirmed" in front of it. Each edition ends with a "My Guess for What Happens Next" section, written in a separate paragraph from the facts. Guesses never use words like "definitely" or "certainly." When the evidence is thin, write "can't tell yet."

**Step 5: Build a page you swipe up and down.**
Make the page a vertical phone feed with five sections: Big Global Stories, Home Country News, Tech Watch, Big Company Moves, plus a 24-hour breaking-news ticker. Each story is a card with six things on it: a colored section bar, a big title, one or two sentences of summary, one sharp one-line comment, a "do this today" action, and a short "My Guess for What Happens Next" paragraph.

**Step 6: Set a regular auto-filtering rhythm.**
Let the helper run on its own every few hours to gather what's new. Our rhythm is once every 6 hours. But before each run, do one thing first: **remove duplicates**. Read today's and the last two days' editions first, and don't publish anything already covered. We made this rule after we once published the same story twice — an embarrassing lesson.

**Step 7: Keep a "scorecard book."**
Every prediction that can be checked gets a "check-back date" — a day to come back and see if it came true. When that day arrives, actually check, and write the result down, right or wrong. Next time you predict something, flip through the book first.

**One honest lesson (method only):** this space started out with a funny illustration for every story. Five days later we deleted all of them by hand and switched to plain text. Why? The pictures looked nice, but they got in the way of reading the news. Something you like can still be cut — cutting it without regret is what real improving looks like.

---

## The Muse Walkthrough, Step by Step

What is Muse? In plain words: an AI helper you talk to, and it writes things and builds pages for you. You don't need to know any code — you just need to type sentences.

> **Save these three links first (you will need them later; if a link won't open, search for the words in brackets instead — don't click ads):**
>
> - Muse download page: https://muse.ai — open it and click download. On a phone, search your app store for "Muse from Meta" and check that the seller is Meta Platforms, Inc.
> - Node.js official site: https://nodejs.org — click the green LTS download button (LTS means "long-term stable version").
> - Codex official docs: https://developers.openai.com/codex — if installing or signing in to Codex gives you trouble, check here first. The code lives at https://github.com/openai/codex.

### Get Ready: Open Muse First

**Get ready: open Muse and find the chat box.**
Why: everything starts with one sentence you say to Muse.
Where to click: open the Muse app (phone or computer — if you haven't installed it yet, use the Muse download link above), click "New chat" or just click the input box at the bottom.
What to type: nothing yet.
What "done right" looks like: you see an empty box you can type in, with a send button next to it.

### Set the Rules: Tell Muse the Rules First

**Step 1: Tell Muse the rules first.**
Why: if you don't set the rules first, Muse will write ordinary news without your style.
Where to click: the same input box.
What to type (copy the block below and paste it in):

```
Please help me build a news space called "Yu Wei News". Its motto is "Spot the shift before it hits you."
Here are four rules:
1. Only keep stories with real substance: ones that affect ordinary people's money, work, daily life, or health; or show where big companies or big money are moving; or signal an industry turning point; or change what to decide next. No fillers, no repeats, no useless stories.
2. Write every story like a wallet ledger, not a headline repeat or a press-release copy. Every story must end with one concrete little action the reader can do today, right now. If you cannot write a real action, drop the story.
3. Label unconfirmed news as "rumor, not confirmed" — never write it as fact. Add a "My Guess for What Happens Next" section in each edition, kept separate from the facts. If the evidence is thin, write "can't tell yet".
4. Write everything in plain language. Explain every technical word on the spot in plain words. Keep the facts short — only the facts and the core point — then end with a funny, sharp comment: one sentence that sums up the core insight, plus a deeper take.
First, repeat the four rules back to me in your own words so I can check you understood them before you build anything.
```

What "done right" looks like: Muse replies by repeating the four rules one by one, without missing any or changing the meaning. If it gets one wrong, reply: "Rule number X is wrong, it should be..." and ask it to repeat them again.

### Say What You Want: Describe the Page

**Step 2: Describe the page layout.**
Why: the page will look however you describe it here. If you don't say it clearly, Muse will guess.
What to type (copy and paste):

```
Make the page a vertical phone feed you swipe up and down, with five sections: Big Global Stories, Home Country News, Tech Watch, Big Company Moves, and a 24-hour breaking-news ticker.
Each story card has six things: a colored section bar, a big title, one or two sentences of summary, one sharp one-line comment, a "do this today" action, and a short "My Guess for What Happens Next" paragraph.
No illustrations and no cover images — plain text only, clean and easy to read.
Font sizes: card titles 21 to 24 pixels, summaries 15 pixels with 1.75 line spacing, full-article text 17 pixels with 1.9 line spacing.
Start each edition with a greeting: "Hello, I'm your news anchor, and today we have..."
```

What "done right" looks like: Muse replies "Got it" and lists the five section names exactly as you gave them. If it adds or drops a section, say: "The sections should be exactly these five, nothing else."

### Build the Page: Let Muse Make Version One

**Step 3: Ask it to build the first version.**
Why: you need something you can look at before you can improve it.
What to type (copy and paste):

```
Now build the first version of the page, filled with simulated data — no real news.
Put 2 simulated stories in each section. Each story needs: a title, a summary, a "do this today" action, one funny sharp comment, and a short "My Guess for What Happens Next" paragraph.
Label all simulated data as "simulated data".
When it is ready, tell me how to open and view it.
```

What "done right" looks like: Muse gives you a page link you can open — click it and you will see all five sections, two simulated stories in each, and every story with a "do this today" action. If Muse only gives you files and no link, find `index.html` in the folder, double-click it, and your browser will open the page. If double-clicking does nothing, drag the file into the browser window.

### Revise in Three Rounds: Don't Stop Until It Looks Right

**Step 4: Round one — check every story has a "do this today."**
Why: this is the soul of the whole space. A story without an action wasn't filtered.
How: open the page and read it story by story. When you find one with facts but no action, send Muse this sentence:

```
Story number X has no "do this today" action. Please add one concrete little action the reader can do today, right now. If you really cannot write one, replace the story.
```

What "done right" looks like: after the fix, every story has a concrete action with a clear time ("today", "now") and a clear thing to do ("check the price first", "don't buy yet") — not empty words.

**Step 5: Round two — check the plain language and the rumor labels.**
Why: unexplained technical words leave readers confused; unlabeled rumors get believed as fact.
What to type (copy and paste):

```
Please check the whole page again:
1. Is every technical word explained in plain words right there — what it means and how it relates to everyday life? Add explanations wherever they are missing.
2. Is every unconfirmed story labeled "rumor, not confirmed"? Add the label wherever it is missing.
3. In "My Guess for What Happens Next", is there any word that states a guess as fact, like "definitely" or "certainly"? Change those to "maybe" or "can't tell yet".
When you finish, list every place you changed.
```

What "done right" looks like: Muse gives you a list of changes, each one saying "it used to say this, now it says that."

**Step 6: Round three — check duplicates, the scorecard, and the auto-run.**
Why: repeating a story makes readers feel fooled; predictions without check-backs keep going wrong; and if the auto-run rule never gets written down, the page will just sit there and never update on its own.
What to type (copy and paste):

```
Please add three features:
1. Before publishing any new breaking update, first read today's and the last two days' editions, and do not publish anything already covered.
2. Give every checkable prediction a "check-back date", and start a "scorecard book" where results are checked on that date and recorded honestly, right or wrong.
3. Add one automatic rule: run a round every 6 hours on its own. Before each run, read today's and the last two days' editions first and skip anything already covered. Then publish what's new.
Write all three features into the page description.
```

What "done right" looks like: the page description now mentions duplicate-checking, the scorecard book, and "one round every 6 hours", and Muse can explain in plain words how it will do all three.

### Check Your Work: Seven Things Must All Pass

**Step 7: Go through this checklist, one item at a time.**
Why: publishing without checking is like handing in homework without reading it.
How: open the page and tick each box:

- [ ] All five sections are there, in the right order
- [ ] Every story has a "do this today" action that is concrete and doable today
- [ ] Every unconfirmed story is labeled "rumor, not confirmed"
- [ ] "My Guess for What Happens Next" is separate from the facts, with no "definitely" or "certainly"
- [ ] Plain text only, no illustrations, comfortable to swipe through on a phone
- [ ] Every example is labeled "simulated data" — no real people, no real events
- [ ] The auto-run rule is written into the page description: one round every 6 hours, with a duplicate check against today's and the last two days' editions first

If every box is ticked, this version is good to keep. If any box fails, go back to Steps 4–6 and ask Muse to fix that round again.

---

## The Codex Walkthrough — Same Steps, Different Tool

What is Codex? In plain words: another AI helper like Muse, made by the company behind ChatGPT. You talk to it, and it writes things and builds pages for you. The job is exactly the same — only the way you open it is different.

### Get Ready: Install Codex (Do This Once)

**Get ready 1: Look at the price tag first.**
Why: so you don't get stuck at the sign-in step and think you did something wrong.
Codex is not free: it rides on a paid ChatGPT account (a Plus, Pro, Team, Edu, or Enterprise plan), or you pay per use with your own API key. A free account will get stuck at sign-in and ask you to upgrade — that is normal, not your mistake.
What to do: pick one of three ways — ① upgrade to a paid plan; ② use an API key (put a little money on your OpenAI account and set the key up); ③ don't want to pay? Just follow the Muse version above — it builds the same thing.
One more thing: on Windows, Codex is still experimental, and the official advice is to use WSL2 (a small environment that lets Windows run Linux). If that sounds like a hassle, use the Muse version instead.

**Get ready 2: Install Node.js (the base Codex runs on).**
Why: Codex sits on top of Node.js, like a TV sits on a TV stand. No stand, no TV.
How: open the Node.js official site from the three links above (https://nodejs.org), click the green download button (the one marked LTS, which means the long-term stable version). Download it and keep clicking "Next" until it finishes installing.
What "done right" looks like: open the terminal (the small window on your computer where you can type commands — called "Terminal" on Mac, "Command Prompt" or PowerShell on Windows), type `node --version`, press Enter, and see a version number, for example `v20.11.0`. It should be v18 or newer (like v20 or v22) — older than that, and Codex won't run. Then type `npm --version`. Seeing a version number there too means it worked.

**Get ready 3: Install Codex with npm.**
Why: npm is the little "app store" that comes with Node.js. One command installs Codex for you.
Where to click: the same terminal window.
What to type (copy the whole line):

```bash
npm install -g @openai/codex
```

What "done right" looks like: lines of text scroll by, then stop, with no red `error` word at the end. A red `error` means it did not install — see the troubleshooting section below.
After it installs, check it with:

```bash
codex --version
```

Seeing a version number means it worked. You can also type `codex doctor` for a self-check — it will tell you if anything is off.
If the npm way won't install: on a Mac you can switch to Homebrew instead — install Homebrew first, then type `brew install codex`.

**Get ready 4: Sign in to Codex.**
Why: the first time you use it, you need to sign in so Codex knows who you are. Otherwise it won't work for you.
What to type:

```bash
codex login
```

What "done right" looks like: the screen tells you to sign in through your browser. Follow the on-screen steps: sign in with your ChatGPT account in the browser, then come back to the terminal. When you see Codex's chat screen (a prompt you can type into), you are signed in.

**Get ready 5: Make a folder, then walk into it.**
Why: Codex needs to know where the work should happen, so make the folder first and "walk into" it. Never the other way around: typing `cd` inside Codex's chat box does nothing — it isn't a command there, it just gets sent to Codex as a sentence.
What to type (copy both lines):

```bash
mkdir yu-wei-xin-wen-kong-jian
cd yu-wei-xin-wen-kong-jian
```

In plain words: `mkdir` means "make a new folder", and `cd` means "walk into" that folder. The folder name matches the GitHub repo name you will use later, so they don't get mixed up.
What "done right" looks like: press Enter after each line, no error shows up, the prompt just moves to a new line, and the folder name in front of the prompt reads `yu-wei-xin-wen-kong-jian` — you are inside.
If it says the folder can't be found: your terminal probably didn't open in your home folder. Go back to your home folder first (on Mac type `cd ~`, on Windows type `cd %USERPROFILE%`), then type the two lines again.

**Get ready 6: Start Codex inside the folder.**
Why: Codex has to start inside the folder to know the work belongs there.
What to type:

```bash
codex --skip-git-repo-check
```

What "done right" looks like: Codex's chat screen appears (a prompt you can type into). You are ready to go.

> A real gotcha we actually hit: if your project folder is not in a directory Codex trusts, Codex will refuse to work. In that case, start it with an extra flag — that's the `codex --skip-git-repo-check` above.
>
> In plain words: `--skip-git-repo-check` means "don't check whether this folder is trusted, just let me work." It is fine to use in your own folder on your own computer.

### Set the Rules: Tell Codex the Rules First

**Step 1: Tell Codex the rules.**
Why: same as with Muse — rules first, work second.
What to type (copy the block below, paste it into Codex's chat box, and press Enter):

```
Please help me build a news space called "Yu Wei News". Its motto is "Spot the shift before it hits you."
Here are four rules:
1. Only keep stories with real substance: ones that affect ordinary people's money, work, daily life, or health; or show where big companies or big money are moving; or signal an industry turning point; or change what to decide next. No fillers, no repeats, no useless stories.
2. Write every story like a wallet ledger, not a headline repeat or a press-release copy. Every story must end with one concrete little action the reader can do today, right now. If you cannot write a real action, drop the story.
3. Label unconfirmed news as "rumor, not confirmed" — never write it as fact. Add a "My Guess for What Happens Next" section in each edition, kept separate from the facts. If the evidence is thin, write "can't tell yet".
4. Write everything in plain language. Explain every technical word on the spot in plain words. Keep the facts short — only the facts and the core point — then end with a funny, sharp comment: one sentence that sums up the core insight, plus a deeper take.
First, repeat the four rules back to me in your own words so I can check you understood them before you build anything.
```

What "done right" looks like: Codex repeats the four rules back, one by one, without missing any or changing the meaning. If it gets one wrong, reply: "Rule number X is wrong, it should be..." and ask it to repeat them.

### Say What You Want: Describe the Page

**Step 2: Describe the page layout.**
Why: the page will look however you describe it here. If you don't say it clearly, Codex will guess.
What to type (copy and paste):

```
Make the page a vertical phone feed you swipe up and down, with five sections: Big Global Stories, Home Country News, Tech Watch, Big Company Moves, and a 24-hour breaking-news ticker.
Each story card has six things: a colored section bar, a big title, one or two sentences of summary, one sharp one-line comment, a "do this today" action, and a short "My Guess for What Happens Next" paragraph.
No illustrations and no cover images — plain text only, clean and easy to read.
Font sizes: card titles 21 to 24 pixels, summaries 15 pixels with 1.75 line spacing, full-article text 17 pixels with 1.9 line spacing.
Start each edition with a greeting: "Hello, I'm your news anchor, and today we have..."
```

What "done right" looks like: Codex replies "Got it" and lists the five section names exactly as you gave them. If it adds or drops a section, say: "The sections should be exactly these five, nothing else."

### Build the Page: Let Codex Make Version One

**Step 3: Ask it to build the first version.**
Why: you need something you can look at before you can improve it.
What to type (copy and paste):

```
Now build the first version of the page, filled with simulated data — no real news.
Put 2 simulated stories in each section. Each story needs: a title, a summary, a "do this today" action, one funny sharp comment, and a short "My Guess for What Happens Next" paragraph.
Label all simulated data as "simulated data".
When it is ready, tell me how to open and view it.
```

What "done right" looks like: Codex builds a first version with all five sections, two simulated stories in each, every story with a "do this today" action and a "My Guess for What Happens Next" paragraph, all labeled "simulated data." To open it and look: find `index.html` in the folder, double-click it, and your browser will open the page. If double-clicking does nothing, drag the file into the browser window.

### Revise in Three Rounds: Don't Stop Until It Looks Right

**Step 4: Round one — check every story has a "do this today."**
Why: this is the soul of the whole space. A story without an action wasn't filtered.
How: open the page and read it story by story. When you find one with facts but no action, send Codex this sentence:

```
Story number X has no "do this today" action. Please add one concrete little action the reader can do today, right now. If you really cannot write one, replace the story.
```

What "done right" looks like: after the fix, every story has a concrete action with a clear time ("today", "now") and a clear thing to do ("check the price first", "don't buy yet") — not empty words.

**Step 5: Round two — check the plain language and the rumor labels.**
Why: unexplained technical words leave readers confused; unlabeled rumors get believed as fact.
What to type (copy and paste):

```
Please check the whole page again:
1. Is every technical word explained in plain words right there — what it means and how it relates to everyday life? Add explanations wherever they are missing.
2. Is every unconfirmed story labeled "rumor, not confirmed"? Add the label wherever it is missing.
3. In "My Guess for What Happens Next", is there any word that states a guess as fact, like "definitely" or "certainly"? Change those to "maybe" or "can't tell yet".
When you finish, list every place you changed.
```

What "done right" looks like: Codex gives you a list of changes, each one saying "it used to say this, now it says that."

**Step 6: Round three — check duplicates, the scorecard, and the auto-run.**
Why: repeating a story makes readers feel fooled; predictions without check-backs keep going wrong; and if the auto-run rule never gets written down, the page will just sit there and never update on its own.
What to type (copy and paste):

```
Please add three features:
1. Before publishing any new breaking update, first read today's and the last two days' editions, and do not publish anything already covered.
2. Give every checkable prediction a "check-back date", and start a "scorecard book" where results are checked on that date and recorded honestly, right or wrong.
3. Add one automatic rule: run a round every 6 hours on its own. Before each run, read today's and the last two days' editions first and skip anything already covered. Then publish what's new.
Write all three features into the page description.
```

What "done right" looks like: the page description now mentions duplicate-checking, the scorecard book, and "one round every 6 hours", and Codex can explain in plain words how it will do all three.

### Check Your Work: Seven Things Must All Pass

**Step 7: Go through this checklist, one item at a time.**
Why: publishing without checking is like handing in homework without reading it.
How: open the page and tick each box:

- [ ] All five sections are there, in the right order
- [ ] Every story has a "do this today" action that is concrete and doable today
- [ ] Every unconfirmed story is labeled "rumor, not confirmed"
- [ ] "My Guess for What Happens Next" is separate from the facts, with no "definitely" or "certainly"
- [ ] Plain text only, no illustrations, comfortable to swipe through on a phone
- [ ] Every example is labeled "simulated data" — no real people, no real events
- [ ] The auto-run rule is written into the page description: one round every 6 hours, with a duplicate check against today's and the last two days' editions first

If every box is ticked, this version is good to keep. If any box fails, go back to Steps 4–6 and ask Codex to fix that round again.

---

## Make It Yours: Swap In Your Own Data

This repo — "repo" is short for "repository", the folder on GitHub that holds one project — shares the method, not ready-made news. To make it yours, change only three things — copy everything else as-is:

1. **Change the sections.** Our five sections are just an example. You could keep only three: "Big Global Stories, Home Country News, Tech Watch." How: swap the section names in the Step 2 message and send it to Muse or Codex.
2. **Change the filter rule.** We filter for stories about money, work, daily life, and health. You could filter for only your own industry. How: swap the first rule in the Step 1 message for your own standard.
3. **Change the tone of the actions.** The "do this today" lines can sound like you — more serious, or funnier. How: add one sentence to the Step 1 rules: "Write the actions in my everyday speaking voice."

Example (**simulated data**): a simulated user named Sam wants a version that only follows tech news. He changes the sections to one, changes rule one to "only tech-industry news," and leaves every other step untouched — it still works.

**One warning:** never put your real name, phone number, address, travel plans, or money amounts into the page or anywhere public. Simulated data is enough for examples.

---

## When You Get Stuck

1. **Muse / Codex repeats the rules back differently from what I said.**
   Don't keep going. Reply: "Rule number X is wrong, it should be..." and ask it to repeat them again. Building on wrong rules means more fixing later.

2. **A story has facts but no "do this today."**
   Send the Step 4 sentence and ask it to add an action. If the action it adds is still empty talk (like "everyone please pay attention"), push back: "The action must be one small thing I can do today, like 'check the price first today.'"

3. **Codex says the folder is not trusted and won't work.**
   Quit Codex and restart it with `codex --skip-git-repo-check`. This is a gotcha we actually hit — the flag fixes it. Only use it in your own folders.

4. **Installing Codex shows a red `error`.**
   First look for the words `permission denied` (it means "no permission") — if you see them, reinstall Node.js from the official installer and try again first; if you really want to use `sudo`, you can (on a Mac), like `sudo npm install -g @openai/codex`, then type your computer password and press Enter. If the error mentions `network`, it is a network problem — wait a while and try again, or switch networks.

5. **The page looks cramped or the text is too small on a phone.**
   Send the font-size part of Step 2 again, and stress: "Card titles 21 to 24 pixels, summaries 15 pixels, full-article text 17 pixels, line spacing 1.9." Then open it on a real phone and check with your own eyes — it only counts as fixed when it looks right on the phone.

6. **Signing in to Codex asks you to upgrade or pay.**
   That is because your ChatGPT account is on the free plan, and the Codex command line needs a paid plan (Plus, Pro, Team, Edu, or Enterprise) or an API key. Three ways out: upgrade the account, use an API key (put a little money on your OpenAI account and set the key up), or don't want to pay — just follow the Muse version above, it builds the same thing. This is not your mistake.

7. **`cd yu-wei-xin-wen-kong-jian` says the folder can't be found.**
   That means the folder hasn't been made yet, or your terminal didn't open in your home folder. First type `mkdir yu-wei-xin-wen-kong-jian` to make it, then `cd yu-wei-xin-wen-kong-jian`. Still failing? Go back to your home folder first (on Mac type `cd ~`, on Windows type `cd %USERPROFILE%`), then type the two lines again.

8. **Typing `cd` inside Codex's chat box does nothing.**
   That is because you are still inside Codex's chat screen, and `cd` isn't a sentence it understands — it just gets sent to Codex as a message. Press `Ctrl+D` first to quit Codex and get back to the terminal, then type `cd`. Once you are inside the folder, type `codex --skip-git-repo-check` to start Codex again.

---

## Publish It to GitHub (Do This Once)

So far, your page only lives on your own computer. To put it online for other people to see, follow these five steps. You only do this once.

**Step 1: Create an empty repo on the website.**
Why: a "repo" on GitHub is the folder that holds one project. Make the empty repo online first, and only then can you push your files into it. Why must it be on the website first? The GitHub mobile app can't create a new repo. Create the empty repo on the website, and if you later want Muse to push for you, add this repo to the app's authorized list.
Where to click: open https://github.com, sign in, click the `+` at the top right, and choose `New repository`.
What to type: name the repo `yu-wei-xin-wen-kong-jian`, and pick Public below it. Leave the three checkboxes below (add a README, add a gitignore file, choose a license) unchecked — keep the repo empty — then click `Create repository`.
What "done right" looks like: the page jumps to your new repo, empty, with one line telling you how to upload files. For the Chinese version, do this once more: create another empty repo named `yu-wei-xin-wen-kong-jian-zh`.

**Step 2: Save a version of the files in your folder.**
Why: before pushing, you need to gather the files and save a version locally.
Where to click: go back to the terminal and make sure you are inside the `yu-wei-xin-wen-kong-jian` folder (the folder name shows in front of the prompt).
What to type (copy them one line at a time):

```bash
git init
git add .
git commit -m "first version"
```

In plain words: `git init` means "start a local repo in this folder"; `git add .` means "gather all the files in this folder"; `git commit -m "first version"` means "save this as a version", and `first version` just means "version one".
What "done right" looks like: all three lines run with no red `error`, and the last line says the commit went through.
If the terminal says it can't find `git` (`command not found`): install Git first. Macs usually have it already. On Windows, download it from https://git-scm.com, install it, close the terminal, reopen it, and type the three lines again.

**Step 3: Link your local repo to the empty GitHub repo, then push.**
Why: the files are saved locally, but the computer still needs to know which online repo to push them to.
What to type (copy them, and replace "your-username" with your own GitHub username):

```bash
git remote add origin https://github.com/your-username/yu-wei-xin-wen-kong-jian.git
git branch -M main
git push -u origin main
```

In plain words: the first line means "connect to that empty online repo"; the second means "call the branch main"; the third means "push it up".
What "done right" looks like: the last line runs with no red `error`. Refresh the GitHub page and your files are there. The first push may pop open your browser to sign in to GitHub — just follow the sign-in steps.

**Step 4: Turn on GitHub Pages.**
Why: the files are up there, but you still need to flip the "Pages" switch before GitHub gives you a web address people can visit.
Where to click: on the repo page, click `Settings`, find `Pages` on the left, pick `main` under Branch, and click `Save`.
What "done right" looks like: a line appears at the top of the page saying your site is being published.

**Step 5: Wait a minute or two, then open the address to check.**
Why: publishing takes a little time. Wait, then open it and look.
Where to click: open this address (replace "your-username" with your own GitHub username):

```
https://your-username.github.io/yu-wei-xin-wen-kong-jian/
```

What "done right" looks like: the browser opens your news page. If it won't open, wait two minutes and refresh once. Still nothing? Go back to Step 4 and check that Branch is set to `main`.
The Chinese version's address is: `https://your-username.github.io/yu-wei-xin-wen-kong-jian-zh/`

---

## Honest Note

This repo does **not** give you one-click deployable code ("one-click deployable" means code you can publish online with a single click — what we share is not that kind of ready-made code). What it shares is a method: the filtering rules, the ledger-style writing method, the "do this today" template, the duplicate-check and scorecard method, the prompt templates for building the page, and the mistakes we made along the way. Follow this guide with Muse or Codex, step by step, and you can build your own version.

This repo is released under the MIT License — that is a permissive license, which means you are free to use, change, and share it, as long as you keep the credit line.

---

*This guide is written in plain, nanny-level language: every step says why, where to click, what to type, and what "done right" looks like. If you get stuck, go back to the step where you stopped, re-read its "what done right looks like" line, and try once more.*
