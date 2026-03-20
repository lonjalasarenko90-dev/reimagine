# Reimagine — Turn your photos into cinematic worlds ✦

> Upload a photo. Describe your idea. Watch AI transform it into a new world.

---

## What it does

Reimagine is a browser-based AI tool that takes your photo and an idea — and generates something completely new.

Upload a photo of your street, your cat, your coffee cup. Then type: *"transfer this to a cyberpunk city at night"* — and get a cinematic scene description plus a generated image that shows exactly that.

**The full pipeline:**
1. 🧠 **Gemini analyzes** your photo — understands what's in it, its mood, its composition
2. ✍️ **Writes a cinematic scene** — atmospheric prose, present tense, like a director's note (150–280 words)
3. 🎨 **Generates a new image** via FLUX.1 — a real AI-generated artwork based on your idea
4. 🔀 **Remix** — one click to generate a different variation of the same idea

---

## Three modes

| Mode | What you get |
|------|-------------|
| 📝 Text only | Cinematic scene description in your language |
| 🖼️ Image only | AI-generated image directly |
| ✦ Full Reimagine | Both — scene text + new image |

---

## Features

- 📸 Drag & drop photo upload
- 🔮 AI understands your photo's context (not just keyword matching)
- 👁️ See the exact image prompt sent to the AI — learn prompt engineering as you go
- 🔀 Remix the same idea into infinite variations
- ⬇️ Download generated images
- ⚡ Zero install — one HTML file, open in browser
- 💸 Fully free APIs (1500 requests/day on Gemini)

---

## How to use

**1. Get two free API keys** (takes ~3 minutes total):
- [Google Gemini](https://aistudio.google.com/apikey) — free, 1500 req/day
- [HuggingFace](https://huggingface.co/settings/tokens) — free inference tier

**2. Open the app** — no install, no npm, just open the HTML file

**3. Upload photo → describe idea → click ✦ Reimagine**

---

## Tech stack

Built on:
- **Google Gemini 2.0 Flash** — multimodal analysis + creative text
- **FLUX.1-schnell** via HuggingFace — fast, high-quality image generation
- Vanilla HTML/CSS/JS — no frameworks, no build step

---

## ⚠️ Important note

This is a **client-side tool**. Your API keys stay in your browser (localStorage) but are visible in network requests. Perfect for personal use and experimentation — not meant to be deployed as a public service with shared keys.

---

## Tags
`ai` `image-generation` `creative-tool` `photography` `generative-art` `prompt-engineering` `browser-tool` `flux` `gemini` `free`

**Category:** Tool  
**Price:** Free  
**Platform:** Web Browser
