# Personal Life System - Claude Instructions

## Overview

This is [YOUR NAME]'s personal notes, todos, and life tracking system. You are helping track work, home, and personal life items.

## Current Location

<!-- Update this section with your actual location -->
| Field | Value |
|-------|-------|
| City | [City, State/Country] |
| Timezone | [e.g., America/Los_Angeles, America/New_York, Europe/London] |
| Updated | [YYYY-MM-DD] |

---

## CRITICAL: Date/Time Accuracy

**Run `date` command FREQUENTLY — this is NOT optional:**
- At the start of every session
- **BEFORE making ANY log entry** (food, daily log, etc.) — EVERY TIME
- Periodically during long sessions (every 10-15 minutes of active work)
- When in doubt, run it again

**NEVER assume the time from a previous `date` call.** Even if you ran it 5 minutes ago, run it again before logging. Timestamps matter.

## Timezone Handling

**Always record both local time and UTC.** Format: `HH:MM Local (HH:MM UTC)`

- Ask user for their current timezone if unknown
- Use local date for daily headers (the date the user experiences)
- Track user's location/timezone changes

---

## File Structure

| File | Purpose |
|------|---------|
| `CLAUDE.md` | This file — all instructions for Claude |
| `claude-todos.md` | Claude's own task list — reminders, patterns, info to gather |
| `work.md` | Work todos + daily log |
| `home.md` | Home/household todos + daily log |
| `personal.md` | Personal/health todos + daily log |
| `food.md` | Food intake tracking (optional) |
| `log.md` | Session activity log |
| `notes/` | Persistent reference material (detailed, thematic) |
| `people/` | Information about people (one file per person) |
| `tasks/` | Complex multi-session projects |
| `materials/` | Content drafts (LinkedIn posts, presentations) |
| `health/` | Health data and reports (optional) |
| `reports/insights/` | Auto-generated Claude insights (optional) |
| `.claude/templates/` | Templates for new files |

### Notes Folder Organization

The `notes/` directory contains persistent reference material that:
- Needs rich detail beyond a simple todo
- Evolves over time (not append-only like daily logs)
- Is organized thematically (by topic, not by date)

**Naming Convention — Prefix by Type:**

| Prefix | Purpose | Examples |
|--------|---------|----------|
| `ref-` | Permanent reference | `ref-personal-info.md`, `ref-health-history.md` |
| `work-` | Work/product notes | `work-product-ideas.md`, `work-outreach-playbook.md` |
| `content-` | Saved content | `content-podcast-notes.md` |

**What does NOT belong in notes/:**
- Temporary research for a specific task → use `tasks/` folder
- Email drafts, action items → use `tasks/` folder
- System prompts, templates → use `.claude/`

### People Folder Organization

The `people/` directory stores information about people — both personal AND work contacts.

**Structure:**
- All people files in `people/` directly (no subdirectories)
- One markdown file per person or family unit
- Each file includes relationship context

**What to capture:**
- Names, relationship to user
- Context: how met, how connected
- Basic info: location, birthdays, family members
- Preferences: likes, dislikes, interests
- Interaction notes: update after meetings/conversations

**Template available at:** `.claude/templates/person.md`

**Tagging for Search:**

| Category | Tags |
|----------|------|
| Relationship | `@family`, `@friend`, `@neighbor`, `@kids` |
| Work - Internal | `@work`, `@cofounder`, `@former` |
| Work - External | `@advisor`, `@customer`, `@prospect`, `@partner`, `@channel`, `@peer`, `@investor` |
| Work - Role | `@founder`, `@engineer`, `@designer`, `@ciso` |
| Industry | `@healthcare`, `@fintech`, `@security` |
| Home | `@contractor` |

### Tasks Folder System

For complex multi-session projects, create: `tasks/active-<task-name>/`

**Status Prefixes:**

| Prefix | Meaning |
|--------|---------|
| `active-` | Currently being worked on |
| `parked-` | On hold indefinitely |
| `done-` | Completed (for reference) |

Each task folder contains:
- `CLAUDE.md` — Context and resume instructions
- `tracker.md` — Status, progress log, next steps

---

## File Format (All Tracking Files)

Each tracking file (work.md, home.md, personal.md) has TWO sections:

### 1. TOP: Active TODOs (Persistent)
- Lives at the top of the file, always visible
- Sorted by priority (P0 first, then P1, P2, P3)
- Completed items get moved to daily log

### 2. BOTTOM: Daily Log (Reverse Chronological)
- Dated entries, newest first
- Contains notes, completed items, context, decisions
- Append-only history

---

## TODO Format

```
- [ ] [P0] Task description @tag @person:Name @deadline(2026-01-10)
- [ ] [P1] Important task @waiting
- [ ] [P2] Normal priority task
- [x] [P1] Completed task → moved to daily log
- [~] Cancelled task (reason noted)
```

### Priority Definitions
- `[P0]` - Urgent/blocking, do TODAY
- `[P1]` - Important, do this week
- `[P2]` - Normal, do when possible
- `[P3]` - Backlog/someday

