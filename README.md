# NutriScanAI (v1 Prototype)

> [!IMPORTANT]
> **Archived v1 Prototype — Superseded by PurePick (v2)**
> NutriScanAI was the initial proof-of-concept built in 2024 using Express, EJS, Socket.IO, and Google Gemini Pro Vision. It has been superseded by **PurePick (v2)**, a full Next.js + Node.js monorepo with dual-image perceptual deduplication, barcode lookup (GoUPC, OpenFoodFacts, OpenBeautyFacts), strict JSON-schema extraction via OpenRouter AI, personalized health scoring, product comparison, and streaming product Q&A.
>
> - **PurePick Repository**: [https://github.com/itsdewendra/PurePick](https://github.com/itsdewendra/PurePick)
> - **PurePick Live Deployment**: [https://purepick.vercel.app/](https://purepick.vercel.app/)
> - **Legacy Deployment Notice**: The former `nutriscanai.onrender.com` prototype endpoint has been retired and is no longer active.

An early proof-of-concept web application for analyzing uploaded photographs of packaged food and body care products using multimodal vision prompts to extract ingredients, nutrition facts, expiry dates, and sustainability ratings in real time.

## Table of Contents

- [Project Evolution (v1 to v2)](#project-evolution-v1-to-v2)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Screenshots](#screenshots)
- [Local Setup](#local-setup)
- [Project Structure](#project-structure)
- [License](#license)

## Project Evolution (v1 to v2)

| Dimension | NutriScanAI (v1 Prototype) | PurePick (v2 Successor) |
| :--- | :--- | :--- |
| Frontend | Server-rendered EJS templates + Tailwind CDN | Next.js 14 App Router + TypeScript + Tailwind + Framer Motion |
| AI Pipeline | Single `gemini-pro-vision` prompt (`@google/generative-ai`) | OpenRouter Gateway (`google/gemini-4-hydrogen` / `google/gemini-3.8-flash`) with strict JSON Schema and web grounding |
| Product Enrichment | Image OCR only | ZXing barcode scanning + GoUPC, OpenFoodFacts, and OpenBeautyFacts |
| Persistence & Auth | Stateless per-socket analysis | MongoDB + Mongoose, NextAuth (Google + Email OTP), history, sharing, and comparison |
| Status | Archived v1 prototype (`nutriscanai.onrender.com` retired) | Active at [purepick.vercel.app](https://purepick.vercel.app/) |

## Features

- **Real-Time Socket.IO Image Processing**: Streams uploaded packaging images from the browser to the Express server over WebSockets (`scan` event) and emits structured JSON results back by session UUID.
- **Packaging Classification**: Distinguishes food and body care packages from unsupported image types and returns guided error states for blurry images.
- **Ingredient and Nutrition Extraction**: Generates ordered ingredient tables (least healthy to most beneficial), per-100g nutrition tables, dietary tags (`Veg`, `Non-Veg`, `Vegan`), and expiry deduction.
- **Age-Group Suitability & Sustainability**: Summarizes suitability across Children, Adults, and Elderly groups alongside a company and packaging sustainability rating.

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Server Runtime | Node.js, Express (`^4.18.3`), Socket.IO (`^4.7.4`) |
| Views & Styling | EJS (`ejs-mate ^4.0.0`), Tailwind CSS CDN, Flowbite CSS CDN, custom CSS (`public/CSS/style.css`) |
| AI Integration | `@google/generative-ai` (`^0.2.1`, `gemini-pro-vision`) |
| Configuration | `dotenv` (`API_KEY`), `uuid` |

## Screenshots

<img src="public/images/logo.png" alt="NutriScanAI Logo" width="240" />

![NutriScanAI Web Preview](public/images/webPreview.png)

## Local Setup

### Prerequisites

- Node.js (`v18+`) and npm
- A Google Gemini API key configured as `API_KEY`

### Installation and Run

```bash
git clone https://github.com/itsdewendra/NutriScanAI.git
cd NutriScanAI
npm install
```

Create a `.env` file in the repository root:

```env
API_KEY=your_gemini_api_key_here
```

Start the server (listens on port `8080` as configured in `app.js`):

```bash
node app.js
```

Open `http://localhost:8080` in your browser.

## Project Structure

```text
NutriScanAI/
|-- app.js                  # Express + Socket.IO server and Gemini Pro Vision pipeline
|-- package.json            # Dependencies and package metadata
|-- views/
|   |-- index.ejs           # Scanner upload UI and result rendering layout
|   `-- error.ejs           # 404 fallback view
`-- public/
    |-- CSS/style.css       # Custom stylesheet
    |-- JS/script.js        # Client Socket.IO upload and DOM rendering logic
    `-- images/             # logo.png and webPreview.png
```

## License

ISC License (as specified in `package.json`).
