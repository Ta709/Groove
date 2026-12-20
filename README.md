# Groove

Groove is a standalone local music player that runs as a single HTML file in your browser. Pick a folder of audio files, play them locally, and control playback with a built-in player UI. This is not affiliated with Microsoft's past music application.

## Features

- Open a local music folder/files (runs fully in your browser; files stay on your device)
- Play/pause, previous/next, seek, volume/mute
- Shuffle and repeat (off / all / one)
- Queue panel (Now playing / Next in queue / Next from library)
- Library list with track metadata and duration
- Album art display when embedded artwork is available
- Audio-reactive visualizer with modes: Off / Studio / Club
- Keyboard shortcuts: Space (play/pause), Alt+Left/Right (prev/next), `m` mute, `s` shuffle, `r` repeat

## Run

1. Download or clone this repo.
2. Open `index.html` in a modern browser (Edge/Chrome recommended).
3. Click **Choose folder** (or **Files**) and select your music.

No install, no build step, no backend.

## Notes

- This project is for playing **your own local audio files**.
- Browser file access requires you to choose the folder/files each time you open the page.
- Some metadata/artwork display depends on what is embedded in your audio files and what the browser can decode.

## Legal / Trademark Notice

Groove is an independent project. It is **not affiliated with, endorsed by, sponsored by, or connected to Spotify** or any other streaming service.

- No Spotify name, logo, branding assets, or proprietary code are included in this repository.
- The UI is a generic music-player layout; do not market this project as a Spotify clone or use third-party trademarks in a confusing way.
- "Spotify" is a trademark of its respective owner. Use this project name/branding only in ways that avoid confusion.

## License

MIT License. See [LICENSE](LICENSE).
