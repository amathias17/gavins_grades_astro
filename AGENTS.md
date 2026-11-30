# Repository Guidelines

## Project Structure & Data
- Astro 5 + Tailwind 4.1 (@tailwindcss/vite); layout in src/layouts/BaseLayout.astro imports src/styles/global.css and retro neon-green/black theme.
- Pages: src/pages/index.astro (A-grade payout dashboard), src/pages/classes/[classId].astro (per-class plan and assignment log), src/pages/calculator.astro (dashboard-style calculator), src/pages/stats.astro (grade history stats), src/pages/anime.astro (Dragon Ball Z proof-of-concept); legacy prototypes in src/pages/new.astro and src/pages/old.astro.
- Layout lab lives at src/pages/lab.astro for dev-only visual experiments and is not linked in navigation.
- Class pages read scraped assignment data from scraper/detailed-grades.json at build time when available, matching by normalized class name first and using period only when exactly one class exists in both feeds for that period. Canonical class links use class_id or a period/name slug from src/utils/classRoutes.ts when periods are duplicated.
- Components in src/components/ (CurrentGrades.astro, GradeCalculator.astro, etc.); utilities in src/utils/gradeCalculator.ts; data in src/data/grades.json and src/data/missing_assignments.json (class_id may be absent; use period). Encoding artifacts exist; do not "clean" without source confirmation.
- The standalone /calculator page shows the grade impact calculation breakdown; class plans do not embed the calculator.
- Class assignments treat past-due pending items as missing, display 0/total, and include them in calculator totals.
- Assignment score display shows 0/total when max points are known, even if the status is pending.
- Assignment log no longer uses simulate checkboxes; clicking an assignment opens an impact modal with a 100% projection using class points.
- Missing.Quests items on the home page open a modal with a 100% score impact estimate that uses scraped class points when available.
- Prototype page src/pages/new.astro now renders missing assignments data for visual review.
- Missing.Quests modal includes aria-describedby, focus handling, and basic focus trap for accessibility.
- Missing assignment dates strip "(Q2)" suffix on display; scraper normalizes missing assignment due_date to drop quarter tags.
- BaseLayout enables Astro view transitions with ClientRouter in the page head.
- CurrentGrades missing quests card shows a dynamic Missing.Quests count sourced from missing_assignments.json.
- Homepage is a positive, mobile-first points quest: it shows current marking-period points, level progress, milestone distance, point bonuses, and incomplete assignments as opportunities.
- Homepage milestone progress follows the next badge unlock threshold using the same shared calculation for raw and protected points; names of locked badges stay hidden in dashboard text and accessible labels until unlocked, and the final collection-complete state is generic.
- Homepage rounds only the displayed quest total, milestone distance, and visible milestone labels to whole points; calculations, thresholds, progress percentages, and ARIA values retain precise numbers.
- Homepage points are derived from scraper assignments and grades by src/utils/points.ts; missing work never triggers a red alarm or subtracts points. Calculator, class-grade rules, and scraper behavior remain unchanged.
- Protected quest progress is stored in src/data/points_progress.json by successful enhanced scraper runs. Within a school year and marking period, the displayed quest total is monotonic (the highest observed raw total); the ledger resets for a new period or school year. Current assignment breakdown rows remain factual even when protected progress is higher.
- Protected quest progress stores the highest persistent assignment-plus-full-credit base; the current A-grade bonus is recalculated from current grades and may rise or fall by 10 points per qualifying class. New ledger entries use maxPersistentPoints; legacy maxTotalPoints entries are read defensively.
- Homepage shows the current DBZ power-level badge, while /badges provides the eleven-badge collection in this order: Yamcha, Piccolo, Gohan, Vegeta, Goku, Gogeta, Frieza, Broly, Goku Ultra Instinct, Beerus, and Jiren. Frieza unlocks at 1,750 points; Broly precedes Goku Ultra Instinct. Unlock milestones run through 4,000 points. Local thresholds and protected quest-point state remain authoritative. Badge artwork and character metadata are hydrated at build time through src/utils/dragonBallApi.ts from the Dragon Ball API; API failures render the existing placeholder, and local public/badges images are not required. Badge artwork uses uniform 4:5 portrait framing with a consistent top-weighted zoomed crop so character faces remain visible. /badges also displays dynamic collected and remaining badge counts with collection progress derived from unlocked badge state.
- Broly's badge uses Dragon Ball API character ID 68; API character ID 6 is Zarbon and must not be used for Broly.
- Homepage current badge panel uses the compact badge card with an OPEN BADGE ROOM link and a keyboard-accessible full-card link to /badges. Locked Badge Room cards conceal character names, initials, final labels, and API artwork behind a CSS mystery silhouette until unlocked; they expose only level, lock state, and points required.
- The homepage compact power-level badge uses the dashboard's Orbitron hierarchy for its fighter name and numeric stats; Badge Room cards retain their own typography.
- Unlocked Badge Room cards also show Dragon Ball API Affiliation, Base KI, and Total KI stats; locked cards omit these stats. Badge artwork is visible by default on first render, with the existing placeholder retained for image failures, and the homepage current badge card has extra heading-to-card spacing.
- Unlocked Badge Room cards link to static `/badges/{badgeId}` fighter dossiers with curated biographies and facts plus Dragon Ball API transformation records and artwork. Only currently unlocked dossier routes are generated; locked badge routes remain unavailable.
- Homepage DATA UPDATED now appears directly below the points encouragement line; the current badge card no longer displays CURRENT BADGE, and its panel no longer displays CURRENT CHARACTER while retaining an accessible section label.
- Homepage marking-period card shows DATA UPDATED using the newest valid grade or detailed-assignment source timestamp, formatted in Eastern Time; the protected quest ledger timestamp is not used as the data freshness indicator.
- Points reconciliation treats src/data/missing_assignments.json as authoritative: matching records override scraper status to OPEN with 0 earned points, and valid current-period feed-only records appear as opportunities.
- Points opportunities distinguish confirmed MISSING work from NOT GRADED work; the dashboard previews five sorted opportunities and provides an accessible full-list dialog when more exist.
- Points dashboard totals distinguish confirmed missing points as READY TO EARN from ungraded points as AWAITING GRADES; availablePoints remains the full-period denominator for completion calculations.
- Homepage uses a softer dark study-room treatment: muted charcoal, sage, and warm sand accents, gentle rounded grouping, restrained shadows, and all-caps labels. It retains Orbitron/DM Mono, with at least 3rem of mobile top breathing room plus the iOS safe-area inset.
- Homepage keeps the live marking-period card and an accessible HOW POINTS WORK modal explaining assignment points, bonuses, milestones, and opportunity missions; the pre-points payout homepage is backed up under backups/homepage-payout/.
- Homepage also provides a VIEW ASSIGNMENT BREAKDOWN modal with all valid current-period assignments grouped by class, earned/possible points, completed/open status, and a separate bonus reconciliation summary.
- Assignment breakdown uses reconciled PointAssignment statuses server-rendered as COMPLETED, MISSING, or NOT GRADED; its summary separates assignment points, period possible, ready-to-earn, awaiting-grade, bonuses, and total earned points.
- ALL OPPORTUNITIES uses responsive cards with wrapping assignment/class/date metadata and visually separated status and point values, including distinct missing and not-graded accents.
- Marking-period card omits the LIVE CALENDAR badge, hides redundant active-period checkpoint reminders, keeps contextual school-day reminders, and uses more generous responsive spacing.
- Homepage includes a generously spaced live school-day marking-period card for the 2026-2027 secondary calendar, showing the current period, school days remaining, end date, and progress while excluding supplied inservice closures.
- The marking-period card also shows school-day-aware reminders for school starts, closures, weekend mode, special schedules, and the next marking-period checkpoint.
- School-year calendar facts live in src/data/school_calendar.json; src/utils/schoolCalendar.ts contains the reusable date calculations and reminder logic.
- Payout calculation lives in src/utils/payout.ts; scraper and grade ingestion remain unchanged.
- Phase 2 points homepage: PayoutDashboard now renders the positive points quest UI from src/utils/points.ts. Phase 3 cleanup of remaining legacy payout references is intentionally deferred until phase confirmation.
- Homepage includes a GRADE RECOVERY QUEST below points opportunities. src/utils/gradeRecovery.ts reconciles grades.json, authoritative missing_assignments.json, and scraped assignment totals, deduplicating assignment keys and projecting 100% completion without changing points or protected progress behavior. Cards sort by recoverable points and link to /classes/{period}; incomplete data shows DATA NEEDED.
- The dedicated /grades Grade Room shows only active classes, matched by normalized class name and period between grades.json and scraper/detailed-grades.json; active classes remain visible when their grade is blank. It uses a responsive card grid with grade-colored marks, counts filtered classes, preserves canonical class-plan links, and is the homepage VIEW CURRENT GRADES target; /history remains the grade trend page.
- Active routes retain the original retro neon-green and black visual theme. Keep anime, lab, and legacy prototypes outside active-page styling changes.
- Grade recovery summary metrics use explicit value/label wrappers in a two-row responsive intro so the heading stays full-width and cards remain below the metrics without mobile compression or horizontal overflow.
- Recovery summary metric groups center their values and labels above the class recovery cards at all responsive widths.
- Recovery metrics use a centered, tighter band with readable labels and reduced summary-to-card whitespace.
- Class-detail assignment rows reconcile normalized class, assignment, and due-date matches from missing_assignments.json, overriding confirmed missing work to MISSING with 0/total points while preserving other scraped statuses.
- Tests: Playwright E2E in tests/e2e/; reports under playwright-report/ and test-results/. Docs in docs/ and DELIVERABLES.md. Scraper scripts in scraper/ (Skyward login/data fetch). Build/test artifacts, debug screenshots, and temp outputs are not tracked (dist/, playwright-report/, test-results/, debug images/html).
- Scraper updates: scraper/enhanced-scraper.cjs now clicks sf_expander, exhausts all "Next" pagination links (moreAssignmentsEvents_*) per class, detects the active quarter from Skyward's highlighted grade cell, filters tagged assignments to that quarter, opens showAssignmentInfo dialogs, and pulls Points Earned/Total Points/Due Date via document XPaths with dialog DOM fallbacks before closing via sf_DialogClose. If Skyward has not highlighted a quarter, assignments are retained instead of silently discarded and the extracted grade is preserved as current_grade. Date fields are normalized to drop numeric-only or label-only values. Runtime sped up with headless launch, no slowMo, shorter waits, and dialog-visible/hidden waits instead of fixed sleeps. Output remains detailed-grades.json (per class with assignment weights/points) plus raw. Graded assignments cache to scraper/detailed-grades-cache.json (gitignored) to skip re-scraping; "* out of x" are kept as 0/out-of-X and left uncached until graded; raw output now includes class names plus due dates; organized output omits classes with no assignments. ClassId mapping now also uses assignment row group-child/group-parent attributes with classDesc lookups to restore className/period/teacher after expansion.
- Scraper supports SKYWARD_MAX_ASSIGNMENTS to cap assignment detail scraping for quick checks.
- GitHub Actions grade scraping schedules both UTC candidates for 7:00 AM, 3:00 PM, and 8:00 PM Eastern. A timezone-aware gate permits only the current EST/EDT candidate, logs the trigger and decision, and lets manual runs proceed; GitHub scheduling can still delay execution.
- The scraper uses a local-only row metadata fingerprint cache for unchanged graded and ungraded assignments, prunes removed entries, and supports SKYWARD_FORCE_REFRESH=1 to reopen every eligible detail dialog. It logs metadata rows scanned, cache hits, dialogs opened, and pruned entries.
- GitHub Actions restores scraper/detailed-grades-cache.json before scraping with a repository-scoped run-specific cache key and stable restore prefix, then saves it only after a successful scraper run; the cache remains gitignored and is never committed.
- Assignment detail scraping scopes score parsing to the visible Skyward dialog, validates current-row score markers before using cached grades, and keeps explicit '* out of X' rows ungraded while preserving numeric zero grades.
- Enhanced scraper passes the detected active quarter into browser-side missing-assignment extraction so valid rows are not lost to an uncaptured Node variable.
- Enhanced scraper detail collection uses authenticated `sff.request()` with `SKYWARD_CONCURRENCY` (default 5), bounded retries, `data-eid` cache fingerprinting, and sequential UI fallbacks; unresolved details stop the run before generated files or cache are written.
- Enhanced scraper validates every existing grade output before writing, aborts with the file path when JSON is malformed, writes JSON through a same-directory temporary file followed by rename, and uses an exclusive local lock. The GitHub Actions scraper workflow serializes runs so concurrent jobs cannot write the same tracked data files.
- Assignment UI fallback closes controls only inside the visible detail dialog, uses Escape only while it remains visible, logs dialog lifecycle, and aborts immediately if the gradebook page/context closes.
- Assignment UI fallback retries a link once when no dialog appears, then leaves the assignment unresolved and aborts without output writes if the dialog still does not open.
- Scraper outputs omit assignDate and normalize dueDate to MM/DD/YYYY format.
- Scraper fix (12/21/2025): extractAssignmentDetails now clicks assignments by unique data attributes (data-aid, data-gid) instead of DOM index to prevent mis-matching after pagination. organizeByClass groups by classId first, correctly separating 9 classes instead of lumping all into one. classIdMap now also attempts assignment row group-child/group-parent mapping with classDesc fallbacks; classId may still be used as a last resort if no mapping is available. See issue gavins_grades_astro-orf.

