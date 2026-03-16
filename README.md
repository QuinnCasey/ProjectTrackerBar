# Project Progress Admin

A lightweight, standalone HTML tool for generating email-ready progress tracker snippets for client update emails.

No login, no dependencies, no internet connection required. Open the file in any browser and it works.

---

## How to use

1. Open `progress-tracker-admin.html` in any browser
2. Fill in your project details
3. Choose a bar color
4. Copy the snippet for your email client and paste into compose

---

## Fields

| Field | Description |
|---|---|
| Project Name | Displays as the bold title in the email snippet |
| Supporting line | Optional secondary line beneath the title (e.g. a thank-you note) |
| Hours completed | Current hours logged on the project |
| Total project hours | The full estimated scope in hours |
| Bar color | Visual color of the progress bar |

---

## Sending the snippet

### Gmail
1. Click **Select for Gmail**
2. Press Cmd+C (Mac) or Ctrl+C (Windows)
3. Paste directly into Gmail compose

### Outlook (web or desktop)
1. Click **Copy for Outlook**
2. Paste directly into Outlook compose

The Outlook button copies a `text/html` clipboard item, which Outlook desktop reads correctly. If your browser doesn't support that API, it falls back to a rendered copy automatically.

---

## Font rendering

The snippet uses the following font stack:

```
'DM Sans', Tahoma, sans-serif
```

- **Gmail** — renders DM Sans via Google Fonts
- **Outlook desktop** — falls back to Tahoma (Word rendering engine ignores external fonts)
- **Outlook web** — renders DM Sans in most cases

---

## Customization notes

- **Bar width** — the progress bar is table-based (not CSS width), so it renders correctly in all email clients including Outlook desktop
- **Full-width layout** — the snippet is set to `width:100%`, filling the email body on all screen sizes
- **Color** — bar color is applied via inline `bgcolor` and `background-color` attributes for maximum client compatibility

---

## Sharing the tool

The file is entirely self-contained. To share it:

- Attach it directly in an email
- Drop it in a shared Google Drive or Dropbox folder
- Host it on GitHub Pages or Netlify for a permanent URL

---

## Raw HTML

A **Show raw HTML snippet** toggle is available at the bottom of the tool for pasting into platforms that accept raw HTML input (e.g. Mailchimp, ConvertKit, Beehiiv HTML blocks).
