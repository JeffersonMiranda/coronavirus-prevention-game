# Corona Prevention Game

A mobile-first 2D arcade browser game built with **Phaser 3** and **JavaScript (ES6+)**, created as an interactive awareness experience around COVID-19 prevention habits.

**[Play Live Demo ↗](https://jeffersonmiranda.github.io/coronavirus-prevention-game/)**

> **Note for Desktop Visitors:** This game is designed for mobile viewports (`width < 768px`). If you are opening the live demo on a desktop browser, enable **Mobile Device Mode** in your browser's DevTools (`F12` / `Cmd+Option+I`) and refresh the page.

## Gameplay Preview

<!-- Arraste o arquivo demo.mp4 aqui no editor web do GitHub para gerar o player embutido -->

## Rules & Mechanics

Players control a basket to catch falling protective items while dodging the virus:

- **Collect Protective Items:** Catch **masks, hand sanitizer, gloves, and soap** to score points and prevent contamination.
- **Three Lives System:** You start with **3 lives**; missing any falling protective item costs 1 life.
- **Instant Game Over:** The game ends immediately if all 3 lives are lost or if you catch the **virus**.
- **Architecture & Physics:** Built around Phaser 3's Arcade Physics (`gravity` collision detection), custom scene transitions (`Menu`, `GamePlay`, `GameOver`), DOM UI overlays, and Web Audio sound effects.

## Tech Stack

- **Game Engine:** Phaser 3 (Arcade Physics, Scene Management, DOM Elements, Web Audio)
- **Language & Build:** JavaScript (ES6+), Babel 7, Webpack 5
- **Deployment:** GitHub Pages (`gh-pages`)

## Running & Deploying

```bash
# Install dependencies
npm install

# Start local development server
npm start

# Build production bundle (/dist)
npm run build

# Deploy to GitHub Pages
npm run deploy