## Build, Test, and Development
- Grade scraping Actions uses ubuntu-24.04 to keep browser installation compatible with Playwright 1.57; avoid ubuntu-latest until Playwright supports the newer runner OS.
- npm install - install deps (Astro, Tailwind, Playwright).
- npm run dev - start dev server at http://localhost:4321.
- npm run build - production build; also type-checks.
- npm run preview - serve the built site locally.
- npx playwright test - run all E2E tests; add --headed or --ui as needed.
- npx playwright test tests/e2e/scraperAssignmentDetails.spec.ts --config=playwright.scraper.config.ts - run scraper browser tests without starting the Astro dev server.

## Coding Style & UX
- TypeScript + ESM; avoid any. Reuse BaseLayout, design tokens, and getGradeColor helpers; keep the current rounded charcoal/sage/sand study-room treatment on active pages. Prefer small incremental edits (apply_patch); stay ASCII unless the file already uses other characters.
- Assignments log table uses a mobile card layout at small breakpoints for readability; Category column removed.
- Assignments log percentage display rounds to whole numbers.
- Shared active-page navigation lives in src/components/PrimaryNav.astro and is rendered by BaseLayout with Home, Grade Room, and Badge Room. Stats Room and Calculator remain off the navigation until their UI refresh is complete. It maps class plans to Grade Room and badge dossiers to Badge Room; legacy Header.astro is not active-page navigation.

