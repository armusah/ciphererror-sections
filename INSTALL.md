# ciphererror — Shopify Liquid Sections
## installation guide

---

### files included

| file | section name | purpose |
|------|-------------|---------|
| `ce-ticker.liquid` | CE — Ticker | scrolling purple announcement bar |
| `ce-hero.liquid` | CE — Hero | split hero with product image + CTAs |
| `ce-signal-bar.liquid` | CE — Signal Bar | drop stats (units, remaining, drop day) |
| `ce-drop-grid.liquid` | CE — Drop Grid | product grid linked to a collection |
| `ce-brand-statement.liquid` | CE — Brand Statement | split brand story + code block decoration |
| `ce-email-signup.liquid` | CE — Email Signup | newsletter form wired to Shopify customers |

---

### step 1 — upload the files

1. Go to **Shopify Admin → Online Store → Themes**
2. Next to your Dawn theme, click **Actions → Edit Code**
3. In the left sidebar, find the **Sections** folder
4. Click **Add a new section** for each file
5. Name each file exactly as listed above (e.g. `ce-ticker`)
6. Paste the contents of each `.liquid` file and click **Save**

---

### step 2 — add sections to your homepage

1. Go to **Online Store → Themes → Customize**
2. Make sure you're on the **Home page** template
3. Click **Add section** in the left panel
4. You'll see all your CE sections listed — add them in this order:

```
1. CE — Ticker          ← very top, above header if possible
2. CE — Hero            ← first section below header
3. CE — Signal Bar      ← directly below hero
4. CE — Drop Grid       ← product grid
5. CE — Brand Statement ← brand story
6. CE — Email Signup    ← bottom, above footer
```

---

### step 3 — configure each section

**CE — Ticker**
- Edit the message text to match your current drop
- Adjust scroll speed (20s default is comfortable)

**CE — Hero**
- Upload your hero product image (min 1200px wide recommended)
- Set the drop tag to match your current drop number
- Link the primary CTA to your collection or product page
- Set the stock count to match your real inventory

**CE — Signal Bar**
- Edit each stat block value directly in the theme editor
- Update the "remaining" stat manually as stock sells
- Keep "restocks ever" at 0 — always

**CE — Drop Grid**
- Select your drop collection from the dropdown
- Set columns to 3 for desktop (responsive on mobile)
- Set low stock threshold — products below this count show the purple warning
- Link "view all" to your full collection

**CE — Brand Statement**
- Edit the title, body, and button in the theme editor
- The code block on the right is hardcoded — edit in the Liquid file if needed

**CE — Email Signup**
- The form submits to Shopify's built-in customer list
- All subscribers get tagged `newsletter` and `ciphererror-signal`
- You can filter by these tags in Shopify Admin → Customers

---

### step 4 — ticker above header (optional but recommended)

To place the ticker above the navigation bar:

1. In Edit Code, open **layout/theme.liquid**
2. Find `<body>` tag (usually near line 80-100)
3. Directly after `<body>`, add:

```liquid
{% section 'ce-ticker' %}
```

This makes the ticker appear above everything else, including the nav.

---

### updating stock counts

The Signal Bar and Hero stock badge are **manually updated** — Shopify doesn't auto-sync them to your section settings. Best practice:

- Update them in the theme editor each time you make a sale batch
- Or hire a developer to wire them to `product.variants.first.inventory_quantity` directly

For the Drop Grid product cards, stock warnings **do** auto-sync — they pull live inventory from Shopify.

---

### customising the code block (Brand Statement)

The code block in `ce-brand-statement.liquid` is hardcoded as:

```
if (you.fit(default)) {
  return elsewhere;
}

ciphererror.run();

// signal detected.
// welcome.
```

To change it, open `sections/ce-brand-statement.liquid` in Edit Code and find the `ce-code-block` div. Edit the lines directly in the HTML.

---

### fonts note

All sections use `Courier New` as the monospace font — this is a system font available on all devices, no Google Fonts import needed. If you want to switch to **IBM Plex Mono** (a cleaner alternative), add this to your `theme.liquid` `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;700&display=swap" rel="stylesheet">
```

Then in `ciphererror.css`, change:
```css
--ce-font-mono: 'Courier New', 'Lucida Console', monospace;
```
to:
```css
--ce-font-mono: 'IBM Plex Mono', 'Courier New', monospace;
```

---

### next sections to build

- `ce-product-page.liquid` — custom product page layout
- `ce-about.liquid` — brand story page
- `ce-404.liquid` — custom glitch error page (big brand moment)
- `ce-archive.liquid` — past drops archive

---

`signal ends.` — ciphererror theme v.001
