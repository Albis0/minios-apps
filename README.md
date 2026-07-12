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

| App | Category | Description |
|-----|----------|-------------|
| 📝 Notes | Productivity | Notebook with autosave, search and instant editing |
| ✅ Tasks | Productivity | To-dos with priorities and active/done filters |
| 🍅 Focus Timer | Productivity | Pomodoro timer with an animated progress ring |
| 🗂️ Kanban | Productivity | Drag-and-drop board with To Do / Doing / Done |
| ✍️ Markdown Pad | Productivity | Live split-pane Markdown editor + preview |
| 📐 Unit Converter | Utilities | Length, mass, temperature, data, speed & area |
| 🌍 World Clock | Utilities | Live clocks for cities around the world |
| 🔑 Password Generator | Utilities | Strong passwords with a live strength meter |
| 🎨 Color Studio | Utilities | Color picker with shades, tints & harmonies |
| 🧩 JSON Studio | Developer | Format, minify, validate & explore JSON |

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
