---
title: "debvulns is now available in Debian Unstable"
date: "2026-12-30T12:18:00+05:30"
slug: "debvulns-in-debian"
categories: ["debvulns", "cli", "prometheus", "debian"]
author: "copyninja"
summary: "debvulns has now been officially accepted into the Debian archive and will be part of Forky"
---

As mentioned in the [previous
post](https://copyninja.in/blog/debvulns-fixes-refactor.html), I took some time
to package `debvulns` for Debian. All the heavy lifting was done by Hermes
Agent powered by *deepseek-v4.1-flash-1017*. I did basic verification and install
testing, and finally uploaded the package to Debian. The LLM caught a license
discrepancy between GPL-2-only and the Apache-2.0 license used by the
`prometheus-client` and `mcp` libraries, which led me to release 0.2.6
relicensed as GPL-2+.

The Debian packaging skill created by Hermes is hosted at
[hermes-skills](https://github.com/copyninja/hermes-skills/). It takes care of
creating autopkgtests, handling lintian warnings, and everything else needed to
make sure the packaging is clean. Proof of its work is the
[LLM Review](https://dfsg-new-queue.debian.org/reviews/debvulns/0.2.6-1) by the
DFSG team. It passed on the first attempt and got accepted in a day. Kudos to
the DFSG team for employing an LLM for the initial review of DFSG compliance
and packaging policy! This speeds up the entire new-package acceptance process
in Debian.

What Next?
==========

From my corporate experience, I see people heavily relying on language package
managers like npm, PyPI, Maven, Gradle, and so on. Many times, these don't get
enumerated by standard vulnerability scanners. The idea is to allow users to
register install paths in a config and utilize the existing OSV.dev cache to
flag vulnerabilities. This isn't directly related to Debian, but it is common in
Debian-based infrastructure. All the milestones are tracked on
[GitHub](https://github.com/copyninja/debvulns/milestones). Until next time,
happy hacking!
