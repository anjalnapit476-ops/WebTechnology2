# Final Submission & Viva Guide — UpacharGo

Follow these steps in order before submitting your project. Every step is written so you can complete it easily on your own.

---

## Step 1: Replace Demonstration Data with Verified Local Pharmacies

Right now, `data.json` contains **18 clearly labelled demonstration records** (`(Demo)` with `555` placeholder phone numbers).

1. Collect **at least 15 real local pharmacies** in Nepal (visit in person, check signboards, or confirm by phone).
2. Open `data.json` in VS Code or any text editor and replace each demo object inside `"pharmacies"` with real details:
   - `id`: `"ph-01"`, `"ph-02"`, ...
   - `name`: Real pharmacy name (remove `(Demo)`)
   - `location`: Area and city (e.g. `"New Baneshwor, Kathmandu"`)
   - `city`: City name (e.g. `"Kathmandu"`)
   - `category`: One of `"24-Hour Pharmacy"`, `"Community Pharmacy"`, `"Hospital Pharmacy"`, `"Diagnostic & Pharmacy"`, `"Ayurvedic & Herbal"`
   - `openingHours`: e.g. `"07:00 AM - 09:00 PM"` or `"Open 24 Hours (00:00 - 24:00)"`
   - `openingDurationHours`: Number of hours open per day (e.g. `14` or `24`)
   - `openSaturday`: `true` or `false`
   - `is24Hours`: `true` or `false`
   - `contact`: Real verified phone number
   - `services`: Array of real services offered
   - `isDemo`: Set to `false` (and set `"isDemoData": false` in `"metadata"`).
3. In `index.html`, remove the line `<p class="demo-caption" ...>Demo data active ...</p>` once real data is in place.
4. Open `sources.md` and fill in the **Field Verification Template** table with how and when you verified each pharmacy.

---

## Step 2: Upload Code to GitHub

