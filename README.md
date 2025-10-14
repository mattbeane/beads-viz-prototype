# Beads Visualization Prototype

Web-based visualization for Beads issue tracking - generates interactive HTML from `bd export`.

## Problem Statement

`bd dep tree` is great for exploring individual issue dependency chains, but doesn't provide:
- Full graph view of all issues and relationships
- Visual identification of blockers/blocked issues
- Orphaned tasks (no dependencies)
- Epic progress tracking
- Timeline analysis (when things were created/completed)

## What This Does

Reads `bd export` JSONL and generates a single self-contained HTML file with:

- **Graph View:** Interactive network with physics simulation, filter by label, hover for details
- **Timeline View:** Chronological issue creation/completion
- **Analytics:** Activity by label and priority
- **Epic Progress:** Visual completion tracking

## Usage

```bash
# Generate visualization
./bd-viz

# Output: beadspace.html (open in browser)
open beadspace.html
```

## Technical Details

**Dependencies:**
- Python 3
- Beads (uses `bd export`)
- vis.js (CDN, BSD license) - network graphs
- vis-timeline (CDN, MIT license) - timeline view
- Chart.js (CDN, MIT license) - analytics charts

**Architecture:**
- Reads JSONL from `bd export`
- Generates single HTML file with inline CSS/JS
- Uses CDN libraries (could vendor for offline use)
- No server/auth required
- Works offline (except CDN initial load)

**Limitations:**
- Python, not Go (Beads is Go)
- Uses CDN dependencies (unpkg.com)
- No tests
- Hardcoded theme (no plugin system)
- No perf benchmarks beyond "feels fine with ~100 issues"
- Single-file HTML doesn't scale to huge graphs (could add build step)

## Design Principles

Aligned with Beads philosophy:
- **Local-first:** No server, no auth
- **Git-committable:** HTML can be committed for team sharing
- **Lightweight:** Single Python script → single HTML file
- **No lock-in:** Uses standard formats, open-source libraries

## Why Not GitHub Issues/Projects?

Beads is local-first and git-committable. GitHub requires auth, has rate limits, doesn't work offline. This matches Beads' philosophy.

## Performance

- Tested with ~100 issues, feels responsive
- vis.js handles ~1000 nodes before slowing down
- No formal benchmarks yet
- Physics simulation stabilizes in 2-3 seconds

## Potential Improvements

If this were integrated into Beads:

1. **Port to Go** - Match Beads' language
2. **Vendor dependencies** - No CDN requirement
3. **Add tests** - Currently none
4. **Plugin system** - Allow custom themes/templates
5. **Performance testing** - Benchmark at scale
6. **Build system** - Handle large graphs better
7. **Export formats** - PNG, SVG, Mermaid diagrams

## Questions

- Is visualization in scope for Beads?
- Should this be integrated (`bd viz`) or stay external?
- Does embedding web UI (HTML/CSS/JS) make sense for a CLI tool?
- What's the max issue count Beads should handle?

## License

MIT License - Use freely, fork as needed

## Author

Matt Beane
Professor, UC Santa Barbara
matt.beane@ucsb.edu
