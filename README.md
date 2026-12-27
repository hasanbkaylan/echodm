# EchoDM

**Turn exported Instagram DM JSON files into private, local-first AI personas powered by your own Gemini API key.**

EchoDM runs entirely in your browser with zero backend and zero personal data stored in the repository. Deploy it once on GitHub Pages, upload any `message_1.json` (or multiple parts like `message_2.json`), let EchoDM fix encoding and perform deep writing-style DNA analysis locally, and chat with each persona in its own mobile-first PWA thread.

## Features

- **100% Client-Side & Private:** No server, no database, no analytics. Conversations and personas stay in **IndexedDB**; your Gemini API key stays in `localStorage`.
- **Dynamic Gemini Model Loader:** Fetches available text-generation models directly from the Gemini API (automatically filtering out image/embedding/TTS/audio models).
- **Deep Personality DNA Analysis:** Computes avg message length, short-reply ratio, double-texting rate, lowercase %, period/question habits, elongation (`yaaa`), laughter style (`asdasd` / `jsjsj` / `hahaha` / emoji), active time of day, slang/fillers, and recurring 2-word phrases. Combine with **Gemini Deep Analysis** for an ultra-detailed system prompt.
- **Automatic Instagram JSON Parser:** Multi-file import (`message_1.json`, `message_2.json`, ...), strips system noise, and decodes broken UTF-8/Latin-1 Turkish characters & emojis.
- **Lightweight Local RAG:** Retrieves relevant historical exchanges for every message so personas echo shared jokes and exact phrasing.
- **Mobile-First PWA & Android Back Gesture:** Installable to your phone home screen via `manifest.json` + `sw.js`, with native-feeling History API back navigation (closes modals/chats instead of exiting the site), rich emoji picker, and locked UI text selection.
- **Backup & Restore:** Export and import all personas and chats as a single JSON backup.

## How to Export Your Instagram Messages

1. Open **Instagram → Accounts Center → Your information and permissions → Download your information**.
2. Choose **Some of your information** and select **Messages** only.
3. Set **Format** to **JSON** and **Media quality** to **Low**.
4. Pick your date range (e.g., *All time* or *Last 3 years*) and request the download.
5. Extract the archive and locate each chat under `messages/inbox/<username_id>/message_1.json`.

## Deploy to GitHub Pages (Free)

1. Create a new GitHub repository (e.g., `echo-dm`).
2. Upload all files from this folder (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `.nojekyll`, `README.md`) to the root of the repository.
3. Go to **Settings → Pages → Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
4. Open `https://<your-username>.github.io/echo-dm/` on your phone and tap **Add to Home Screen** (or use the install button inside Settings).

## Privacy & Responsibility

- Never commit your exported Instagram JSON files or Gemini API key to a public repository.
- Use AI personas responsibly and keep them private unless you have explicit consent from the people involved.

## License

MIT
