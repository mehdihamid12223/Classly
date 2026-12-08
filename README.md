# Classly

**Classly** is a lightweight, offline-first Progressive Web App for managing university weekly schedules, classes, and assignments.  
Built for Persian (Farsi) students with full RTL support and Jalali calendar.

---

## Features

- **Weekly Schedule** — Add, edit, and organize classes by day and time
- **Task Manager** — Track homework, projects, and exams with priority, status, and tags
- **Jalali Calendar** — Full Persian calendar view
- **Dashboard** — Overview of today’s classes and upcoming tasks
- **Pomodoro Timer** — Built-in focus timer
- **Themes** — Multiple color presets + custom accent colors
- **Offline Support** — Works completely offline (PWA + Service Worker)
- **Data Persistence** — Saves everything in `localStorage`
- **Export / Import** — Backup and restore your data as JSON
- **Optional Cloud Sync** — Netlify Blobs integration for multi-device sync
- **Installable** — Can be installed on phone/desktop like a native app

---

## Tech Stack

| Technology        | Purpose                          |
|-------------------|----------------------------------|
| Alpine.js         | Reactive UI                      |
| Tailwind CSS      | Styling                          |
| Chart.js          | Dashboard charts                 |
| SortableJS        | Drag & drop tasks                |
| iro.js            | Color picker                     |
| Jalali Datepicker | Persian calendar                 |
| Vazirmatn         | Persian font                     |
| Service Worker    | Offline caching                  |
| Netlify Functions | Optional cloud sync              |

---

## Getting Started

### Option 1: Just open it
Since it’s a static site, you can simply open `index.html` in a browser.

### Option 2: Local development

```bash
# Install dependencies (only needed for Tailwind watch mode)
bun install
# or
npm install

# Watch Tailwind (optional)
bun run watch
# or
npm run watch
```

Then open `index.html` with any local server, for example:

```bash
npx serve .
```

### Option 3: Deploy to Netlify

1. Push the repository to GitHub
2. Connect it to Netlify
3. Deploy settings are already configured in `netlify.toml`

The optional sync endpoint (`/api/sync`) uses Netlify Blobs.

---

## Project Structure

```
├── index.html              # Main app
├── css/
│   ├── style.css           # Custom styles
│   └── tailwind.css        # Compiled Tailwind
├── js/
│   ├── app.js              # Core application logic
│   ├── components.js
│   ├── data.js             # Default data & constants
│   ├── schedule.js
│   └── tasks.js
├── libs/                   # Vendor libraries
├── fonts/                  # Vazirmatn font
├── icons/                  # PWA icons
├── netlify/
│   └── functions/
│       └── sync.mjs        # Cloud sync endpoint
├── manifest.json           # PWA manifest
├── sw.js                   # Service Worker
└── data.json               # Sample data
```

---

## Data Storage

All user data is stored in the browser under the key `barname-v3`.

You can export your data as JSON from the Settings page and import it later.

---

## License

MIT