## Testing Guidance
- Playwright is primary; add/adjust E2E when behavior changes. Place specs in tests/e2e/ and favor stable, accessible selectors. Build (npm run build) should pass before delivery; run targeted tests during iteration.

## Commit & PR Guidelines
- Commits: short, imperative summaries (e.g., "Add calculator dashboard test coverage").
- PRs: describe scope, tests run, and UI changes (include screenshots for UI tweaks); link issues when applicable.

## Security & Configuration
- Secrets must be supplied through environment variables or GitHub Actions Secrets; the scraper launcher contains no credentials. Never commit or log secrets. Treat data files as sensitive student info.

## Working Agreement
- Any change (add/remove/update feature, data, tooling, or process) must be reflected in this file and memory.md immediately; remove entries when features are removed.
- No extra permission needed to edit/add/remove files or run necessary commands (respect safety constraints). Keep entries concise and ASCII unless existing content differs.

## Tooling Directives
- Required tool order (use ALL MCPs sequentially; explicitly state what you learned from each):
- sequential-thinking: produce phases + acceptance criteria + "definition of done". Allow only 3-5 thoughts at a time.
- context7 + octocode: inspect repo structure, existing scraper/auth/session code, models (Course/Assignment/Category), caching/storage, and where calculator reads assignment data.
- astrodocs: confirm best practices for server-side data fetching/scraping patterns in Astro and where this logic should live.
- deepwiki: map grade domain rules that affect correctness (points vs %, weighting, dropped/exempt/missing, extra credit, rounding).
- playwright: open real class pages and identify where assignment data lives (network requests, GraphQL/REST responses, or DOM). Capture evidence: endpoints (paths only), response shapes, and robust selectors.
- If any required MCP is unavailable in the current environment, note it explicitly, skip that step, and proceed with the closest local alternative (repo files, tests, or documented assumptions).