### Option A — Easy Way (GitHub Website, No Terminal Needed)
1. Go to [https://github.com](https://github.com) and sign in.
2. Click **`+`** (top right) → **New repository**.
3. Repository name: `upachargo` (set visibility to **Public**). Click **Create repository**.
4. Click **uploading an existing file**.
5. Drag and drop **all project files** from inside the unzipped folder (`index.html`, `directory.html`, `insights.html`, `add.html`, `about.html`, `style.css`, `script.js`, `data.json`, `README.md`, `NETWORK.md`, `sources.md`, `AI_LOG.md`, `SUBMISSION_GUIDE.md`).
   - *Tip: Do not upload `UpacharGo.zip` itself.*
6. Scroll down, write commit message `Initial upload of UpacharGo`, and click **Commit changes**.

### Option B — Using Git in Terminal
```bash
cd UpacharGO
git init
git add index.html directory.html insights.html add.html about.html style.css script.js data.json README.md NETWORK.md sources.md AI_LOG.md
git commit -m "Initial commit: UpacharGo pharmacy discovery platform"
git branch -M main
git remote add origin https://github.com/<your-username>/upachargo.git
git push -u origin main
```

---

## Step 3: Deploy Using GitHub Pages with HTTPS

1. Open your GitHub repository → click **Settings** (top tab).
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` and folder `/ (root)`
   - Click **Save**.
4. Wait 1–2 minutes and refresh the **Pages** settings page.
5. Copy your live URL: `https://<your-username>.github.io/upachargo/`
6. Make sure the **Enforce HTTPS** checkbox is ticked (enabled).
7. Open the live URL in Chrome and test all 5 pages (`Home`, `Find Pharmacy`, `Insights`, `+ Add Pharmacy`, `About`).

---

## Step 4: Capture Required Network, Caching, URL & DNS Screenshots

Create a `screenshots/` folder in your repository and capture these **5 actual screenshots** from your live GitHub Pages site, then link them in `NETWORK.md` (Section 6):

1. **HTTP Requests (`01-http-requests.png`)**
   - Open your live `directory.html` in Chrome.
   - Press `F12` (or `Cmd + Option + I` on Mac) → click the **Network** tab → reload the page.
   - Screenshot the request list showing `directory.html`, `style.css`, `script.js`, and `data.json` all returning Status **`200`**.

2. **Response Headers & HTTPS (`02-response-headers.png`)**
   - In the **Network** tab, click **`data.json`** → open the **Headers** panel.
   - Screenshot **General** (`Request URL: https://...`, `Status Code: 200`) and **Response Headers** (`content-type: application/json`, `server: GitHub.com`, `cache-control`, `etag`).

3. **Caching (`03-caching.png`)**
   - Make sure **"Disable cache"** is **unchecked** in the Network tab.
   - Reload the page again.
   - Screenshot showing `style.css` / `script.js` served from cache (`200 (memory cache)` / `304 Not Modified`) and their `cache-control` / `etag` headers.

4. **URL Structure (`04-url-structure.png`)**
   - On `directory.html`, filter by a City (e.g. `Kathmandu`) and check `24-Hour`.
   - Screenshot the browser window clearly showing the clean query URL in the address bar:
     `https://<your-username>.github.io/upachargo/directory.html?city=Kathmandu&h24=1`

5. **DNS Resolution (`05-dns-lookup.png`)**
   - Open Terminal (Mac) or Command Prompt (Windows) and run:
     ```bash
     nslookup <your-username>.github.io
     ```
   - Screenshot the terminal output showing the DNS server and resolved GitHub Pages IP addresses.

6. Upload the `screenshots/` folder and updated `NETWORK.md` to your GitHub repository.

---

## Step 5: Document AI Usage & Run Lighthouse Check

1. Open `AI_LOG.md`, add your **Name**, **Student ID**, and note any manual changes you made (such as collecting real pharmacy records, testing on GitHub Pages, and taking network screenshots).
2. Run a **Lighthouse Accessibility Check** in Chrome:
   - Open your live GitHub Pages URL → `F12` → **Lighthouse** tab → check **Accessibility** → click **Analyze page load**.
   - Confirm your score is **90 or above** (this codebase is built to score 95–100).

---

## Step 6: Submit Repository & Live Website Links

Double-check you submit both links:
- **GitHub Repository URL:** `https://github.com/<your-username>/upachargo`
- **Live Website URL (HTTPS):** `https://<your-username>.github.io/upachargo/`

---

## Step 7: Viva Preparation Cheat Sheet

Review these common examiner questions so you can answer confidently in your own words:

### 1. What problem does UpacharGo solve, and how does it link to UN SDG 3?
> In Nepal, people often struggle to find which nearby pharmacies are open late at night or on Saturdays. UpacharGo is a fast, zero-dependency local pharmacy directory that supports **UN SDG 3 (Good Health and Well-being, Target 3.8)** by making essential medicine access easier to discover.

### 2. Why did you use pure HTML, CSS, Vanilla JS, and JSON instead of a framework or backend?
> A static architecture loads fast even on slow mobile networks, needs zero build tools or servers, costs nothing to host on GitHub Pages with HTTPS, and keeps the code transparent and easy to maintain.

### 3. How does `fetch('./data.json')` work, and what happens if it fails?
> In `script.js`, `fetchPharmacies()` uses `async/await` with `fetch('./data.json', { cache: 'no-cache' })`. While loading, skeleton cards appear (`#loading-state`). If the HTTP response is not OK or the network fails (for example, opening via `file://`), a `try/catch` block shows `#error-state` with a **Retry** button.

### 4. How does `localStorage` work in your project?
> We store three JSON keys in `localStorage` (wrapped in `try/catch` for safety):
> - `upachargo_favourites_v1` — bookmarked pharmacy IDs (synced to the navbar counter across all 5 pages).
> - `upachargo_custom_pharmacies_v1` — pharmacies submitted through `add.html`.
> - `upachargo_theme_v1` — light/dark mode preference (defaults strictly to light mode).

### 5. How do shareable filtered URLs work?
> Whenever a filter changes on `directory.html`, `syncFiltersToURL()` builds a query string with `URLSearchParams` (e.g. `?city=Kathmandu&h24=1&sort=duration-desc`) and updates the address bar without reloading using `window.history.replaceState()`. When someone opens that link, `readFiltersFromURL()` restores the exact same filters automatically.

### 6. How does the Insights bar chart work without any charting library?
> `renderInsightsChart()` groups pharmacy records by city, category, or average opening hours in plain JavaScript, calculates each bar's percentage width relative to the maximum value, and renders native HTML/CSS bars. Clicking any bar navigates to `directory.html` with the matching query parameter.

### 7. How did you handle security (XSS) and accessibility?
> - **Security:** All text rendered into HTML cards passes through `escapeHTML()` so user-submitted form values cannot inject scripts.
> - **Accessibility:** Semantic landmarks (`header`, `nav`, `main`, `footer`), skip-to-content link, `aria-live="polite"` result announcements, `aria-pressed` states, inline `role="alert"` form errors, keyboard focus rings, and WCAG AA contrast ratios.

### 8. How does HTTPS, caching, and DNS work on GitHub Pages?
> - **DNS:** Translates `<username>.github.io` into GitHub Pages IP addresses (`A`/`AAAA` records).
> - **HTTPS:** GitHub Pages provides a TLS certificate so traffic between browser and server is encrypted.
> - **Caching:** GitHub Pages sends `Cache-Control` and `ETag` headers so static assets (`style.css`, `script.js`) load quickly on repeat visits, while `data.json` uses `no-cache` to keep listings fresh.
