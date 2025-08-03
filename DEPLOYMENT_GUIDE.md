# 🚀 Type B Website - Quick Deployment Guide

## Option 1: GitHub Pages (Recommended - Free & Fast)

### Steps:
1. **Create a GitHub repository**
   - Go to github.com
   - Create new repository named `typeb-website`
   - Make it public

2. **Upload website files**
   ```bash
   cd website
   git init
   git add .
   git commit -m "Initial Type B website"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/typeb-website.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to Settings → Pages
   - Source: Deploy from a branch
   - Branch: main
   - Folder: / (root)
   - Click Save

4. **Your site will be live at:**
   - `https://YOUR_USERNAME.github.io/typeb-website/`

### Custom Domain (Optional):
To use typeb.app:
1. Add a CNAME file with `typeb.app` in the root
2. Configure DNS at your domain registrar:
   - Add A records pointing to GitHub's IPs
   - Or add CNAME record pointing to YOUR_USERNAME.github.io

---

## Option 2: Netlify (Also Free)

1. **Visit netlify.com**
2. **Drag & drop the website folder**
3. **Site deploys instantly!**
4. **Get a URL like:** `amazing-nobel-123456.netlify.app`

### Custom Domain:
- Add custom domain in Netlify settings
- Follow their DNS instructions

---

## Option 3: Vercel (Also Free)

1. **Install Vercel CLI:**
   ```bash
   npm i -g vercel
   ```

2. **Deploy:**
   ```bash
   cd website
   vercel
   ```

3. **Follow prompts and done!**

---

## For App Store Submission URLs:

### Using GitHub Pages:
- Privacy Policy: `https://YOUR_USERNAME.github.io/typeb-website/privacy.html`
- Support URL: `https://YOUR_USERNAME.github.io/typeb-website/support.html`

### Using Custom Domain:
- Privacy Policy: `https://typeb.app/privacy.html`
- Support URL: `https://typeb.app/support.html`

### Temporary Solution:
If you need URLs immediately, use GitHub Pages - it's live in minutes!

---

## Quick Test:
Open the files locally to preview:
```bash
cd website
open index.html
```

## Next Steps:
1. Deploy using one of the options above
2. Get your live URLs
3. Use them in App Store submission
4. You can always update the design later!
