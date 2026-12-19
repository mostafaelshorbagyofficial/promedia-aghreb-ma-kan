# ProMedia — أغرب ما كان (Aghreb Ma Kan) | Interactive Digital Pitch

An interactive, bilingual (Arabic RTL default / English LTR) static presentation website prepared by **ProMedia** presenting the original cultural-historical series **«أغرب ما كان — وقائع حقيقية.. أغرب من الخيال»** proposed for **Al Jazeera 360** and its affiliated platforms.

## Highlights

- **16-Section Narrative Pitch (00 – 15):** Follows the complete executive pitch arc from ProMedia's introduction and showreel through format identity, 7-stage storytelling methodology, visual language, interactive 13-episode Season One explorer, visual identity, proposed studio concept, editorial standards, Al Jazeera 360 fit, future expansion franchise, and cinematic closing.
- **Zero Build Pipeline:** Built purely with semantic **HTML5**, **CSS3**, and **Vanilla JavaScript** — opens directly from `index.html` with no compilation, bundlers, or Node.js runtime required.
- **Full Bilingual Support (AR / EN):** Complete Arabic RTL interface by default and complete professional English LTR translation with zero mixed-language UI strings.
- **Interactive Controls:** Fixed top navigation, reading progress indicator, live section counter (`IntersectionObserver`), previous/next section controls, slide index drawer, fullscreen mode, interactive 7-stage timeline, filterable 13-episode explorer with detailed modal, custom video player controls, and accessible image lightbox.

## Project Structure

```text
promedia-aghreb-ma-kan/
  index.html
  README.md
  .nojekyll
  assets/
    images/
      production-bts-souq.jpeg
      production-coastal-dhows.jpeg
      production-desert-caravan.jpeg
      production-historic-souq.jpeg
      production-mountain-village.jpeg
      project-wardiya-ref.png
      studio-concept-proposed.svg
      visual-identity-moodboard.svg
    logos/
      aljazeera360-logo.webp
      promedia-logo.jpeg
    videos/
      promedia-showreel.mp4
  css/
    style.css
    animations.css
    responsive.css
  js/
    episodes-data.js
    language.js
    navigation.js
    lightbox.js
    main.js
```

## Running Locally

1. **Direct Open:** Double-click `index.html` to open directly in any modern browser.
2. **Local HTTP Server (Optional):**
   ```powershell
   npx --yes serve .
   ```
   or with Python:
   ```bash
   python -m http.server 8080
   ```

## Deploying to GitHub Pages

1. Push this directory to a GitHub repository named `promedia-aghreb-ma-kan` on the `main` branch.
2. In **Settings → Pages**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, then save.
3. The included `.nojekyll` file ensures all static assets serve directly without Jekyll processing.
