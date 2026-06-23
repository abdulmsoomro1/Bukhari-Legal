# Bukhari Legal Assistant

A dark-themed, browser-based AI legal research tool that lets you upload PDF documents, analyze them with an AI assistant (powered by Google Gemini), visualize key concepts as mind maps, and generate presentation slides — all in one interface.

---

## Features

| Feature | Description |
|---|---|
| 📄 **Document Viewer** | Upload and view PDF files from your local machine |
| 🤖 **AI Chat** | Ask questions about your documents using the Gemini API |
| 🗺️ **Mind Map** | Visualize document structure and key legal concepts (D3.js) |
| 🖼️ **Slides View** | Auto-generate analysis slides from document content |
| 🔑 **API Key Manager** | Save your Gemini API key locally in the browser |

---

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, Safari)
- A valid [Google Gemini API key](https://aistudio.google.com/app/apikey)
- PDF documents for legal analysis

### Installation

No installation required. This is a standalone HTML file.

1. Download `index.html` (or whatever you named the file)
2. Open it in your browser — double-click or drag into a browser tab

---

## Usage

### 1. Enter Your API Key
- Paste your Gemini API key into the **"Gemini API Key"** field in the left sidebar
- Click **Save Key** — it is stored in your browser's `localStorage`

### 2. Upload Documents
- Click **Upload Documents** in the sidebar
- Select one or more `.pdf` files
- Uploaded files appear in the **Document Library**

### 3. Select a Document
- Click any document in the library to load it
- The header updates with the file name and the Document Viewer becomes active

### 4. Analyze with AI
- Type your question in the chat panel on the right (e.g., *"What are the main obligations?"*)
- Press **Enter** or click **Send**
- The AI responds based on the document context

### 5. Generate a Mind Map
- Switch to the **Mind Map** tab from the header
- Click **Generate Mind Map** to render a D3.js tree of key legal concepts
- Use **Reset** to return to the default structure
- Drag to pan, scroll to zoom

### 6. Generate Slides
- Switch to the **Slides** tab
- Click **Generate Slides** to produce a summary presentation of the document

---

## Interface Layout

```
┌──────────────┬───────────────────────────────┬──────────────┐
│   Sidebar    │        Main Content            │  AI Chat     │
│              │                                │  Panel       │
│  API Key     │  [ Document | Mind Map | Slides│              │
│  Upload Btn  │                                │  Messages    │
│  Doc Library │  Viewer / Map / Slides         │              │
│              │                                │  Input       │
└──────────────┴───────────────────────────────┴──────────────┘
```

---

## Technologies Used

| Library | Version | Purpose |
|---|---|---|
| [Tailwind CSS](https://tailwindcss.com/) | CDN | Utility-first styling |
| [D3.js](https://d3js.org/) | v7 | Mind map rendering |
| [Font Awesome](https://fontawesome.com/) | 6.4.0 | Icons |
| [Google Fonts](https://fonts.google.com/) | — | Inter + Playfair Display |
| Google Gemini API | — | AI chat responses |

---

## Configuration

All configuration is done via the UI. No `.env` file or server is needed.

- **API Key** is saved to `localStorage` under the key `gemini_api_key`
- **Uploaded files** are stored in memory only — they are cleared on page refresh
- **Chat history** resets when you click **Clear** or refresh the page

---

## Limitations

- PDF text extraction is **not implemented** in the current version — the AI does not actually read the PDF content; it simulates responses
- Document content is **not persisted** between sessions
- The app is **client-side only** — no backend, no database
- Mind map and slide generation use **placeholder data** until connected to the Gemini API for real extraction

---

## Roadmap / Planned Improvements

- [ ] Integrate Gemini API for real PDF text extraction and analysis
- [ ] Persist uploaded documents across sessions (IndexedDB)
- [ ] Export mind maps as PNG or SVG
- [ ] Export slides as PDF or PPTX
- [ ] Arabic RTL support for Saudi legal documents
- [ ] Multi-document cross-referencing

---

## Security Notes

- Your API key is stored in **browser localStorage** — do not use this on shared or public computers
- No data is sent to any server other than the Google Gemini API
- PDF files never leave your device

---

## License

This project is for personal/internal use. No license is currently specified.

---

## Credits

Built by — **Bukhari Legal Assistant** project  
Branding: Arabic letter **ب** (Ba) as the logo mark
