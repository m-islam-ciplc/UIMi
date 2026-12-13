# UIMi

UIMi is a workspace UI kit for HTML, React, Vue, and Svelte. One CSS file, same class names everywhere.

**License:** [MIT](LICENSE) — free to use, copy, modify, and ship in your apps.

Open `index.html` to preview the catalog. That page is a **design playground**, not a finished product.

---

## Use it in your app

1. Copy into your project:
   - `uimi.css`
   - `fonts/` (if you use kit typefaces)
   - `icons/` (if you use kit icons)
   - `uimi.js` only if you need catalog behaviors (tabs, charts, datepicker, notify, etc.)
2. Set theme attributes on `<html>`.
3. Build with UIMi classes (`uimi-btn`, `uimi-card`, …).
4. Take **one** layout variant from the catalog (e.g. Login A **or** Login B) — not every demo.
5. Replace the UIMi brand and demo copy with your product.

### Minimal HTML

```html
<!DOCTYPE html>
<html
  lang="en"
  data-uimi-palette="apricot"
  data-uimi-font="inter"
  data-uimi-display="inter"
  data-uimi-shell="sidebar"
  data-uimi-glass="off"
>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <link rel="stylesheet" href="uimi.css" />
  </head>
  <body class="uimi-body">
    <button class="uimi-btn uimi-btn--primary">Save</button>
  </body>
</html>
```

### React

```jsx
import "./uimi.css";

export function SaveButton() {
  return <button className="uimi-btn uimi-btn--primary">Save</button>;
}
```

Also see `examples/vanilla.html`, `examples/react.jsx`, and `examples/vue.vue`.

---

## What not to copy

These are **authoring tools** for this repo. Do not ship them in product apps:

- Design bar (`.uimi-studio`) — theme / font / Paint / Move / Glass controls
- Paint popover, liquid-glass gear/modal, copy FAB
- Catalog nav that lists every Login / Dashboard / Buttons demo
- The **UIMi** logo in that shell (kit branding)

Marked in markup as `data-uimi-kit="authoring"` or `data-uimi-kit="catalog"`.

---

## Themes

Themes are palette + type + shell — not Liquid Glass.

| Attribute | Values | Role |
| --- | --- | --- |
| `data-uimi-palette` | `apricot` · `midnight` · `pastel` · `orchid` · `moss` | Colors |
| `data-uimi-font` | `inter` · `cooper-hewitt` · `poppins` | UI typeface |
| `data-uimi-display` | same | Headings |
| `data-uimi-shell` | `sidebar` · `navbar` | App chrome layout |

Same palette can power many apps.

**End-user theme switcher (product UI):** copy the palette icon menu from the catalog chrome (`.uimi-theme`). It is shippable — not the Design bar. Clicking a theme sets `data-uimi-palette` and remembers it.

---

## Liquid Glass (optional)

Glass is a **separate preference**, like iPhone wallpaper vs transparency. Themes do **not** turn glass on.

| App | Theme | Glass |
| --- | --- | --- |
| Solid app | e.g. `data-uimi-palette="apricot"` | `data-uimi-glass="off"` |
| Glass app | same palette | `data-uimi-glass="on"` + class `uimi-glass` on chosen surfaces |

Presets (pick **one**): **Regular** (default), **Clear**, **Chrome**, **Thick**.

- Don’t invent “Apricot LG” as a fifth theme.
- Don’t ship the Glass Off/On studio chips, gear, or modal.
- If glass isn’t requested, leave it off.

In the catalog: Design bar → Glass **On** → click a surface → gear → preset → Apply.

---

## Pick one variant

The catalog shows options side by side. Ship **one** of each family you need.

| Need | Options | Default if undecided |
| --- | --- | --- |
| Login | `login-a`, `login-b` | `login-a` |
| Dashboard | `dashboard-a` … `dashboard-c` | `dashboard-a` |
| Heading | `heading-a` … `heading-c` (each A1/A2 style pair) | `heading-a` (A1) |
| Banner | `banner-a` | `banner-a` |
| Time | `time-a` (basic) · `time-b` (analog) · `time-c` (parts) | `time-a` |
| Buttons | rounded / square / pill / oval | rounded |
| Tables | plain wrap · freeze-head · freeze-col · both | plain wrap |

In the preview: open the page you want → copy button in the corner (respects Usage: HTML / React / Vue / Svelte).

---

## Components (quick)

**Buttons** — color then treatment. Colors: `primary`, `info`, `success`, `warning`, `danger`. Treatments: solid (default), border, gradient, soft, liquid, flip. Shapes: default rounded, `--square`, `--pill`, `--oval`. Sizes: `--lg`, `--md` (default), `--sm`.

```html
<button class="uimi-btn uimi-btn--primary">Save</button>
<button class="uimi-btn uimi-btn--primary uimi-btn--border">Save</button>
<button class="uimi-btn uimi-btn--primary uimi-btn--pill uimi-btn--sm">Save</button>
```

**Modals & popups** — modal = centered dialog (`.uimi-modal`); popup = panel under a button (`.uimi-popup`). Open with `data-uimi-modal-open` / `data-uimi-popup-toggle`. Escape or outside click closes.

```html
<button data-uimi-modal-open="confirm">Open</button>
<div class="uimi-modal" data-uimi-modal="confirm" hidden>…</div>
<div class="uimi-popup-anchor">
  <button data-uimi-popup-toggle>Open</button>
  <div class="uimi-popup" hidden>…</div>
</div>
```

