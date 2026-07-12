# App API v1

MiniOS apps run inside a **sandboxed iframe** and talk to the shell over
`postMessage`. The `MiniOS` helper in [`template/app.html`](../template/app.html)
wraps all of this — you rarely need the raw protocol, but it's documented here.

## The sandbox

Your app runs with `sandbox="allow-scripts"` and **no** `allow-same-origin`,
which means an **opaque origin**. Practically:

| ✅ You can | ❌ You can't |
|-----------|-------------|
| Run JS, canvas, WebGL, audio | Access the file system |
| Handle keyboard & mouse | Call Tauri / OS APIs |
| `fetch()` the internet & CDNs | Read the MiniOS shell or other apps |
| Persist data via `MiniOS.save()` | Use your own `localStorage`* |

\* Because the origin is opaque, browser `localStorage` is unavailable inside
your app. Use `MiniOS.save()` / `MiniOS.ready()` for persistence instead.

## The `MiniOS` helper

```js
// Runs once with your previously saved data (or null the first time).
MiniOS.ready((data) => { /* restore your state */ });

// Persist any JSON-serializable value. Max 200KB. Call it as often as you like.
MiniOS.save({ notes: [...] });

// React to the user changing the accent color live.
MiniOS.onTheme((accentHex) => { /* optional */ });
```

The helper also applies `--accent` to `document.documentElement` automatically,
so if you use `var(--accent)` in CSS you get live theming for free.

## The raw protocol (what the helper does)

```
app  → shell : { type: "minios:ready" }
shell → app  : { type: "minios:init",  accent: "#6366f1", data: <saved|null> }
app  → shell : { type: "minios:save",  data: <json> }
shell → app  : { type: "minios:theme", accent: "#hex" }   // on accent change
```

- Send `minios:ready` once when your app loads. The shell replies with
  `minios:init` carrying your saved data and the current accent.
- Send `minios:save` whenever your state changes. The shell stores it (keyed by
  your app id) under its own origin, so it's genuinely persistent.
- The shell validates that messages come from your iframe and rejects `save`
  payloads over **200KB**.

## Storage limits & tips

- **200KB per app.** Store structured data (arrays/objects), not blobs. Don't
  base64 large images into your state.
- Data is per-app and per-device. It is **removed when the user uninstalls**
  your app.
- There is no cloud sync for app data (yet). Keep it local-first.

## Copying to the clipboard

The sandbox may block `navigator.clipboard` (it needs a secure, same-origin
context). Use a **fallback chain** so copy still works everywhere:

```js
async function copyText(text) {
  try { await navigator.clipboard.writeText(text); return true; } catch {}
  try {
    const ta = document.createElement("textarea");
    ta.value = text; ta.style.position = "fixed"; ta.style.opacity = "0";
    document.body.appendChild(ta); ta.select();
    const ok = document.execCommand("copy"); ta.remove(); return ok;
  } catch { return false; }
}
```

The built-in apps (Password Generator, JSON Studio, Color Studio) all use this
pattern — copy the helper verbatim.

## Not available in v1

File access, notifications, inter-app messaging, and window control are **not**
part of v1. They may arrive in a future version.

---

**Next:** [Publishing](publishing.md)