## Issue Tracking with bd (beads)

**IMPORTANT**: This project uses **bd (beads)** for ALL issue tracking. Do NOT use markdown TODOs, task lists, or other tracking methods.

### Why bd?

- Dependency-aware: Track blockers and relationships between issues
- Git-friendly: Auto-syncs to JSONL for version control
- Agent-optimized: JSON output, ready work detection, discovered-from links
- Prevents duplicate tracking systems and confusion

### Quick Start

**Check for ready work:**
```bash
bd ready --json
```

**Create new issues:**
```bash
bd create "Issue title" -t bug|feature|task -p 0-4 --json
bd create "Issue title" -p 1 --deps discovered-from:bd-123 --json
bd create "Subtask" --parent <epic-id> --json  # Hierarchical subtask (gets ID like epic-id.1)
```

**Claim and update:**
```bash
bd update bd-42 --status in_progress --json
bd update bd-42 --priority 1 --json
```

**Complete work:**
```bash
bd close bd-42 --reason "Completed" --json
```

### Issue Types

- `bug` - Something broken
- `feature` - New functionality
- `task` - Work item (tests, docs, refactoring)
- `epic` - Large feature with subtasks
- `chore` - Maintenance (dependencies, tooling)

### Priorities

- `0` - Critical (security, data loss, broken builds)
- `1` - High (major features, important bugs)
- `2` - Medium (default, nice-to-have)
- `3` - Low (polish, optimization)
- `4` - Backlog (future ideas)

