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
  <strong>A self-contained HTML5 &amp; Progressive Web App farming RPG</strong> with a living 60fps day/dusk/night cycle, seasonal crops &amp; mutations, wave-and-dart fishing, carnival minigames, pets, villagers, and real-time co-op multiplayer.
</p>

<p>
  <a href="#languages--tech-stack">Tech Stack</a> •
  <a href="#how-the-game-works">How It Works</a> •
  <a href="#function-flowcharts">Flowcharts</a> •
  <a href="#limitations--known-constraints">Limitations</a> •
  <a href="#controls">Controls</a> •
  <a href="#deployment--launch">Deploy</a>
</p>

</div>

---

## Languages & Tech Stack

| Layer | Technology | Role in the Project |
| :--- | :--- | :--- |
| **App Shell** | **HTML5** | Single-file game shell, HUD overlays, modals, and PWA metadata (`index.html`) |
| **Styling & Layout** | **CSS3** | Glassmorphic HUD, responsive mobile breakpoints, smooth transitions, Compact HUD |
| **Core Engine** | **JavaScript (ES6+)** | Fixed-timestep 60 Hz simulation, farming, fishing AI, inventory, multiplayer sync |
| **2D Graphics** | **HTML5 Canvas 2D** | Tile world, sprites, sunbeams, dusk/night grading, fireflies, falling stars, 2-layer rain |
| **Audio & Synth** | **Tone.js (Web Audio)** | Procedural sound effects, terrain footsteps, weather ambience, and title-screen synth |
| **Backend Sync** | **Firebase Realtime DB** | Room-based co-op world sync, chat, emotes, trading, duels, bounties, gifts, leaderboard |
| **Offline & Install** | **PWA (`sw.js` + Manifest)** | Offline asset caching (bypassing live Firebase traffic) and standalone installability |
| **Security Rules** | **JSON (`database.rules.json`)** | Strict shape, type, and size validation for every synced Realtime Database path |
| **CI/CD Hosting** | **GitHub Actions (YAML)** | Automated deployment to GitHub Pages on push to `main` |

---

## How the Game Works

![Day Dusk Night Cycle](assets/day-night-cycle.svg)

A continuous 1,440-minute clock (`0` = 12:00 AM) drives **60fps smoothstep canvas color grading** (`DAY_NIGHT_KEYFRAMES`) and phase-specific world perks:
- **Dawn (`300–539`):** Soft lavender-rose sky, 3× bird spawns, and **+1 Energy** restored per crop harvest.
- **Day (`540–1019`):** Warm golden diagonal sunbeams and a **15% chance for a bonus crop** on harvest.
- **Dusk (`1020–1199`):** Light purple, pink, and sunset-orange sky; fireflies emerge and **fish bite 25% faster**.
- **Night (`1200–299`):** Dark blue starlit sky with glowing fireflies and falling stars rendered **on top** of the night hue, boosted rare/legendary fish odds, and sleeping pets.

![Core Feature Highlights](assets/features-strip.svg)

### Core Systems
- **Farming & Artisan Crafting:** 4 seasons + Greenhouse, daily watering quality (Silver/Gold/Mutations), Blueprint Mode (`U`), Sprinklers, Beehives, Artisan Kegs, and Storm Catchers, plus expanded crops (**Moonberry**, **Dragonfruit**, **Star Peach**, **Crimson Rose**, **Sunberry**, **Twilight Plum**, **Frost Melon**, **Golden Lotus**) and dishes.
- **Fishing & Weather:** Wave-and-dart fish AI with **Perfect Catch (+50% gold)** when missed time stays under `0.85s`, habitat/weather fish pools (Lake, Ocean, Storm, Ice, Dusk/Night), 2-layer diagonal rain with splash ripples, and terrain-tinted footstep particles.
- **Carnival Minigames:** Chicken Shoot, Duck Pond, Bug Catch, Treasure Dig, Coconut Toss, and **Pumpkin Chuckin'** (pointer-capture aiming, dotted trajectory preview, power %, wind physics, combo multipliers, and bonus-shot targets).
- **Upgraded Inventory & Compact HUD:** 52px slots with unit prices, an interactive **Item Inspector** (Equip, Eat, Apply, Place, Pin, `Sell 1`, `Sell All`), Search, Category Filters, **Sort: Value ↓**, and persistent Compact HUD.

![Multiplayer Sync Architecture](assets/multiplayer-sync.svg)

---

## Function Flowcharts

### 1. Main Simulation & Rendering Pipeline (`gameLoop` → `update` → `render`)

```mermaid
flowchart TD
    A["requestAnimationFrame (60 Hz Accumulator)"] --> B["update(dt)"]
    B --> C["updatePlayer(dt) + Footstep Particles"]
    B --> D["updateParticles(dt) + Weather & Fireflies"]
    B --> E["updateGameTime(dt)"]
    E --> F{"gameTime >= 1440?"}
    F -- "Yes" --> G["Wrap gameTime -= 1440 & advanceCalendarDate()"]
    F -- "No" --> H["Check 3:00 AM Exhaustion & Phase Toasts"]
    C --> I["render()"]
    D --> I
    H --> I
    I --> J["Draw World Tiles, Crops, NPCs & Player"]
    J --> K["Canvas Smoothstep Day/Dusk/Night Grade + Sunbeams"]
    K --> L["Draw Stars, Moonlight, Falling Stars & Fireflies On Top"]
    L --> M["Draw Minimap & Vignette"]
```

