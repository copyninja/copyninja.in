---
title: "Releasing debvulns-exporter: Prometheus exporter for Debian System Vulnerabilities"
date: "2026-07-21T16:55:00+05:30"
slug: "debvulns-exporter"
categories: ["development"]
tags: ["debvulns", "cli", "prometheus", "debian"]
author: "copyninja"
summary: "Announcing the release of debvulns-exporter, a standalone Prometheus exporter for tracking vulnerabilities on Debian systems."
---

Following up on my previous [post](https://copyninja.in/blog/debvulns-cli.html), I am releasing [debvulns-exporter](https://pypi.org/project/debvulns/), a Prometheus exporter for tracking Debian system vulnerabilities. The underlying vulnerability analysis logic remains identical to the previously released MCP server and CLI utility.

# Why an Exporter?

In my engineering workflows, I frequently deal with Debian and vulnerability management. Most enterprise environments rely on commercial, paid vulnerability platforms like Tenable or Rapid7. While these platforms provide extensive feature sets, I noticed a distinct lack of open-source tools tailored for this specific pipeline. While <span class="title-ref">debsecan</span> exists, it lacks a structured, parseable format suitable for building dashboards aimed at management consumption. What started as an experimental MCP server for learning purposes evolved into a practical question: why not convert it into a Prometheus exporter? Given that Prometheus is the de facto standard metrics platform across the industry, this architecture was the logical next step.

# Design and Exported Metrics

The exporter is implemented as a native Prometheus exporter utilizing the <span class="title-ref">prometheus-client</span> library. It operates using two threads: one handles fetching the vulnerability data, parsing EPSS feeds, and cross-referencing installed packages to identify local vulnerabilities; the second handles serving the metrics endpoint. The full architecture details and metrics specifications can be found in the [design doc](https://github.com/copyninja/debsecan-mcp/blob/main/docs/prometheus_exporter_design.md). The specification was drafted during a technical brainstorming session with *Claude 4.6 Sonnet* on *Antigravity* prior to writing the implementation.

# Testing and Dashboarding

To validate the exporter, I spun up older *Debian 11* and *Debian 12* cloud images sourced from the [Debian Cloud team](https://cloud.debian.org/images/cloud/). The older image was intentionally selected to guarantee a standard baseline of unpatched vulnerabilities for testing. The local evaluation topology is structured as shown below:

![image](/images/debvulns-exporter-setup.png)

Rather than constructing the Grafana dashboard from scratch, I used Claude 4.6 Sonnet via Antigravity to generate the layout configuration. The generated dashboard for the local testbed functions effectively:

![image](/images/debvulns-exporter-dashboard.png)

The complete, ready-to-import Grafana dashboard configuration is included directly in the <span class="title-ref">debvulns</span> [source code](https://github.com/copyninja/debsecan-mcp/blob/main/contrib/grafana/debvulns-dashboard.json).

# Renaming the project

To prevent namespace conflicts and confusion with the native <span class="title-ref">debsecan</span> utility in Debian, I have unified the ecosystem under the *debvulns* moniker. The core CLI is named <span class="title-ref">debvulns</span>, the exporter is <span class="title-ref">debvulns-exporter</span>, and the MCP component is <span class="title-ref">debvulns-mcp</span>. The migration release has been published to [PyPI](https://pypi.org/project/debsecan-mcp/), and the new consolidated repository is active at [debvulns](https://pypi.org/project/debvulns/).

# Conclusion

While this began as a personal utility to fill a niche tool gap, I expect it will be useful for others managing Debian infrastructure at scale. My next objective is to formalize Debian packaging for both the CLI and the exporter. The MCP component will likely remain available as an independent artifact. Until then, happy hacking.

*Note: As a core design choice, \`debvulns\` still uses native \`debsecan\` as its ground-truth standard. The tool continuously cross-verifies its output against \`debsecan\` to ensure perfect functional parity and data consistency.*