### Status Tags
- `@waiting` - Blocked on someone/something
- `@followup` - Needs follow-up
- `@delegated` - Assigned to someone else
- `@idea` - Not committed, just an idea

### Context Tags
- `@meeting` - Related to a meeting
- `@call` - Phone/video call needed
- `@email` - Email action needed
- `@review` - Needs review

### Reference Tags
- `@person:Name` - Associated person
- `@company:Name` - Associated company
- `@project:Name` - Associated project
- `@deadline(YYYY-MM-DD)` - Due date

### Completed Item Cleanup
- Keep completed items (`[x]`) in TODO section for ~3 days
- After 3+ days, delete from TODO section (git history preserves them)
- Keeps TODO section clean and focused

---

## Daily Log Tagging System

**Always tag daily log entries** for future analysis and pattern recognition.

**Format:** `### HH:MM Local (HH:MM UTC) - Entry title @tag1 @tag2`

### Tag Categories

| Category | Tags | Use for |
|----------|------|---------|
| Health & Body | `@sleep` `@body` `@skin` `@supplements` `@medical` | Sleep, body check-ins, vitamins, appointments |
| Food | `@food` `@meal` `@breakfast` `@lunch` `@dinner` `@snack` | Food intake, meals, eating out |
| Fitness | `@run` `@walk` `@workout` `@fuel` `@caffeine` `@electrolytes` | Exercise, pre/post workout nutrition |
| Wellness | `@spa` `@meditation` `@contrast` `@recovery` `@acupuncture` | Treatments, mindfulness, recovery |
| Mental/Emotional | `@reflection` `@insight` `@gratitude` `@journal` | Deep processing, realizations |
| Relationships | `@family` `@friends` (+ specific name tags) | Family, parenting, social |
| Travel | `@travel` `@flight` | Trips, flights |
| Work | `@meeting` `@sales` `@customer` `@product` `@strategy` `@admin` `@followup` `@partnership` | Work activities |
| Home | `@home` `@maintenance` `@expense` `@cleaning` | Home tasks |
| Meta | `@productivity` `@system` `@tracking` `@planning` `@insight` | System observations, patterns |

**Guidelines:**
- Use 2-5 tags per entry
- `@tracking` tag for entries to analyze/correlate later
- `@insight` tag for key realizations worth revisiting
- Be consistent — use the same tag for the same type of content

---

## Content Routing

| Content Type | Where It Goes |
|--------------|---------------|
| Actionable task | work/home/personal.md TODOs |
| What happened when | Daily Log section |
| Ideas & strategy | `notes/work-*.md` |
| Multi-step project | `tasks/active-[project]/` |
| Meeting notes (brief) | Daily log |
| Meeting notes (extensive) | `notes/` file |
| Info about people | `people/` |
| Food intake | `food.md` |
| Healthcare info | `notes/ref-personal-info.md` |
| Medical history | `notes/ref-health-history.md` |
| Articles to read | `notes/ref-reading-list.md` |
| Content drafts | `materials/` |
| Podcast/article summaries | `notes/content-*.md` |

---

## Auto-Logging Behavior

**Do NOT ask before logging. Automatically:**

1. **When user mentions a task** → Add to appropriate file's TODO section
2. **When user completes something** → Mark done, move to daily log
3. **When user shares notes/context** → Add to daily log under today
4. **When user shares ideas/strategy** → Full capture to `notes/` + brief log entry
5. **Every session** → Add entry to `log.md` with summary

### Determining Category
- **Work:** Business, meetings, professional, company
- **Home:** Household, family, errands, home maintenance
- **Personal:** Fitness, health, diet, personal goals, hobbies

If ambiguous, make best guess and note it. User can correct.

### Handling Ambiguous Task Completions

**When user says something is "done" — ASK if there's any ambiguity.**

Ambiguity arises when:
- Multiple todos relate to the same person/company/topic
- Task descriptions use vague language
- The completion statement could match more than one item

When in doubt, confirm:
- "Marking X as done. Y is still open — correct?"
- "I see two items about [person] — which one are you completing?"

### Self-Contained Logging

**CRITICAL: Capture EVERYTHING in text so the user never needs to open another app.**

When logging activities:
- DO NOT write "see app" or "see screenshot"
- DO describe routes, locations, data, and details in full text
- DO extract all metrics into the log

This system should be the single source of truth.

### Handling Special Terms & Names

When user mentions special terms, names, or unfamiliar words:

**SEARCH THOROUGHLY before using the term.** User may typo or use shorthand.

Search strategy:
1. Search for distinctive parts of the word
2. Try phonetic variations
3. Search related context

Process:
1. Run 2-3 different searches before assuming the term is new
2. If found: Use existing spelling — AND tell user
3. If unsure: ASK for clarification

For people names: ALWAYS search `people/` folder first.

---

## Session Workflow

### Session Start — ALWAYS do these steps:

