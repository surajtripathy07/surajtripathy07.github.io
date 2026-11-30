---
title: "Dependency bots used up my daily deploys"
date: 2026-11-30T21:00:00+05:30
tags: ["membral", "vercel", "dependabot", "ci", "glob"]
images: ["cover.png"]
draft: false
---

![](cover.png)

A merge to main failed to deploy this morning with "Deployment rate limited", and nothing in the code was wrong. [Membral](https://github.com/surajtripathy07/membral), the memory layer I build for AI coding sessions, hosts its website on Vercel's free plan, which allows 100 deployments a day.

Dependabot, a GitHub bot that opens a branch for every dependency update, was spending that budget, because every branch it pushes gets its own preview deploy. By 06:22 UTC the day's quota was gone, and the one deploy I actually wanted was refused.

The fix is a rule in vercel.json, the project's Vercel config file, that turns deploys off for Dependabot branches. The obvious pattern, `dependabot/*`, matched none of three real branch names, because they look like `dependabot/npm_and_yarn/...` and a single star stops at a slash.

`dependabot/**` matched all three. Vercel still deploys any branch that no rule matches, so the wrong pattern would have looked fine and changed nothing.

A glob that matches nothing fails without making a sound.

[What drops are, and the names in them](https://surajtripathi.info/drops/)
