# Architecture & Technical Design Specification

This document defines the technical architecture, DOM structure, data models, state persistence patterns, and design system for the single-page music player web application.

---

## 1. Architectural Principles & Constraints Compliance

In accordance with [AGENTS.md](file:///c:/Users/Adv.Rekha%20Singh/OneDrive/Desktop/project%20spotify/AGENTS.md):
- **Single-File Encapsulation**: The entire application is packaged within a single `index.html` containing internal `<style>` and `<script>` blocks.
- **Zero External Dependencies**: All icons are crafted as inline SVGs; system typography stacks are utilized; no external CDN links or frameworks are permitted.
- **Vanilla ES6+ Execution**: Pure JavaScript handles data binding, audio lifecycle management, DOM updates, and browser event delegation.
- **Local Storage Persistence**: Session data and user preferences are serialized and restored via the `window.localStorage` API.

---

## 2. Structure of the Single `index.html`

The single file is organized into three primary sections:

```
index.html
├── <head>
│   ├── Meta Tags (charset, viewport, SEO description)
│   ├── <title>
│   └── <style> (Design system, CSS variables, layouts, animations)
│
├── <body>
│   ├── <div id="app" class="app-layout">
│   │   ├── <header class="top-nav">
│   │   │   ├── Brand Logo (SVG + Text)
│   │   │   ├── Search Container (Input, Search Icon, Clear Icon)
│   │   │   └── Filter / Action Bar (All Tracks / Liked Songs Toggle)
│   │   │
│   │   ├── <main id="main-content" class="content-view">
│   │   │   ├── Section Header (Active View Title & Track Count)
│   │   │   ├── Library Grid (<div id="track-grid" class="track-grid">)
│   │   │   │   └── Dynamic Track Cards
│   │   │   └── Empty State View (<div id="empty-state">)
│   │   │
│   │   └── <footer id="player-bar" class="player-bar">
│   │       ├── Left Segment: Current Track Info
│   │       │   ├── Track Thumbnail Image
│   │       │   ├── Track Details (Title, Artist)
│   │       │   └── Player Like Button (Heart SVG)
│   │       │
│   │       ├── Center Segment: Playback & Timeline Controls
│   │       │   ├── Control Buttons (Shuffle, Previous, Play/Pause, Next, Repeat)
│   │       │   └── Timeline Row (Current Time, Seek Bar Range Input, Total Duration)
│   │       │
│   │       └── Right Segment: Audio & Volume Controls
│   │           ├── Volume/Mute Button (Speaker SVG)
│   │           └── Volume Slider Range Input
│   │
│   ├── <audio id="audio-engine" preload="metadata"></audio>
│   └── <script> (Application logic, state, rendering, event listeners)
```

### Key Structural Components

1. **Top Navigation (`<header class="top-nav">`)**:
   - Fixed header containing the application logo, search input with instantaneous keyup/input event binding, and quick filter pills ("All Tracks", "Liked Songs").

2. **Main Library Grid (`<main class="content-view">`)**:
   - Responsive CSS Grid container (`grid-template-columns: repeat(auto-fill, minmax(180px, 1fr))`).
   - Each track item card hosts:
     - Album art image container with a hover-revealed floating Play/Pause action button.
     - Title and artist text elements with truncation handling.
     - Like (heart) action button with visual toggle state.
     - Active playing visual indicator (animated equalizer waves or accent highlight).

3. **Bottom Player Bar (`<footer class="player-bar">`)**:
   - Fixed at the viewport bottom (`position: fixed; bottom: 0; left: 0; right: 0`).
   - Three-column Flexbox layout (`justify-content: space-between; align-items: center`):
     - **Track Info**: Current active track metadata and like toggle.
     - **Control Center**: Transport buttons and continuous seek bar.
     - **Utility/Volume**: Volume slider and mute toggle.

4. **Audio Engine (`<audio id="audio-engine">`)**:
   - Headless native HTML5 `<audio>` element manipulated programmatically via the JavaScript controller.

---

## 3. Track Data Model & Array Specification

Track data is hardcoded in the script as an immutable array of track objects.

### Track Object Schema

| Field Name | Type | Description |
| :--- | :--- | :--- |
| `id` | `string` | Unique identifier for the track (e.g., `"track-1"`). |
| `title` | `string` | Name of the song (e.g., `"Midnight City Lights"`). |
| `artist` | `string` | Primary artist or band name. |
| `album` | `string` | Album or EP name. |
| `duration` | `number` | Track duration in seconds (e.g., `214`). |
| `coverUrl` | `string` | URL or base64/SVG data URI representing album artwork. |
| `audioUrl` | `string` | URL or local path to the audio stream/file. |

### Schema Representation (Data Structure)

```javascript
const TRACKS = [
  {
    id: "track-1",
    title: "Celestial Drift",
    artist: "Nova Horizon",
    album: "Starlight Resonance",
    duration: 198,
    coverUrl: "data:image/svg+xml;utf8,...",
    audioUrl: "https://example.com/audio/track1.mp3"
  },
  {
    id: "track-2",
    title: "Neon Horizon",
    artist: "Synthwave Pulse",
    album: "Cyber Boulevard",
    duration: 245,
    coverUrl: "data:image/svg+xml;utf8,...",
    audioUrl: "https://example.com/audio/track2.mp3"
  }
];
```

---

## 4. State Management & Liked State Persistence

### 4.1. Application State Schema

The runtime state is centralized in a single JavaScript object:

```javascript
const state = {
  tracks: TRACKS,              // Master track list
  activeTrackId: null,         // Currently selected track ID
  isPlaying: false,            // Audio playback status
  currentTime: 0,              // Current playback timestamp (seconds)
  volume: 0.8,                 // Volume scale (0.0 to 1.0)
  isMuted: false,              // Mute toggle flag
  previousVolume: 0.8,         // Volume snapshot prior to mute
  likedTrackIds: new Set(),    // Set of liked track IDs for O(1) lookups
  recentTrackIds: [],          // Array of track IDs ordered by most recently played first
  playQueue: [],               // Array of queued track IDs played next with priority
  searchQuery: "",             // Active search query
  activeFilter: "all",         // 'all' | 'liked' | 'recent' | 'queue'
  isQueueDrawerOpen: false     // Toggle state for Queue side drawer/modal
};
```

### 4.2. State Persistence & Scheduling Lifecycle

#### Storage Key Constants
- `STORAGE_KEYS.LIKED_TRACKS` = `"spotify_player_liked_tracks"`
- `STORAGE_KEYS.RECENT_TRACKS` = `"spotify_player_recent_tracks"`
- `STORAGE_KEYS.PLAY_QUEUE` = `"spotify_player_queue"`
- `STORAGE_KEYS.PLAYER_STATE` = `"spotify_player_state"`

#### Play Queue Scheduling & Prioritization Workflow
1. **Enqueueing**:
   - When the user taps the "+ Queue" button on any track card, append `trackId` to `state.playQueue`.
   - Update the Queue badge count in real-time.
   - Save to `localStorage.setItem(STORAGE_KEYS.PLAY_QUEUE, JSON.stringify(state.playQueue))`.
   - Render a temporary toast feedback ("Added to Queue").
2. **Prioritized Next Playback**:
   - When `playNextTrack()` is triggered or current track ends:
     - Check `if (state.playQueue.length > 0)`:
       - Dequeue the next track: `const nextId = state.playQueue.shift()`.
       - Persist the remaining queue to `localStorage`.
       - Update the Queue count badge and start playback of `nextId`.
     - Otherwise: fall back to normal sequential library playlist progression (or shuffle).
3. **Queue Management UI**:
   - Dedicated Queue Drawer / View displaying "Now Playing", "Next In Queue" (with delete buttons and clear queue action), and "Next from: Library".

#### Recently Played (Playback History) Workflow
1. **Recording on Playback**:
   - Whenever a track begins playback (card click, player bar, next/prev, auto-advance):
     - Filter out any existing occurrence of `track.id` from `state.recentTrackIds`.
     - Prepend `track.id` to the front of `state.recentTrackIds` (`unshift`).
     - Save `JSON.stringify(state.recentTrackIds)` to `localStorage.setItem(STORAGE_KEYS.RECENT_TRACKS, ...)`.
2. **Restoration on Startup**:
   - Read and parse `localStorage.getItem(STORAGE_KEYS.RECENT_TRACKS)`.
   - Populate `state.recentTrackIds` (defaulting to empty array `[]`).
3. **Recently Played View Filtering**:
   - When `state.activeFilter === 'recent'`, map `state.recentTrackIds` to their corresponding track objects, displaying the most recently played songs at the top of the grid.

#### Liked State Workflow

1. **Restoration (On Page Load)**:
   - Read `localStorage.getItem(STORAGE_KEYS.LIKED_TRACKS)`.
   - If present, parse the JSON array into an Array of IDs and instantiate `state.likedTrackIds = new Set(parsedIds)`.
   - If absent or invalid, fallback to an empty Set `new Set()`.
   - Render the initial track list with heart icons reflecting whether `state.likedTrackIds.has(track.id)` is `true` or `false`.

2. **Toggle & Persistence (On User Like Click)**:
   - When a like button is triggered for `trackId`:
     - If `state.likedTrackIds.has(trackId)`: Remove `trackId` from Set.
     - Else: Add `trackId` to Set.
   - Synchronize `localStorage`:
     - `localStorage.setItem(STORAGE_KEYS.LIKED_TRACKS, JSON.stringify([...state.likedTrackIds]))`.
   - Synchronize UI:
     - Update heart icon on the corresponding track card in the grid.
     - If the liked track is the currently playing track, update the heart icon in the bottom player bar simultaneously.
     - If viewing the "Liked Songs" filter, re-evaluate filtered track list and update grid view.

3. **Player Session State Persistence**:
   - On volume change or track selection, persist `{ activeTrackId, volume, isMuted }` to `STORAGE_KEYS.PLAYER_STATE`.
   - On initial load, restore previous volume setting and cue the last active track without auto-starting playback (respecting browser autoplay restrictions).

---

## 5. Design System & Aesthetics Tokens

### 5.1. Color Palette

```css
:root {
  --bg-base: #121212;
  --bg-surface: #181818;
  --bg-surface-elevated: #242424;
  --bg-surface-hover: #2a2a2a;
  --bg-player: #181818;
  
  --text-primary: #ffffff;
  --text-secondary: #b3b3b3;
  --text-muted: #6a6a6a;
  
  --accent-brand: #1db954;
  --accent-brand-hover: #1ed760;
  --accent-brand-active: #169c46;
  
  --slider-track: #4d4d4d;
  --slider-thumb: #ffffff;
  --danger-color: #e91429;
  
  --border-subtle: rgba(255, 255, 255, 0.08);
  --glass-bg: rgba(24, 24, 24, 0.85);
  --glass-border: rgba(255, 255, 255, 0.1);
  --shadow-card: 0 8px 24px rgba(0, 0, 0, 0.5);
}
```

### 5.2. Typography & Iconography
- **Font Stack**: `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, "Open Sans", "Helvetica Neue", sans-serif`.
- **Icons**: Inline SVG paths embedded directly in HTML elements with fill/stroke bound to CSS `currentColor`.
- **Animations**:
  - `transition: background-color 0.2s ease, transform 0.2s ease`.
  - Micro-interactions on card hover (elevation lift + scale on play button).
  - Progress bar hover highlight from gray to Spotify green.
