<div align="center">

![Scallywag Farms](assets/banner.svg)

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Canvas_2D-60_FPS-4A90E2?style=for-the-badge" alt="Canvas 2D"/>
  <img src="https://img.shields.io/badge/Firebase-Realtime_DB-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase"/>
  <img src="https://img.shields.io/badge/PWA-Installable-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white" alt="PWA"/>
  <img src="https://img.shields.io/badge/License-MIT-2ea44f?style=for-the-badge" alt="MIT License"/>
</p>

<p>
  <strong>A self-contained HTML5 &amp; Progressive Web App farming RPG</strong> with a living day/dusk/night cycle, seasonal crops &amp; mutations, wave-and-dart fishing, carnival minigames, pets, villagers, and real-time co-op multiplayer.
</p>

<p>
  <a href="#languages--tech-stack">Tech Stack</a> •
  <a href="#how-the-game-works">How It Works</a> •
  <a href="#controls">Controls</a> •
  <a href="#project-structure">Structure</a> •
  <a href="#deployment--launch">Deploy &amp; Run</a>
</p>

</div>

---

## Languages & Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **App Shell** | **HTML5** | Single-file game shell, HUD, modals, and PWA metadata (`index.html`) |
| **Styling & Layout** | **CSS3** | Glassmorphic HUD, responsive mobile breakpoints, smooth transitions, Compact HUD |
| **Core Engine** | **JavaScript (ES6+)** | Fixed-timestep 60 Hz loop, farming, fishing AI, inventory, and multiplayer sync |
| **2D Graphics** | **HTML5 Canvas 2D** | Tile world, sprites, sunbeams, dusk/night grading, fireflies, falling stars, 2-layer rain |
| **Audio & Synth** | **Tone.js (Web Audio)** | Procedural sound effects, terrain footsteps, weather ambience, and title-screen music |
| **Backend Sync** | **Firebase Realtime DB** | Room-based co-op world sync, chat, emotes, trading, duels, bounties, gifts, leaderboard |
| **Offline & Install** | **PWA (`sw.js` + Manifest)** | Offline asset caching (bypassing live Firebase traffic) and standalone installability |
| **Security Rules** | **JSON (`database.rules.json`)** | Strict shape, type, and size validation for every synced Realtime Database path |
| **CI/CD Hosting** | **GitHub Actions (YAML)** | Zero-config automated deployment to GitHub Pages on push to `main` |

---

## How the Game Works

### 1. Dynamic Day, Dusk & Night Cycle
A continuous 1,440-minute clock (`0` = 12:00 AM) drives **60fps smoothstep canvas color grading** and distinct phase-specific gameplay:

| Phase | Hours | Visuals | Active Perks & World Behavior |
| :--- | :--- | :--- | :--- |
| **Dawn** | 5:00 AM – 8:59 AM | Soft lavender-rose sky & morning mist | **Morning Dew:** +1 Energy per harvest & 3× more birds |
| **Day** | 9:00 AM – 4:59 PM | Golden diagonal sunbeams & sunlit air | **Sunlit Peak:** 15% chance for a bonus crop on harvest |
| **Dusk** | 5:00 PM – 7:59 PM | Light purple, pink & sunset-orange hue | **Firefly Hour:** Fireflies emerge & fish bite **25% faster** |
| **Night** | 8:00 PM – 4:59 AM | Dark blue starlit sky, glowing fireflies & falling stars | **Starlight:** Boosted rare/legendary fish odds; pet sleeps (`💤`) |

> **Time & Day Warp:** Click the **top-left clock** anytime (or enter `↑ ↑ ← → ↓ ↓ A B`) to jump to any time of day, advance `+1 / +3` hours, rewind/skip days, or jump seasons.

---

