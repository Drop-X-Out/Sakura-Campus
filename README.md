# Sakura Campus — HTML & CSS Project

A six-page, Japanese spring-inspired campus website built with **HTML5 and CSS3 only**. No Bootstrap and no JavaScript.

## Run the project
1. Extract the ZIP.
2. Open the `sakura-campus` folder in VS Code.
3. Open `index.html` in a browser (or use the Live Server extension).
4. Use the navigation bar to visit all six pages.

## Pages
- `index.html` — Home
- `events.html` — Events and schedule table
- `courses.html` — Course cards, progress and meter
- `gallery.html` — CSS Grid scrapbook, audio/video examples
- `register.html` — HTML form controls and native validation
- `about.html` — About, ordered list, iframe and dialog example

## CSS topics demonstrated
External stylesheet, CSS variables, selectors, pseudo-classes, pseudo-elements, box sizing, spacing, typography, colors, gradients, shadows, border radius, Flexbox, Grid, sticky/fixed positioning, z-index, transitions, transforms, keyframes, responsive media queries, `::selection`, and form states.

## Notes
- The registration form is a front-end demonstration. It uses GET with `action="#"`; no server stores the data.
- `dialog[open]` is shown as a static example. Opening/closing it interactively requires JavaScript.
- The audio and video tags point to `media/campus-audio.mp3` and `media/campus-video.mp4`. Add your own media files there to make them playable.
- Google Fonts and the sample OpenStreetMap iframe need an internet connection. The rest of the site is local.
- The campus scene on the homepage is drawn using CSS shapes and emoji; there are no external image dependencies.

## Illustrated assets
The `images/` folder contains hand-drawn anime-inspired campus artwork used in the hero, event/course cards, gallery and about page. These image assets are local and included in the project ZIP.
