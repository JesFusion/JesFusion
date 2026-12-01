Footer contact icons
=====================

The footer's 5 contact buttons (.footer-icons in index.html and projects.html)
each load an <img> from this folder. Drop your own icon files in here using
these EXACT filenames and they'll appear automatically — no HTML/CSS changes
needed:

  email.png       — Email icon
  linkedin.png    — LinkedIn icon
  github.png      — GitHub icon
  whatsapp.png    — WhatsApp icon
  call.png        — Phone / Call icon

Recommended format: transparent-background square PNG, SVG or WebP,
approximately 64x64px to 128x128px. Simple, single-color glyphs read best
inside the 54x54px rounded tile.

Using a different file format? Swap the ".png" extension in the matching
<img class="icon-btn-img" src="assets/icons/....png"> tag in index.html and
projects.html to ".svg" or ".webp".

Until an image is dropped in (or if a file ever fails to load), each button
shows a small two-letter fallback label (EM, IN, GH, WA, TEL) instead, handled
automatically by initContactIcons() in script.js — so the site never shows a
broken-image icon.
