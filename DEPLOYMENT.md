# Deployment Guide

This is a static portfolio website that can be deployed to various platforms. Here are the easiest options:

## Option 1: Netlify (Recommended - Easiest)

### Method A: Drag & Drop
1. Go to [netlify.com](https://netlify.com) and sign up/login
2. Drag and drop your entire `portfolio` folder onto the Netlify dashboard
3. Your site will be live in seconds!

### Method B: Git Integration
1. Push your code to GitHub
2. Connect your GitHub repo to Netlify
3. Netlify will auto-deploy on every push

**Configuration:** Already set up with `netlify.toml`

---

## Option 2: Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in the project directory
3. Follow the prompts

Or use the web interface:
1. Go to [vercel.com](https://vercel.com) and sign up
2. Import your GitHub repository
3. Deploy automatically

**Configuration:** Already set up with `vercel.json`

---

## Option 3: GitHub Pages

1. Initialize git repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. Create a repository on GitHub

3. Push your code:
   ```bash
   git remote add origin <your-github-repo-url>
   git branch -M main
   git push -u origin main
   ```

4. Go to your repository Settings → Pages
5. Select source branch (usually `main`)
6. Your site will be available at `https://<username>.github.io/<repo-name>`

---

## Option 4: Cloudflare Pages

1. Go to [pages.cloudflare.com](https://pages.cloudflare.com)
2. Sign up/login
3. Connect your GitHub repository or upload files
4. Deploy automatically

---

## Option 5: Render

1. Go to [render.com](https://render.com) and sign up
2. Create a new "Static Site"
3. Connect your GitHub repository or upload files
4. Deploy

---

## Quick Start with Git (Recommended)

If you want to use Git-based deployment:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Portfolio website"

# Add your GitHub remote (replace with your repo URL)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Then connect to Netlify, Vercel, or GitHub Pages using the Git integration.

---

## Notes

- All assets (images, PDFs) are included and will be deployed
- The site is fully static and requires no build process
- Make sure `profile.jpg` and `Final Resume.pdf` are in the root directory
- After deployment, test all links and ensure images load correctly

---

## Custom Domain

Most platforms allow you to add a custom domain:
- **Netlify**: Site settings → Domain management
- **Vercel**: Project settings → Domains
- **GitHub Pages**: Repository settings → Pages → Custom domain

