# 🎧 VibeSmith

**VibeSmith** is an AI-powered web application that generates personalized music playlists tailored to the user's current mood, activity, preferred musical era, and favorite genres.

By combining Large Language Models (OpenAI API) with the Spotify Web API, the application translates abstract user preferences into curated, ready-to-listen tracklists complete with album artwork and direct links.

---

### 🔗 Live Demo
* 🌐 **Frontend Application:** [Live Demo on Netlify](TUTAJ_WKLEJ_LINK_DO_NETLIFY)
* ⚙️ **Backend API:** [Server on Render](TUTAJ_WKLEJ_LINK_DO_RENDER)

> **Note:** The backend is hosted on Render's free tier, so the first request may take ~30–50 seconds to spin up the server.

---

### 🚀 Key Features
* **Multi-dimensional Filtering:** Combine mood, activity, decade/era, and multi-select music genres into a single query.
* **AI-Driven Curation:** Uses prompt engineering with OpenAI's API to generate context-aware song recommendations based on user inputs.
* **Spotify Integration:** Automatically fetches official track metadata, direct Spotify links, and album covers via the Spotify Web API.
* **Responsive UI:** Clean, intuitive interface designed for quick playlist generation in seconds.

---

### 🏗️ How It Works (Architecture)
1. **User Input:** The frontend collects selected parameters (mood, activity, era, genres) and sends a structured JSON payload to the Node.js backend.
2. **LLM Processing:** The Express.js server constructs a tailored system prompt and queries the OpenAI API to generate a curated list of song titles and artists.
3. **Metadata Enrichment:** The backend queries the Spotify Web API for each suggested track to verify availability, retrieve album cover URLs, and attach direct playable links.
4. **Rendering:** The enriched playlist is returned to the client and dynamically rendered in the UI.

---

### 🛠️ Tech Stack
* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Backend:** Node.js, Express.js
* **External APIs:** OpenAI API (GPT-3.5), Spotify Web API
* **Deployment & Workflow:** Netlify (Frontend), Render (Backend), Git & GitHub (feature-branch workflow)

---

### 👨‍💻 Team & My Contribution
Developed collaboratively as a 4-person student engineering team:

* **Piotr Kalinowski** – *Project Coordination & Full-Stack Integration*: Led team workflow and task distribution on GitHub, designed the communication layer between the JavaScript frontend and Express.js backend, and handled API request/response orchestration.
* **Dominik Olejniczak** – *Backend Development*: Implemented server-side routing, OpenAI prompt handling, and Spotify API authentication.
* **Norbert Linek** – *Frontend Development*: Built the responsive user interface, multi-select components, and dynamic playlist rendering.
* **Karol Prętki** – *UX & Content Architecture*: Designed user preference categories, mood/activity taxonomy, and copywriting.

---
