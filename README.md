# ✦ Abundance Portal — Complete Setup Guide

## What You Have
One single file: **index.html** — your complete Abundance Portal.
No server needed. No database needed. No monthly fees. Works forever.

---

## Features
- 🕉  **Chant Ritual** — 21 / 54 / 108 / 1008 times, with progress tracker
- 💰  **Wealth Dashboard** — net worth display, deposit manifestation with flowing notes animation
- 🌸  **Mood & Affirmations** — 8 moods × 3 custom affirmations each + daily quotes
- 🎯  **Goals & Daily Actions** — wealth trackers + 7 daily abundance checkboxes (reset every day)
- 📜  **Session History** — every chant session logged with date, mantra, amount, account digits
- 🏆  **Game / Badges** — 7 abundance levels + 10 earnable badges
- 💵  **Currency Toggle** — ₹ INR and $ USD, floating notes match your choice
- 💾  **Persistent** — all data saved in your browser automatically (survives refresh & reopen)
- 🌊  **Money Rain** — currency notes rain down on every completed session

---

## Option A — Use Directly (Simplest, Free, Permanent)

1. Download `index.html`
2. Double-click it — it opens in your browser
3. Bookmark it
4. Done. Works forever offline.

**Data is saved in your browser's localStorage automatically.**

---

## Option B — GitHub Pages (Free, Online, Shareable, Never Goes Down)

### Step 1 — Create a GitHub account
Go to https://github.com → Sign up (free)

### Step 2 — Create a new repository
1. Click the **+** icon → **New repository**
2. Name it: `abundance-portal`
3. Set it to **Public**
4. Tick **Add a README file**
5. Click **Create repository**

### Step 3 — Upload your file
1. In your new repository, click **Add file** → **Upload files**
2. Drag and drop `index.html`
3. Scroll down, click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to your repository **Settings** (top tab)
2. Scroll down to **Pages** in the left sidebar
3. Under **Source**, select **Deploy from a branch**
4. Set Branch to **main**, folder to **/ (root)**
5. Click **Save**

### Step 5 — Your live URL
Wait 1–2 minutes, then your portal is live at:
```
https://YOUR_USERNAME.github.io/abundance-portal/
```

**This URL never expires. GitHub Pages is free forever for public repos.**

---

## Option C — Netlify (Free, Drag & Drop, Custom Domain Possible)

1. Go to https://app.netlify.com → Sign up free
2. Click **Add new site** → **Deploy manually**
3. Drag your `index.html` file onto the deploy area
4. Your site is instantly live at a free Netlify URL like:
   `https://random-name-12345.netlify.app`
5. You can rename it or add a custom domain for free

---

## Option D — Vercel (Free, Fast, Global CDN)

1. Go to https://vercel.com → Sign up free
2. Click **Add New** → **Project**
3. Choose **Import from local** or connect GitHub
4. Deploy — live in seconds

---

## Which option will never shut down?

| Option | Cost | Uptime | Offline? |
|--------|------|--------|----------|
| Local file | Free | Forever | ✅ Yes |
| GitHub Pages | Free | 99.9% (GitHub SLA) | ❌ No |
| Netlify | Free tier | 99.9% | ❌ No |
| Vercel | Free tier | 99.9% | ❌ No |

**Best answer:** Save the file locally AND deploy to GitHub Pages.
- Local = always works, even without internet
- GitHub Pages = shareable link, works on mobile, accessible anywhere

GitHub has been running since 2008. Pages has been free since 2009. It is extremely unlikely to ever go away.

---

## Customisation Tips

### Change your default mantra
Open `index.html` in any text editor (Notepad on Windows, TextEdit on Mac).
Find `placeholder="Om Shreem Mahalakshmiyei Namaha` and replace with your mantra.

### Add more quotes
Find `const QUOTES = [` and add entries in the same format:
```js
{ text: "Your quote here.", author: "Author Name" },
```

### Change background note denominations
Find `['₹ 500', '₹ 2000', ...]` and change the values.

### Add more tracker goals
Find `const TRACKERS_DEF = [` and edit the target values.

---

## Data & Privacy

- All your data stays **100% in your own browser**
- Nothing is sent to any server
- Nobody can see your data
- To back up: open DevTools → Application → Local Storage → copy the value of `abundancePortal_v2`
- To restore on another device: paste that value back

---

## Support

This is a static HTML file. It requires no maintenance, no updates, no hosting costs.
As long as web browsers exist, this file will work.

**May abundance flow to you freely, endlessly, and joyfully. ✦**
