# NEXFLIX — Premium World-Class OTT Streaming Platform

![NEXFLIX Brand](https://images.unsplash.com/photo-1518709268805-4e9042af9f23?w=1920&auto=format&fit=crop&q=80)

**NEXFLIX** is a complete, production-quality, visually stunning OTT streaming platform frontend inspired by Netflix, Apple TV+, Amazon Prime Video, and Disney+ Hotstar. Engineered with a deep black cinematic design system, advanced motion graphics, responsive multi-column layouts, and complete frontend functionality.

---

## 🌟 Key Highlights & Engineering Features

### 1. Pure Vanilla Architecture (Zero Framework Overhead)
- **HTML5 & CSS3** with modular semantic markup.
- **Vanilla JavaScript (ES6+)** with dedicated service modules and event buses.
- **Tailwind CSS** with a custom cinematic color palette and token extensions.
- **Swiper.js 11** for hardware-accelerated touch and desktop horizontal carousels.
- **GSAP 3** for coordinated cinematic banner reveals, staggered card transitions, and micro-interactions.
- **LocalStorage Persistence** for watchlists, continue-watching progress, search history, and profile settings.
- **No Node.js backend or database required**: Zero build step; open directly or run via any lightweight HTTP server.

### 2. Comprehensive 8-Page Cinematic Flow
1. **Home (`index.html`)**:
   - Auto-rotating cinematic hero banner with smooth GSAP crossfade, tagline, metadata badges, synopsis, and action buttons.
   - Dynamic **Continue Watching** carousel powered by browser localStorage.
   - **Top 10 Trending Today** row with Netflix-style giant outline numeral rank typography.
   - Curated Swiper carousels for Popular Movies, Top Rated Series, NEXFLIX Originals, Indian Cinema, Sci-Fi & Cyberpunk, Anime Masterpieces, and Award-Winning Documentaries.
2. **Movies Discovery (`movies.html`)**:
   - Live multi-dimensional filtering by genre, spoken language, release year, and minimum rating.
   - Instant search input with debounced query execution.
   - Multi-option sorting (Popularity, Highest Rating, Release Date, Alphabetical).
   - View mode switcher (Responsive multi-column poster grid vs detailed horizontal list view).
   - Pagination / "Load More" handling with result counters.
3. **TV Shows & Web Series (`series.html`)**:
   - Dedicated episodic discovery engine covering global phenomena and regional web series.
   - Season counter tags, episode badges, and filterable categories.
4. **Content Details (`details.html?id=...`)**:
   - High-definition wide 16:9 backdrop banner with left and bottom vignette gradients.
   - Rich technical specs: 4K UHD, Dolby Vision, Dolby Atmos 5.1, Subtitle formats, and Age ratings.
   - Interactive cast pills linking directly to actor search queries.
   - Integrated **Trailer Modal** playing HD previews.
   - **Season & Episode Guide** for series: Interactive season selector displaying episode thumbnails, durations, synopses, and direct "Play Episode" triggers.
   - "More Like This" recommendation engine with similarity scoring.
5. **Streaming Video Player (`player.html?id=...`)**:
   - Custom overlay HUD that auto-hides after 3 seconds of inactivity and restores on cursor movement.
   - Interactive scrubbable progress bar with hover timestamps and buffered indicators.
   - **Skip Intro** trigger button appearing during opening credits.
   - Variable playback speed controls (0.5x, 0.75x, 1.0x, 1.25x, 1.5x, 2.0x).
   - Audio & volume slider with mute toggle.
   - Native HTML5 Fullscreen API integration.
   - Full keyboard accessibility:
     - `Space` / `K`: Play & Pause
     - `M`: Mute / Unmute
     - `F`: Toggle Fullscreen
     - `Left` / `Right` Arrow: Seek backward/forward 10 seconds
     - `Up` / `Down` Arrow: Volume up/down 10%
   - Periodically saves current timestamp to `localStorage` and offers automated resume when reopened!
6. **Advanced Universal Search (`search.html`)**:
   - Full-text search engine matching titles, synopses, actors, directors, and genres.
   - Trending search chips for immediate discovery.
   - Persistent **Recent Searches** chips with one-click replay and clear capability.
   - Global search drawer modal accessible from **any page** via the navbar icon or keyboard shortcuts (`/` or `Ctrl+K` / `Cmd+K`).
7. **Watchlist / My List (`my-list.html`)**:
   - Displays all user-saved titles from `localStorage`.
   - Category filtering (All, Movies, TV Series) and sorting (Recently Added, Rating, Title).
   - Single-click remove with instant UI refresh and toast notifications.
   - Empty state with CTA to browse trending catalog.
8. **User Profile & Preferences (`profile.html`)**:
   - Multi-avatar selector with 5 customized avatars.
   - Display name and account email updates.
   - VIP Membership badge ("Ultra HD 4K Active").
   - Preferences: Default streaming resolution, default audio/subtitle language, and autoplay toggles.
   - Comprehensive streaming history manager with progress bars and "Clear All" option.

---

## 🎨 Design System & Palette

- **Primary Background**: `#08090D` (Deep cinematic void)
- **Secondary Background**: `#11131A` (Dark charcoal surface)
- **Card Background**: `#181B24` (Subtle elevated card surface)
- **Primary Accent**: `#E50914` (Nexflix Vibrant Red)
- **Secondary Accent**: `#8B5CF6` (Neon Violet for series & sci-fi)
- **Rating Accent**: `#E5A914` (IMDb Gold)
- **Primary Text**: `#FFFFFF`
- **Secondary Text**: `#A1A1AA`
- **Typography**: Plus Jakarta Sans for modern UI readability & Cinzel for brand elegance.

---

## 📂 Project Structure

```
CINEPHILE/
├── index.html              # Cinematic Home Page & Hero Rotator
├── movies.html             # Movies Discovery & Multi-Filter Catalog
├── series.html             # TV Shows & Series Explorer
├── details.html            # Content Details, Cast & Episode Guide
├── search.html             # Advanced Search Engine & History
├── my-list.html            # User Watchlist Page
├── player.html             # Custom 4K Streaming Video Player
├── profile.html            # User Profile, Preferences & History
│
├── assets/
│   ├── images/             # Static graphic assets
│   ├── icons/              # Brand icons
│   └── videos/             # Sample video assets
│
├── css/
│   ├── style.css           # Master stylesheet, animations & tokens
│   ├── input.css           # Tailwind entry directives
│   └── output.css          # Compiled CSS reference
│
├── js/
│   ├── data.js             # 55+ Title rich database & video streams
│   ├── api.js              # Data service & TMDB API integration
│   ├── utils.js            # LocalStorage persistence, card renderer, toasts
│   ├── animations.js       # GSAP motion timelines & scroll triggers
│   ├── app.js              # Shared layout, navbar blur & quick search drawer
│   ├── home.js             # Hero rotation and Swiper carousels
│   ├── movies.js           # Movies filter & sort engine
│   ├── series.js           # TV Series filter & seasons engine
│   ├── details.js          # Details banner, cast & episode manager
│   ├── search.js           # Live search indexing & recent tags
│   ├── watchlist.js        # Watchlist CRUD operations
│   ├── player.js           # Custom video player controls & keyboard shortcuts
│   └── profile.js          # Account preferences & history manager
│
└── README.md               # Complete documentation
```

---

## 🚀 Getting Started & Local Launch

The application is completely standalone and requires no compilation, npm dependencies, or backend database.

### Option 1: Python Built-in Server (Recommended)
Run in terminal from the project directory:
```bash
python3 -m http.server 8000
```
Then open your browser at:
```
http://localhost:8000
```

### Option 2: Node npx serve
```bash
npx serve .
```

### Option 3: Direct File Execution
You can also open `index.html` directly in modern web browsers (Chrome, Safari, Edge, Firefox).

---

## 🔑 Optional TMDB API Configuration
By default, NEXFLIX comes bundled with **55+ high-definition curated titles** with real TMDB poster and backdrop artwork, trailers, and demo video streams.

If you have a personal TMDB API key and wish to query the TMDB live database:
1. Click the **"TMDB API Configuration"** link in the footer of any page.
2. Enter your TMDB v3 API Key in the prompt.
3. The key is securely saved in your browser's `localStorage` and used by `js/api.js`.

---

## 📱 Responsive Viewport Testing Matrix

The layout has been verified across standard modern breakpoints:
- **Ultra-wide & Desktop**: 1920px, 1440px (Full navigation, 6-column content rows, widescreen hero)
- **Laptop & Tablet**: 1024px, 768px (Adapted multi-column layouts, touch-swipeable carousels)
- **Mobile**: 390px, 375px (Compact sticky navigation, hamburger slide-down drawer, touch-friendly player controls)

---

## 📜 License
Educational & Demonstration Platform. Licensed under the MIT License. Movie posters and backdrops are copyrighted by their respective studios via TMDB. Demo video streams are provided courtesy of the Blender Foundation (Tears of Steel, Big Buck Bunny, Sintel, Elephant's Dream).
