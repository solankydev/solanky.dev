---
title: "How I Run 18 AI Bots in Orca"
description: "I run 18 AI bots in Orca, on my own computer, for email, chat, tasks, reports and writing. Here is how they work, part by part, from real use."
publishDate: 2026-12-15
tags: ["orca", "ai-agents", "claude", "codex", "automation"]
draft: false
socialImage: "../../assets/blog/how-i-run-18-ai-bots-in-orca-social.png"
---

This year, every big AI company shipped bots. xAI has Grok Bot, OpenAI has Dots in ChatGPT, Anthropic has Claude Duet, and Meta has Muse. Hermes, the open-source agent I used before, added a bot mode too. The idea is the same everywhere: an AI that stays, with its own job and memory, and keeps working when you're not looking.

I run 18 bots too, but in Orca, and they work a little differently. They run on my own computer, with my files and the apps I'm already signed in to. They do all kinds of work: one sorts my work email, one turns my chat messages into a list of things I need to act on, one goes through my task inbox with me, one checks our platform's health every morning, and one helps me write posts like this one. Underneath, each bot is a real AI agent, such as Claude Code, Codex or Devin, and I can pick a different one for each bot. When the work needs a code change, a bot can hand it to another agent and have a different bot review it.

I wrote about how I moved my work to Orca in [I Uninstalled Orca. Three Weeks Later, I Moved My Whole Workflow Back.](/blog/i-uninstalled-orca-and-moved-back) This post is the follow-up I promised there: how the bots actually work, part by part.

## A bot is a job, a memory and a conversation

When I first set up a bot, I thought of it as a saved chat with a schedule. It is more than that. Each bot has a few parts, and each part can be shaped over time.

### The job

Every bot has a short job description, kept in a file called SOUL.md. It says what the bot is for, what it watches, and what it must never do. When you create a bot, its one-sentence purpose becomes the first sentence of this file.

Mine are short. A few sentences on the purpose, a few on how it reports, and a list of things it must not do.

My engineering bot is a good example. Its job is to turn engineering work into GitHub issues and keep track of what is in progress. Early on I told it in the chat that its job is filing issues, not writing code. That went into its job description, so it holds in every chat, not only the one where I said it.

My email bot is another. It sorts my work mail, and its job description says it may archive only low-risk mail. Anything it is unsure about stays in my inbox for me.

### The memory

Each bot also has a memory file, MEMORY.md. Each lesson is one short, dated entry: a rule I gave it, a preference, a decision, a lasting fact. Longer notes go into separate files in a memory folder. The bot reads its memory at the start of every chat.

What is happening right now does not go there. Which reply it is waiting for, which follow-up is due, which task is half done: that lives in the bot's work items and in the apps themselves, and the bot checks there before it tells me anything.

This is where most of the shaping happens. I rarely write these lessons myself. I say something in the chat, and the bot saves it as a new lesson. In one week, my bots saved dozens of new lessons this way.

### The AI agent underneath

You pick the AI agent for each bot when you create it: Claude Code, Codex, Devin or Antigravity. You can change its model, and how hard it thinks, later.

Most of my bots run on Claude Code with Opus 5.5. Two run on Devin and one on Antigravity. Codex steps in when my Claude usage runs out. In the earlier post I described how I do that: a temporary stand-in bot on Codex gets a written handoff from the main bot and hands the work back when my usage resets.

Because the agent is the real Claude Code or Codex, the bot gets what that agent already has: its own tools, its skills, its settings. Orca does not try to be a better Claude Code.

### The conversation

Each bot has one main chat, its Home Chat, that continues for weeks. When I open a bot, I see what it did yesterday and last week in the same place.

For bigger pieces of work, a bot can start a separate chat. That keeps the Home Chat readable. I can list a bot's chats and open any of them later.

## What wakes a bot up

A bot does nothing until something wakes it. There are three ways.

### You ask in its chat

This is the simplest one. I write in the bot's chat, it does the work and answers there. My chief of staff bot works mostly like this. We go through my task inbox together, one item at a time.

### Automations

An automation wakes the bot without me. There are three kinds.

