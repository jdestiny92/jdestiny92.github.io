# Walk with the Lord — Spiritual Walk App (MVP)

A responsive, single-page web app that helps believers keep a private record of their walk with the Lord and choose what to share with others in the church. It is intended for **multiple churches to sign up for and use**.

> **Scope change:** the app was first designed only for The Church in Edison. It is now intended for any number of churches.
>
> **Where the MVP stands:** there are no accounts, no church sign-up and no server. Everything a member enters stays in one browser. Other members, their journeys and the events are sample data from The Church in Edison. A second church, Iglesia Torre Fuerte, can be chosen but has no members, events or small groups of its own.

---

## 1. Goal & Principles

The app is a calm personal companion for members of non-denominational Christian churches: to reflect, record prayer burdens, set spiritual goals and write down their testimony.

* **Private by default:** nothing is shared until the member chooses. Each of *Faith Journal*, *Spiritual Goals*, *Prayer Burdens*, *My Christian Life* and *Profile* has its own **Share** button for picking churches, small groups or individual people.
* **Grace over gamification:** no leaderboards or streaks, just a daily verse, a gentle *Accomplishments to Celebrate* summary and encouragement from the feed.
* **No setup:** one HTML file plus a few assets, with data kept in the browser's `localStorage`.

---

## 2. Features

### Home
* **Daily Encouragement:** one verse for each day of the year (365 verses).
* **Welcome message** with the member's name and profile picture.
* **View a Saint's Journey:** a read-only view of the sections another member has shared with you. Their writing is translated into your language only where the browser has a built-in translator (such as recent desktop Chrome). Elsewhere it appears as written, and topic labels are never translated.
* **Accomplishments to Celebrate:** *Lifetime* and *Year to Date* counts of journal entries, goals achieved and prayers answered. An empty card links to the page where you can add the first one.
* **Activity Feed:** up to 10 recent updates from members who have shared with you.
* **Church Events:** each card shows the church, meeting name, time, place and a Zoom link. The church-wide meetings also have a Maps button.

### Faith Journal
* **Text entries** and **image entries**, each with an optional topic. **Speak** dictates text where the browser supports it.
* **Image entries** take JPEG, PNG or WebP and require a description. The picture appears only after tapping its placeholder.
* Each card can be **minimized** to its date and Delete button, and maximized again.
* **Export** and **Import** as CSV (see section 3).

### Spiritual Goals and Prayer Burdens
* Add, mark as achieved or answered, and delete. Both the date added and the date completed are kept.
* Active items are listed before completed ones.

### Shared by Journal, Goals and Prayers
* Entries are grouped into collapsible years.
* **Filter by topic** dropdown (*No Filter* shows everything). It appears once an entry has a topic.
* Deleting asks for confirmation and is permanent.

### My Christian Life
Four sections (*Childhood*, *Adolescence*, *Young Adulthood*, *Adulthood*), each with **Speak** and **Save**. Saving asks for confirmation.

### Bible
The Recovery Version shown inside the app. You can save your book, chapter and verse.

