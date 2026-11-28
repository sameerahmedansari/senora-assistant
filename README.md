# 🎙️ Senora Assistant

> **Author:** Sameer Ahmed Ansari ([@sameerahmedansari](https://github.com/sameerahmedansari))

Context-Aware Voice & Text AI Companion for Task Automation — **Built by Sameer Ahmed Ansari**.

**Senora Assistant** is a Progressive Web App (PWA) voice and text AI assistant powered by a Node.js / serverless API backend (`api/ask.js`, `api/tts.js`), optional local Python Edge-TTS synthesis (`generate_tts.py`), and offline-ready service worker caching.

---

## ✨ Key Features

- **Context-Aware Conversational Engine (`api/ask.js`)**: Handles contextual natural-language queries, task automation prompts, and structured responses.
- **Neural Text-to-Speech Pipeline (`api/tts.js` & `generate_tts.py`)**: Supports both cloud API TTS endpoints and offline/local Python neural voice generation.
- **Voice & Text Dual Interface (`app.js`, `index.html`, `style.css`)**: Interactive voice capture, live transcript display, and conversational history.
- **Installable PWA (`manifest.json`, `sw.js`)**: Offline-first shell caching and mobile/desktop install support.
- **Local Development Server (`local_server.js`)**: Zero-friction local runtime for testing voice and API routes together.

---

## 📁 Project Structure

```
senora-assistant/
├── api/
│   ├── ask.js            # Context-aware AI query handler
│   └── tts.js            # Text-to-speech synthesis endpoint
├── app.js                # Frontend voice & conversation controller
├── generate_tts.py       # Python TTS generator utility
├── index.html            # Application shell & UI
├── local_server.js       # Local HTTP/API development server
├── manifest.json         # PWA manifest
├── package.json          # Node dependencies & scripts
├── style.css             # UI styling
├── sw.js                 # Service worker
└── README.md
```

---

## 🚀 Quick Start

```bash
npm install
node local_server.js
```

---
*Built by Sameer Ahmed Ansari*
