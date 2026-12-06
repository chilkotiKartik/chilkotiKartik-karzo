<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Overview"/>

<a href="https://github.com/chilkotikartik/chilkotiKartik-karzo"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2600&pause=800&color=00FF9C&center=true&vCenter=true&width=780&height=42&lines=Overview%20%E2%80%94%20JavaScript%3BKrashak.AI%20%28Farmer-Call-Center%29%20is%20a%20web%20and%20voice-assisted%20portal%20built%20to%20help%20farmers%20acc...%3BClean%20Architecture%20%C2%B7%20Automated%20Setup%20%C2%B7%20Production%20Ready" alt="Overview animated summary"/></a>

<img src="https://img.shields.io/badge/JavaScript-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="JavaScript"/>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

## Overview

**Krashak.AI** (`Farmer-Call-Center`) is a web and voice-assisted portal built to help farmers access agricultural guidance from a single interface. It combines dedicated workflows for crop selection, disease checks, fertilizer advice, SMS alerts, and voice interaction powered by the Alan AI Web SDK.

## Key Modules

| Module | Path | Purpose |
|---|---|---|
| **Home** | `src/pages/Home.js` | Main landing view with header, preheader, feature cards, and help cards |
| **Crop Guidance** | `src/pages/crop` | Crop recommendations and agricultural guidance |
| **Disease Support** | `src/pages/disease` | Plant disease identification and guidance workflow |
| **Fertilizer Advisory** | `src/pages/fertilizer` | Fertilizer usage recommendations |
| **SMS Alerts** | `src/pages/sms` | Farmer SMS notification interface |
| **Voice Assistant** | `src/pages/voice` | Voice-guided support via `@alan-ai/alan-sdk-web` |

## Tech Stack

- **Frontend:** React 18, React Router DOM 6, Create React App (`react-scripts`)
- **Styling:** Tailwind CSS 3, PostCSS, Autoprefixer
- **Voice & HTTP:** `@alan-ai/alan-sdk-web`, `axios`
- **Docs:** Architecture & UI deck included in `Farmer-Call-Center-master/UIA- Krashak.AI.pdf`

## Getting Started

```bash
cd Farmer-Call-Center-master
npm install
npm start
```

Open `http://localhost:3000` to run locally, or `npm run build` to generate a production bundle.

## Repository Structure

```text
.
├── LICENSE
└── Farmer-Call-Center-master/
    ├── public/                 # Static assets, manifest, and SPA _redirects
    ├── src/
    │   ├── components/         # Header, PreHeader, Footer, CardBar, HelpCard, body
    │   └── pages/              # Home, crop, disease, fertilizer, sms, voice
    ├── package.json
    └── UIA- Krashak.AI.pdf
```

<div align="center">

<img src="./assets/divider.svg" width="100%" alt=""/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A0E14,50:00B4FF,100:00FF9C&height=115&section=footer&text=OVERVIEW%20%C2%B7%20KARTIK%20CHILKOTI&fontSize=16&fontColor=E2E8F0&fontAlignY=70&animation=fadeIn" width="100%" alt="Footer"/>

</div>
