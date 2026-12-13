# ☁️ Bulut Saat

An analog clock built with nothing but **HTML** and **CSS**. Not a single line of JavaScript.

![Bulut Saat preview](preview.png)

## Features

- **100% HTML + CSS:** The hour, minute and second hands are driven entirely by CSS animations
- **Pause on hover:** Hover over the clock and time stops; move the cursor away and it picks up where it left off
- **Clean design:** Dark teal background, cream dial, orange second hand
- **Lightweight:** No libraries, no build step, no dependencies

## How it works

Each hand is a `div` rotated around its center. A single `@keyframes` animation handles the rotation; the only difference between the hands is the duration:

| Hand   | Full rotation    | Motion                  |
|--------|------------------|-------------------------|
| Second | 60 s             | Ticks with `steps(60)`  |
| Minute | 3600 s (1 h)     | Smooth, `linear`        |
| Hour   | 43200 s (12 h)   | Smooth, `linear`        |

```css
@keyframes rotate {
  to { transform: rotate(360deg); }
}

.second { animation: rotate 60s    steps(60) infinite; }
.minute { animation: rotate 3600s  linear    infinite; }
.hour   { animation: rotate 43200s linear    infinite; }

/* time stops on hover */
.clock:hover .hand {
  animation-play-state: paused;
}
```

> **Note:** CSS can't read the system time. The clock starts counting from the position defined in the CSS when the page loads, so it doesn't show your computer's current time.

## Getting started

```bash
git clone https://github.com/<username>/bulut-saat.git
cd bulut-saat
```

Then open `index.html` in your browser. That's it.

## Project structure

```
bulut-saat/
├── index.html
├── style.css
├── preview.png
└── README.md
```

## Tech stack

- HTML5
- CSS3 (`@keyframes`, `transform`, `animation-play-state`)



![Bulut Saat preview](screenshot.png)