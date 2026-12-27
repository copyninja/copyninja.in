Cleaning Up debvulns 0.2.5: Fixes, Refactoring, and Heading to Debian
######################################################################

:date: 2026-12-26 17:11 +5:30
:slug: debvulns-fixes-refactor
:tags: debvulns, cli, prometheus, debian
:author: copyninja
:summary: New version of debvulns 0.2.5 released with bug fixes, refactoring,
          and cleanup ahead of Debian packaging.

In my `previous post <https://copyninja.in/blog/debvulns-needrestart.html>`__, I
mentioned that I would do a round of source analysis and refactoring before
considering packaging *debvulns* for Debian. This post covers the fixes and
refactoring work that went into the 0.2.5 release.

How Did I Review?
=================

Reading AI-generated code can be painful. When I started going through the
codebase, it felt a bit too complicated. The original code was written using
Claude Sonnet and other open LLMs via OpenCode, so I decided to use the
`Elephant and Goldfish Model <https://egm.dev/>`__ from Google to review it.
Bringing in independent critique rather than reviewing it myself helped catch
issues that are easy to miss as the author.

Changes
=======

Exporter Scrape Overhead, Concurrency, and Shutdown
---------------------------------------------------

The exporter was rebuilding every Prometheus gauge it exports on every scrape
request to ``/metrics``. That was unnecessary because scan data is only
refreshed once a day. The updated code caches the rendered metrics payload and
only rebuilds it when a new ``ScanResult`` arrives.

The exporter was also using ``TCPServer``, which is single-threaded. We
switched to a subclass of ``ThreadingTCPServer`` and registered a ``SIGTERM``
handler so the server shuts down cleanly under systemd.

Kernel Reboot Detection False Positives
---------------------------------------

Our original code compared the kernel package version from ``dpkg-query``
against the string returned by ``platform.release()``. That is like comparing
``7.3.10-1`` with ``7.3.10+deb14-amd64``, which never matches and causes a
permanent false-positive reboot flag.

We updated the check to use ``get_running_kernel_version()``, which inspects
multiple sources to resolve the exact Debian package version of the running
kernel so it can be compared directly against ``dpkg-query``.

OSV.dev CVSS Scoring and Cache Invalidation
-------------------------------------------

We added ``osv.py`` to catch vulnerabilities in packages installed from
third-party repositories rather than Debian. However, it only looked for
``base_score`` in the OSV.dev API response; when that field was missing, it
fell back to a hardcoded score of ``5.0`` (medium). The new code parses CVSS
v3.0/v3.1 vector strings (such as
``CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H``) directly into a ``0.0–10.0``
base score, giving accurate severity ratings.

Previously, the OSV.dev cache saved a plain JSON list and kept it until the
7-day TTL expired. Now it stores the results keyed by installed non-Debian
package names and versions, and invalidates the cache whenever a package is
added, removed, or upgraded on the system instead of blindly waiting out the
7-day TTL.

Code Deduplication and Decoupling
---------------------------------

Several parts of the scan pipeline and disk-cache helpers were duplicated and
scattered across the codebase. Those now live in ``scanner.py`` and are reused
by the CLI, exporter, and MCP server.

We also fixed a few smaller issues along the way:

* An EPSS download failure in the exporter previously still reported
  ``scan_ok=True``; it now sets ``scan_ok=False`` to surface the degraded
  state.
* Replaced the deprecated ``asyncio.get_event_loop()`` call with
  ``asyncio.run()``.
* Moved ``ruff`` out of runtime dependencies into optional ``dev``
  dependencies, and cleaned up lint and formatting issues across the codebase
  and test suite.

What Next?
==========

I have already filed an
`ITP <https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1159154>`__ to package
``debvulns`` for Debian. It is now in good shape for Debian and should target
*Forky*. Given the current security landscape, having this available out of the
box should be genuinely useful for maintaining large Debian infrastructure.
Until next time, happy hacking!
