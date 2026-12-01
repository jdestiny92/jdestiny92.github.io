# The Church in Edison — Spiritual Walk App (MVP)

A responsive, single-file web application designed for **The Church in Edison** to help believers privately track their spiritual journey while offering an opt-in oversight hub for church leadership.

---

## 1. Application Goal & Core Philosophy

The primary goal of the **Spiritual Walk App** is to provide a calm, personal digital companion for members of a non-denominational Christian church to reflect on their walk with the Lord, record prayer burdens, set spiritual goals, and chronicle their testimony.

### Key Pillars
* **Dual-Access Architecture:**
  * **Member Access (Personal View):** A private, distraction-free space focused on daily reflection, prayer, goal tracking, and personal testimony.
  * **Leadership Access (Oversight View):** A pastoral hub allowing elders and ministry leaders to view high-level church discipleship health and review member profiles.
* **Privacy-First & Opt-In Sharing:** To foster psychological safety and trust, spiritual data is controlled by the individual. Every major section (*Faith Journal*, *Spiritual Goals*, *Prayer Burdens*, *My Christian Life*, and *Profile*) features a **page-level "Share with Leadership" checkbox** so members choose exactly what they want to open up for pastoral care and shepherding.
* **Grace Over Gamification:** The app intentionally avoids competitive leaderboards or guilt-inducing streaks. Instead, it highlights personal encouragement through a daily Bible verse and a gentle *"Accomplishments to Celebrate"* summary.
* **Zero-Setup MVP Persistence:** Built as a self-contained HTML file using browser `localStorage`, allowing the entire application to be opened and tested immediately on any device without a backend server.

---

## 2. Design Choices & UX Architecture

### Aesthetic & Color Palette
Rather than a stark corporate dashboard, the app uses a warm, earthy, and reflective palette configured via Tailwind CSS:

| Token Name | Hex Code | Purpose |
| :--- | :--- | :--- |
| `cream` | `#FBF9F5` | Main page canvas background (easier on the eyes than pure white) |
| `stoneBg` | `#F3F0EA` | Header, sidebar, and mobile navigation bar surfaces |
| `charcoal` | `#2C2A29` | Primary body and heading text (softer contrast than pure black) |
| `olive` | `#4A5D4E` | Primary accent for active navigation tabs, buttons, and lifetime stats |
| `terracotta` | `#A65D37` | Secondary accent for Year-to-Date stats and the Leadership Oversight banner |
| `gold` | `#D4A373` | Warm callout accents (such as the guidance prompt in *My Christian Life*) |

### Typography
* **Headings & Scripture (`Lora`):** A warm, classic serif font used for titles, headers, and Bible verses to give the app a timeless, devotional feel.
* **Body & UI Controls (`Plus Jakarta Sans`):** A clean, modern sans-serif font ensuring crisp readability for form inputs, dates, buttons, and journal entries across all screen sizes.

### Responsive Breakpoints
The interface adapts smoothly across three target device classes using Tailwind's mobile-first utility classes:
* **Phone (`< 768px`):** Single-column vertical stack with a fixed **bottom navigation bar** (`md:hidden`) for thumb-friendly switching between all 6 tabs.
* **Laptop & Desktop/Monitor (`≥ 768px`):** Expands into a balanced flex layout featuring a persistent **left-hand sidebar** (`hidden md:flex w-64`) paired with a readable, centered main content column (`max-w-4xl`).

---

## 3. Detailed Breakdown of the HTML Code (`index_2.html`)

The entire application lives inside a single HTML file organized into five distinct architectural layers.

### A. Document `<head>` & Styling Setup
* **Tailwind CSS CDN & Custom Config:** Loads Tailwind CSS via CDN and extends the default theme with the custom church color palette (`cream`, `stoneBg`, `charcoal`, `olive`, `terracotta`, `gold`).
* **Google Fonts & Base CSS:** Imports `Lora` and `Plus Jakarta Sans`, applying the sans-serif font to `body` and the serif font to `h1, h2, h3`, and `.serif-font` classes.

### B. Global Shell & Navigation
* **Top Header (`<header>`):** A sticky top bar displaying the church branding (*The Church in Edison — Spiritual Walk App*). Kept intentionally minimal (username and role-switching controls were moved out of the global header to reduce clutter).
* **Desktop/Laptop Sidebar (`<aside>`):** Contains the 6 primary navigation buttons (`Home`, `Faith Journal`, `Spiritual Goals`, `Prayer Burdens`, `My Christian Life`, `Profile`), each wired to `switchTab(tabId)` with a `data-tab` attribute for active state styling.
* **Mobile Bottom Bar (`<nav>`):** Mirrors the 6 navigation tabs at the bottom of the screen on smaller viewports using compact icons and labels.

