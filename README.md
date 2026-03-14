# ⚡ InternOS — Chaheth's Internship Command Centre

A full-featured web app built from your Excel roadmap. Deploy to GitHub Pages in minutes.

## 🚀 GitHub Pages Deployment (5 Steps)

1. **Create a new GitHub repository**
   - Go to github.com → New repository
   - Name it: `internship-roadmap` (or anything you like)
   - Set to **Public** (required for free GitHub Pages)
   - Click "Create repository"

2. **Upload the file**
   - In your new repo, click "Add file" → "Upload files"
   - Drag and drop `index.html`
   - Commit directly to `main`

3. **Enable GitHub Pages**
   - Go to your repo → **Settings** → **Pages**
   - Under "Source" → select **Deploy from a branch**
   - Branch: `main` / Folder: `/ (root)`
   - Click **Save**

4. **Wait ~2 minutes**, then visit:
   ```
   https://YOUR-USERNAME.github.io/internship-roadmap/
   ```

5. **Set your API keys** (for AI Chat)
   - Open the website → click ⚙️ Settings
   - Add at least one API key:
     - **Gemini**: console.cloud.google.com → AI Studio → Get API Key (FREE)
     - **OpenAI**: platform.openai.com/api-keys
     - **Claude**: console.anthropic.com
     - **Grok**: console.x.ai
     - **GitHub Models**: github.com/settings/tokens (FREE)

## 🔐 Login Credentials
- **Username**: `chaheth`
- **Password**: `SafeText@2026`

## ✨ Features
- 🎯 Dashboard with track readiness bars
- ✅ Interactive progress tracker (36 tasks)
- 📅 Week-by-week roadmap
- 📨 Application tracker with status pipeline
- 🏢 73+ Sri Lanka companies with filter & search
- 📆 Sprint countdown + milestones
- 🏃 56-day daily habit tracker
- 💪 LeetCode problem log
- 🤝 Networking contact tracker  
- 🤖 AI chatbot with 5-provider fallback
  - Gemini → OpenAI → Claude → Grok → GitHub Models
  - Auto-switches when rate limited

## 💾 Data Storage
All data is saved in your browser's localStorage. It persists across sessions as long as you use the same browser.

## 🛡️ Security Note
API keys are stored only in your browser's localStorage and sent directly to the respective API providers. They are never sent to any third-party server.
