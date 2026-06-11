# Taskie

A polished Trello-like task manager for Expedia Group employees. Built in vanilla HTML5/CSS/JS as a single-file app to showcase Claude Code's rapid development capabilities.

**Status:** ⭐ Ready to use  
**Demo:** Open `taskie.html` in your browser  
**Storage:** All data saves locally (localStorage — no database required)

---

## Quick Start

1. **Open the app:** Double-click `taskie.html` or open it in your browser
2. **See sample tasks:** Claude Code onboarding flow pre-loaded
3. **Drag cards between columns** to move tasks through your workflow
4. **Click a card** to edit details, add labels, set due dates, create checklists
5. **Toggle views** between Cards (Kanban) and List
6. **Filter by labels, dates, or starred tasks** from the left sidebar
7. **Switch themes** with the light/dark toggle (top-right)

Everything syncs to your browser's localStorage instantly.

---

## Features

### Board & List Views
- **Kanban board** (default): 5 columns (Backlog → To Do → In Progress → Review → Done)
- **List view**: Flat rows grouped by status with checkboxes
- **Drag-and-drop**: Move cards between columns with native HTML5 drag-and-drop
- **Toggle view**: Switch between cards and list with one click

### Card Details
Click any card to open a modal where you can:
- Edit **title** and **description**
- Set **status** (which column it lives in)
- Pick a **due date**
- Select **labels**: Dev, EG, Onboard, or Skills (color-coded)
- Build a **checklist** with progress tracking
- **Star** important tasks for quick access

### Filtering & Search
- **Label filters** in sidebar (Dev, EG, Onboard, Skills)
- **Due-date buckets** (Overdue, Today, This week)
- **Starred section** to pin important tasks
- **Search bar** filters cards by title in real time

### Themes
- **Dark mode** (default): Spotify-inspired with Expedia Yellow accent
- **Light mode**: Clean, minimal aesthetic
- Preference saved to localStorage

### Adding Tasks
- Click **"+ Add task"** at the bottom of any column
- Or click the search bar and use the global add button
- Pre-fill status, labels, description, and checklist items

---

## Sample Tasks

Taskie comes with 9 pre-loaded tasks mimicking a Claude Code beginner's first workflow:

**Done** (3 tasks)
- Install Claude Code
- Create a Project Folder
- Open Claude Code

**In Progress** (1 task)
- Vibe-Code a simple Web App (with checklist tracking)

**To Do** (3 tasks)
- Set-up project folder
- Connect to MCPs
- Install Skills

**Backlog** (2 tasks)
- Additional setup variations

Each task includes labels, descriptions, due dates, and checklist items to showcase all features.

---

## Keyboard & Interaction

- **Click a card** → Open edit modal
- **Drag a card** → Move to a different column
- **Click a label** in sidebar → Filter by that label
- **Type in search** → Real-time filter
- **☀️ / 🌙 button** → Toggle light/dark theme
- **Cards / List button** → Switch view
- **⭐ button on card** → Star/unstar for quick access

---

## Storage & Persistence

All data is stored in your browser's **localStorage**:
- Tasks (title, description, status, labels, due dates, checklists, starred state)
- Theme preference (light or dark)
- Search state is not persisted (fresh on page reload)

**No server, no database, no login required.** Clearing your browser's cache will reset Taskie to the sample tasks.

---

## Technical Details

- **Single file:** `taskie.html` (1177 lines)
- **No dependencies:** Pure HTML5, CSS3, and vanilla JavaScript
- **CSS features:** Custom properties, CSS Grid, Flexbox, transitions, animations
- **Drag-and-drop:** Native HTML5 API (no external library)
- **Theme switching:** CSS custom properties (`data-theme` attribute on `<html>`)
- **Browser support:** All modern browsers (Chrome, Firefox, Safari, Edge)

---

## Design

**Aesthetic:** Gen-Z minimalist with bold accents  
**Accent color:** Expedia Yellow (`#FFC72C`)  
**Background:** Near-black (`#0F0F13`) in dark mode  
**Typography:** System fonts (system-ui) for performance  
**Animations:** Smooth 200ms transitions on hover and interactions

---

## Use Cases

- **Task management** for Expedia projects
- **Sprint planning** with Kanban workflow
- **To-do lists** with due dates and checklists
- **Claude Code training:** Demo rapid full-stack development
- **Learning:** Study vanilla JS, CSS Grid, localStorage, drag-and-drop

---

## Future Ideas (Not Implemented)

- Recurring tasks
- Task subtasks (beyond checklists)
- Bulk actions (multi-select)
- Export to CSV/JSON
- Keyboard shortcuts (↑↓← →)
- Dark mode for individual components
- Task priority levels
- Time tracking

---

## About

Built by **Claude Code** for Expedia Group.  
Completed in ~5 minutes to showcase the speed and simplicity of AI-assisted development.

**Questions?** Check the task details for inline documentation or open an issue.

---

Happy tasking! 🚀
