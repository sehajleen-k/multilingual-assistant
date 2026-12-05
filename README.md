# Multilingual Conversation Partner

A voice-first language tutor. Speak in Portuguese, Spanish, Hindi, or Panjabi (WIP) and it talks back in that language, correcting your grammar along the way (with explanations in English).

**Live demo:** [web-production-f93ef.up.railway.app](https://web-production-f93ef.up.railway.app)

## Features

- **Tutor mode:** a spoken back-and-forth conversation. Your speech is transcribed, the tutor replies in the target language, and you get a list of corrections (`what you said → correct version — why`).
- **Doc mode:** upload a PDF, image, or text file (or paste a URL) and get a summary, key vocabulary, and thematic analysis, all narrated in the target language like a language-learning podcast.
- **Attachments in conversation:** share a file mid-conversation and discuss it in the target language.

## Stack

- **Backend:** Python, FastAPI (`backend/`)
- **LLM:** Anthropic Claude (Haiku 4.5)
- **Speech:** ElevenLabs speech-to-text and text-to-speech
- **Frontend:** vanilla HTML/CSS/JS (`frontend/`), served by the backend
- **Hosting:** Railway

## Run locally

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # add your ANTHROPIC_API_KEY and ELEVENLABS_API_KEY
cd backend && uvicorn main:app --reload --port 8000
# open http://localhost:8000/
```
