---
title: "Four approved posts never left my laptop"
date: 2026-11-18T21:00:00+05:30
tags: ["git", "automation", "publishing"]
images: ["cover.png"]
draft: false
---

![](cover.png)

Four posts I had approved never went live, and nothing told me. Every day a script drafts a short post for my site, I reply "go" on Telegram, and the script saves it with git and pushes it to GitHub, which serves the site.

On 12 Nov I pushed a small analytics fix from a second working copy of the site's code, and my main copy never pulled it in. From then on the two copies of the branch had split, with 4 commits only on my laptop and 2 only on GitHub, so GitHub refused every push.

The script did stop with "git push failed", but it printed that only to a terminal nobody watches. The posts for 12, 14, 15 and 16 Nov sat on my laptop, and the page for 16 Nov returned a 404 until I came across it while checking the site's traffic.

The fix was to merge the two copies and push again. One command now checks for a split: git rev-list --left-right --count main...origin/main prints how many commits each side has that the other lacks, and it should print 0 0.

Saying go is not the same as going live.

[What drops are, and the names in them](https://surajtripathi.info/drops/)