### Workflow for AI Agents

1. **Check ready work**: `bd ready` shows unblocked issues
2. **Claim your task**: `bd update <id> --status in_progress`
3. **Work on it**: Implement, test, document
4. **Discover new work?** Create linked issue:
   - `bd create "Found bug" -p 1 --deps discovered-from:<parent-id>`
5. **Complete**: `bd close <id> --reason "Done"`
6. **Commit together**: Always commit the `.beads/issues.jsonl` file together with the code changes so issue state stays in sync with code state

### Auto-Sync

bd automatically syncs with git:
- Exports to `.beads/issues.jsonl` after changes (5s debounce)
- Imports from JSONL when newer (e.g., after `git pull`)
- No manual export/import needed!

### GitHub Copilot Integration

If using GitHub Copilot, also create `.github/copilot-instructions.md` for automatic instruction loading.
Run `bd onboard` to get the content, or see step 2 of the onboard instructions.

### MCP Server (Recommended)

If using Claude or MCP-compatible clients, install the beads MCP server:

```bash
pip install beads-mcp
```

Add to MCP config (e.g., `~/.config/claude/config.json`):
```json
{
  "beads": {
    "command": "beads-mcp",
    "args": []
  }
}
```

Then use `mcp__beads__*` functions instead of CLI commands.

### Managing AI-Generated Planning Documents

AI assistants often create planning and design documents during development:
- PLAN.md, IMPLEMENTATION.md, ARCHITECTURE.md
- DESIGN.md, CODEBASE_SUMMARY.md, INTEGRATION_PLAN.md
- TESTING_GUIDE.md, TECHNICAL_DESIGN.md, and similar files

**Best Practice: Use a dedicated directory for these ephemeral files**

**Recommended approach:**
- Create a `history/` directory in the project root
- Store ALL AI-generated planning/design docs in `history/`
- Keep the repository root clean and focused on permanent project files
- Only access `history/` when explicitly asked to review past planning

**Example .gitignore entry (optional):**
```
# AI planning documents (ephemeral)
history/
```

**Benefits:**
- Clean repository root
- Clear separation between ephemeral and permanent documentation
- Easy to exclude from version control if desired
- Preserves planning history for archeological research
- Reduces noise when browsing the project

### CLI Help

Run `bd <command> --help` to see all available flags for any command.
For example: `bd create --help` shows `--parent`, `--deps`, `--assignee`, etc.

### Important Rules

- Use bd for ALL task tracking
- Always use `--json` flag for programmatic use
- Link discovered work with `discovered-from` dependencies
- Check `bd ready` before asking "what should I work on?"
- Store AI planning docs in `history/` directory
- Run `bd <cmd> --help` to discover available flags
- Do NOT create markdown TODO lists
- Do NOT use external issue trackers
- Do NOT duplicate tracking systems
- Do NOT clutter repo root with planning documents

For more details, see README.md and QUICKSTART.md.

## Claude Code Best Practices (summary)
- Maintain Agents.md and memory.md as live context; keep concise actionable notes and update after changes.
- Gather targeted context before coding: use rg/ls to map files, read nearby relevant files, avoid over-fetching.
- Plan multi-step work when non-trivial; keep the plan updated; prefer small, incremental edits (apply_patch) to stay safe.
- Use fast local tools first; avoid destructive commands; protect secrets/data; adhere to existing style/theme and retro UI patterns.
- Validate changes with focused builds/tests for touched areas; add or adjust tests when behavior changes; report results clearly.
- Communicate succinctly: state assumptions, questions, and next steps; reflect state changes here immediately.

## Landing the Plane (Session Completion)

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **PUSH TO REMOTE** - This is MANDATORY:
   ```bash
   git pull --rebase
   bd sync
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session

**CRITICAL RULES:**
- Work is NOT complete until `git push` succeeds
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds

