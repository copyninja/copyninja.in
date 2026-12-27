---
title: "debsecan-mcp v0.1.2 released to PyPI"
date: "2026-06-07T18:19:00+05:30"
slug: "debsecan-mcp-pypi"
categories: ["development"]
tags: ["generative_ai", "debsecan", "mcp", "debian"]
author: "copyninja"
summary: "Brief about the release of debsecan-mcp server v0.1.2"
---

I finally carved out some time today to prepare and release debsecan-mcp [v0.1.2](https://pypi.org/project/debsecan-mcp/) to PyPI. During this release, I integrated PyPI's trusted publisher mechanism, which authenticates directly via GitHub Actions and eliminates the need for manual uploads or static API tokens.

# What is New?

There are no feature updates in this release; the changes are strictly focused on PyPI publishing requirements. This was handled entirely within the Antigravity IDE.

The primary change replaces the <span class="title-ref">python-apt</span> dependency with <span class="title-ref">python-debian</span> for version comparison. PyPI rejects packages that reference external Git repositories, and <span class="title-ref">python-apt</span> lacks an official PyPI release. The original <span class="title-ref">python-apt</span> logic remains intact: if the system has <span class="title-ref">python-apt</span> installed, the server defaults to it. Otherwise, it falls back to the comparison logic implemented via the <span class="title-ref">python-debian</span> <span class="title-ref">NativeVersion</span> class.

# What Next?

The next release will introduce a standalone CLI utility called <span class="title-ref">debvulns</span>. It mirrors <span class="title-ref">debsecan</span> functionality but surfaces the cleaner, richer vulnerability data already implemented in <span class="title-ref">debsecan-mcp</span>. The code is written, and I will release it once testing is complete.

I also owe a post explaining my rationale for designing a CLI utility alongside the MCP server, and my broader thoughts on CLI vs. MCP workflows. I aim to publish that next week.
