# Beads Visualization - Prototype & Questions

Hey Steve,

Been using Beads for a research project - really clean design. The git-committable JSONL + local-first approach is exactly right.

## Problem I Hit

I'm tracking a complex research project (60+ issues, multiple epics, lots of dependencies). `bd dep tree` is great for spot-checking individual issue chains, but I kept wanting a "full graph view" to see:

- Which issues are blockers vs. blocked
- Orphaned tasks with no dependencies
- Epic progress at a glance
- Timeline gaps (created issues but never closed them)

Basically: spatial reasoning about the whole workspace, not just trees.

## What I Built (Prototype)

Quick Python script that:
1. Reads `bd export` JSONL
2. Generates single-file HTML with interactive graph
3. Uses vis.js for network layout (handles ~1000 nodes, physics-based)

**Why Python:** Fast to prototype. Know Beads is Go - if you wanted this integrated, I'd port it or hand off the pattern.

**Why single HTML:** Team members aren't terminal-fluent. I can generate the file and email it. They open it in a browser, done.

**Current limitations I know about:**
- Uses CDN dependencies (unpkg.com) - should vendor libs or use a build step
- No tests
- No real perf benchmarks beyond "feels fine with 100 issues"
- Theme is hardcoded CSS - no plugin system
- Python, not Go

## Demo

Included `beadspace.html` - just open it in a browser. Built from my actual Beads database.

Features:
- **Graph view:** Interactive network, filter by label, hover for details
- **Timeline view:** When things were created/completed
- **Analytics:** Activity by label/priority
- **Epic progress:** Visual completion tracking

## Questions for You

1. **Is visualization in scope for Beads?** Or should this stay a separate tool?

2. **If you wanted it integrated:** Would you prefer `bd viz` subcommand, or external tool that reads `bd export`?

3. **Go vs. Python:** If integrated, I'd port to Go. But does embedding a web UI (HTML/CSS/JS) make sense for Beads? Or is that bloat?

4. **Architecture:** I hardcoded one theme. Better approach: plugin system where people can drop in custom templates?

5. **Performance:** What's the max issue count you expect Beads to handle? (So I know if vis.js scales, or if we need something else)

## Why I'm Asking

If this doesn't fit Beads' vision, no problem - I'll just keep using it locally. But if it solves a real gap, I'm happy to:
- Port to Go
- Add tests
- Implement proper theming/plugin system
- Benchmark at scale
- Maintain it

Just want to check before investing more time.

## Technical Notes

**Libraries used:**
- vis.js (network graphs, BSD license)
- vis-timeline (timeline view, MIT)
- Chart.js (analytics, MIT)

**Current approach:** Inline all CSS/JS in generated HTML. Works for <1MB files, but doesn't scale to huge graphs. Could switch to a proper build system if needed.

**Why not just use GitHub Issues/Projects?** Beads is local-first and git-committable. GitHub requires auth, rate limits, and doesn't work offline. Wanted something that matches Beads' philosophy.

---

Anyway, curious what you think. If it's useful, great. If not, no worries - Beads is already solving my core problem (lightweight, AI-agent-friendly task tracking).

Thanks for building it.

Matt

**Matt Beane**
Professor, UC Santa Barbara
Technology & Organization
matt.beane@ucsb.edu
