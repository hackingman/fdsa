# FDSA

**FDSA (Fuck DSA)** is a [uBlock Origin](https://github.com/gorhill/uBlock) filter list made of **cosmetic (aesthetic) filters**.

Its purpose is simple: make websites cleaner and easier to browse by hiding annoying or distracting page elements — without blocking the content you actually want to read.

---

## What it does

FDSA focuses on **aesthetic filtering**, not on blocking ads or trackers (uBlock Origin's default lists already handle that very well). Instead, this list removes visual clutter such as:

- Cookie banners and consent pop-ups
- Newsletter subscription prompts
- "Sign up / Log in" overlays and walls
- Chat widgets and floating buttons
- Sticky headers, footers and sidebars that take up screen space
- Social sharing bars and "follow us" widgets
- Promo banners, "related articles" blocks and other distractions
- Scroll-jacking overlays and full-screen interstitials
- Any element that covers or obstructs the page content

The goal is a **better navigation experience**: less noise, more content.

---

## How to install

### Option 1 — Add the list by URL (recommended)

1. Open the uBlock Origin dashboard (click the uBlock Origin icon → **Dashboard** / ⚙️).
2. Go to the **Filter lists** tab.
3. Scroll down and expand **Import**.
4. Paste the raw URL of this list, for example:

https://raw.githubusercontent.com/hackingman/fdsa/refs/heads/master/fdsa.txt


5. Click **Apply changes**.

uBlock Origin will now fetch and apply the list automatically, and keep it updated.

### Option 2 — Add it as a custom list

1. Open the uBlock Origin dashboard → **Filter lists**.
2. Enable **Custom** lists, then click **Import**.
3. Paste the raw URL above and confirm.

### Option 3 — Manual copy

If you prefer, you can open `fdsa.txt`, copy its contents, and paste them into the **My filters** tab of the dashboard, then click **Apply changes**. Note that this method does not auto-update.

---

## Filter syntax used

FDSA relies primarily on uBlock Origin's **cosmetic filter syntax**:

| Syntax | Meaning |
|--------|---------|
| `example.com##.cookie-banner` | Hides the element matching the CSS selector on `example.com` |
| `example.com##.promo:style(display: none !important;)` | Hides the element via inline style |
| `##.ad-slot` | Hides the element on **all** websites (use sparingly) |
| `example.com#@#.cookie-banner` | Exception: un-hides an element that another filter would hide |

Because these are cosmetic filters, they only **hide** elements visually — they do not block network requests. This makes the list lightweight and safe to combine with other filter lists.

---

## Compatibility

- **uBlock Origin** (Firefox, Chrome, Edge, Opera, Brave) — fully supported
- **uBlock Origin Lite** — supported (cosmetic filtering is available)
- **AdGuard** — mostly compatible, since it supports the same cosmetic syntax
- Other content blockers may work partially depending on their filter syntax support

FDSA is designed to **complement**, not replace, uBlock Origin's built-in filter lists. Keep the default lists enabled.

---

## Contributing

Contributions are welcome! If you find a website that still shows distracting elements:

1. Fork this repository.
2. Add your cosmetic filter to `fdsa.txt`, following the existing format and keeping entries grouped by domain.
3. Test it locally in uBlock Origin (the **Filter lists** tab shows any syntax errors).
4. Open a pull request describing the site and the element you hid.

Guidelines:

- One domain per section, with a short comment explaining what is hidden.
- Use specific selectors — avoid hiding content that users may want.
- Do **not** add network-blocking rules or anti-adblock circumvention; this list is cosmetic only.
- Prefer element-picker–generated selectors for accuracy.

---

## Disclaimer

FDSA only hides visual elements on web pages. It does **not** block ads, trackers, malware, or any network traffic. It is provided "as is", without warranty of any kind. Some websites may change their markup at any time, which can make individual filters stop working — reports and fixes are always appreciated.

---

## License

This project is released under the [MIT License](LICENSE). Feel free to use, modify and redistribute it.
