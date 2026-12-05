---
title: "I Uninstalled Orca. Three Weeks Later, I Moved My Whole Workflow Back."
description: "How I went from Codex Desktop to Claude, from Hermes bots to Orca bots, and why Orca went from a side experiment to where I spend 90% of my time."
publishDate: 2026-12-04
tags: ["orca", "ai-agents", "codex", "claude", "automation", "productivity"]
draft: false
socialImage: "../../assets/blog/i-uninstalled-orca-and-moved-back-social-v2.png"
---

On 1 November I uninstalled Orca. Orca is an ADE, an agentic development environment. Think of it as an IDE, but built around AI coding agents instead of a code editor.

I wrote a short post on X about it. It got more than 26,000 views. Most of my posts get between 10 and 100.

Three weeks later, I moved my whole workflow back to Orca. Today I spend about 90% of my working time there.

This is the story of how that happened, and what I learned about running AI agents as long-lived bots instead of one-off chats.

## Six months of switching tools

To understand why Orca bots clicked for me, it helps to see where I came from.

In June I was on Windows. I had moved from Fedora to Windows because Codex Desktop launched there first. My code still lived in WSL, and I wrote about that friction in [Codex Desktop is Great, But My Code Lives in WSL](/blog/codex-desktop-is-great-but-my-code-lives-in-wsl).

In August, Codex Desktop came to Linux. The next day I moved back, this time to Ubuntu.

For the next two months, Codex Desktop was my main tool. I used it for planning, research, coding and, most of all, automations. Most of my Codex automations were heartbeats: one ongoing thread per automation, where every run lands in the same conversation. I could open one thread and see the whole history of that job.

I also tried Orca and Herdr on the side. They were experiments, not my daily driver. I was using only one model provider, OpenAI, and what Orca offered at that point I already had, often better, inside Codex itself.

## Moving to Claude

In September, Codex usage limits started to hurt. Some days I burned through a big part of my weekly allowance in a couple of days. I added Devin as a backup.

In October I made a bigger change. I subscribed to Claude Max and did not renew my Codex Pro plan. Codex is still a great product. But Opus 5.5 was too good to ignore.

Claude Desktop became my main tool. And I immediately missed one thing: automations.

Claude's scheduled jobs were nowhere near as good as Codex's heartbeat automations. Each run became a new conversation, and I had to check every one of them.

So I moved my automations to Hermes. I ended up with twelve Hermes bots running on schedules: pull request review, an inbox for my CTO work, email triage, production health checks, system maintenance, and a few personal ones.

It worked, but it took a lot of manual work to keep running. Getting Hermes to work cleanly with my real Chrome browser was always a struggle. And the app took up 13 GB on my disk.

## Why I uninstalled Orca

On 1 November, the Herdr desktop app launched. I uninstalled Orca and moved fully to Herdr.

Herdr was lighter on my laptop. Orca is built on Electron, while Herdr is written in Rust. I also mentioned that Orca put hooks into every agent's configuration, and that I found 13 of them in my Claude settings when I cleaned up. Many people focused on the hooks, but they were not my only reason, and not the main one.

I wrote that Orca had served me well and that the team ships fast. That was true. I just preferred Herdr's approach at that moment.

## Why I came back

On 20 November, Orca launched bots.

A bot in Orca is a long-lived assistant with a purpose. It has its own instructions, its own memory, its own automations, and it can start workers for code changes. It keeps one ongoing conversation.

Two things brought me back.

**First, the bots themselves.** Orca found my Hermes bots and offered to migrate them. I imported the first one, and it worked within minutes. Over the next three days I moved all twelve. Every one of them ran fine on day one. Then I uninstalled Hermes. It had been using 13 GB of disk. Orca uses 1.8 GB for the app and all its data.

**Second, sessions resume after a restart.** Codex, Claude Desktop and Hermes all do this, so I had taken it for granted. Herdr didn't. After every laptop restart, my agent sessions in Herdr were gone, and I had to start them again. In Orca, my bots and their conversations come back where they were.

Once my automations were in Orca, the rest of my Claude Desktop work followed. A week later I noticed I had stopped using projects and workspaces altogether. Most of my daily work now starts in a bot.

## What I run today

I now have about 20 bots. Some examples:

- **Master Bot**, which looks after all the other bots and their setup.
- **A CTO chief of staff**, which clears my task inbox with me one item at a time. My tasks live in [Openza Tasks](https://openza.org/tasks/), a local-first task app I build and maintain as an open-source project. The bot reads my inbox through Openza's command-line tool, suggests one outcome per task, and moves it after I choose. This has worked better than any task setup I had before.
- **An engineering chief of staff**, which turns engineering work into GitHub issues and keeps track of what is in progress.
- **A pull request reviewer**, a **platform health** bot, and an **email triage** bot.
- **A few personal bots**, including one for family updates and this writing assistant, which helped me prepare this post.

Most of these bots run on Claude with Opus 5.5. A few still run on Codex.

## Lessons from living with 20 bots

A few things I changed after the first two weeks.

### One thread per automation

At first, some of my automations opened a new conversation on every run. I had to open and check each one. I moved them all into their bot's own chat, like Codex heartbeats. Now each bot's chat is a running log of its work.

### Stand-in bots when usage runs out

This week I ran short of Claude usage. The obvious move was to switch my main engineering bot to another model. But that would have lost its conversation and context.

Instead, I created temporary stand-in bots on other agents. I tried Devin first. It is good at focused coding, but my engineering bot does more planning than coding. Devin Desktop also had trouble with my Outlook and Teams integrations, so it couldn't read them for context. I switched the stand-in to Codex, which handled both better. Each stand-in got a written handoff from the main bot and kept a hand-back file of what it did. When my Claude usage reset, all the work went back to the main bot with its history intact.

## Where I am now

Opus 5.5 is still my main model. I have changed tools many times this year, so I won't promise this setup will last. For now, it is the first one where my automations and my daily work live in the same place.

In a follow-up post, I will go into how the bots are set up and the small rules that made them easier to live with.
