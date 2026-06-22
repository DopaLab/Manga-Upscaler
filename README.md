# 📖 Manga Upscaler

<img src="https://i.imgur.com/lzDX1qV.png" alt="Manga Upscaler Preview" width="600" max-width="100%">

A high-performance, zero-dependency browser extension designed to dynamically upscale and sharpen manga panels in real-time for a crystal-clear reading experience. 

---

## ✨ Under the Hood

Built entirely in pure Vanilla JS, this extension bypasses heavy libraries in favor of raw web APIs to maximize performance:

* 🚀 **On-the-Fly Processing:** Uses the HTML5 Canvas API to intercept, scale (1.5x, 2x, 3x), and apply custom sharpening matrixes to images before they hit the screen.
* 👁️ **Smart Lazy-Rendering:** Leverages `IntersectionObserver` to only process images entering the viewport, and `MutationObserver` to seamlessly support Single Page Applications (SPAs) without polling the DOM.
* 🧠 **Aggressive Caching:** Implements a custom cache layer managed by an MV3 Service Worker (`background.js`) to store and serve optimized WebP output, drastically reducing CPU overhead on reread.
* ⚡ **Zero-Dependency:** 100% native code. No React, no Lodash. Just fast, raw JavaScript built for modern browsers.

---
*Built with Vanilla JS, Web APIs, and Chrome Manifest V3.*
