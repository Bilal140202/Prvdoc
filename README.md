# PrivacyThink (browser build)

A local document assistant that runs entirely in the browser tab. You add your own PDFs, Word files or images, it indexes them, and you ask questions about them. No server, no upload: the model, the embeddings and the index all live on your device.

## What it does

- **Document intake**: PDF (`pdfjs-dist`, `pdf-parse`), Word (`mammoth`) and images via OCR (`tesseract.js`).
- **Local model**: `@xenova/transformers` runs the LLM and the embedding model in the browser; the model files download once and are cached (`src/services/llm.ts`).
- **Retrieval**: `src/services/rag.ts` chunks, embeds, searches and feeds the top passages to the model, returning answers with their sources.
- **Storage**: IndexedDB via `idb` and `localforage`, so documents survive a reload without leaving the machine.
- **Export**: answers to `.docx` (`docx`).
- Screens: document upload and list, chat, model downloader with progress, system status, privacy notice.

## Run it

```bash
npm install
npm run dev
```

First run downloads the model into the browser cache, so the first question is slow and the tab needs a few hundred MB of memory. `netlify.toml` is configured for a static deploy.

## What it does not do

- No cloud sync, no accounts, no sharing. Clearing site data loses the index.
- Quality is limited by the small in-browser model; it is not a replacement for a hosted LLM on hard questions.
- No OCR tuning per language, and no table extraction.
- Early prototype from May 2026. This repo is the browser app; `privacy-think` and `privacythink-built` in the same account hold the Tauri desktop and backend work.
