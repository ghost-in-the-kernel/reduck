<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
**Closed on 2026-12-19: a false finding.** The page has its meta description. During the crawl one of the site's script files failed to load over the network, and the crawl read the site's error screen in the page's place; loaded again, the page and its description are there.

# SITE-17: 1 page has no description for search results

Filed from the crawl of 2026-12-19, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Search results show the description under the title; without one, the search engine picks a line of the page, often the menu or a cookie notice.

**Likely fix:** Give each page a <meta name="description"> of a sentence or two saying what it offers.

**Where:**

- https://reduck.ai/explore/scripts/reduck/platform.openai.com/login_with_google: no meta description

## Items (closed: a false finding)

- `SITE-17-77e6c3f6` /explore/scripts/reduck/platform.openai.com/login_with_google: has no description for search results (since 2026-12-19)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
