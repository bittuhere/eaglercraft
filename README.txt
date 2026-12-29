Eaglercraft 26.4 - Website Integration Package (with Custom Mobile Keyboard)
================================================------------------------------

This package contains everything needed to host Eaglercraft 26.4 on your own website.

CONTENTS:
  - index.html    : The main 26.4 game page, patched with the custom floating mobile keyboard
  - assets.epk    : Game texture and model assets archive
  - sounds.epk    : Game sound effects archive

HOW TO HOST:
1. Upload all 3 files (index.html, assets.epk, sounds.epk) into the same directory on your web server.
2. Serve the directory with any standard web server (Nginx, Apache, Caddy, Cloudflare Pages, GitHub Pages, Vercel, Netlify, etc.).
3. Access index.html in a WebAssembly GC-compatible browser (e.g., modern Chrome, Edge, Safari, Firefox).

IFRAME / EMBEDDING ON YOUR SITE:
To embed the game inside your own website page or web app:

<iframe
  src="path/to/index.html"
  style="width: 100%; height: 600px; border: none;"
  allow="fullscreen; autoplay; pointer-lock"
  allowfullscreen
></iframe>

PATCH DETAILS:
  - Custom floating mobile keyboard (drag to move, pinch or drag corner to resize, swipe/glide typing, alt-character popups, double-tap space for period).
  - Stays active in Fullscreen mode (attached inside #ef-stage).
  - Native OS soft keyboard is suppressed to prevent viewport flickering.
  - NO game engine or performance settings were modified (purely visual/input keyboard patch).
