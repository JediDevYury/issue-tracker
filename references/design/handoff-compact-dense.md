# Handoff: Compact / Dense visual direction

Reference wireframe: `Issues Tracker.html` → tab **04 Compact / Dense**.

## Goal
Visual-only refresh of the existing kanban board. **No new functionality, no new API routes, no schema changes.** Same components (`Board.tsx`, `Column.tsx`, `IssueCard.tsx`), same `Issue` type, same `STATUSES` list, same dnd-kit behavior.

## Files to touch
- `app/globals.css` — full rewrite of board / column / card styles
- `components/Board.tsx` — wrap form + board in a new `.toolbar` row (search placeholder + view-mode segments are static for now)
- `components/Column.tsx` — restructure column header (status dot, uppercase mono label, count + points placeholder, "+ add issue" footer row)
- `components/IssueCard.tsx` — restructure to: top row (id + tag pill), title, foot row (timestamp + assignee avatar). Keep the existing select for status — visually shrink it but functionally unchanged.

## Visual system
- **Type:** system-ui for body, `ui-monospace` for IDs / labels / counts / timestamps. No web fonts.
- **Colors** (add as CSS vars on `:root`):
  - `--ink: #1a1a1a`
  - `--ink-2: #4a4a4a`
  - `--ink-3: #888`
  - `--paper: #fafaf6`
  - `--paper-2: #f2f0e8`
  - `--line: #2a2a2a`
  - `--accent: oklch(0.68 0.14 35)` (warm coral, used for in_progress dot, priority left-border, "+ new" pill)
  - `--accent-soft: oklch(0.92 0.04 35)`
- **Status dots** (8px circle, left of column name): backlog `#bbb`, todo `var(--ink)`, in_progress `var(--accent)`, done `#6b8e6b`.

## Layout
- Page: max-width 1280, padding 20–32px.
- **Toolbar** (above board): white card, 1.5px solid `--line`, 10px radius, `3px 3px 0 0 var(--line)` shadow.
  - Left: dashed-border search input placeholder + small "+ filter" / "+ group" pills.
  - Right: two segmented controls — `List | Board | Timeline` (Board active) and `Compact | Comfy` (Compact active) — plus accent "+ new" pill. Segments are 1.5px solid `--line`, mono 10px uppercase, active = ink bg / paper text.
- **Board:** 4 equal columns, 10px gap.
- **Column:** 1.5px solid `--line`, 10px radius, white bg.
  - **Header:** `--paper-2` bg, 8×12 padding, bottom border 1.5px solid `--line`. Left: status dot + uppercase mono label (11px). Right: mono 10px `{count} · {points}pts` (points is hardcoded 0pts placeholder for now).
  - **Body:** 6px padding.
  - **Footer row:** `+ add issue`, centered, mono 12px, color `--ink-3`, top border 1px dashed.
- **Card:** 1px solid `--ink-3`, 5px radius, 7×9 padding, 5px bottom margin.
  - Top row: mono 9px ID (e.g. `ISS-104`) + mini-pill tag (1px border, 3px radius, mono 9px uppercase).
  - Title: 13px, line-height 1.3.
  - Foot row: mono 10px timestamp left, 18×18 circle avatar right (initials, mono-like).
  - **Priority variant:** add 3px left border in `--accent`.
  - **Done variant:** opacity 0.6, title `text-decoration: line-through`.
- **Density:** keep type at 11–13px in compact mode. (Comfy toggle can be future work — just leave the segment in place.)

## Behavior unchanged
- dnd-kit drag/drop across columns + reorder still works.
- Status dropdown on each card still works (just style it small/quiet — borderless, mono 10px, only visible on hover/focus is acceptable).
- `POST /api/issues`, `PATCH /api/issues/:id`, `PUT /api/columns/:status/reorder` all unchanged.

## Out of scope (don't build)
- Real search, filter, group functionality.
- List or Timeline views — segments are decorative.
- Points/estimates — display `0pts` / `est. —` as placeholders.
- Labels persistence — show one hardcoded label pill per card (`enh`, `infra`, `api`, `design`, `setup`).
- Avatars — derive initials from a hardcoded assignee map keyed by issue id, or just render `—`.

## Acceptance
- Board still functions identically (drag, drop, reorder, add, status change).
- Visual matches the **04 Compact / Dense** tab in `Issues Tracker.html`.
- No new dependencies.
- Works at 900px+ viewports; below that, collapse to 2 columns then 1.
