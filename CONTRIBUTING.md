# Contributing to the MiniOS App Store

Thanks for building for MiniOS! This guide covers how to get your app into the
store.

## The workflow

1. **Fork** this repository.
2. **Create your app** as a single HTML file at `apps/<your-app-id>/app.html`.
   - `<your-app-id>` must be lowercase, using only letters, numbers and hyphens
     (e.g. `pomodoro`, `unit-converter`).
   - Start from [`template/app.html`](template/app.html).
   - Follow the [design guidelines](docs/app-guidelines.md).
3. **Add an entry** to [`registry.json`](registry.json) (see
   [publishing.md](docs/publishing.md) for the schema).
4. **Test locally**: open your `app.html` in a browser. If it works in the
   browser, it works in MiniOS.
5. **Open a pull request.** Once it's merged, your app appears in the store
   within a few minutes (raw file CDN caching).

## Review checklist

Your PR should tick these boxes:

- [ ] Single self-contained `app.html` (inline CSS/JS, or loaded from a CDN)
- [ ] No console errors on load
- [ ] Works from a fresh state (no saved data) **and** with restored data
- [ ] Responsive — fills its window, no fixed pixel width that breaks on resize
- [ ] Dark theme, uses the [design tokens](docs/app-guidelines.md)
- [ ] Uses `--accent` for the primary action color
- [ ] Keyboard support where it makes sense (Enter to submit, Esc to cancel)
- [ ] Sensible empty states
- [ ] `registry.json` entry is valid, with a unique `id` and `version` `1.0.0`
- [ ] No tracking, ads, or requests to third-party servers with user data

## What we accept

✅ Productivity tools, utilities, developer tools, calculators, editors,
generators, viewers — anything genuinely useful.

## What we don't accept (for now)

❌ **Games.** The store is focused on useful tools right now. This may change
later.

❌ Apps that phone home with user data, show ads, or try to fingerprint the user.

❌ Apps that just embed an external website in an iframe.

## Updating an existing app

Change your `app.html`, **bump the `version`** in `registry.json` (semver), and
open a PR. Users who have it installed will see an **Update** button in the store.

## Questions?

Open an issue. This is a friendly, low-stakes project — don't overthink it.
