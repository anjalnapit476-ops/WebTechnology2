# UpacharGo — Local Pharmacy Discovery Platform for Nepal

**Tagline:** *Healthcare, closer to you.*  
**SDG Alignment:** UN SDG 3 — Good Health and Well-being (Target 3.8: Access to essential medicines)

UpacharGo is a clean, lightweight, responsive static web application that helps residents and travellers in Nepal discover local pharmacies by city, category, daily opening duration, 24-hour emergency availability, Saturday schedules, and healthcare services.

---

## Features

- **Modern Responsive UI:** Clean emerald, white, soft gray, and deep charcoal aesthetic across mobile, tablet, and desktop.
- **Dark & Light Mode:** Accessible high-contrast themes with saved user preference in `localStorage`.
- **Dynamic Data Loading:** Loads pharmacy records asynchronously from `data.json` via `fetch()`, with dedicated loading skeleton, error + retry, and empty states.
- **Real-Time Search, Filtering & Sorting:**
  - Live search across pharmacy name, area, city, category, and services.
  - Category and location (city) dropdown filters.
  - Quick toggles for **Favourites Only**, **24-Hour Only**, and **Open Saturday**.
  - Ascending/descending sorting by opening duration and alphabetical sorting.
- **Shareable Filtered URLs:** Uses `URLSearchParams` and `history.replaceState` so any filtered view can be copied and shared directly.
- **Automatic Summary Statistics:** Dynamically calculates total pharmacies, unique cities, average daily opening duration, 24-hour count/percentage, and Saturday availability.
- **Interactive Pharmacy Insights:** Native HTML/CSS/JS bar chart comparing coverage by city, category, and average opening hours per city—clicking any bar filters the directory.
- **Favourites Persistence:** Bookmark pharmacies with `localStorage` persistence and a live navbar counter.
- **Add Pharmacy Form:** Validated client-side form that calculates opening duration, persists new entries in `localStorage`, and immediately updates stats, directory, and charts.

---

## Tech Stack (Zero Dependencies)

- **HTML5** (Semantic landmarks, accessible forms, inline SVG logo and icons)
- **CSS3** (Custom properties, CSS Grid & Flexbox, dark mode, responsive breakpoints)
- **Vanilla JavaScript (ES6+)** (`fetch()`, `URLSearchParams`, `localStorage`, DOM event delegation)
- **JSON** (`data.json` structured pharmacy dataset)

No frameworks, no external libraries, no backend, and no build step required.

---

## Project Structure

```text
UpacharGO/
├── index.html     # Home page (hero search, quick filters, stats, featured 24h preview)
├── directory.html # Find Pharmacy page (search, filters, sorting, URLSearchParams, favourites)
├── insights.html  # Pharmacy Insights page (summary stats & interactive native bar chart)
├── add.html       # Add Pharmacy page (validated form with localStorage persistence)
├── about.html     # About page (community problem, project objectives & UN SDG 3)
├── style.css      # Light-default & dark theme tokens, components, and responsive rules
├── script.js      # Shared modular ES6+ application logic across all pages
├── data.json      # Structured demonstration pharmacy dataset (18 records)
├── sources.md     # References, demonstration data notice, and verification template
├── NETWORK.md     # Client-side network, fetch(), URLSearchParams, and storage docs
├── AI_LOG.md      # Transparent academic AI assistance log
└── README.md      # Project overview and deployment guide
```

---

## Running Locally

Because browsers restrict `fetch('./data.json')` on `file://` URLs, serve the folder with any static HTTP server:

```bash
# Using Python 3 (built into macOS/Linux)
python3 -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

---

## Deploying to GitHub Pages

1. Push all files in this directory to a GitHub repository (e.g. `main` branch).
2. Go to **Repository Settings &rarr; Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/` with zero build configuration.

---

## Replacing Demonstration Data Before Submission

The initial 18 entries in `data.json` are clearly labelled demonstration records (`(Demo)` with fictional `555` phone numbers). Before final academic submission:

1. Collect verified local pharmacy details (name, location, city, category, opening hours, duration, Saturday status, contact number, and services).
2. Replace the objects inside `"pharmacies"` in `data.json` and set `"isDemoData": false` in `"metadata"`.
3. Remove or update the demonstration notice banner in `index.html`.
4. Document your verification method and dates in `sources.md`.
