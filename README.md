<div align="center">

# 🌾 Krashak.AI — Farmer Call Center & Smart Agri-Assistant

**Voice-first farming support platform for crop guidance, plant disease assistance, fertilizer recommendations, and SMS/voice outreach.**

[![React](https://img.shields.io/badge/React-18.2-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.2-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Alan AI](https://img.shields.io/badge/Voice-Alan_AI-2563EB?style=flat-square)](https://alan.app/)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](LICENSE)

</div>

---

## 📌 Overview

**Krashak.AI** (`Farmer-Call-Center`) is a web and voice-assisted portal built to help farmers access agricultural guidance from a single interface. It combines dedicated workflows for crop selection, disease checks, fertilizer advice, SMS alerts, and voice interaction powered by the Alan AI Web SDK.

## ✨ Key Modules

| Module | Path | Purpose |
|---|---|---|
| **Home** | `src/pages/Home.js` | Main landing view with header, preheader, feature cards, and help cards |
| **Crop Guidance** | `src/pages/crop` | Crop recommendations and agricultural guidance |
| **Disease Support** | `src/pages/disease` | Plant disease identification and guidance workflow |
| **Fertilizer Advisory** | `src/pages/fertilizer` | Fertilizer usage recommendations |
| **SMS Alerts** | `src/pages/sms` | Farmer SMS notification interface |
| **Voice Assistant** | `src/pages/voice` | Voice-guided support via `@alan-ai/alan-sdk-web` |

## 🛠️ Tech Stack

- **Frontend:** React 18, React Router DOM 6, Create React App (`react-scripts`)
- **Styling:** Tailwind CSS 3, PostCSS, Autoprefixer
- **Voice & HTTP:** `@alan-ai/alan-sdk-web`, `axios`
- **Docs:** Architecture & UI deck included in `Farmer-Call-Center-master/UIA- Krashak.AI.pdf`

## 🚀 Getting Started

```bash
cd Farmer-Call-Center-master
npm install
npm start
```

Open `http://localhost:3000` to run locally, or `npm run build` to generate a production bundle.

## 📂 Repository Structure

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
