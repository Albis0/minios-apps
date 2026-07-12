# Getting Started — Your First MiniOS App

You'll build and publish a working app in about five minutes. A MiniOS app is
just **one HTML file**.

## 1. Copy the template

Grab [`template/app.html`](../template/app.html). It's a complete, working app
with the MiniOS helper already wired up. Open it in your browser — you'll see a
click counter that remembers its count.

## 2. Understand the two halves

The template has two parts:

**The `MiniOS` helper** (the block at the top of `<script>`) — copy it verbatim
into every app. It gives you:

```js
MiniOS.ready((data) => { /* data = what you saved last time, or null */ });
MiniOS.save(myState);              // persist JSON (survives close/restart)
MiniOS.onTheme((accent) => { ... }); // react to accent color changes
```

**Your app code** — everything below the helper. Replace it with your own.

## 3. Make it yours

Here's a minimal note-taker to show the shape of a real app:

```html
<textarea id="note" style="width:100%;height:100%"></textarea>
<script>
  /* ...MiniOS helper here... */
  const note = document.getElementById("note");

  MiniOS.ready((data) => { note.value = data?.text ?? ""; });

  note.addEventListener("input", () => {
    MiniOS.save({ text: note.value });   // autosave
  });
</script>
```

That's a fully persistent notes app. When the user closes and reopens the
window — or restarts MiniOS entirely — their text is still there.

## 4. Style it like MiniOS

Use the design tokens (already in the template's `:root`) and `var(--accent)`
for your primary buttons. See [app-guidelines.md](app-guidelines.md) for the
full system. Dark theme, soft corners, subtle motion.

## 5. Test it

Open your `app.html` in a browser. Everything except `MiniOS.save()` works
directly (in the browser there's no shell to save to, but `ready` still fires
with `null`). If it looks and behaves right in the browser, it'll behave right
in MiniOS.

## 6. Publish

1. Put your file at `apps/<your-app-id>/app.html`.
2. Add an entry to [`registry.json`](../registry.json) — see
   [publishing.md](publishing.md).
3. Open a pull request.

Once merged, users see your app in the App Store. 🎉

---

**Next:** [App Guidelines](app-guidelines.md) · [App API](api.md) · [Publishing](publishing.md)
