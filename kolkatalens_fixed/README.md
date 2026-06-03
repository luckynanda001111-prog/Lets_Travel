# KolkataLens — Deployment Guide

## ✅ Fixed in this version
1. **Real Kolkata Map** — Leaflet.js with OpenStreetMap dark tiles, actual GPS coordinates, clickable pins
2. **Quiz Buttons** — All difficulty/topic buttons and Start Quiz now work correctly
3. **Explore AI** — World language search (40+ languages), bullet-point story output, TTS on/off toggle, strict language generation
4. **Explore AI** — Removed "Powered by Groq AI" line from placeholder
5. **Community Submissions** — New section to submit heritage sites, stored locally
6. **Photos** — Robust loading with graceful fallbacks

## 📸 IMPORTANT: Photos for Deployment

The `photo/` folder MUST be uploaded alongside your HTML files. When deploying to:

### GitHub Pages
- Make sure the `photo/` folder is committed to your repository
- Files must be: `photo/photo1.jpg` through `photo/photo9.jpg`
- Linux servers are case-sensitive: use lowercase filenames exactly

### Netlify / Vercel
- Drag-and-drop the entire project folder including `photo/`
- Or link your GitHub repo that includes the `photo/` folder

### Checking photos are there
After deployment, open: `https://yoursite.com/photo/photo1.jpg`
If you see the image, photos are deployed correctly.

## 📁 File Structure
```
kolkatalens/
├── index.html
├── explore.html
├── map.html
├── quiz.html
├── about.html
├── css/
│   ├── style.css
│   ├── explore.css
│   ├── map.css
│   ├── quiz.css
│   └── about.css
├── js/
│   ├── explore.js
│   ├── quiz.js
│   ├── map.js
│   └── main.js
└── photo/          ← MUST BE UPLOADED
    ├── photo1.jpg
    ├── photo2.jpg
    └── ... (through photo9.jpg)
```

## 🔐 API Key — Security Guide

### ❌ Galat tarika (KABHI MAT KARO)
```js
let apiKey = 'gsk_abcd1234...'; // seedha code mein — GitHub par leak ho jaegi!
```

### ✅ Sahi tarika — Is project mein kya ho raha hai
Is project mein API key **browser ke localStorage** mein save hoti hai.  
- Key kabhi bhi source code mein nahi hoti
- GitHub par push karne se key expose nahi hogi
- User ko explore page par ek baar apni key daalni hogi, woh save ho jaegi

### GitHub par push karne se pehle checklist
- [ ] `js/explore.js` mein koi `gsk_...` ya koi API key nahi hai
- [ ] `.gitignore` file mein `.env` likha hai
- [ ] `.env` file commit nahi ki gayi (sirf `.env.example`)

### Agar aapne galti se key push kar di
1. Groq dashboard par jaake **us key ko turant revoke karein**
2. Nayi key banayein
3. Git history se purani key hatane ke liye:
   ```
   git filter-repo --path js/explore.js --invert-paths
   ```
   (ya BFG Repo Cleaner use karein)
