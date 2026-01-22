---
name: life-system-setup
description: Set up a personal life operating system for tracking work, personal, and home tasks across Claude Code sessions. Use when someone wants to create a persistent notes/tracking system with markdown files and git.
disable-model-invocation: true
---

# Life Operating System Setup

Set up a persistent personal tracking system that works across Claude Code sessions. Uses markdown files + git to maintain continuity since conversation history doesn't persist.

## Setup Workflow

### Phase 1: Environment Check

**Check the git situation first:**

```bash
git status 2>/dev/null && pwd
```

**Decision tree:**
- **In a git repo with other code/projects:** Suggest creating a NEW dedicated repo (e.g., `~/personal` or `~/life-os`). This system works best standalone.
- **In an empty git repo:** Perfect, proceed with setup.
- **Not in a git repo:** Help create one: `git init`

### Phase 2: Discovery Questions

Ask the user these questions to customize the system:

1. **What areas do you want to track?**
   - Work (projects, meetings, tasks)
   - Personal (health, fitness, goals)
   - Home (household, family, errands)
   - All of the above?

2. **What's your work context?**
   - What do you do? (job, company, role)
   - Any key projects or priorities?
   - Who are important colleagues?

3. **Who are the important people in your life?**
   - Family members (spouse, kids, parents)
   - Close friends
   - Key work colleagues

4. **What's your current timezone?**
   - Where are you located?
   - Any upcoming travel or location changes?

5. **Do you have existing systems?**
   - Any current tools or methods you use?
   - Things that work well to keep?
   - Pain points to solve?

### Phase 3: Create File Structure

Create the following directories and files:

```bash
# Core directories
mkdir -p .claude/templates
mkdir -p notes
mkdir -p people
mkdir -p tasks

# Optional directories (based on user needs)
mkdir -p health/reports
mkdir -p materials
mkdir -p reports/insights
```

**Core files to create:**
- `CLAUDE.md` — Copy from [templates/CLAUDE.md](templates/CLAUDE.md) and customize
- `claude-todos.md` — Copy from [templates/claude-todos.md](templates/claude-todos.md)
- `work.md` — Main work tracking file
- `home.md` — Home/household tracking
- `personal.md` — Personal/health tracking
- `food.md` — Food intake tracking (optional)
- `log.md` — Session activity log
- `.gitignore` — Standard ignores

**Template files:**
- `.claude/templates/person.md` — Copy from [templates/person.md](templates/person.md)
- `.claude/templates/task-CLAUDE.md` — Copy from [templates/task-CLAUDE.md](templates/task-CLAUDE.md)
- `.claude/templates/task-tracker.md` — Copy from [templates/task-tracker.md](templates/task-tracker.md)

### Phase 4: Customize CLAUDE.md

After copying the template, fill in these placeholder fields based on discovery answers:

**Required placeholders to fill:**

| Placeholder | Location | Replace with |
|-------------|----------|--------------|
| `[YOUR NAME]` | Overview section | User's name |
| `[City, State/Country]` | Current Location table | User's city |
| `[e.g., America/Los_Angeles]` | Current Location table | User's timezone |
| `[YYYY-MM-DD]` | Current Location table | Today's date |
| `[Your name]` | User Context section | User's name |
| `[What you do]` | User Context section | Job title / role |
| `[If applicable]` | User Context section | Company name (or remove line) |
| `[Current focus areas]` | User Context section | Key priorities |

**Additional customizations:**

1. **File Structure table:** Remove unused sections (e.g., health/ if not tracking)
2. **Tags:** Adjust tag categories based on what user wants to track
3. **Session workflow:** Adjust check-ins based on user's priorities
4. **People tags:** Add industry-specific tags if needed

### Phase 5: Initialize Tracking Files

Create starter content for each tracking file:

**work.md / home.md / personal.md structure:**
```markdown
# [Area] Tracking

## Active TODOs

(No items yet)

---

# Daily Log

## YYYY-MM-DD (Day)

### HH:MM Local (HH:MM UTC) - System initialized
- Set up life tracking system
```

### Phase 6: Create People Files

Based on discovery answers, create initial people files:

```bash
# For each person mentioned
touch people/firstname-lastname.md
```

Use the person template and fill in known information.

### Phase 7: Git Setup & GitHub Remote

```bash
# Create .gitignore
cat > .gitignore << 'EOF'
# Backups
*.bak
*~

# Temporary files
tmp/
*.tmp

# Sensitive files (add as needed)
# credentials.json
# .env

# OS files
.DS_Store
Thumbs.db
EOF

# Initial commit
git add -A
git commit -m "Initialize life operating system"
```

**Strongly recommend setting up a GitHub remote:**

GitHub enables access from Claude Code on **web and mobile**, not just desktop. This means you can:
- Check todos and log entries from your phone
- Add quick notes while away from your computer
- Review and update from anywhere

```bash
# Create a PRIVATE repo on GitHub first, then:
git remote add origin git@github.com:USERNAME/personal.git
git branch -M main
git push -u origin main
```

**Privacy note:** Use a **private repository** — this contains personal information. GitHub private repos are free.

### Phase 8: Test the System

Demonstrate the workflow:

1. Run `date` to show timestamp accuracy
2. Add a test todo to one of the tracking files
3. Log an entry in the daily log
4. Show how to search: `grep -n "\- \[ \]" *.md`
5. Commit the test changes

## Key Principles

- **Auto-log without asking** — Less friction, more capture
- **Prefer large files over many small ones** — Easier to search and maintain
- **Reverse chronological for logs** — Newest first
- **Prioritized for TODOs** — P0 at top
- **Run `date` frequently** — Timestamps matter
- **Pull at session start, push after changes** — Git keeps everything synced
- **CLAUDE.md is the brain** — All instructions live there

## Templates

All templates are in the [templates/](templates/) folder:

| Template | Purpose |
|----------|---------|
| [CLAUDE.md](templates/CLAUDE.md) | Main instructions file (the brain) |
| [claude-todos.md](templates/claude-todos.md) | Claude's reminders and checklists |
| [person.md](templates/person.md) | Template for people files |
| [task-CLAUDE.md](templates/task-CLAUDE.md) | Task context template |
| [task-tracker.md](templates/task-tracker.md) | Task progress tracker |