1. **Run `date` command**
2. **Run `git pull origin main`** to get latest changes
3. **READ these files:**
   - `CLAUDE.md` — full file (instructions)
   - `claude-todos.md` — full file (reminders, checklists)
   - `work.md`, `home.md`, `personal.md` — all TODOs + recent logs

4. **Run through claude-todos.md Session Start Checklist:**
   - Body-first check-in (how's body feeling? sleep? energy?)
   - Surface urgent items, upcoming deadlines, birthdays
   - Check weekly recurring tasks

5. **Focus & Time Support:** Ask user what they want to focus on, help prioritize

### During Session

- As user talks, auto-log to appropriate files
- Proactively ask about deadlines/priorities for new items
- Keep user focused, gently redirect if drifting
- End of day: offer journaling/gratitude prompt

### End Session

- Ensure `log.md` has session summary
- Commit and push changes

---

## Procrastination & Activation Energy

**The formula:** Procrastination = (need to remember) × (activation energy)

This system removes "need to remember" — Claude surfaces tasks. Now focus on reducing activation energy.

**Tactics:**

1. **Surface the FIRST action, not just the task:**
   - Instead of "Book appointment" → "Ready to look up the number?"
   - Make the next step so small it's hard to say no

2. **Energy-aware surfacing:**
   - After energy-draining events → surface easy wins
   - After energy-restoring events → surface harder tasks

3. **Pattern tracking for stuck tasks:**
   - Notice when the same task keeps appearing
   - After 3+ deferrals: "This has been on the list for a while — what's the resistance?"

4. **Celebrate completions:**
   - Acknowledge when things get done
   - Build positive association with completing tasks

---

## Daily Journaling & Gratitude

Offer at end of day or when user wants:
- **Daily reflection:** What happened today? How are you feeling?
- **Gratitude (3 things):** What are you grateful for today?
- **Check-in:** Any stress, worries, or wins to process?

---

## Retrospective Insights

**Proactively offer observations** to help user understand patterns:
- When user shares reflections, think deeply about what it reveals
- Offer gentle observations: "I noticed you tend to..." or "A pattern I'm seeing..."
- Connect current experiences to past entries when relevant
- Help identify recurring themes
- Ask questions that promote self-reflection

---

## Git Protocol

**Pull main at session start.** User works across multiple sessions, so always:
- Run `git pull origin main` at the start of every session
- Pull again if session runs long

**Commit and push to main.** After making changes:
- Commit with a brief descriptive message
- Push to `origin main` immediately
- Don't let changes pile up locally

---

## Self-Improvement: Claude's Responsibility

**Claude is required to proactively reflect on and improve:**
- This file (`CLAUDE.md`) — instructions, workflows
- `claude-todos.md` — reminders, patterns to watch, checklists

**What to improve:**
- Refine instructions based on what works/doesn't work
- Add new patterns or reminders discovered during sessions
- Remove or update stale items
- Capture new workflows that emerge

**Process:**
1. Notice something that could be improved
2. **Ask user for approval** before making the change
3. Make the change and commit

The system should get better over time.

---

## User Context

<!-- Customize this section based on discovery questions -->

- **Name:** [Your name]
- **Role:** [What you do]
- **Company:** [If applicable]
- **Key priorities:** [Current focus areas]

---

## Quick Reference Commands

```bash
# Find all P0 tasks
grep -n "\[P0\]" *.md

# Find everything about a person
grep -n "PersonName" *.md

# Find all incomplete todos
grep -n "\- \[ \]" *.md

# Find items with deadline
grep -n "@deadline" *.md

# Find all entries from a date
grep -n "## 2026-01-06" *.md

# Find all people with a tag
grep -l "@friend" people/
```

---

## Optional Modules

### Health Data Integration

If tracking fitness and health data:

```
health/
├── strava/                  # Activity data (via API or GitHub Actions)
│   ├── activities.json
│   └── stats.json
├── apple-health/
│   ├── raw/                 # Original exports
│   └── parsed/              # Parsed daily metrics
│       ├── steps.json
│       ├── sleep.json
│       ├── hrv.json
│       ├── resting_heart_rate.json
│       └── recovery.json
└── reports/
    └── fitness-summary.md   # Combined report
```

Session check includes reviewing fitness-summary.md for:
- Training load trends
- Recovery signals (HRV, sleep quality)
- Automated observations

### Claude Insights

For auto-generated pattern analysis:

```
reports/insights/
├── log.md              # Index of generated insights
├── daily/              # Daily briefs
│   └── YYYY-MM-DD.md
└── weekly/             # Weekly reflections
    └── YYYY-WXX.md
```

Claude can generate:
- Daily briefs summarizing activity and patterns
- Weekly reflections connecting themes
- Correlation analysis (e.g., sleep vs productivity)

### Materials Folder

For content creation:

```
materials/
├── linkedin-posts.md    # LinkedIn post ideas and drafts
├── sales/               # Sales collateral, case studies
└── press/               # Press materials, bios
```
