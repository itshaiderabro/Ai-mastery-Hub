# ⚡ AIMasteryHub

> Master AI. Get Real Results.
> 100+ tools · 50+ prompts · Visual workflows · Free to deploy

---

## 🚀 Deploy to Vercel — Step by Step (FREE)

### Prerequisites
- A [GitHub](https://github.com) account (free)
- A [Vercel](https://vercel.com) account (free — sign in with GitHub)
- [Node.js](https://nodejs.org) installed (v18+)

---

### STEP 1 — Set Up the Project Locally

```bash
# 1. Create the project folder and navigate into it
mkdir ai-mastery-hub
cd ai-mastery-hub

# 2. Copy all files from this package into the folder
# (or clone if you have a git repo)

# 3. Install dependencies
npm install

# 4. Run locally to test
npm run dev
# → Opens at http://localhost:5173
```

---

### STEP 2 — Push to GitHub

```bash
# 1. Initialize git
git init

# 2. Add all files
git add .

# 3. Commit
git commit -m "Initial commit: AIMasteryHub"

# 4. Go to github.com → New Repository
# Name it: ai-mastery-hub
# Set to Public (for free Vercel)
# Do NOT initialize with README (you already have files)

# 5. Connect and push
git remote add origin https://github.com/YOUR_USERNAME/ai-mastery-hub.git
git branch -M main
git push -u origin main
```

---

### STEP 3 — Deploy on Vercel (FREE)

1. Go to **[vercel.com](https://vercel.com)**
2. Click **"Add New Project"**
3. Click **"Import Git Repository"**
4. Select your `ai-mastery-hub` repo
5. Vercel auto-detects Vite — keep all settings as default:
   - Framework: **Vite**
   - Build Command: `npm run build`
   - Output Directory: `dist`
6. Click **"Deploy"**
7. ⏳ Wait ~60 seconds
8. ✅ Your site is live at `https://ai-mastery-hub.vercel.app`

---

### STEP 4 — Custom Domain (Optional, Free)

1. In Vercel dashboard → Your project → **Settings → Domains**
2. Add your domain (e.g. `aimasteryhub.com`)
3. Update your domain's DNS:
   - Add CNAME record: `www` → `cname.vercel-dns.com`
   - Add A record: `@` → `76.76.21.21`
4. Done — SSL is automatic ✅

---

### Auto-Deploy on Every Push

Every time you `git push` to `main`, Vercel auto-rebuilds and redeploys. Zero effort.

```bash
# Update your site anytime:
git add .
git commit -m "Added more prompts"
git push
# → Live in 60 seconds automatically
```

---

## 📁 Project Structure

```
ai-mastery-hub/
├── public/
│   └── favicon.svg
├── src/
│   ├── App.jsx          ← All pages, data, and components
│   └── main.jsx         ← React entry point
├── index.html           ← SEO meta tags
├── package.json
├── vite.config.js
├── vercel.json          ← SPA routing fix
└── .gitignore
```

---

## 🧩 What's Included

### Pages
- **Home** — Hero, stats, feature cards, Prompt of the Day, trending tools, email subscribe
- **Tools Directory** — 30+ tools (expandable to 100+), search, category filter, pros/cons
- **Prompt Library** — 15+ prompts, expandable with explanations + tips, copy button
- **Workflows** — 4 visual step-by-step guides with flowcharts

### Features
- ✅ Dark / Light mode
- ✅ Search across all content
- ✅ Category filters
- ✅ Copy prompts to clipboard
- ✅ Bookmark tools, prompts, workflows (localStorage)
- ✅ Email subscription (frontend only — wire to Mailchimp/ConvertKit)
- ✅ Mobile responsive
- ✅ SEO meta tags
- ✅ SPA routing via vercel.json

---

## 🔧 How to Add More Content

### Add a Tool
In `App.jsx`, add to the `TOOLS` array:
```js
{ 
  id: 35,           // increment
  name: "Tool Name", 
  category: "Writing",  // must match CATEGORIES.tools
  desc: "What it does", 
  useCase: "Best used for...", 
  pros: ["Pro 1", "Pro 2"], 
  cons: ["Con 1"], 
  link: "https://...", 
  icon: "✍️",
  trending: false   // set true to show on homepage
}
```

### Add a Prompt
```js
{
  id: 16,
  category: "Business & Freelancing",  // must match CATEGORIES.prompts
  title: "Your Prompt Title",
  prompt: `Your actual prompt text here with [VARIABLES]`,
  explanation: "Why this works...",
  example: "What output you'll get...",
  tips: "How to customize...",
  difficulty: "Beginner",  // Beginner | Intermediate | Advanced
  tool: "ChatGPT / Claude"
}
```

---

## 💰 Monetization Plan

### Phase 1 (Now — Free)
- Build audience with free content
- Email list via ConvertKit (free up to 1000 subscribers)

### Phase 2 (After 500 subscribers)
- Add affiliate links to tool cards (Amazon Associates, tool referral programs)
- Many AI tools pay $20-100/referral (ElevenLabs, Jasper, Semrush)

### Phase 3 (After 2000 subscribers)
- Premium prompt packs ($9-29 one-time)
- Use Gumroad or Lemon Squeezy (no monthly fee)

### Phase 4
- Notion/Obsidian template bundles
- AI course or cohort

---

## 🛠 Tech Stack (Current — 100% Free)

| Layer | Tech | Cost |
|-------|------|------|
| Frontend | React 18 + Vite | Free |
| Hosting | Vercel | Free |
| Storage | localStorage (bookmarks) | Free |
| Fonts | Google Fonts | Free |
| Email | ConvertKit (later) | Free tier |

## 🛠 Tech Stack (When You Scale)

| Layer | Tech | Cost |
|-------|------|------|
| Database | Supabase (PostgreSQL) | Free tier |
| Auth | Supabase Auth | Free tier |
| Email | ConvertKit / Resend | Free tier |
| Analytics | Vercel Analytics | Free tier |

---

## 📈 SEO Strategy

Each category page targets keywords like:
- "best AI prompts for [category]"
- "how to use AI for [use case]"
- "AI tools for [audience]"

The `index.html` includes all critical meta tags. Extend by adding React Helmet for per-page SEO.

---

Built with ❤️ by [Your Name] | AIMasteryHub