* **Chinese:** [recoveryversion.com.tw](https://recoveryversion.com.tw/) (`/verse/<book number>/<chapter>?verse=<verse>`). It opens in Traditional characters, and its own button switches to Simplified.
* **Other languages:** [text.recoveryversion.bible](https://text.recoveryversion.bible/).

### Profile
Picture (upload or URL), language, English and Chinese names (pinyin is generated), phone, year born (with age), church, small group, years saved and baptized (with the time since), function in the Body, how often you read the Bible and speak or lead, and how much of the Bible you have read.

* **Church:** *The Church in Edison* (default), *Iglesia Torre Fuerte* or *None*.
* **Small group:** the named groups (*English*, *Edison 1*, *Edison 2*, *Westfield*, *Other*) belong to The Church in Edison. Any other church choice offers only *Other*.

### Sharing
The window goes **Everyone → church → small group → person**. Picking a church or group includes everyone in it. Changes apply on **Save**. When a section is shared with no one, the window says so.

### Music and language
Background music starts automatically where the browser allows it, and the header button pauses it. The interface, event cards and Bible book names are available in English, Chinese (Simplified), Spanish and Korean. Still in English: the daily verse, sample entries and CSV column names. Names of people and churches are not translated.

---

## 3. Data

### Where it is stored

| `localStorage` key | Holds |
| :--- | :--- |
| `edison_church_app_v3` | Profile, entries, goals, prayers, testimony, sharing choices, member list |
| `edison_church_app_img_<entry id>` | One journal image each |
| `edison_church_app_language` | Chosen language |
| `edison_church_app_bible_place` | Saved Bible place |
| `edison_church_app_music_paused` | Whether music is paused |

* The key names still say `edison_church_app`. Renaming them would lose what people have already saved unless it is converted.
* Events are always read from the code, not from saved data. Their translated names and times are in `TRANSLATIONS`, keyed by event id.
* Sharing is saved for each section as `churches`, `groups` and `people`. A group is stored by its name for The Church in Edison and as `Church|Group` for any other church.
* Browsers limit how much can be stored. A message appears when something does not fit. A header meter showing storage use exists in the code but is commented out.

### Image processing
Images are converted to lossy WebP: longest edge at most 2560 px, quality starting at 82 and lowered to as little as 60, then resized further until the file is 1 MB or less. Rotation is applied and EXIF data (including location) is removed. Browsers that cannot write WebP download an encoder (`@jsquash/webp`) when first needed. Since storage is small, only a few images fit.

### CSV format
Columns: `date, entry_type, content, topic, description`

| `entry_type` | `content` | `description` |
| :--- | :--- | :--- |
| `Text` | The journal text | Empty |
| `Image` | The image's web address | The image's description |

* Export lists every entry, newest date first.
* Until images have real storage locations, exported image rows use the placeholder `https://www.walk-with-the-lord.com/images/image-799`.
* **A CSV export is not a backup of photos**: it holds no picture data.
* Import adds to the journal and never replaces anything. It skips duplicates and invalid rows. Image addresses must start with `https://`.

---

## 4. Design

| Token | Hex | Purpose |
| :--- | :--- | :--- |
| `cream` | `#FBF9F5` | Page background |
| `stoneBg` | `#F3F0EA` | Header, sidebar and bottom bar |
| `charcoal` | `#2C2A29` | Text |
| `olive` | `#4A5D4E` | Main buttons and active navigation |
| `terracotta` | `#A65D37` | Year-to-date numbers on another member's journey |
| `gold` | `#D4A373` | Callout accents |

The accomplishment numbers on your own Home page are black.

* **Fonts:** `Lora` for headings and verses, `Plus Jakarta Sans` for everything else.
* **Phone (under 768px):** one column with a bottom navigation bar.
* **Wider screens:** a left sidebar and a centered content column.
* **Navigation:** Home, Faith Journal, Spiritual Goals, Prayer Burdens, My Christian Life, Bible, Profile.

---

## 5. Code Layout

| File | Purpose |
| :--- | :--- |
| `index.html` | The whole app: markup, translations and JavaScript |
| `Christ-is-the-Tree-of-Life.mp3` | Background music |
| `365_randomized_bible_verses.csv` | Source of the daily verses, which are copied into `index.html` |
| `logo*.png` | Header logo and icons |

Loaded from the internet: Tailwind CSS, Google Fonts, `pinyin-pro`, the two Bible sites and, only where needed, the WebP encoder.

---

## 6. How to Run

1. Keep the files of this folder together.
2. Open `index.html` in a modern browser, or serve the folder with any static web server (some features, such as dictation, may need that).
3. An internet connection is needed for the items listed in section 5.
4. To reset to the sample data, delete every `localStorage` key that starts with `edison_church_app` and reload.

---

## 7. Next Steps for Production

1. **Church sign-up and data separation:** each church registers and manages its own members, small groups, events, meeting links and map address, and no church sees another's data unless a member shares it. Today these are fixed in the code.
2. **Backend and database:** move data from `localStorage` to a cloud database (such as Supabase or Firebase).
3. **Accounts and access rules:** real sign-in, with sharing choices enforced by the server. Today they are only recorded in the browser and nothing is sent to anyone.
4. **Image storage:** upload images to S3 and use those addresses in the app and in CSV files.
5. **Event management:** let each church edit its events in the app.
6. **Translation on every device:** translate shared writing through a server, using a service that does not keep the text (Azure Translator states this), and tell members their shared writing is sent for translation.
7. **Leadership view (idea, not built):** an oversight page for elders that shows only what members have shared with them.

---

## 8. Translation Requirements (Required for All New Text)

The app supports four languages, selected in the **Profile** section: **English (`en`)**, **Chinese, Simplified (`zh-Hans`)**, **Spanish (`es`)**, and **Korean (`ko`)**. Translations are stored in the `TRANSLATIONS` object in `index.html`, with one block per language.

**Rule:** Any new text-based UI content (labels, buttons, headings, placeholders, popups, messages, empty-state text, and so on) must have a translation for **all four languages**: English, Chinese (Simplified), Spanish, and Korean. Text that is not translated will not change when the language is switched.

Events are part of this rule: each event id needs `event<id>Title` and `event<id>Time` in all four blocks. A new Bible-language list goes in `BIBLE_BOOK_NAMES`.

### How to add new text
1. **Add a key to all four language blocks** (`en`, `zh-Hans`, `es`, `ko`) in `TRANSLATIONS`, using the same key name in each block. Example:
   ```js
   deleteConfirmTitle: "Delete permanently?",     // en
   deleteConfirmTitle: "永久删除？",               // zh-Hans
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
* **User-entered content is not translated.** Journal entries, goal titles, prayer requests, names, and other text typed by members are stored and shown as entered. The one exception is viewing another member's journey, where the browser's built-in translation is used if available.
* **Status names, frequencies, and group names** are translated through the lookup maps (`STATUS_KEYS`, `FREQ_KEYS`, `GROUP_KEYS`). A new option in one of these lists also needs a key in all four language blocks and an entry in the matching map.

---

## 9. Readme Change Policy

Changes to this readme must be **approved by the user before they are finalized**. Do not update the readme as part of a feature change, a bug fix, or any other work unless the user has asked for that update. When a readme change is requested, make the proposed edit, show it to the user, and wait for their approval before treating it as final.