### 2. Core Gameplay Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🌾 Farming, Seasons &amp; Crafting</h4>
      <ul>
        <li><strong>4 Seasons + Greenhouse:</strong> Spring, Summer, Fall, and Winter with 2×2 season chips on planted tiles.</li>
        <li><strong>Quality &amp; Mutations:</strong> Daily watering unlocks Silver, Gold, and mutated harvests.</li>
        <li><strong>New Crops &amp; Recipes:</strong> Moonberry, Dragonfruit, Star Peach, Crimson Rose, Sunberry, Twilight Plum, Frost Melon, Golden Lotus, plus Moonberry Tart, Dragon Smoothie, Glazed Koi, Sunberry Jam, Twilight Tart, and Golden Elixir.</li>
        <li><strong>Blueprint &amp; Build Mode (<code>U</code>):</strong> Plan or place Sprinklers, Scarecrows, Fences, Beehives, Artisan Kegs, and Storm Catchers.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🎣 Fishing, Weather &amp; Minigames</h4>
      <ul>
        <li><strong>Wave-and-Dart Fishing (<code>6</code>):</strong> Smooth fish AI with dynamic bar glow and a <strong>Perfect Catch (+50% gold)</strong> bonus.</li>
        <li><strong>Dusk &amp; Night Catch Pools:</strong> Twilight Tetra, Dusk Angler, Moonlight Koi, Abyssal Eel, Crystal Trout, Starlight Salmon, and Nebula Jelly.</li>
        <li><strong>2-Layer Rain &amp; Footsteps:</strong> Dual-depth rain streaks with splash ripples, plus terrain-tinted footstep particles (grass, dirt, sand, snow, wood, stone).</li>
        <li><strong>Carnival Booths (<code>C</code>):</strong> Chicken Shoot, Duck Pond, Bug Catch, Treasure Dig, Coconut Toss, and upgraded <strong>Pumpkin Chuckin'</strong> (trajectory arc, wind, combos, and bonus shots).</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🎒 Upgraded Inventory &amp; Compact HUD</h4>
      <ul>
        <li><strong>52px Grid &amp; Item Inspector:</strong> Shows unit prices and stack counts with inline Equip, Eat, Apply, Place, Pin (<code>⭐</code>), <code>Sell 1</code>, and <code>Sell All</code>.</li>
        <li><strong>Search, Filter &amp; Sort:</strong> Instant search, category pills, and sorting by Default, Name, Count, or <strong>Value ↓</strong>.</li>
        <li><strong>Compact HUD:</strong> Hides status pills and bottom tool bars cleanly and persists across reloads.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🌐 Real-Time Co-op Multiplayer</h4>
      <ul>
        <li><strong>Smooth Sync:</strong> Frame-by-frame position interpolation (<code>_rx</code>/<code>_ry</code>), active tool badges, indoor indicators, and cyan minimap dots.</li>
        <li><strong>Co-op Bonus:</strong> Automatic <strong>+10% sell bonus</strong> whenever 2+ players are online in the same 6-character world.</li>
        <li><strong>Social Tools:</strong> <strong>🧭 Warp to Friend</strong>, Trading (<code>X</code>), Duels (<code>P</code>), Shared Bounties, Gifts, House Visits (<code>V</code>), and Live Chat (<code>L</code>).</li>
      </ul>
    </td>
  </tr>
</table>

---

## Controls

<details open>
<summary><strong>Desktop &amp; Mobile Controls</strong></summary>

| Platform | Action | Input |
| :--- | :--- | :--- |
| **Desktop** | Move | `W A S D` or Arrow Keys |
| **Desktop** | Use Tool / Interact | Left Click or `C` |
| **Desktop** | Select Tool `1–8` | `1` Hoe · `2` Water · `3` Plant · `4` Harvest · `5` Pickaxe · `6` Rod · `7` Craft · `8` Pet |
| **Desktop** | Cycle Seed / Sleep | `Q` (Seed) · `Z` or `Space` (Sleep 7 PM – 3 AM) |
| **Desktop** | Menus &amp; Multiplayer | `B` Bag · `E` Shop · `M` Mail · `G` Map · `H` House · `U` Build · `L` Chat · `X` Trade · `P` Duel · `V` Visit |
| **Mobile** | Move &amp; Actions | Left analog joystick + right action pad (Use/Fish, `🔄` Tool, `🌱` Seed, `🎒` Bag) |
| **Both** | Time &amp; Day Warp | Click/tap the **top-left clock** |

</details>

---

## Project Structure

<details>
<summary><strong>View Repository Files</strong></summary>

```text
├── assets/
│   └── banner.svg              # Custom SVG hero banner for README
├── .github/
│   └── workflows/
│       └── pages.yml           # Automatic GitHub Pages deployment workflow
├── index.html                  # Complete game (HTML5, CSS3, ES6+ JS, PWA registration)
├── manifest.webmanifest        # PWA app manifest (standalone mode, icons, theme)
├── sw.js                       # Service Worker (offline cache; bypasses live Firebase traffic)
├── icon-192.png                # 192×192 PWA icon
├── icon-512.png                # 512×512 PWA icon
├── database.rules.json         # Firebase Realtime Database validation & security rules
├── firebase.json               # Firebase CLI config pointing to database.rules.json
├── .nojekyll                   # Disables Jekyll processing on GitHub Pages
├── .gitignore                  # Standard ignore rules
└── LICENSE                     # MIT License
```

</details>

---

## Deployment & Launch

### 1. Host on GitHub Pages (Automatic)
1. Push all files to the `main` branch of your GitHub repository.
2. Open **Settings → Pages → Build and deployment → Source** and select **GitHub Actions**.
3. Every push to `main` triggers `.github/workflows/pages.yml` and deploys the live HTTPS PWA.

### 2. Publish Firebase Realtime Database Rules
- **Firebase Console:** Go to **Realtime Database → Rules**, paste `database.rules.json`, and click **Publish**.
- **Firebase CLI:**
  ```bash
  firebase deploy --only database
  ```

### 3. Run Locally
Serve the folder over a local HTTP server (required for Service Worker & PWA support):
```bash
python3 -m http.server 8080
```
Then open `http://localhost:8080`.
