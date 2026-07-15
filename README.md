# Flower — Dashboard + E-Commerce

A pixel-faithful recreation of the Figma design, built with **Vite + React + Tailwind CSS**.

## Run it (localhost:5173)

```bash
npm install
npm run dev
```

Open http://localhost:5173

## Build for production

```bash
npm run build
npm run preview
```

## Screens implemented

### Dashboard (Overview)
Sidebar nav, sticky topbar with **Notifications** + **User** dropdowns, stat cards with
sparklines, Statistics bar chart, green Balance area chart, My Cards panel, Transactions,
plus **Add Card** and **Add Contact** modals.

### E-Commerce
Expandable sidebar submenu (Products / Orders / Customers), each with All/Available/…
tabs, list/grid where relevant, live search autocomplete, Filter popover (with dual price
slider), Export dropdown (Print/Excel/PDF/CSV), Actions menu, selectable rows, status
badges, and pagination.

**Products** — list + grid view toggle · **Add Product V2** tabbed modal
(Information·Images·Pricing·Inventory·Shipping) · **Add Product V1** side drawer ·
**Product quick-view** modal (click a product name, or Actions → Quick View).

**Orders** — All/Pending/Processing/Refunded tabs · Shipped/Processing/Cancelled badges ·
click a row for the **Order Detail** modal (Order Details · Products · Invoice tabs, with
billing/shipping accordions and a full invoice layout).

**Customers** — All/Active/Blocked tabs · avatar rows · **Add Customer** 4-step wizard
(Profile → Address → Payment → Submission) with Previous/Next Step navigation.

### Calendar
Month / Week / Day views with a shared toolbar (‹ › nav, Today, September 2020 title,
view toggle) and a **CALENDARS** panel in the sidebar (colored checkboxes, per-calendar
options menu, and a **New Calendar** side drawer).

- **Month** — 7-column grid, out-of-month days hatched, today highlighted, spanning event
  bars, and a **+N more** popover.
- **Week** — hour grid (01:00–12:00), 7 day columns, positioned event blocks, red
  current-time line at 06:30.
- **Day** — single-column hour grid with full-width events.
- **New Event** modal — title, description, Time & Date with a **time dropdown** and a
  **mini date-picker**, All Day / Repeat toggles, and a colored calendar picker.
- **Event preview** popover (edit / delete / more) and a **Deleting Event** confirm dialog.

Click any event to preview it; the trash icon opens the delete confirm. The green **+
Add Event** opens the New Event modal.

### Mail
Uses a collapsed icon-rail sidebar for more room. Inner folder sidebar (New Message,
Inbox/Marked/Drafts/Sent/Important/Deleted with counts, and **LABELS** with a per-label
options menu). Two layouts toggled top-right:
- **Reading** — folder list · message list · reading pane with the email body, attachment
  cards, and a reply composer (rich toolbar + emoji picker).
- **List** — full-width rows with select-all, star, bookmark, subject preview, attachment.

Plus a **Compose** floating panel (To chips, Cc/Bcc, subject, rich editor, attachment with
upload progress) and a **New Label** drawer with color palette.

### Chat
Also uses the icon rail. Left list of **TEAMS** and **PEOPLE** (online dots, unread
badges). Center thread with message bubbles (green / white), image grids with **+3**, file
and **Download** bubbles, date dividers, emoji picker, and a composer. Right info panel
switches between a **team** view (files / photos / members) and a **person** view
(info / media). The **+** in the header opens the **Invite New Members** modal.

Switch between a team and a person in the left list to see the info panel and header change.

### Task
A project board with a **Board ⇄ List** view and a project switcher in the title.
- **Board** (kanban) — TODO / IN PROGRESS / COMPLETED columns with count chips and a
  column options menu (Move / Sort / Complete / Archive / Delete + color palette). Cards
  show description, image, gallery, or an expandable **sub-tasks** checklist, plus
  attachment/comment counts and assignee avatars. Add Column / add-card affordances.
- **List** — collapsible ToDo / In Progress / Completed sections with a persistent
  **task-details side panel** (assignees, labels, due date, description, checklist,
  attachments).
- **Task Details** modal — Complete, watchers, description, checklist with progress,
  attachments, and Comments/Activity tabs, plus a meta column (created by, assigned to,
  due date, labels, timestamps).
- Popovers & dialogs: **Assign To**, **Due Date** picker, **Labels**, the **Add New
  Label** editor (inline color pickers), the **Add** dropdown (Task/Board/Project/Invite),
  and a right-hand **Filter** drawer.

The **Add ▾** menu switches Board/List; the sliders icon opens Filter; click the
"Template Progress" card/row to open the details modal.

### Projects (Project Management)
- **All / Started / On Hold / Completed** tabs with counts, a **Grid / List / Timeline**
  view toggle, Filter, and Add Project.
- **Grid** — project cards with brand-style logos, description, member avatars, progress
  bar, task/comment counts, a deadline pill, and a card options menu (Edit / Add Member /
  Add Due Date / Delete).
- **List** — table (project, created by, progress, deadline) with search, actions, and
  pagination.
- **Timeline (Gantt)** — grouped rows with expandable subtasks, positioned timeline bars
  with % fill, a dependency link, today marker, a task options menu, a task preview
  popover, and Today / Days controls.
- **Project Details** — three columns: project list · details (budget/dates, description,
  checklist, comments) · a status dropdown with members and files.
- **Add / Edit Project** modal and a right-hand **Filter** drawer.

Click a project card/row to open Details; the calendar icon in the toggle opens the Gantt
timeline. Brand logos are simplified hand-drawn SVG marks, not official assets.

## Structure
```
src/
  App.jsx                      # routing + layout
  data/                        # dashboard.js, products.js  (all mock data)
  components/
    Sidebar.jsx  Topbar.jsx  Ui.jsx  Icons.jsx
    StatCards.jsx StatisticsChart.jsx BalanceCard.jsx MyCards.jsx
    Transactions.jsx Modals.jsx
    ecommerce/
      ProductsPage.jsx  ProductTable.jsx  ProductGrid.jsx
      SearchBar.jsx  FilterPopover.jsx  ExportMenu.jsx  Pagination.jsx
      AddProductModal.jsx  AddProductDrawer.jsx
```

Responsive down to tablet/mobile, smooth fade/pop transitions, respects
`prefers-reduced-motion`. All data lives in `src/data/` for easy swapping to a real API.
# flower
