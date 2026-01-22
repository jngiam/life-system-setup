# Life System Setup

A Claude Code plugin that helps you set up a personal life operating system for tracking work, personal, and home tasks across sessions.

## What It Does

This skill guides you through creating a persistent personal tracking system using markdown files and git. Since Claude Code conversation history doesn't persist between sessions, this system uses files to maintain continuity.

**Features:**
- Track work, personal, and home tasks with priorities (P0-P3)
- Daily logging with a comprehensive tagging system
- People tracking (contacts, relationships, interactions)
- Multi-session task management for complex projects
- Auto-logging behavior (Claude captures without asking)
- Session workflows with check-ins and reminders
- Git-based sync for access from web, mobile, or desktop

## Installation

1. **Add the plugin marketplace:**
   ```
   /plugin marketplace add jngiam/life-system-setup
   ```

2. **Install the plugin:**
   ```
   /plugin install life-system-setup@life-system-setup
   ```

## Usage

1. Create a new directory for your life system (or use an existing empty git repo):
   ```bash
   mkdir ~/personal && cd ~/personal && git init
   ```

2. Open Claude Code in that directory

3. Run the skill:
   ```
   /life-system-setup
   ```

4. Answer the discovery questions about:
   - What areas you want to track (work, personal, home)
   - Your work context and role
   - Important people in your life
   - Your timezone

5. The skill will create:
   - `CLAUDE.md` — The brain: all instructions for Claude
   - `claude-todos.md` — Claude's reminders and checklists
   - `work.md`, `home.md`, `personal.md` — Tracking files
   - `people/` — Directory for contact information
   - `tasks/` — Directory for complex multi-session projects
   - `notes/` — Directory for reference material

6. **Recommended:** Push to a private GitHub repo for access from anywhere:
   ```bash
   git remote add origin git@github.com:USERNAME/personal.git
   git push -u origin main
   ```

## File Structure

```
your-repo/
├── CLAUDE.md                 # Instructions for Claude (the brain)
├── claude-todos.md           # Claude's reminders, patterns, checklists
├── work.md                   # Work todos + daily log
├── home.md                   # Home todos + daily log
├── personal.md               # Personal todos + daily log
├── food.md                   # Food tracking (optional)
├── log.md                    # Session activity log
├── notes/                    # Reference material
│   ├── ref-personal-info.md
│   └── work-product-ideas.md
├── people/                   # One file per person
├── tasks/                    # Complex projects
│   ├── active-*/
│   ├── parked-*/
│   └── done-*/
├── materials/                # Content drafts (optional)
├── health/                   # Health data (optional)
└── .claude/templates/        # Templates for new files
```

## Key Concepts

### TODO Format
```
- [ ] [P0] Urgent task @deadline(2026-01-15)
- [ ] [P1] Important task @person:Name
- [ ] [P2] Normal task @waiting
- [x] Completed task
```

### Daily Log Tagging
```
### 14:30 PST (22:30 UTC) - Meeting with team @meeting @work
```

Tags: `@sleep`, `@food`, `@run`, `@meditation`, `@meeting`, `@reflection`, `@insight`, and many more.

### Session Workflow
Each session, Claude will:
1. Pull latest changes
2. Read CLAUDE.md and claude-todos.md
3. Check in on how you're feeling
4. Surface urgent items and deadlines
5. Help you focus on priorities

## Why This System Works

1. **Persistence** — Files + git = nothing lost between sessions
2. **Claude remembers** — claude-todos.md lets Claude maintain its own reminders
3. **Auto-logging** — Less friction, more capture
4. **Git sync** — Access from web, mobile, or desktop Claude Code
5. **Self-improving** — Claude updates the system as patterns emerge

## License

MIT