**Time** — catalog pages `#time-a` … `#time-c`. All use 12-hour `hh:mm AM/PM` and 5-minute steps. Pick one: basic columns (`data-uimi-timepicker="basic"`), analog clock (`="analog"`), or inline parts (`.uimi-timeparts`). Default: Time A.

```html
<div class="uimi-timepicker" data-uimi-timepicker="basic">
  <input class="uimi-input" type="text" readonly value="09:30 AM" />
  <button class="uimi-timepicker__btn" type="button" aria-label="Open time">…</button>
  <div class="uimi-timepanel" hidden role="dialog" aria-label="Time"></div>
</div>
```

**Forms** — sizes match buttons: `--md` (32px, default) and `--sm` (28px). Use the same size on the field and its button. Also: checkbox (`.uimi-check`), radio (`.uimi-radio`), switch (`.uimi-switch`), toggle group (`.uimi-toggle`), datepicker (`.uimi-datepicker`). Inline errors use `.uimi-field-msg--error`. Browser-like required bubble: `.uimi-valid-tip` inside `.uimi-field-control` (show/hide yourself; not native UA UI).

```html
<div class="uimi-field-control">
  <input class="uimi-input uimi-input--error" aria-invalid="true" aria-describedby="email-tip" />
  <div class="uimi-valid-tip" id="email-tip" role="alert">
    <span class="uimi-valid-tip__ico" aria-hidden="true">!</span>
    Please fill out this field.
  </div>
</div>
```

```html
<input class="uimi-input uimi-input--md" />
<input class="uimi-input uimi-input--sm" />
<select class="uimi-select uimi-select--sm">…</select>
<textarea class="uimi-textarea uimi-textarea--sm"></textarea>
<label class="uimi-search uimi-search--sm">…</label>
<label class="uimi-check"><input type="checkbox" /> Opt in</label>
<label class="uimi-radio"><input type="radio" name="plan" /> Monthly</label>
<button class="uimi-switch" type="button" role="switch" aria-checked="false"></button>
<div class="uimi-toggle" data-uimi-toggle>
  <button class="uimi-toggle__opt" type="button" aria-pressed="true">List</button>
  <button class="uimi-toggle__opt" type="button" aria-pressed="false">Board</button>
</div>
```

**Cards**

```html
<article class="uimi-card">…</article>
<article class="uimi-card" data-uimi-card-corner="cut">…</article>
<article class="uimi-card" data-uimi-card-corner="square">…</article>
```

Global corner: `data-uimi-corner="cut"` on `<html>`.

**Tables**

```html
<div class="uimi-table-wrap">
  <table class="uimi-table">…</table>
</div>
```

Freeze helpers: `uimi-table-wrap--freeze-head`, `--freeze-col`, `--freeze-end`.

**Icons** — Lucide (ISC), vendored in `icons/`:

```html
<span class="uimi-icon uimi-icon-sun" aria-hidden="true"></span>
```

More patterns (forms, tabs, charts, alerts, pagination) live in `index.html` and the catalog pages.

---

## Catalog map

| Nav | Pages |
| --- | --- |
| Login | `#login-a`, `#login-b` |
| Dashboard | `#dashboard-a`, `#dashboard-b`, `#dashboard-c` |
| Heading | `#heading-a` … `#heading-c` |
| Banner | `#banner-a` |
| Time | `#time-a` … `#time-c` |
| Settings | `#settings` |
| Components | `#buttons`, `#cards`, `#tables`, `#charts`, `#notifications`, `#modals`, `#badges`, `#forms`, `#tabs` |

- Login A — split brand + form (`uimi-auth--split uimi-auth--slant` + `<span class="uimi-auth-slant">`; glass off keeps the `/` wedge)  
- Login B — centered card (`.uimi-auth--center` + `.uimi-auth-card` only — no `.uimi-card`)  
- Dashboard A — hero + stats/charts  
- Dashboard B — title + stats, no hero  
- Dashboard C — work queue table + activity  
- Heading A — shade; two sections: A1 UPPERCASE · A2 Title Case (pick one)
- Heading B — plain; two sections: B1 UPPERCASE · B2 Title Case (pick one)
- Heading C — gradient underline; two sections: C1 UPPERCASE · C2 Title Case (pick one)
- Banner A — `.uimi-banner` chrome surface + content (not a heading variant)  
- Time A — basic columns, 5-min, AM/PM + Cancel/OK  
- Time B — analog clock, 5-min, AM/PM + Cancel/OK  
- Time C — inline hour / minute / AM·PM parts (C1 mid · C2 small)


---

## Sharing this kit

1. Give people access to this repo (public GitHub, invite, or zip).
2. Point them at this README.
3. They copy CSS + fonts/icons and one layout — not the Design studio.

Agent / Cursor notes: see [AGENTS.md](AGENTS.md).

---

## Credits

- Icons: [Lucide](https://lucide.dev/) (ISC), vendored in `icons/`
- Catalog brand mark (`.uimi-kit-mark` only): [letter U](https://www.flaticon.com/free-icon/letter-u_8149880) (Flaticon — attribution required). Do not ship in product apps; use your own logo in `.uimi-mark`.
- Fonts: [Inter](https://open-foundry.com/fonts/inter), [Cooper Hewitt](https://open-foundry.com/fonts/cooper-hewitt), [Poppins](https://fonts.google.com/specimen/Poppins) (OFL)
- Palettes: Apricot · Midnight · Pastel · Orchid · Moss
