# 🐸 Frogman Academy — Competitive Swim Coaching & Tournament Registration

A fully custom-designed Blogger theme for a competitive swim coaching academy — hero landing page, tournament info panel, a public registration form with document upload, and an admin console — with **zero database server and zero monthly hosting cost**, backed entirely by Google Sheets + Apps Script.

Blog post content itself is rendered by Blogger's native `Blog1` widget; everything else (hero, nav, tournament info, registration form, footer, and every animation) is hand-built HTML/CSS/JS layered on top.

---

## ✨ Features

- **Custom hero section** — animated ripple background, hand-drawn SVG frog logo with gradients and clip-path animation
- **"Depth-gauge" scroll indicator** — a signature UI element: a swim-pool depth gauge on the side of the screen that fills as the visitor scrolls, with active-state markers (0.0m → DIVE)
- **Live tournament info panel** — date, location, and description are pulled dynamically from a Google Sheet, so the info can be updated without touching any code
- **Registration form** — name, age group, guardian details, contact/email/address, multi-event selection (capped at 5 events), and optional document upload
- **Client-side file handling** — uploaded documents are base64-encoded in-browser (via `FileReader`) and sent directly to the backend, capped at 5MB
- **Two-tier Apps Script deployment**:
  - a **public** endpoint (`Execute as: Me`, `Access: Anyone`) for loading tournament info and submitting registrations
  - a separate **admin-only** endpoint (`Execute as: Me`, `Access: Only myself`) that opens a real Admin Console — protected by Google's own sign-in wall rather than any custom passcode
- **XLSX export ready** — ships with [SheetJS](https://sheetjs.com/) loaded for exporting registration data
- **Fully responsive**, dark aquatic color palette (deep teal/navy with coral accents)

---

## 🗂️ Repo Contents

| File | Purpose |
|---|---|
| `blogger-theme.xml` | The complete Blogger theme — import into a Blogger site's **Theme → Edit HTML** to deploy |

This ships as a Blogger XML theme (not a standalone HTML file) because the blog-post section relies on Blogger's own server-side templating engine (`b:widget`, `b:if`, `b:loop`, `data:blog.*` expressions) to render actual post content — it only fully renders once deployed on Blogger.

> ⚠️ This file ships with placeholder values in place of real credentials — see **Setup** below before using it.

---

## 🔧 Setup

### 1. Backend Setup (Google Sheet + Apps Script)

This project uses **two separate Apps Script deployments** from the same script project — one public, one admin-only. This split matters: the public one only ever needs to *read* tournament info and *append* new registrations, so it's safe to expose to every visitor; the admin one can do anything (view/edit/delete registrant data), so it stays locked to your Google account only.

1. Create a Google Sheet to store tournament info + registrations.
2. Open **Extensions → Apps Script** and write a `doGet`/`doPost` script:
   - `doGet` — returns the current tournament `description`, `date`, and `location` as JSON (for the public site), and separately renders the Admin Console HTML when called with `?page=admin`
   - `doPost` — appends a new registration row (name, age group, guardian, contact, email, address, selected events, and the uploaded file's name/MIME type/base64 data)
3. **Deploy the public version:**
   - Deploy → New deployment → Web app
   - Execute as: **Me**, Who has access: **Anyone**
   - Copy the resulting URL into:
     ```js
     const SCRIPT_URL = 'PASTE_YOUR_PUBLIC_APPS_SCRIPT_URL_HERE';
     ```
4. **Deploy the admin version:**
   - Deploy → New deployment → Web app (as a *second*, separate deployment of the same script)
   - Execute as: **Me**, Who has access: **Only myself**
   - Copy the resulting URL into:
     ```js
     const ADMIN_URL = 'PASTE_YOUR_ADMIN_APPS_SCRIPT_URL_HERE?page=admin';
     ```
   - Because access is restricted to your own Google account, Google's sign-in wall itself blocks anyone else before your code even runs — no separate passcode needed for this one.

### 2. Deploying to Blogger

1. Go to your Blogger dashboard → **Theme → Edit HTML**
2. Paste in the full contents of `blogger-theme.xml`, replacing the existing theme
3. Save — the site is now live

---

## 🧱 Tech Stack

- Vanilla JavaScript (no framework, no build step)
- Blogger's native templating (`b:widget`, `b:section`, `b:if`) for the blog posts area
- Google Sheets + Apps Script (backend/database, dual-deployment pattern)
- [SheetJS](https://sheetjs.com/) for spreadsheet export
- Hand-coded SVG (logo mark, animated ripple background)
- CSS custom properties + scroll-driven animation (no animation library)

---

## 📌 Why this exists

Built for a real competitive swim coaching academy that needed a tournament registration flow — form + file upload + admin visibility — without paying for backend hosting, using tools (Blogger + Google Sheets) that the academy could keep maintaining without a developer on call.

---

## 📄 License

MIT — see [LICENSE](LICENSE).
