# Plan: Compact / Dense visual refresh

Implementation plan for the kanban board's visual redesign per `handoff-compact-dense.md` and the wireframe in `design-photo.png`. Drafted before any code was written.

## Reading the inputs

The three source documents don't all agree, so worth pinning down which one drives the work:

- **`handoff-compact-dense.md`** is the implementation contract — explicit files, exact CSS values, declared scope. **This is the spec to build to.**
- **`DESIGN.md`** is a broader Anthropic-style system (serif display, Tiempos/Styrene web fonts, terracotta `#c96442`). The handoff overrides it for this task: system-ui only, no web fonts, accent expressed as `oklch(0.68 0.14 35)`.
- **The wireframe image** shows Caveat/Kalam handwritten fonts — that's wireframe-only flavor; the handoff explicitly says system-ui.

**Decision to confirm:** handoff wins where it conflicts with the others. If the actual goal is the DESIGN.md serif/terracotta system, that's a different (bigger) job.

## Scope (locked by handoff)

Visual-only refresh. No API, no store, no `Issue` type changes, no new dnd behavior.

Files to touch:
- `app/globals.css` — full rewrite of board / column / card styles
- `components/Board.tsx` — wrap form + board in a `.toolbar` row
- `components/Column.tsx` — restructure header (status dot, mono label, count + points) + footer add-issue row
- `components/IssueCard.tsx` — restructure to top row (id + tag pill), title, foot row (timestamp + assignee avatar)
- `app/page.tsx` — minor header treatment (optional, see decisions)

## Plan

### 1. CSS foundation (`app/globals.css`, full rewrite)

- Add `:root` vars from handoff §"Visual system": `--ink`, `--ink-2`, `--ink-3`, `--paper`, `--paper-2`, `--line`, `--accent`, `--accent-soft`. Plus four status-dot colors as vars (`--dot-backlog`, `--dot-todo`, `--dot-in_progress`, `--dot-done`).
- Body: `background: var(--paper)`, system-ui, ink text.
- Layout shell: `.app` max-width 1280, padding 20–32.
- Sections: `.toolbar`, `.board`, `.column` (header / body / footer), `.card` (top row / title / foot row), segmented controls, pills.
- Use the handoff's exact numbers (1.5px borders, 10px radius, `3px 3px 0 0 var(--line)` shadow on toolbar, etc.) so visual review is unambiguous.
- Responsive: ≥900px = 4 cols, 640–900 = 2 cols, <640 = 1 col.

### 2. `Board.tsx` — add toolbar wrapper, keep DnD untouched

- New `<div class="toolbar">` above the `DndContext`. Left: dashed-border search input placeholder (decorative, no state) + two static pills `+ filter`, `+ group`. Right: two segmented controls (`List | Board | Timeline`, `Compact | Comfy`) — purely visual `<button>`s, Board + Compact get the active class. Then accent `+ new` pill.
- The `+ new` pill replaces the existing `.new-issue` form: clicking it focuses an inline input. Simplest path is keep an `<input>` next to the pill and submit on Enter. A popover is more work than the handoff implies.
- Page header (`page.tsx`) optionally gets the "Compact / dense" eyebrow + the "POWER-USER VIEW · 2-3× MORE CARDS VISIBLE" right-aligned caption from the wireframe. The handoff doesn't actually require it. **Default:** skip — stay strictly inside the handoff's scope.

### 3. `Column.tsx` — restructure header + footer

- Header: `<div class="col-head">` with left group (status dot span + uppercase mono label) and right group (`{count} · 0pts`).
- Body: existing `SortableContext` wrapping cards, with 6px padding wrapper.
- Footer: `<button class="col-add">+ add issue</button>`. Wire it to the same add-issue path as the toolbar `+ new`, but pre-seed `status` to this column's status. **One tiny new prop or callback** — not new functionality, just routing the existing POST through a different entry point. Or make the footer purely decorative for v1 (confirm).
- Drop the `<div class="empty">No issues</div>` — handoff layout doesn't show it; the dashed footer reads as "empty state" by itself.

### 4. `IssueCard.tsx` — restructure into three rows

- Top row: mono ID (derive `ISS-###` from the issue's existing `id` — last 3 chars or a stable hash) + tag pill. Tag comes from a hardcoded map of issue id → label (`enh`/`infra`/`api`/`design`/`setup`) per handoff "Out of scope" §.
- Title: 13px line-height 1.3.
- Foot row: mono timestamp (relative — "3h ago", "5d ago" — from `createdAt`; tiny inline helper) on the left, 18×18 avatar circle with initials on the right (initials from a hardcoded assignee map keyed by id; fallback `—`).
- Variants: `.card.priority` (3px left border `--accent`) when `status === "in_progress"`. `.card.done` (opacity 0.6, line-through title) when `status === "done"`.
- Status `<select>`: keep functionality, restyle to borderless mono 10px, visible only on `:hover`/`:focus-within` of the card. **Tradeoff:** hidden-by-default is great for density but hurts touch users — confirm.

### 5. Data shims (small, deliberate)

- `lib/labels.ts` (or inline in `IssueCard`): `Record<string, { label: string; assignee?: string }>` keyed by issue id, populated for the three seeded issues plus sensible defaults. Keeps the visual-only constraint honest.
- `formatRelativeTime(iso)` helper — small enough to live in `IssueCard.tsx`.

## Risks / decisions to surface before coding

1. **Handoff vs DESIGN.md.** Build to the handoff. Confirm.
2. **Editorial header (the "Compact / dense" Caveat title in the wireframe).** Skip — not in handoff. Confirm.
3. **`+ new` and `+ add issue` UX.** Tiny inline input vs popover. Recommendation: keep the existing always-visible `<input>` styled to match, anchored next to the `+ new` pill in the toolbar. Column-footer `+ add issue` posts with that column's status preselected.
4. **Status `<select>` visibility.** Hover/focus-only matches the dense aesthetic but is a real accessibility regression on touch. Recommendation: visible but small/quiet, no hover-hiding.
5. **Tag/assignee hardcoding.** Static maps now; flagged as future schema work. Don't touch the `Issue` type.

## Effort estimate

If the four decisions above land with the recommended defaults, the work is roughly:
- CSS rewrite (~150 lines)
- Toolbar JSX in `Board.tsx`
- Header/footer split in `Column.tsx`
- Three-row restructure in `IssueCard.tsx`
- Two tiny helpers (`formatRelativeTime`, label/assignee map)

No dependencies, no API, no store changes.

## Verification

- `bun run typecheck` (no test runner per CLAUDE.md)
- Visual review at `bun run dev`
- DnD still works: drag within column, drag across columns, status dropdown change, add issue
