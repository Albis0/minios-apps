# Publishing to the Registry

The store reads [`registry.json`](../registry.json) at the repo root. Adding your
app = adding one entry to the `apps` array.

## `registry.json` schema

```json
{
  "apps": [
    {
      "id": "unit-converter",
      "name": "Unit Converter",
      "icon": "📐",
      "description": "Convert length, mass, temperature and more.",
      "category": "utilities",
      "version": "1.0.0",
      "author": "your-github-username",
      "entry": "apps/unit-converter/app.html",
      "defaultSize": { "w": 460, "h": 520 },
      "minSize": { "w": 360, "h": 420 }
    }
  ]
}
```

### Field reference

| Field | Type | Notes |
|-------|------|-------|
| `id` | string | **Unique.** Lowercase, `a-z 0-9 -` only. Never change it after release. |
| `name` | string | Display name shown in the store and window title. |
| `icon` | string | A single emoji. |
| `description` | string | One sentence. Shown on the store card. |
| `category` | enum | `"productivity"`, `"utilities"`, or `"developer"`. (`"system"` is reserved for built-ins.) |
| `version` | string | Semver, e.g. `1.0.0`. **Bump it** on every update. |
| `author` | string | Your GitHub username. |
| `entry` | string | Path to your HTML, e.g. `apps/<id>/app.html`. |
| `defaultSize` | `{w,h}` | Initial window size in px. |
| `minSize` | `{w,h}` | Optional. Minimum window size. |

Entries that fail validation are silently skipped by the store, so double-check
your JSON (a trailing comma will drop your app).

## Versioning & updates

MiniOS compares the installed `version` with the catalog `version`:

- Change your `app.html`
- **Bump `version`** in `registry.json` (e.g. `1.0.0` → `1.1.0`)
- Open a PR

Users who have your app installed will see an **Update** button in the store.
If you don't bump the version, they won't be offered the update.

Use [semver](https://semver.org/): patch for fixes, minor for features, major for
breaking changes to saved-data format (remember: users have old data saved).

## After merge: the CDN delay

Apps are served from `raw.githubusercontent.com`, which caches for **~5 minutes**.
After your PR merges, give it a few minutes and hit **Refresh** in the store.

## Sizing tips

Pick a `defaultSize` that fits your content without scrolling on first open:

| Kind of app | Rough size |
|-------------|-----------|
| Compact tool (timer, converter) | 380–460 × 500–560 |
| Editor / list app | 560–720 × 480–560 |
| Wide board (kanban) | 720–820 × 520 |

---

**Back to:** [README](../README.md) · [Getting Started](getting-started.md)
