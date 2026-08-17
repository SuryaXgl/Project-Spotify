# Requirements Specification

This document defines the functional requirements for the single-page music player web application. Every requirement follows the EARS (Easy Approach to Requirements Syntax) pattern: `WHEN <trigger> THE SYSTEM SHALL <behaviour>`.

---

## 1. Library Grid & Track Selection

1. **REQ-01**: WHEN the application is loaded, THE SYSTEM SHALL render a library grid displaying all available tracks with album artwork, title, artist, album, and duration.
2. **REQ-02**: WHEN a user clicks on any track card in the library grid, THE SYSTEM SHALL set that track as the active track and immediately begin audio playback.
3. **REQ-03**: WHEN a track is actively playing, THE SYSTEM SHALL visually highlight the active track item in the library grid.

---

## 2. Player Bar Controls

4. **REQ-04**: WHEN the user clicks the play button while playback is paused, THE SYSTEM SHALL resume playback of the active track and display the pause icon.
5. **REQ-05**: WHEN the user clicks the pause button while playback is active, THE SYSTEM SHALL pause playback and display the play icon.
6. **REQ-06**: WHEN the user clicks the next track button, THE SYSTEM SHALL switch playback to the next track in the playlist sequence.
7. **REQ-07**: WHEN the user clicks the previous track button within the first 3 seconds of track playback, THE SYSTEM SHALL switch playback to the previous track in the playlist sequence.
8. **REQ-08**: WHEN the user clicks the previous track button after 3 seconds of track playback, THE SYSTEM SHALL restart playback of the current track from 0:00.
9. **REQ-09**: WHEN the current track finishes playing, THE SYSTEM SHALL automatically advance to and begin playing the next track in the sequence.
10. **REQ-10**: WHEN the last track in the library finishes playing, THE SYSTEM SHALL wrap around to the first track and continue playback.

---

## 3. Seeking & Time Display

11. **REQ-11**: WHEN audio playback is active, THE SYSTEM SHALL continuously update the current playback time display (`MM:SS`) and seek bar position.
12. **REQ-12**: WHEN a track is loaded, THE SYSTEM SHALL calculate and display the total track duration in `MM:SS` format.
13. **REQ-13**: WHEN the user interacts with (clicks or drags) the seek bar, THE SYSTEM SHALL seek the audio position to the corresponding timestamp immediately.

---

## 4. Volume Control

14. **REQ-14**: WHEN the user adjusts the volume slider, THE SYSTEM SHALL update audio output volume accordingly and save the volume level to `localStorage`.
15. **REQ-15**: WHEN the user clicks the volume/mute button, THE SYSTEM SHALL toggle between muting the audio and restoring the prior volume level.

---

## 5. Search & Filtering

16. **REQ-16**: WHEN the user types into the search input field, THE SYSTEM SHALL filter the library grid in real-time to show only tracks matching the query by title, artist, or album.
17. **REQ-17**: WHEN the user clears the search input field, THE SYSTEM SHALL restore the full library grid of tracks.
18. **REQ-18**: WHEN the search query matches no tracks, THE SYSTEM SHALL display an empty state message indicating no matching results were found.

---

## 6. Like / Favorites Persistence

19. **REQ-19**: WHEN the user clicks the like (heart) button on any track card or the player bar, THE SYSTEM SHALL toggle the track's liked state, update the visual heart indicator, and persist the updated list of liked tracks in `localStorage`.
20. **REQ-20**: WHEN the application is loaded or reloaded, THE SYSTEM SHALL read the liked tracks list from `localStorage` and restore the liked status on all relevant track cards and player controls.

---

## 7. State Persistence & Initialization

21. **REQ-21**: WHEN the application is launched, THE SYSTEM SHALL restore the last active track, playback position, and volume setting from `localStorage`.

---

## 8. Playback History & Recently Played

22. **REQ-22**: WHEN a track begins playing (via card click, player bar, next/previous buttons, or auto-advance), THE SYSTEM SHALL record the track in a persistent playback history list in `localStorage`, placing the most recently played track at the top and removing any earlier duplicate entry.
23. **REQ-23**: WHEN the user selects the "Recently Played" view filter, THE SYSTEM SHALL render the library grid ordered by most recently played tracks first.
24. **REQ-24**: WHEN the application is loaded or reloaded, THE SYSTEM SHALL restore the playback history list from `localStorage`.
25. **REQ-25**: WHEN the "Recently Played" filter is active and no tracks have been played yet, THE SYSTEM SHALL display an empty state message prompting the user to start listening to build their history.

---

## 9. Play Queue & Next Track Scheduling

26. **REQ-26**: WHEN the user adds a track to the queue (via card queue button or track options), THE SYSTEM SHALL append that track to the play queue, update the queue badge indicator, and persist the queue in `localStorage`.
27. **REQ-27**: WHEN playback advances (via next track button click or auto-advance on track completion) AND the play queue contains one or more tracks, THE SYSTEM SHALL dequeue the first queued track and immediately play it next before standard library sequence tracks.
28. **REQ-28**: WHEN the user toggles the Queue view/panel, THE SYSTEM SHALL display the currently playing track, the list of upcoming queued tracks with individual remove actions, and an option to clear the entire queue.
29. **REQ-29**: WHEN the user removes a track from the queue or clears the queue, THE SYSTEM SHALL update the queue order, decrement/reset the queue badge indicator, and persist changes to `localStorage`.
30. **REQ-30**: WHEN the application is loaded or reloaded, THE SYSTEM SHALL restore the saved play queue from `localStorage`.

