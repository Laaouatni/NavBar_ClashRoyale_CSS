# Clash Royale–Inspired Animated Navigation
![Repository views](https://visitor-badge.laobi.icu/badge?page_id=Laaouatni/NavBar_ClashRoyale_CSS)

This repository is a small HTML, CSS and JavaScript experiment focused on recreating the feel of **Clash Royale's animated bottom navigation**. It is not a recreation of the game itself, and it is not a playable game.

The most complete part is the navigation interaction: selecting an icon enlarges it, reveals its label, moves a highlighted background, and shifts the content area horizontally. Around that, the prototype experiments with a Supercell-style splash screen, a simulated loading sequence, random loading hints and looping menu audio.

## What the prototype does

- Shows an animated Supercell logo splash screen, then moves to a loading screen.
- Simulates a progress bar and percentage with a timer; it does not download or load game data.
- Selects one random text hint for the loading screen.
- Attempts to play a local menu sound after loading and loop it while the menu is displayed, subject to browser audio autoplay policies.
- Displays five bottom navigation icons labelled **Negozio**, **Carte**, **Battaglia**, **Clan** and **Eventi**.
- On navigation clicks, expands the selected tab, animates its icon and label, moves the blue selection background and slides the content strip to the corresponding panel.
- Shows a basic battle-menu mockup with static chest-slot cards and **Battaglia** / **Party** buttons.

## What is unfinished

Only the selected battle panel has any designed content, and that content is a static mockup. The other panels contain placeholder sections. Chest cards, battle buttons, cards, clan, shop and event sections do not implement game behavior; there is no gameplay, account, multiplayer, backend, or connection to Clash Royale.

This project is best understood as an animation and layout exercise, especially for making a game-like navigation bar respond to clicks and move between full-screen panels.

## How it is implemented

- `index.html` contains the splash, loading view, five navigation items and five horizontally arranged content panels.
- `style.css` defines the game-inspired palette, font-face, loading and logo animations, fixed navigation, panel transitions and the narrow-screen adjustment for chest cards.
- `script.js` controls the timed splash/loading sequence, random hint selection, audio playback and click-driven navigation state.
- `images/` contains the logos, backgrounds and navigation icons.
- `audio/` contains OGG and MP3 versions of the menu sound; the script selects a format based on browser support.

There is no package manifest, framework, build step or automated test suite.

The current navigation code registers a new window-resize listener each time a tab is clicked. This is part of the unfinished prototype and has not been refactored into a single shared resize handler.

## Run locally

Serve the repository root with a static web server so the local images and audio can load:

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000). The game-style font is requested from an external Clash Royale website, so it may not load if that URL changes or is unavailable. Browsers may also block the menu sound because playback starts without a user gesture.

## Notes on assets and branding

Clash Royale, Supercell and related names and visual assets belong to their respective owners. The repository's MIT license covers the project as stated in its `LICENSE` file, but should not be read as a grant of rights to third-party game artwork, logos, fonts or audio. This is an unofficial fan-style learning experiment.

## Commit history

The repository has 66 commits. Most development happened between January 21 and January 30, 2022; the final commit, in May, only updated the README. The history reads as a hands-on animation experiment:

1. **Splash and loading sequence (January 21–22):** Started with the initial page and font experiments, then built the progress-bar interaction, percentage display and transition between splash, loading and menu screens.
2. **Menu sound and random hints (January 22–26):** Added local audio, later added OGG/MP3 format selection, and implemented a random loading hint with text formatting for line breaks.
3. **Five-item navigation and page transitions (January 24–28):** Added the navigation icons, responsive sizing, selected-item animation and blue highlight. The page content was then arranged horizontally and moved when a navigation item is clicked. Several commits record experiments and fixes for the transition and overflow behavior.
4. **Battle-panel mockup (January 28–30):** Added the chest-slot area and the Battle/Party buttons, then refined their layout and styling. These are visual elements, not functional game controls.
5. **Documentation (May 29):** Updated the README; no later application implementation appears in the main-branch history.

The commit history makes the learning focus clear: animating selected navigation state, coordinating CSS transitions with JavaScript, and building a multi-panel layout—not recreating the underlying game.

## License

The repository includes an MIT License. See [`LICENSE`](LICENSE). Third-party assets and trademarks remain subject to their owners' rights.
