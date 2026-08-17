# Implementation Tasks Specification

This document details the implementation plan for the single-page music player web application. The implementation is divided into **exactly 3 phases**. Every task explicitly references the requirement(s) from [spec/requirements.md](file:///c:/Users/Adv.Rekha%20Singh/OneDrive/Desktop/project%20spotify/spec/requirements.md) that it fulfills, and every phase concludes with a clear verification procedure testable by opening `index.html`.

---

## Phase 1: Visual Foundation, Responsive Layout & Library UI

**Objective**: Construct the complete single-file structure (`index.html`), dark theme CSS design system, responsive library grid, and bottom player bar layout with full visual fidelity.

- [ ] **Task 1.1: Document Shell & CSS Design Tokens**
  - Establish the HTML5 skeleton, meta tags, and root CSS variables (Spotify dark theme palette: `#121212`, `#181818`, `#1DB954`, neutral greys, typography stack, scrollbar styling, glassmorphic header, and responsive grid rules).
  - *Implements*: [REQ-01]

- [ ] **Task 1.2: Hardcoded Track Dataset Definition**
  - Embed the `TRACKS` array containing diverse, high-quality audio tracks with metadata (title, artist, album, duration, audio source URLs, and inline SVG album artworks).
  - *Implements*: [REQ-01, REQ-12]

- [ ] **Task 1.3: Library Grid View & Card Rendering**
  - Implement dynamic rendering of track cards in the library grid (`#track-grid`). Each card includes album artwork, title, artist, album name, formatted duration, a floating hover play button, and a like heart icon.
  - *Implements*: [REQ-01, REQ-03]

- [ ] **Task 1.4: Fixed Bottom Player Bar Markup & Layout**
  - Implement the fixed bottom player bar (`#player-bar`) featuring:
    - Left: Active track artwork thumbnail, title, artist, and heart icon.
    - Center: Playback control buttons (shuffle, previous, play/pause, next, repeat) with inline SVGs, current time display (`0:00`), timeline seek slider, and total duration display (`0:00`).
    - Right: Volume icon (speaker SVG) and volume range slider.
  - *Implements*: [REQ-01, REQ-11, REQ-12, REQ-14]

### Phase 1 Verification
> **How to Verify**: Open `index.html` in a web browser. Verify that the Spotify-inspired dark UI renders with high visual polish: the top navigation header is visible, all track cards appear in a responsive grid with crisp album covers and metadata, and the fixed bottom player bar displays all controls and sliders.

---

## Phase 2: Core Audio Engine & Player Bar Controls

**Objective**: Integrate the HTML5 audio engine and bind all transport, timeline, volume, and playback progression controls.

- [ ] **Task 2.1: Native Audio Engine & Track Activation**
  - Attach the hidden `<audio>` element and implement the track activation handler. Clicking any track card loads its audio URL, updates the bottom player bar details, highlights the active card, and begins playback.
  - *Implements*: [REQ-02, REQ-03]

- [ ] **Task 2.2: Play/Pause Transport Controls**
  - Bind the main play/pause button and card play buttons to toggle audio playback state and switch between play and pause SVG icons.
  - *Implements*: [REQ-04, REQ-05]

- [ ] **Task 2.3: Sequential Navigation & Previous Track Threshold Logic**
  - Implement Next track switching and Previous track logic: if current playback is under 3 seconds, jump to the previous track; if over 3 seconds, restart the current track at `0:00`. Implement library boundary wrap-around.
  - *Implements*: [REQ-06, REQ-07, REQ-08, REQ-10]

- [ ] **Task 2.4: Real-time Timeline Tracking & Seeking**
  - Bind `timeupdate` and `loadedmetadata` audio events to update the current time display (`MM:SS`), total duration display (`MM:SS`), and seek bar position. Bind seek slider `input`/`change` events to seek audio position immediately.
  - *Implements*: [REQ-11, REQ-12, REQ-13]

- [ ] **Task 2.5: Volume & Mute Controls**
  - Implement volume slider input handler to adjust audio output level. Implement speaker icon click handler to toggle mute/unmute while preserving the prior volume setting.
  - *Implements*: [REQ-14, REQ-15]

- [ ] **Task 2.6: Auto-Play Next Track on Completion**
  - Listen to the audio `ended` event and automatically advance to and begin playing the subsequent track in the playlist sequence.
  - *Implements*: [REQ-09]

### Phase 2 Verification
> **How to Verify**: Open `index.html` in a web browser. Click any track card to start audio. Verify that the track plays, play/pause toggles audio and icons, seek bar reflects progress and allows dragging to seek, volume slider and mute toggle adjust volume, previous button rewinds or skips back based on 3-second threshold, and letting a track finish automatically starts the next song.

---

## Phase 3: Search, Liked Songs & Full State Persistence

**Objective**: Add live search filtering, empty states, like/favorites toggle with two-way sync, and persistent state management via `localStorage`.

- [ ] **Task 3.1: Live Search & Filtering with Empty State**
  - Implement instantaneous search filtering on keyup/input in the search bar across track title, artist, and album. Display a polished empty state message when no tracks match the query, and restore the full library when cleared.
  - *Implements*: [REQ-16, REQ-17, REQ-18]

- [ ] **Task 3.2: Liked Songs System & Two-Way Synchronization**
  - Implement like/heart button handlers on track cards and the bottom player bar. Toggle liked status in the centralized state Set, update visual heart fill/color in both locations simultaneously, and persist `spotify_player_liked_tracks` to `localStorage`.
  - *Implements*: [REQ-19, REQ-20]

- [ ] **Task 3.3: Session Restoration & Persistence Lifecycle**
  - Persist player state (`activeTrackId`, `volume`, `isMuted`) to `localStorage` on change. On application load (`DOMContentLoaded`), restore liked tracks, set the initial volume, and cue the last active track into the player bar.
  - *Implements*: [REQ-20, REQ-21]

- [ ] **Task 3.4: Playback History & Recently Played View**
  - When a track begins playing, record its ID at the front of the playback history list in `localStorage` (`spotify_player_recent_tracks`). Provide a "Recently Played" navigation/filter view showing tracks ordered by most recently played first, with full state restoration on reload and empty state handling.
  - *Implements*: [REQ-22, REQ-23, REQ-24, REQ-25]

- [ ] **Task 3.5: Play Queue & Prioritized Next Track Playback**
  - Implement the "Add to Queue" action across track cards and the player bar. Persist the queue in `localStorage` (`spotify_player_queue`), update queue badge count, provide a dedicated Queue drawer/view with remove and clear actions, and ensure `playNextTrack()` and auto-advance dequeue and play queued tracks first with highest priority before standard library playback.
  - *Implements*: [REQ-26, REQ-27, REQ-28, REQ-29, REQ-30]

### Phase 3 Verification
> **How to Verify**: Open `index.html` in a web browser. Type a query in the search bar to verify real-time filtering and empty state handling. Click heart icons on various tracks and the player bar to like them. Add several tracks to the play queue, then trigger Next track or let the current song end to verify that the queued tracks play next in order. Open the Queue drawer to verify queued items, test individual removal, and reload the page to confirm that the queue, history, and liked songs persist in `localStorage`.
