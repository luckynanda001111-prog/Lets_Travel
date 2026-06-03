# 🏛️ KolkataLens — AI Heritage Guide for Kolkata

An AI-powered travel and heritage guide for the City of Joy. Built with HTML, CSS, and JavaScript — no frameworks, no backend.

## 🌟 Features

- **AI Story Generator** — History, Mythology, Architecture, Time Travel & Tour Guide modes
- **Interactive Map** — 12 heritage sites with descriptions
- **Heritage Quiz** — Test your Kolkata knowledge
- **40+ Languages** — AI responds in any language you choose
- **AR Experience** — Augmented reality heritage viewer
- **Community Submissions** — Add hidden gems of Kolkata

## 🚀 Live Demo

> Deploy on GitHub Pages, Netlify, or Vercel — pure static site, no server needed.

## 🔧 Setup

1. Clone or download this repository
2. Open `index.html` in your browser
3. Go to the **Explore** page
4. Enter your free Groq API key and click **Save Key**
5. Start exploring Kolkata's heritage!

## 🔑 Getting a Free API Key

1. Go to [console.groq.com](https://console.groq.com)
2. Create a free account
3. Generate an API key
4. Paste it on the Explore page — it saves in your browser only

## 📁 Project Structure
kolkatalens/
├── index.html          # Home page
├── explore.html        # AI story generator
├── map.html            # Interactive heritage map
├── quiz.html           # Heritage quiz
├── about.html          # About page
├── ar.html             # AR experience
├── css/                # Stylesheets
├── js/                 # JavaScript files
└── photo/              # Site photos (photo1.jpg – photo9.jpg)
## 🔐 API Key Security

- API key is stored **only in your browser's localStorage**
- It is **never** in the source code
- It will **never** be uploaded to GitHub
- Each user enters their own key on first visit

## 🤖 AI Model

Powered by **Groq API** using **LLaMA 3.3 70B** — fast, free tier available, multilingual.

## 📸 Photos

The `photo/` folder must be present for images to load. Files should be named `photo1.jpg` through `photo9.jpg`.

## 🌍 Deployment

### GitHub Pages
1. Push all files including the `photo/` folder
2. Go to Settings → Pages → Deploy from main branch
3. Your site will be live at `https://yourusername.github.io/kolkatalens`

### Netlify / Vercel
- Drag and drop the entire project folder
- Or connect your GitHub repository

## 🛠️ Tech Stack

- HTML5, CSS3, Vanilla JavaScript
- Groq API (LLaMA 3.3 70B)
- Leaflet.js (maps)
- Web Speech API (text-to-speech)

## 📄 License

MIT License — free to use, modify, and share.

---

Made with ❤️ for Kolkata — the City of Joy.
