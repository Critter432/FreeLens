# 📷 FreeLens — Royalty-Free Photo Search

> Search over **912 million royalty-free images** across 6 major databases — all from a single HTML file.  
> No install. No server. No framework. Just open it in your browser.

![FreeLens](critter_logo.jpg)

---

## ✨ Features

- 🔍 **6 image sources** in one search bar — Openverse, Pixabay, Pexels, NASA/JPL, Unsplash, Wikimedia Commons
- 🖼 **Hover metadata overlay** — author, dimensions, date, and license badge on every tile
- 🔎 **Fullscreen HD modal** — zoom, ← → keyboard navigation, image details panel
- 💾 **Save images** — single image or bulk batch download, direct to a folder you choose
- 🕐 **Search history** — recent searches auto-saved, pin favourites with ⭐
- 🌙 **Dark / Light theme** — remembers your preference
- 🔑 **Smart API key indicator** — header button glows green / amber / red based on key status
- 📊 **Live database tally** — image counts per source displayed in the header
- 📥 **Export CSV** — save all search results as a spreadsheet

---

## 🚀 Quick Start

**No install required.**

1. Download `royalty_free_search.html`
2. Copy your `ASSPHAT_2026.mp4` into the same folder *(optional — used as the animated logo)*
3. Double-click the HTML file — it opens in your browser

> ✅ Best in **Chrome** or **Edge**  
> ✅ Works in Firefox (folder-picker saves to Downloads instead)  
> ⚠ Brave users: lower the Brave Shield for local files if downloads are blocked

---

## 🔑 API Keys

FreeLens works best with API keys. All are **free** with no credit card required.

| Source | Key needed? | Where to get it | Images |
|--------|-------------|-----------------|--------|
| **Openverse** | ✅ Client ID + Secret | Register button built into the app | 800M+ |
| **Pixabay** | ✅ API Key | [pixabay.com/api/docs](https://pixabay.com/api/docs/) | 4.5M+ |
| **Pexels** | ✅ API Key | [pexels.com/api](https://www.pexels.com/api/) | 3M+ |
| **NASA / JPL** | ❌ Optional | [api.nasa.gov](https://api.nasa.gov) — works without one | 140K+ |
| **Unsplash** | ✅ Access Key | [unsplash.com/developers](https://unsplash.com/developers) | 5M+ |
| **Wikimedia** | ❌ None needed | Works immediately, no signup | 100M+ |

**To enter your keys:** Click **⚙ API Keys** in the top-right corner of the app.  
Keys are stored in your browser's `localStorage` — you only enter them once.

### Openverse registration (built-in)
Openverse requires a free OAuth credential pair. Click **⚙ API Keys** → fill in your name and email → click **✦ Register & Auto-fill**. The app registers and fills in your credentials automatically.

---

## 📁 Files

```
FreeLens/
├── royalty_free_search.html   ← The entire app — this is all you need
├── critter_logo.jpg           ← Critter432x logo
├── ASSPHAT_2026.mp4           ← Animated logo video (add your own copy)
├── .gitignore
└── README.md
```

---

## ⌨ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Enter` | Run search |
| `← →` | Navigate images in modal |
| `Z` | Toggle zoom in modal |
| `Esc` | Close modal / settings |

---

## 🛡 License & Image Rights

**FreeLens itself:** MIT License — free to use, fork, and modify.

**Images found via FreeLens:** Each image carries its own license.  
FreeLens displays the license on every tile and in the detail panel.  
Always check the license before commercial use.  
CC0 / Public Domain images are safe for any use.

---

## 👤 Author

**Critter432x**  
Built with [Claude](https://claude.ai) by Anthropic

---

## 🌐 Part of the Critter432x suite

FreeLens is a standalone tool and also integrates with the **Critter432x Video Production Studio** *(coming soon)*.
