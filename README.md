# Techpedia — Social Media App

A premium social media platform built as a feature-rich Instagram + Snapchat replica.

## ✨ Features

- **Home Feed** — Global & Following feed with post creation and image filter studio
- **Stories** — Snapchat-style story tray with animated progress bars
- **Explore Visuals** — Instagram-style photo grid with post detail modal
- **Direct Messages** — Real-time chat interface with conversation threads
- **User Profiles** — Follow/unfollow, post grid, edit profile
- **Authentication** — Email/password sign up + Google / Apple / Microsoft OAuth buttons
- **Password Security** — Strength meter with 5-rule requirements checklist
- **Privacy & Terms** — Full legal pages (Privacy Policy, Terms of Service)

## 🚀 Getting Started

This is a pure frontend app (HTML + CSS + JS). To run it locally:

1. Open `index.html` directly in your browser, **or**
2. Serve with any static file server:

```bash
# Using Python
python3 -m http.server 8080

# Using Node.js / npx
npx serve .
```

Then visit `http://localhost:8080`

> **Note:** The app connects to a Node.js/SQLite backend at `/api/social/*`.  
> For full functionality (posts, auth, DMs) you'll need the backend running.

## 📁 File Structure

```
techpedia-repo/
├── index.html        # Main app shell (all views)
├── styles.css        # Glassmorphic dark UI styles
├── app.js            # Frontend logic (feed, stories, DMs, auth)
├── privacy.html      # Privacy Policy page
├── terms.html        # Terms of Service page
├── forgot-password.html  # Password reset page
└── README.md
```

## 🎨 Tech Stack

- **HTML5** — Semantic markup with `<dialog>` modals
- **Vanilla CSS** — Glassmorphism, animations, responsive grid
- **Vanilla JavaScript** — No framework dependencies

## 📄 License

MIT
