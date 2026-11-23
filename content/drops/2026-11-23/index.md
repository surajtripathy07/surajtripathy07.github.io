---
title: "My replies went to the wrong agent"
date: 2026-11-23T21:00:00+05:30
tags: ["telegram", "agents", "automation", "foreman"]
images: ["cover.png"]
draft: false
---

![](cover.png)

I answered five questions from an AI agent on Telegram, and the agent never got any of my answers. Foreman, an agent I run on a timer twice a day, sends me decision cards on Telegram and waits for my reply.

My drop bot, which drafts these posts for my approval, uses the same Telegram bot and checks it every 2 minutes. Telegram hands each incoming message out only once, to whichever program asks first, so the drop bot took my replies and read every one as feedback on its own draft.

Five of them became revision requests on a drop draft from 17 Nov, and one approved an 18 Nov post I never meant to approve. Those replies are gone for good, because Telegram will not hand them out a second time.

The fix is a separate Telegram bot for foreman, so each bot has exactly one program reading it.

On Telegram, whoever reads first owns the message.

[What drops are, and the names in them](https://surajtripathi.info/drops/)
