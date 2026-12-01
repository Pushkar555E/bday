# 🎂 Happy Birthday, Adrija (sweetu) 💖

A custom interactive birthday website made for **Adrija** (**sweetu**) to celebrate **02/12/2005**.

## ✨ Pages & Features

1. **Intro (`index.html`)** — Welcome greeting, birthday badge (`02/12/2005`), and animated floating background.
2. **Our Little Moments (`gallery.html`)** — Interactive Polaroid photo slideshow with arrow controls, touch swipe, pagination dots, and tap-to-pop hearts.
3. **100 Reasons Why I Love You (`reasons.html`)** — Hanging Polaroid clothesline with click-to-zoom lightbox and an auto-scrolling list of 100 reasons.
4. **Birthday Letter (`letter.html`)** — Typewriter birthday letter paired with a canvas confetti celebration.
5. **Shared Extras (`js/script.js`)** — Persistent background music toggle (`assets/music.mp3`) across pages and an editable sticky-note modal saved locally in the browser (`localStorage`).

## 📁 Project Structure

```text
bday/
├── index.html          # Page 1: Hero / intro
├── gallery.html        # Page 2: Interactive photo slideshow
├── reasons.html        # Page 3: Hanging photos + 100 reasons
├── letter.html         # Page 4: Typewriter birthday letter + confetti
├── css/
│   └── style.css       # Shared styles, pastel palette, animations, responsive rules
├── js/
│   ├── script.js       # Page transitions, music player, sticky note, letter & confetti
│   ├── gallery.js      # Photo slideshow logic
│   └── reasons.js      # Lightbox & auto-scroll logic
├── assets/             # GIFs and background audio
└── photos/             # Gallery and clothesline photos
```

## 🚀 Local Preview

Run any static HTTP server in the project root (so cross-page audio state and `localStorage` share one origin), for example:

```bash
npx serve .
```

or with Python:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.
