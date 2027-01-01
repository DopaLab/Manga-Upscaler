<div align="center">
<img src="docs/cover.png" width="100%" alt="Manga Upscaler — Read every line. Kissa Linen popup and the Focus Eye logo.">

**A small browser extension for clearer manga and webtoons.**

[Download v2.3.0](https://github.com/DopaLab/Manga-Upscaler/releases/download/v2.3.0/manga-upscaler-v2.3.0.zip) · Chrome / Edge / Brave · All processing happens on your device

</div>

## The difference

<img src="docs/comparison.png" width="100%" alt="Identical crops of the original input, Fast DSP output, and trained Anime4K CNN output.">

Same 780 × 665 compressed source, displayed at 1560 × 1330. Left is ordinary bilinear enlargement; the other two are actual extension outputs (not retouched).

<sub>Artwork: Katsushika Hokusai, <em>Hokusai Manga</em>, 1814. [Public-domain source](https://commons.wikimedia.org/wiki/File:Hokusaimangapas.png). Source downsampled and JPEG-compressed for the test; equal crops at matching output size.</sub>

## Make it yours

<table><tr><td width="42%" align="center"><img src="docs/neural-popup.png" width="360" alt="Actual native extension popup in neural mode"></td><td width="58%">

<p><strong>Fast DSP</strong> — your lightweight default. Adaptive sharpening, ink restoration and artifact reduction.</p>

<p><strong>AI CNN · 2×</strong> — optional real learned Anime4K super-resolution, processed on your GPU. Large images or unsupported GPUs fall back to DSP.</p>

<p><strong>Auto</strong> matches output to the display. Choose a fixed scale if you prefer.</p>

<p><strong>Alt+C</strong> switches between original and enhanced views without leaving the page.</p>

<p>Only pages near the viewport are processed, and results are cached locally.</p>

</td></tr></table>

## Install

1. [Download the extension ZIP](https://github.com/DopaLab/Manga-Upscaler/releases/download/v2.3.0/manga-upscaler-v2.3.0.zip) and extract it to a permanent folder.
2. Open `chrome://extensions` (or `edge://extensions` / `brave://extensions`), enable **Developer mode**, then choose **Load unpacked**.
3. Select the folder containing `manifest.json`. Open a manga chapter and choose your enhancement engine.

If updating an existing unpacked copy, extract the new files into the same folder, reload the extension, then refresh the reader tab.

## Under the hood

MV3, WebGL2, viewport-aware scheduling, local IndexedDB cache, and a tiled trained [Anime4K CNN x2 M](https://github.com/bloc97/Anime4K/tree/7684e9586f8dcc738af08a1cdceb024cc184f426/glsl/Upscale) model (MIT, upstream attribution bundled). AI mode is optional and uses one inference at a time; it never uploads pages, needs no API key, and preserves the original through Compare. Different artworks respond differently; no model can recover every missing detail.

<div align="center">
<img src="docs/reading-birb.gif" width="100" alt="Tiny animated house bunting reading manga"><br>
<sub>Happy reading.</sub>
</div>
