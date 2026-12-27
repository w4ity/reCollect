<div align="center">
  <img src="banner.png" alt="reCollect — all your movies, series, anime and manga in one app" width="100%">
</div>

<div align="center">

![Version](https://img.shields.io/badge/version-2.0.0-14b8a6?style=flat-square)
![Platform](https://img.shields.io/badge/Android-7.0%2B-3ddc84?style=flat-square&logo=android&logoColor=white)
![Size](https://img.shields.io/badge/size-3.5&nbsp;MB-blue?style=flat-square)
![License](https://img.shields.io/badge/license-proprietary-red?style=flat-square)

**[⬇️ Download reCollect v2.0.0](reCollect-v2.0.0.apk)** · [What's new](#-whats-new) · [Installation](#-installation)

</div>

---

## 🎬 What is reCollect?

**reCollect** is your personal entertainment collection: an Android app to keep track of everything you **watch** (movies, series and anime) and everything you **read** (manga), with a polished dark design built mobile-first.

Unlike other tracking apps, **your data is 100% yours**: it stays on your device, works offline, and you can export it anytime. No accounts, no sign-up, no servers.

## ✨ Features

**Your collection**
- 📺 Track **movies, series, anime and manga** in one place
- ➕ One-tap progress: add an episode or chapter with a single button and watch your progress update in real time
- 🎯 Watch states: *In progress, Completed, Planning, Dropped*
- ⭐ Rate your titles with **half-star precision** (3.5, 4.0…)
- 🔍 Vault with search, type & status filters, sorting, and list or grid views

**Discover what to watch**
- 🔥 **Trending** section with posters and community ratings (data from [TMDB](https://www.themoviedb.org))
- 🛡️ Duplicate detection when you add a title you already own

**Make it yours**
- 🎨 **11 color themes** (Midnight, Sunset, Forest, Ocean, Rose, Light, plus 5 pastel themes: Lilac Cinema, Peach & Ribbon, Moonlit Night, Bubblegum Pink, Cat Sunset) and a **custom accent color**
- 🌍 Available in **English, Spanish and Russian**
- 🏆 **Achievements**, **Genre Radar** & viewer archetypes, **shareable taste cards** (4:5 / 9:16 PNG), and weekly discovery challenges
- 👋 Welcome tutorial to get you started in 30 seconds

**Your data, safe**
- 💾 **Offline-first**: everything works without a connection
- 📥📤 **Backup & restore** to a single JSON file (including your activity log), with an automatic snapshot before any import
- 🔄 **Import your history** from **Letterboxd**, **MyAnimeList**, and **AniList**
- 🧯 Data protection under the hood: atomic writes, quarantine for corrupted data, and undoable actions

## 📸 Screenshots

| Home & progress | Library | Trending |
|:---:|:---:|:---:|
| ![Home screen with episode progress](capturas/01-inicio-progreso.png) | ![Library with filters](capturas/02-biblioteca.png) | ![Trending with posters](capturas/03-tendencias.png) |
| **Add & smart search** | **Detail & ratings** | **11 themes & languages** |
| ![Add with smart search](capturas/06-anadir-busqueda.png) | ![Detail sheet with rating](capturas/07-detalle.png) | ![Themes, colors and languages](capturas/04-temas-idiomas.png) |
| **Profile & stats** | **Genre Radar** | **Activity & habits** |
| ![Profile stats overview](capturas/08-perfil-stats.png) | ![Genre Radar and archetype](capturas/12-radar-generos.png) | ![Activity log and diary](capturas/13-actividad-diario.png) |
| **Shareable taste card** | | |
| ![Share card preview](capturas/14-share-card.png) | | |

## 📥 Installation

> **Requirements**: Android 7.0 or newer · ~3.5 MB of space
> **Devices**: works on phones and tablets from any manufacturer (Samsung, Xiaomi, Pixel, Motorola…) — the app contains no device-specific code and adapts to any screen size and aspect ratio, including the latest Android 15+ edge-to-edge displays.

> [!TIP]
> **Updating from an older version?** Before installing `v2.0.0`, the safest and easiest step is to export a **manual JSON backup** from **Profile / Stats → Settings → Backups**. If Android asks you to uninstall the previous version before installing the new APK, simply install `v2.0.0` and restore your backup afterward — all your titles, ratings, and history will come right back.

1. **Download** the APK: **[reCollect-v2.0.0.apk](reCollect-v2.0.0.apk)** (download button at the top right of the page that opens)
2. **Open the file** on your phone
3. If Android warns you about installing from an *unknown source*, accept — this is normal for apps installed outside the Play Store. The app is digitally signed by its author
4. Done! Open reCollect and add your first title (or restore your backup) 🎉

<details>
<summary><b>Installation problems?</b></summary>

- **"Installation blocked"**: go to Settings → Security (or Settings → Apps → Special access) and allow *Install unknown apps* for your browser or file manager.
- **"App not installed"**: make sure the APK downloaded completely (it should weigh ~3.5 MB) and that you're on Android 7.0 or newer.
- **Updating from an older version**: export a manual JSON backup first just in case; if installing on top fails, uninstall the old version, install `v2.0.0`, and restore your backup.
</details>

## 🔒 Privacy

- Your data lives **only on your device** (local storage). Nobody else can see it — not even me.
- reCollect **does not collect, track or send** any personal information to any server.
- The only network usage is fetching **trending titles and search results from TMDB**. Without a connection, the app keeps working as usual.
- Storage permissions are used exclusively to **export/import your backups**.

> This product uses the TMDB API but is not endorsed or certified by TMDB.

## ❓ FAQ

**Is it free?**
Yes, completely. No ads, no purchases, no subscriptions.

**Is there an iOS version?**
Not for now — Android only.

**Why isn't it on the Play Store?**
It's a personal project shared with friends. Publishing on the Play Store takes extra paperwork; it may come in the future.

**What happens if I uninstall the app?**
Your data is deleted. Before uninstalling or switching phones, export a backup from **Stats → Backups**.

**Can I move my data to another phone?**
Yes: export the backup on the old phone, send the file to yourself (WhatsApp, email…), and import it on the new one.

## 📋 What's new

### v2.0.0 — *December 2026*

The biggest reCollect update yet — a full UI/UX overhaul, Genre Radar, activity tracking, and external importers:

- 🧭 **Genre Radar & Viewer Archetypes**: interactive 6-axis hexagon chart comparing *Movies & Series* vs *Anime & Manga* with Count/Affinity/Comparison modes, taste insights, achievements, and weekly discovery challenges
- 🖼️ **Shareable Taste Cards**: export your Genre Radar and archetype as a crisp **4:5 or 9:16 PNG** card, or copy a localized text summary
- 📊 **Profile & Stats overhaul**: rebuilt **Overview**, **Genre Radar**, and **Activity & Habits** tabs with accurate multi-season episode counts, real `runtimeMin`, rewatch multipliers, rating histogram, and top 4 favorites
- 📅 **Activity Ledger, Streaks & Diary**: daily/weekly/monthly stacked activity chart, active/best streaks, and chronological watch/read diary with full undo/rollback support
- 🔄 **External Importers**: bring your history from **Letterboxd**, **MyAnimeList**, and **AniList** with automatic TMDB/AniList resolution, deduplication, and import undo
- 🎨 **11 themes & visual polish**: Midnight, Sunset, Forest, Ocean, Rose, Light, plus 5 pastel themes (*Lilac Cinema*, *Peach & Ribbon*, *Moonlit Night*, *Bubblegum Pink*, *Cat Sunset*) with subtle decorative SVGs and a custom accent color
- ✨ **UI/UX refinement (`unslop` pass)**: nested radii, unified easing, elevated `+1` controls, Home `Recent` rail bubbling updated titles, and smarter auto-`COMPLETED` progression on final episode/chapter increments
- 🛡️ **Reliability & i18n hardening**: full `en`/`es`/`ru` parity (including Russian genre mapping), diacritic-insensitive search, circuit breakers & discover fallback for Trends, atomic v6 backup round-trips (including `activityLog`), and 413 passing automated tests

### v1.2.3 — *October 2026*

Honest time tracking:

- ⏱️ **Time watched now counts everything**: completed movies with their real runtimes, series & anime by episodes × per-episode length (fetched from TMDB/AniList/Jikan/Kitsu, with sensible estimates when unknown) and manga chapters at ~4 min each
- 🛠️ Fixed an old inconsistency where movies completed via "Done" weren't flagged as watched — your existing library counts fully, no action needed

### v1.2.2 — *October 2026*

Compact settings:

- ⚙️ **Settings card**: Theme & accent, Language and Backups & tutorial are now three tidy rows that expand in place — same features, a third of the space

### v1.2.1 — *October 2026*

Stats & Trends redesign:

- 📊 **Stats tab rebuilt**: lifetime counters that always grow (movies watched, episodes, chapters read, time watched) replace the misleading completion ring and the 4 total milestones
- 🧱 Your collection is now a composition bar with per-type breakdown rows that take you straight to the filtered vault
- 🔥 **Trends redesigned**: a #1 featured pick on top and a compact type switcher (Movies · Series · Anime · Manga) with dense rows — no more 4 side-scrolling carousels
- ➕ **One-tap add** from Trends: the "+" button adds a title straight to your collection (titles you already own show a green check)
- 🌍 Fully localized, including the new stats

### v1.2.0 — *October 2026*

UI refinement pass:

- ▶️ **Continue** section reworked: unwatched movies get a direct *Mark as watched* button instead of a meaningless progress stepper; series/anime/manga keep the stepper with larger 44 px buttons
- 🎛️ **Vault filters** are now two always-visible rows (status + type with icons) — type filters are no longer hidden behind a horizontal scroll
- 🧩 **Add form**: the selected type tile now shows its own color gradient with a check badge (previously barely visible), and the rating control is compact inline stars
- 🌍 Progress text like "6 episodes left" is now fully localized, and progress bars follow your theme accent color

### v1.1.0 — *October 2026*

Big quality-of-life update:

- 🛡️ **Deep data safety**: atomic writes, quarantine if data gets corrupted, and an automatic snapshot before every restore/import
- ↩️ **Undo** destructive actions (delete, mark as completed…) from snackbar notifications
- 🛡️ **Duplicate warning** when adding a title that's already in your collection
- 🎨 **Forest / Ocean / Rose themes** + a pick-your-own accent color
- 🌍 Interface in **English, Spanish and Russian**
- ⭐ Half-star ratings
- 🏆 Achievement system
- 👋 **First-run tutorial** for new users
- 🖼️ Automatic cover compression (saves space without losing quality)
- 📱 Adapted to Android 15+ edge-to-edge *safe areas*

<details>
<summary><b>v1.0.0 — first release</b></summary>

- Movie, series, anime and manga tracking with per-episode/chapter progress
- Vault with filters, search, sorting and views
- Trending titles from TMDB
- JSON backup & restore
- Dark mobile-first design, 100% offline
</details>

## 🛠️ Technologies

React · Vite · Tailwind CSS · Zustand · Capacitor · Data from TMDB

*(The app is distributed as a compiled APK only; the source code is not public.)*

## 📄 License

reCollect is **proprietary** software — see [LICENSE](LICENSE). You may use it and share it with friends as-is; decompiling it, reusing its code or assets, or distributing it for profit is not allowed.

---

<div align="center">
  <sub>Made with ❤️ by a movie & manga enthusiast · Suggestions? Drop me a line!</sub>
</div>
