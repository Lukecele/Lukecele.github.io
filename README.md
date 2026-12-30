<div align="center">

# Luca's Cave

**Medicine · Bioinformatics · Computational Oncology**

[![Website](https://img.shields.io/badge/🌐_Official_Site-lucacelebrano.me-60d9c5?style=for-the-badge)](https://lucacelebrano.me/)
[![PWA](https://img.shields.io/badge/PWA-Installable-blue?style=for-the-badge)](https://lucacelebrano.me/)
[![Play Apex on GamePix](https://img.shields.io/badge/PLAY_ON_GAMEPIX-Apex_Mech_Survivor_3D-22d3ee?style=for-the-badge&labelColor=0b1220)](https://www.gamepix.com/play/apex-mech-survivor-3d)
[![GitHub](https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/Lukecele/lukecele-research)
[![GitHub stars](https://img.shields.io/github/stars/Lukecele/lukecele-research?style=for-the-badge&logo=github&color=gold)](https://github.com/Lukecele/lukecele-research)

<p>
  <a href="https://lucacelebrano.me/">Explore the research portfolio (lucacelebrano.me) ↗</a>
</p>

</div>

## Overview

A lightweight, fast, and accessible research portfolio for **Luca Celebrano**, Independent computational oncology researcher.

It showcases current scientific monographs and preprints, open-source computational oncology and neuro-biophysics packages (6 official **Bioconda** packages and 9 merged **`nf-core/modules`** PRs), spatial multi-omics tools, interactive Hugging Face WebGL spaces, and prior algorithmic systems projects.

This portfolio is purposefully separated from institutional analysis pipelines and thesis codebases. It serves as a personal index of research and software, not a clinical decision support system.

## Featured Live Game

**[Apex Mech Survivor 3D](https://www.gamepix.com/play/apex-mech-survivor-3d)** is live on **GamePix** (and [Playgama](https://playgama.ai/play/h56tssx6cwboj5)). It is a 6.4 MB instant-play Three.js/WebGL 3D roguelite mech arena for desktop and mobile with Full Manual, Auto-Move + Manual Aim, and Smart Auto-Pilot AI modes, Mythic Weapon Fusions, Endless Inferno, Boss Rush, 3D Hangar upgrades, AFK Patrol rewards, adaptive graphics, and nine languages.

## Sections

- **01 / My Story** — Naples roots across research, open source, Web3, product building, and independent creative work.
- **02 / Scientific Research & Preprints** — *Inflammatory Onco-Physics*, *The Spatial-Genomic Oncology Continuum*, *Conditional Sub-Threshold Compartments & Translational Extensions*, and *Neuro-Glymphatic Tau Dynamics (NGTD)*.
- **03 / Computational Lab & 3D Twin** — Interactive 3D Tumor Sanctuary, Spatial Oncology 60 FPS simulation, and the 5-part biophysical video series.
- **04 / Software, Products & Open Source** — Bioconda and nf-core packages, PyPI/MCP software, CiteGuard Web, mobile apps, and upstream contributions.
- **05 / Featured Game** — Direct GamePix & Playgama launch, Smart Auto-Pilot AI & control modes, progression, localization, and adaptive graphics for *Apex Mech Survivor 3D*.
- **06 / Web3 & DeFi** — Arbitrage Inception DEX, yield, RWA, scanner, and on-chain intelligence projects.
- **07 / Music & Discography** — Audiomack releases, albums, singles, and the personal music PWA.
- **08 / Creative Apps, Media & The Cave** — Historical video, interactive PWAs, side quests, quotes, and cinema.
- **09 / Contact & Network** — Direct email, GitHub, LinkedIn, ORCID, Scholar, Hugging Face, CV, and site source repository.

## Technical Architecture

Built as a high-performance static Progressive Web App (PWA) with a minimal build step:

- Semantic HTML5;
- Custom responsive CSS with design tokens;
- Lightweight vanilla JavaScript bundled with `esbuild`;
- Google Analytics 4 (GA4) and Google Tag Manager (GTM) telemetry with custom click and engagement event streaming;
- Web App Manifest (`manifest.webmanifest`) and offline Service Worker (`sw.js`);
- Comprehensive Open Graph 2.0 and Twitter Card metadata with optimized social preview cards;
- JSON-LD `Person` schema structured data;
- Validated `robots.txt` and XML sitemap;
- High-resolution SVG/PNG app and touch icons;
- Serverless and zero-database architecture.

The interface is designed for keyboard accessibility, reduced motion preferences (`prefers-reduced-motion`), mobile devices, and high-density desktop displays. Audio is strictly opt-in and never autoplays.

## Local Development

Install dependencies and start the local preview server:

```bash
npm install
npm run build
python3 -m http.server 4173
```

Navigate to <http://localhost:4173>.

## Deployment

The production deployment is hosted statically on GitHub Pages with custom domain and automated Let's Encrypt SSL:

**[lucacelebrano.me](https://lucacelebrano.me/)**

Continuous deployment triggers automatically on push to the `main` branch.

## Project Structure

- [`index.html`](./index.html): Main portfolio interface and structured semantic sections.
- [`styles.css`](./styles.css): Design system, responsive layouts, typography, and dark theme tokens.
- [`app.js`](./app.js): Interactive controls, audio player, telemetry handlers, and terminal logic.
- [`privacy.html`](./privacy.html): GDPR (EU 2016/679) disclosure and medical-scientific disclaimers.
- [`cookie-policy.html`](./cookie-policy.html): ePrivacy and technical storage disclosure.
- [`sitemap.xml`](./sitemap.xml) & [`robots.txt`](./robots.txt): Search engine discovery and indexing maps.

---

## ⭐ Support Open Science

If Luca's Cave, its research systems, or the interactive oncology tools aid your work, please consider **starring this repository on GitHub**!

---

## License

The portfolio source code is open source and distributed under the [MIT License](./LICENSE). Research software, manuscripts, trademarks, and third-party media retain the licenses and terms of their respective repositories and owners.