### C. Application Views (Inside `<main>`)
Each view is a `div` with the class `.tab-content`. Only the active tab is visible; all others carry the `hidden` class.

1. **Home (`#tab-home`):**
   * **Daily Encouragement Banner:** A gradient `olive` card showcasing a daily scripture verse (*Psalm 119:105*).
   * **Welcome Message:** A centered, italicized greeting (`Welcome back Julian. God bless you always 🙏`) that dynamically pulls the user's English name from their profile.
   * **Accomplishments to Celebrate:** A 3-card responsive grid (`grid-cols-1 sm:grid-cols-3`) displaying live **Lifetime** and **Year to Date (YTD)** counts for:
     * *Journal Entries Posted*
     * *Goals Achieved*
     * *Prayers Answered*
   * **The Church in Edison Events:** A dynamic list (`#eventsList`) of upcoming local church gatherings, prayer meetings, and small group times.

2. **Faith Journal (`#tab-journal`):**
   * Features a page-level **Share with Leadership** checkbox (`#journalPageShared`) and a `+ New Entry` button.
   * Renders titleless reflection cards (`#journalList`) displaying pure blocks of text, the date added, and a delete action.

3. **Spiritual Goals (`#tab-goals`):**
   * Mirrors the clean UX of the Prayer Burdens page.
   * Features a page-level **Share with Leadership** checkbox (`#goalsPageShared`) and a `+ Spiritual Goal` button.
   * Displays each goal with its status badge (`Active` vs. `Achieved`), dual date tracking (**Added** and **Achieved**), a `Toggle Status` button, and a `Delete` button.
   * **Smart Sorting:** Automatically sorts uncompleted (`Active`) goals to the top, followed by `Achieved` goals in descending chronological order.

4. **Prayer Burdens (`#tab-prayers`):**
   * Features a page-level **Share with Leadership** checkbox (`#prayersPageShared`) and a `+ Prayer Burden` button.
   * Displays each burden with its status (`Active` vs. `Answered`), dual date tracking (**Added** and **Answered**), `Toggle Status`, and `Delete` controls.
   * Uses the same smart sorting logic as Spiritual Goals (active burdens first, answered burdens in descending order).

5. **My Christian Life (`#tab-christian-life`):**
   * Features a page-level **Share with Leadership** checkbox (`#christianLifeShared`).
   * Includes a warm amber/gold callout box encouraging detailed reflection on meaningful human and spiritual events.
   * Provides four structured, real-time autosaving textareas: **1. Childhood**, **2. Adolescence**, **3. Young Adulthood**, and **4. Adulthood**.

6. **Profile (`#tab-profile`):**
   * Houses the **Share Profile** checkbox and the **Switch to Leadership View** button.
   * **Profile Picture Section:** Accepts an optional image URL and renders a live circular preview (`#profilePicPreview`).
   * **Personal & Spiritual Grid:** Includes inputs for:
     * *English Name* (defaults to `Julian`)
     * *Chinese Name* & *Pinyin* (formatted dynamically in parentheses)
     * *Year Born* (automatically calculates and displays current Age)
     * *Phone Number*
     * *Year Saved* & *Year Baptized* (automatically calculates and displays `yrs since`)
     * *Small Group* (defaults to `English`)
     * *Function in the Body of Christ* (defaults to `Shepard`)
     * Dropdown selectors for *Frequency of Bible Reading* and *Frequency of Speaking / Leading from the Lord* (both default to `Weekly`).

7. **Leadership Oversight Hub (`#tab-leadership`):**
   * Accessible via the role toggle on the Profile page; includes a **Switch to Member View** button to return.
   * Displays a `terracotta` oversight banner, 3 church-wide metric cards (*Active Members*, *Pending Baptisms*, *Small Group Assimilation*), and a simulated **Member Directory** (`#leadershipMemberList`) that reflects the current user's live profile data and opt-in sharing status alongside sample church members.

### D. Interactive Modals
Three lightweight overlay modals (`fixed inset-0 bg-black bg-opacity-40`) handle creating new items without leaving the current page:
* `#journalModal`: Captures reflection text for a new Faith Journal entry.
* `#goalModal`: Captures the title for a new Spiritual Goal.
* `#prayerModal`: Captures the request text for a new Prayer Burden.

