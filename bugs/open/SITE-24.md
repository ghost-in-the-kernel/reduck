<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-24: Content-Security-Policy is sent in report-only mode, not enforced

Filed from the crawl of 2026-12-19, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** A Content-Security-Policy limits which scripts a page may run, so a script slipped into a page cannot run. Sent as report-only, the browser reports what the policy would block and blocks nothing. The site already sends a full policy this way: it looks part-way through rolling one out.

**Likely fix:** Once the reports are clean, send the same policy under the name `Content-Security-Policy`.

**Where:**

- every page sends `Content-Security-Policy-Report-Only` (a nonce-based policy reporting to /api/csp-report) but no enforcing `Content-Security-Policy`; once the reports are clean, switching the header name enforces it.

## Items expected open

- `SITE-24-cad315d8` content-security-policy: no page sends it (since 2026-12-19)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
