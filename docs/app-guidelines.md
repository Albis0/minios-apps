# App Design Guidelines

Apps that follow these guidelines feel like a native part of MiniOS. None of this
is enforced by code, but PRs are reviewed against it.

## Aim for depth — model it on a real app

MiniOS's built-in apps are each modelled on a best-in-class product (Notes →
Notion, Kanban → Trello, Tasks → Things, Color Studio → Coolors…). Aim for the
same bar:

- **Pick a reference app** and deliver its *core* experience — not a stripped
  toy. A notes app should have real editing; a kanban should have real
  drag-and-drop and card details.
- **Go past the happy path:** empty states, keyboard shortcuts, editing and
  deleting, sensible defaults, and data that survives a reload.
- **A few features done well** beats a long list done shallowly. Depth over
  breadth.

Single-purpose micro-tools are welcome too — just make the one thing excellent.

## Design tokens

MiniOS is a **dark environment**. Use this palette (already in the template):

| Token | Value | Use |
|-------|-------|-----|
| `--bg` | `#0a0a0a` | App background |
| `--surface` | `#171717` | Cards, panels, inputs |
| `--border` | `#262626` | Borders, dividers |
| `--text` | `#e5e5e5` | Primary text |
| `--text-dim` | `#a3a3a3` | Secondary text |
| `--text-faint` | `#6b6b6b` | Hints, placeholders |
| `--accent` | *(from shell)* | Primary actions, highlights, focus |

**Always use `var(--accent)`** for your primary button and active/selected
states. The shell sets it to the user's chosen accent color and updates it live
via `MiniOS.onTheme()`. Never hard-code an accent — it should match the rest of
the OS.

## Shape & spacing

- **Radius:** 8px for buttons/inputs, 10–12px for cards/panels
- **Spacing:** multiples of 4px (4, 8, 12, 16, 24)
- **Borders:** 1px `var(--border)`; hover states can raise to `var(--accent)`
- Generous padding — don't cram. Let content breathe.

## Typography

- System font stack (in the template) — no web-font downloads
- Sizes: 12px (small/labels), 14px (body), 18–22px (headings)
- Use weight and color for hierarchy, not size alone
- `-webkit-font-smoothing: antialiased`

## Motion

Motion should be **quick and subtle** — it guides, it doesn't perform.

- Durations: **150–250ms**, `ease-out` for enters, `ease-in` for exits
- Animate `opacity`, `transform` (cheap on the GPU) — avoid animating layout
- Good moments to animate: item add/remove, hover lift, completion, tab switches
- **Always respect reduced motion:**
  ```css
  @media (prefers-reduced-motion: reduce) {
    * { animation: none !important; transition: none !important; }
  }
  ```
  (already in the template)

## UX rules

- **Responsive:** fill `100%` width/height. The window can be any size and gets
  resized — never assume fixed pixels. Use flexbox/grid.
- **Keyboard:** support the obvious keys — Enter to submit, Esc to cancel/close,
  arrow keys where they make sense.
- **Empty states:** when there's no data yet, show a friendly hint, not a blank
  void ("No notes yet — press + to add one").
- **Instant feedback:** reflect actions immediately; never leave the user
  wondering if a click registered.
- **Autosave:** if your app holds user data, save on every change with
  `MiniOS.save()`. Don't make people hit a save button.
- **No scroll surprises:** keep the app body from scrolling horizontally; put
  overflow in its own scroll container.

## Quality checklist

Before you open a PR:

- [ ] Works at small **and** large window sizes
- [ ] No console errors
- [ ] Fresh state looks intentional (good empty state)
- [ ] Data persists across close/reopen (if applicable)
- [ ] Primary action uses `var(--accent)`
- [ ] Respects `prefers-reduced-motion`
- [ ] Keyboard-friendly

---

**Next:** [App API](api.md) · [Publishing](publishing.md)