### E. JavaScript Application Logic (`<script>`)
All interactivity and state management are handled with vanilla JavaScript—no external JS frameworks required:
* **Data Schema & Persistence (`defaultData`, `saveData`):** Initializes pre-populated sample data for Julian on first load and persists all changes to `localStorage` under the key `edison_church_app_v3`.
* **Navigation & Role Management (`switchTab`, `toggleRole`):** Controls view visibility, updates active styles on both desktop and mobile nav bars, and hides member tabs while in Leadership mode.
* **Live Calculations (`updateProfileCalculatedLabels`, `render`):**
  * Dynamically computes Age, Years Saved, and Years Baptized against `CURRENT_YEAR`.
  * Dynamically tallies Lifetime and Year-to-Date (YTD) metrics on the Home dashboard whenever entries are added, deleted, or toggled.
* **Autosave & CRUD Handlers:**
  * `updateProfileField()`, `updateChristianLifeStage()`, and `updatePageShared()` save keystrokes and checkbox toggles directly to `localStorage` without triggering a full DOM re-render (preventing input focus loss).
  * `saveJournalEntry()`, `saveGoalEntry()`, `savePrayerEntry()`, `toggleMilestoneStatus()`, `togglePrayerStatus()`, and `delete*()` update state arrays and re-render the UI immediately.

---

## 4. How to Run Locally

1. Save `index_2.html` anywhere on your computer or mobile device.
2. Double-click the file to open it in any modern web browser (Chrome, Safari, Edge, Firefox).
3. *(Note: An internet connection is required on load to fetch Tailwind CSS and Google Fonts via CDN.)*
4. To reset all data back to the default sample state, clear your browser's `localStorage` or run `localStorage.removeItem('edison_church_app_v3')` in the browser developer console and refresh.

---

## 5. Next Steps for Production (Post-MVP)

When transitioning this MVP into a live multi-user web application for The Church in Edison:
1. **Backend & Database:** Migrate the `localStorage` JSON schema to a cloud database (such as **Supabase** or **Firebase**).
2. **Authentication & RBAC:** Implement real user login and Row-Level Security (RLS) so that Leadership accounts can query real member records *only* where the corresponding page-level `shared` boolean is `true`.
3. **Dynamic Daily Verses & Event Management:** Connect the Home page's Bible verse to a rotating scripture array or API, and allow leaders to add/edit upcoming church events directly from the Leadership Hub.

---

## 6. Translation Requirements (Required for All New Text)

The app supports four languages, selected in the **Profile** section: **English (`en`)**, **Chinese, Simplified (`zh`)**, **Spanish (`es`)**, and **Korean (`ko`)**. Translations are stored in the `TRANSLATIONS` object in `index.html`, with one block per language.

**Rule:** Any new text-based UI content (labels, buttons, headings, placeholders, popups, messages, empty-state text, and so on) must have a translation for **all four languages**: English, Chinese (Simplified), Spanish, and Korean. Text that is not translated will not change when the language is switched.

### How to add new text
1. **Add a key to all four language blocks** (`en`, `zh`, `es`, `ko`) in `TRANSLATIONS`, using the same key name in each block. Example:
   ```js
   deleteConfirmTitle: "Delete permanently?",     // en
   deleteConfirmTitle: "永久删除？",               // zh
   deleteConfirmTitle: "¿Eliminar permanentemente?", // es
   deleteConfirmTitle: "영구적으로 삭제하시겠습니까?",  // ko
   ```
2. **Reference the key in the HTML or JavaScript:**
   * Static HTML text: add `data-i18n="yourKey"` to the element.
   * Text built in JavaScript: use `t('yourKey')`.
   * Text with placeholders: use `t('yourKey', { name: value })` with a `{name}` placeholder in the translation. Escape user-supplied values with `escapeHtml()` before placing them in HTML.
3. **Verify** by switching the language in the Profile section and confirming that the new text changes in all four languages.

### Notes
* **Fallback:** If a key is missing in the current language, the app shows the English text. If it is also missing in English, the raw key name appears on screen. This makes missing translations easy to spot, but they should still be added before release.
* **User-entered content is not translated.** Journal entries, goal titles, prayer requests, names, and other text typed by members are shown exactly as entered.
* **Status names, frequencies, and group names** are translated through the lookup maps (`STATUS_KEYS`, `FREQ_KEYS`, `GROUP_KEYS`). A new option in one of these lists also needs a key in all four language blocks and an entry in the matching map.

---

## 7. Readme Change Policy

Changes to this readme must be **approved by the user before they are finalized**. Do not update the readme as part of a feature change, a bug fix, or any other work unless the user has asked for that update. When a readme change is requested, make the proposed edit, show it to the user, and wait for their approval before treating it as final.