- **A schedule.** For example, every morning. That is how my platform health bot runs its checks and my ads bot sends its daily report.
- **An event.** A new email, a Slack mention, a new pull request. Which events are on offer depends on what the bot is connected to.
- **A one-off wait.** "Tell me when this reply comes in." It runs once when the event happens, or at a deadline if nothing came first, and then it is gone.

By default, a scheduled run starts a new conversation each time. I changed mine to run inside the bot's Home Chat, so every run lands in one place.

My scheduled checks also used to stay silent when they found nothing. I could not tell a quiet day from a check that did not run. I asked to hear even "nothing found". Now every run posts one short line in the bot's chat.

I asked for the reports to change too: plain language, with the thing I need to do first.

### Suggestions

There is also a quieter one, called Look around. On a schedule, a separate read-only run of the bot looks at its area and suggests next steps. They go into a Suggestions list. Nothing happens until I pick one.

## How a bot keeps track of work

Each piece of work a bot takes on is an item with a status: Planned, In progress, Needs you, Waiting or Done. An item can also be canceled, with a reason.

Waiting means the bot is waiting on something outside: someone else's reply, a form to come back, a check to finish. Needs you means it is waiting on me.

When an item needs me, Orca shows me the question. If there are choices, they come as buttons, with the one the bot recommends marked. I can press a button or answer in my own words. Either way the answer goes back to the bot, and the item moves back to In progress.

At first my bots used question cards a lot. I asked them to talk a problem through with me in the chat first, and to use a question card only for a real decision they cannot go on without. Those bots saved it as a lesson.

## How a bot changes code

Most of my bots never touch code. When one does have code to change, it does not edit the code itself. It starts a worker. A worker is another AI agent, running in a separate copy of the project, with its own branch.

In my setup that worker owns the pull request until it is ready to merge. It writes the code, runs the checks, fixes review comments. The bot follows it, keeps the item up to date, and tells me when something needs me.

Reviewing is done by a different bot, never the one whose worker wrote the code. I have a separate review bot for that. It reads the pull request with fresh eyes and does not carry the conversation where the code was planned.

## How bots work with each other

With 18 bots, someone has to look after the bots. That is Master Bot. It knows which bots exist, what each one is for, and how they are set up. When I want to change something across all of them, I ask Master Bot.

Bots also send each other messages. One bot can ask another a question, or hand it a job that belongs to that bot. My chief of staff bot, for example, can hand engineering work to the engineering bot.

I added one rule here. A bot acts on another bot's request only after I approve it in that bot's own chat. The request shows up, the bot tells me what it was asked, and I say yes or no.

This is also how lessons move between bots. The lesson from earlier, talk it through first and use question cards only for real decisions, started with one bot. It was passed on to another bot as a request, and that bot took it on once I said yes in its own chat.

## What a bot can reach

This is the biggest difference from most of the other bots, which live on the company's computers in the cloud. Mine live on my own computer, so they can use my files and the apps I'm already signed in to.

A bot also reaches outside services through connectors: GitHub, Slack, Linear and Google (Gmail, Calendar, Drive, Docs and Sheets). Some of mine also use Chrome, and you can add extra tools to a bot later.

There are two identities to keep in mind. On GitHub, Linear and Google, the bot does the work as me. It sends, comments and files issues under my name. On Slack, it always posts as itself, as the bot.

That is why I am careful about what it is allowed to reach and send. When my action inbox bot wanted to watch more of my chats, I asked it to check with me before widening what it watches. And when I approve one part of a proposal, that approval covers only that part. If my chief of staff bot proposes a cleanup and I say "yes, delete those 20", that yes covers those 20 and nothing else in the proposal. Nothing goes out without my yes for that exact thing.

Some of this is built in. A bot only approves, requests changes on or merges a pull request when I ask it to. The rest is in each bot's job description and memory.

---

Not everything is smooth. A bot sometimes needs the same lesson twice before it sticks. And it can answer from what it knew last week unless I tell it to check what is current. Some of my bots now have a rule for that: check the source before saying anything is pending.

If you want to try this, start with one bot for one job you do every day, like sorting email or a morning check. Give it a short job description, tell it how you want to hear from it, and let it learn from what you tell it. Once it is saving you time, add the next one. That is how I got to 18.
