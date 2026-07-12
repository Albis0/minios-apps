<div align="center">

# 🛍️ MiniOS App Store

**The community app registry for [MiniOS](https://github.com/Albis0/miniOS)** — a
single-window desktop environment that runs its own apps inside sandboxed windows.

Apps here are **single, self-contained HTML files**. Users browse them in the
MiniOS App Store, click **Install**, and the app is downloaded and runs in its own
MiniOS window.

</div>

---

## 📦 What's in the store

Each app is modelled on a real, best-in-class app — not a toy demo.

| App | Category | Modelled on | What it does |
|-----|----------|-------------|--------------|
| 📝 Notes | Productivity | Notion | Block editor with **slash commands**, markdown shortcuts, to-dos, favorites & emoji pages |
| ✅ Tasks | Productivity | Things 3 | Today / Upcoming / Anytime / Logbook views, **projects with progress**, due dates & priorities |
| 🍅 Focus Timer | Productivity | Pomofocus | Auto-cycling focus/break loop, gradient ring & a **7-day focus chart** |
| 🗂️ Kanban | Productivity | Trello | **Multiple boards**, unlimited lists, labels, due dates, card detail modal & drag-and-drop |
| ✍️ Markdown Pad | Productivity | Typora | Document library, **split/editor/preview modes**, tables, outline & reading stats |
| 📐 Unit Converter | Utilities | Amount | **One input → every unit at once** across 9 categories, favorites & precision control |
| 🌍 World Clock | Utilities | macOS Clock | **Analog + digital** clocks for 80 cities, a **time-travel slider** & home city |
| 🔑 Password Generator | Utilities | 1Password | Password / passphrase / PIN modes, **entropy meter + crack-time** & masked history |
| 🎨 Color Studio | Utilities | Coolors | 5-column palette with **lock & shuffle**, shades, harmonies & **WCAG contrast** |
| 🧩 JSON Studio | Developer | JSON Crack | Line-numbered editor, **interactive tree**, path breadcrumb, sort/escape & error jumping |

## 🚀 Build your own app

1. Read **[docs/getting-started.md](docs/getting-started.md)** — you'll have an
   app running in about five minutes.
2. Copy **[template/app.html](template/app.html)** and make it yours.
3. Follow the **[design guidelines](docs/app-guidelines.md)** so your app feels
   at home in MiniOS.
4. Open a pull request (see **[CONTRIBUTING.md](CONTRIBUTING.md)**).

## 📚 Documentation

- **[Getting Started](docs/getting-started.md)** — your first app, step by step
- **[App Guidelines](docs/app-guidelines.md)** — design system, tokens, animation & UX rules
- **[App API](docs/api.md)** — the sandbox + `MiniOS.save()` / theme bridge
- **[Publishing](docs/publishing.md)** — `registry.json` schema, versioning & updates
- **[Contributing](CONTRIBUTING.md)** — PR workflow and review checklist

## 🎮 Note on games

The store currently focuses on **useful tools and productivity apps**. Games are
not being accepted right now — see [CONTRIBUTING.md](CONTRIBUTING.md).

## 🔒 Safety

Every app runs inside a sandboxed `<iframe>` (`allow-scripts`, opaque origin). It
**cannot** touch the user's files, the MiniOS shell, or other apps' data. It's as
privileged as a normal web page — no more.

---

<div align="center">
<sub>MiniOS is a personal hobby project. Apps here are community-contributed.</sub>
</div>