### 2. Time & Day Warp (`devSetTime`, `devAdvanceHours`, `devSkipDays`)

```mermaid
flowchart LR
    A["Click Top Clock / Cheat ↑↑←→↓↓AB"] --> B["openTimeWarpModal()"]
    B --> C["devSetTime(mins)"]
    B --> D["devAdvanceHours(hrs)"]
    B --> E["devSkipDays(n) / devNextSeason()"]
    D --> F{"Roll past 1440?"}
    F -- "Yes" --> G["advanceCalendarDate()"]
    F -- "No" --> H["_syncWorldAfterTimeWarp()"]
    G --> H
    E --> I["Set gameTime > 360 -> advanceDay() loop"]
    I --> H
    C --> H
    H --> J["Sync Water, Pet Sleep, Blood Moon & Fireflies"]
```

### 3. Fishing Minigame (`startFishing` → `updateFishing` → `catchFish`)

```mermaid
flowchart TD
    A["startFishing(x, y, isOcean)"] --> B["Init wave phase, dart timer & missedTime = 0"]
    B --> C["updateFishing(dt)"]
    C --> D["Update Fish Wave + Dart Target"]
    D --> E{"Bar overlaps Fish?"}
    E -- "Yes" --> F["progress += (Dusk ? 18 : 14.5) * dt"]
    E -- "No" --> G["missedTime += dt; progress -= 8.5 * dt"]
    F --> H{"progress >= 100?"}
    G --> I{"progress <= 0?"}
    I -- "Yes" --> J["Fish got away"]
    H -- "Yes" --> K["catchFish() -> Roll Habitat/Time Rarity"]
    K --> L{"missedTime < 0.85?"}
    L -- "Yes" --> M["Perfect Catch! +50% Bonus Gold"]
    L -- "No" --> N["Standard Catch Reward"]
```

### 4. Multiplayer Sync (`mpConnect` → `mpBroadcast` → `renderOtherPlayers`)

```mermaid
flowchart LR
    A["mpConnect(roomCode)"] --> B{"Host or Guest?"}
    B -- "Host" --> C["mpPushFullWorldSnapshot() + Heartbeat"]
    B -- "Guest" --> D["mpSyncFromHost() + Subscribe World/Farm"]
    C --> E["mpBroadcast() every 300ms"]
    D --> E
    E --> F["Write x, y, facing, tool, level, inHouse, emote"]
    F --> G["Firebase Realtime DB (database.rules.json)"]
    G --> H["mpPlayersRef listener -> Join/Leave Toasts"]
    H --> I["renderOtherPlayers(): Lerp _rx/_ry + Co-op +10%"]
```

---

## Limitations & Known Constraints

- **No Firebase Authentication (Self-Generated Player IDs):** Player IDs (`p_xxxxxxxx`) are generated client-side and stored in `localStorage`. `database.rules.json` strictly validates the **shape, types, lengths, and numeric bounds** of every write, but cannot cryptographically verify which user sent a write without adding Firebase Auth.
- **Host-Authoritative World Clock & Weather:** In multiplayer, the **host** drives `advanceCalendarDate()`, weather, and world snapshots. If the host disconnects without transferring or reconnecting, guests keep their synced state locally until a host reconnects.
- **Client-Side Saves (`localStorage`):** Single-player farm progress, settings, and Compact HUD state are stored in the browser's `localStorage`. Clearing browser site data will erase local saves unless you use **Settings → Export Save** (JSON backup).
- **HTTPS / Localhost Required for PWA:** Service Worker (`sw.js`) and app installation (`manifest.webmanifest`) only activate when served over `https://` (e.g., GitHub Pages) or `http://localhost`—opening `index.html` directly via `file://` disables Service Worker registration.
- **First-Load CDN Libraries:** Tone.js (`14.8.49`) and Firebase JS SDK (`10.12.2`) are loaded from CDNs on first visit before `sw.js` caches them for offline use.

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
│   ├── banner.svg              # Hero banner (night sky, farmhouse, lake, falling star, fireflies)
│   ├── day-night-cycle.svg     # 4-phase atmospheric & perk visual card
│   ├── features-strip.svg      # PWA, Mobile/Compact HUD & Inventory highlights card
│   └── multiplayer-sync.svg    # Firebase Realtime DB sync diagram
├── .github/workflows/pages.yml # Automatic GitHub Pages deployment workflow
├── index.html                  # Complete game (HTML5, CSS3, ES6+ JS, PWA registration)
├── manifest.webmanifest        # PWA app manifest (standalone mode, icons, theme)
├── sw.js                       # Service Worker (offline cache; bypasses live Firebase traffic)
├── icon-192.png                # 192×192 PWA icon
├── icon-512.png                # 512×512 PWA icon
├── database.rules.json         # Firebase Realtime Database validation & security rules
├── firebase.json               # Firebase CLI config
├── .nojekyll                   # Disables Jekyll processing on GitHub Pages
├── .gitignore                  # Standard ignore rules
└── LICENSE                     # MIT License + Third-Party Notices
```

</details>

---

## Deployment & Launch

1. **GitHub Pages:** Push to `main` and set **Settings → Pages → Source** to **GitHub Actions** (`.github/workflows/pages.yml` deploys automatically).
2. **Firebase Rules:** Paste `database.rules.json` into **Firebase Console → Realtime Database → Rules → Publish** or run `firebase deploy --only database`.
3. **Local Server:** Run `python3 -m http.server 8080` and open `http://localhost:8080`.
