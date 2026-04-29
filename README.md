# ReelText AI 🎙️

> AI-powered video transcription app for Reels & Shorts — supports Hindi, English, and Hinglish using Sarvam AI

![Python](https://img.shields.io/badge/Python-3.11-blue?style=flat-square&logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green?style=flat-square&logo=fastapi)
![Sarvam AI](https://img.shields.io/badge/Sarvam_AI-Saaras_v3-purple?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

---

## ✨ Features

- 🎬 Upload short videos (Reels, Shorts, Stories)
- 🗣️ Transcribes **Hindi**, **English**, and **Hinglish** (code-mixed)
- ⏱️ Timestamped transcript with captions view
- 📄 Export as **TXT** or **SRT** subtitle file
- 🔪 Auto-splits long videos into chunks (handles up to 2 min)
- ⚡ Powered by **Sarvam AI Saaras v3** — India's best ASR model
- 🖥️ Clean desktop web UI

---

## 🗂️ Project Structure

```
reeltext-ai/
├── frontend/
│   ├── index.html       # Main UI
│   ├── style.css        # Styles
│   └── script.js        # Frontend logic
├── backend/
│   ├── main.py          # FastAPI backend
│   ├── requirements.txt # Python dependencies
│   └── .env             # API keys (not committed)
├── Dockerfile
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- FFmpeg installed and in PATH
- Sarvam AI API key → [dashboard.sarvam.ai](https://dashboard.sarvam.ai)

### 1. Install FFmpeg

```bash
winget install Gyan.FFmpeg
```

Restart your terminal after installation.

### 2. Clone the repo

```bash
git clone https://github.com/Susovan12/Reeltext-ai.git
cd reeltext-ai
```

### 3. Setup Backend

```bash
cd backend
py -3.11 -m pip install -r requirements.txt
```

### 4. Configure API Key

Create/edit `backend/.env`:

```env
SARVAM_API_KEY=your_sarvam_api_key_here
```

Get your free API key at [dashboard.sarvam.ai](https://dashboard.sarvam.ai) (1000 min/month free).

### 5. Run Backend

```bash
cd backend
py -3.11 main.py
```

Backend runs at `http://localhost:8000`

### 6. Run Frontend

Open a new terminal:

```bash
python -m http.server 3000
```

Then open: [http://localhost:3000/frontend/index.html](http://localhost:3000/frontend/index.html)

---

## 🎯 How It Works

1. Upload a video (MP4, MOV, WEBM, AVI, MKV)
2. FFmpeg extracts audio from the video
3. Audio is split into 25-second chunks
4. Each chunk is sent to **Sarvam AI Saaras v3** with `translit` mode
5. Transcripts are merged with timestamps
6. Results displayed as timestamped captions

---

## 📦 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML, CSS, Vanilla JS |
| Backend | Python, FastAPI |
| ASR Engine | Sarvam AI Saaras v3 |
| Audio Processing | FFmpeg |
| Server | Uvicorn |

---

## ⚙️ API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Health check |
| POST | `/api/transcribe` | Upload video and get transcript |

### Response Format

```json
{
  "status": "success",
  "text": "full transcript text...",
  "srt": "1\n00:00:00,000 --> 00:00:05,000\n...",
  "segments": [
    { "ts": "00:00", "text": "Yaar kya kar raha hai...", "lang": "hi-en" }
  ],
  "duration": 55.9,
  "engine": "sarvam"
}
```

---

## 🔒 Environment Variables

| Variable | Description |
|----------|-------------|
| `SARVAM_API_KEY` | Your Sarvam AI API key |

---

## 📝 License

MIT License — feel free to use and modify.

---

<p align="center">Made with ❤️ for Indian content creators</p>
