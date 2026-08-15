# GitHub Pages Deployment Guide

## Quick Start (5 minutes)

### Step 1: Initialize Git (if needed)

```bash
cd path/to/blenmekonen
git init
```

### Step 2: Add Files to Git

```bash
git add .
git commit -m "Initial portfolio commit"
```

### Step 3: Create Repository on GitHub

1. Go to [github.com](https://github.com)
2. Click **"+"** in top right → **New repository**
3. Name it: `blenmekonen` (or `YOUR_USERNAME.github.io` for user page)
4. Leave other settings default
5. Click **Create repository**

### Step 4: Connect and Push

Copy and run these commands (replace YOUR_USERNAME):

```bash
git remote add origin https://github.com/YOUR_USERNAME/blenmekonen.git
git branch -M main
git push -u origin main
```

**If prompted:** Enter your GitHub username and personal access token (or password)

### Step 5: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Click **Pages** (left sidebar)
4. Under **Source**, select **main** branch
5. Click **Save**

✅ **Done!** Your site is now live at: `https://YOUR_USERNAME.github.io/blenmekonen/`

---

## Detailed Setup Instructions

### Prerequisites

- [Git](https://git-scm.com/download) installed
- [GitHub](https://github.com) account
- Your portfolio files (index.html, styles.css, script.js)

### Option A: GitHub Pages with Project Repository

**Best for:** Portfolio at `https://YOUR_USERNAME.github.io/blenmekonen/`

#### Step-by-Step:

1. **On Your Computer:**
   ```bash
   cd ~/path/to/your/projects
   cd blenmekonen
   git init
   ```

2. **Create `.gitignore`** (optional but recommended):
   ```
   .DS_Store
   node_modules/
   .env
   ```

3. **Commit your files:**
   ```bash
   git add .
   git commit -m "Initial commit: Personal portfolio website"
   ```

4. **On GitHub:**
   - Create new repository named `blenmekonen`
   - Do NOT initialize with README (you already have files)

5. **Link and Push:**
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/blenmekonen.git
   git branch -M main
   git push -u origin main
   ```

6. **Enable Pages:**
   - Repository Settings → Pages
   - Source: `main` branch
   - Folder: `root` (default)
   - Save

7. **Access your site:**
   ```
   https://YOUR_USERNAME.github.io/blenmekonen/
   ```

### Option B: GitHub Pages with User Repository

**Best for:** Portfolio at `https://YOUR_USERNAME.github.io/`

**Note:** Only one user page per GitHub account

1. **Create repository** named exactly: `YOUR_USERNAME.github.io`

2. **Upload files:**
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_USERNAME.github.io.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable Pages:**
   - Already automatically enabled!
   - Access at: `https://YOUR_USERNAME.github.io/`

---

## Updating Your Portfolio

After deployment, to update your site:

```bash
# Make changes to your files locally

# Commit changes
git add .
git commit -m "Update: Added new project"

# Push to GitHub
git push
```

**Changes are usually live within 30 seconds to 5 minutes.**

---

## Custom Domain (Optional)

Want to use your own domain like `www.blenmekonen.com`?

### Steps:

1. **Purchase domain** from:
   - GoDaddy
   - Namecheap
   - Google Domains
   - Any registrar

2. **Configure DNS:**
   ```
   Type: CNAME
   Name: www
   Value: YOUR_USERNAME.github.io
   ```

3. **Add to GitHub:**
   - Repository Settings → Pages
   - Custom domain: `www.blenmekonen.com`
   - Check "Enforce HTTPS"
   - Save

4. **Wait for DNS:** Usually 15 minutes to 24 hours

**More details:** [GitHub Docs - Custom Domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)

---

## Troubleshooting

### Site Not Showing

1. **Check GitHub Pages is enabled:**
   - Settings → Pages
   - Source should be `main` branch

2. **Check file names:**
   - Filename must be `index.html` (lowercase)
   - Not `Index.html` or `INDEX.html`

3. **Wait for build:**
   - First deployment takes 1-5 minutes
   - Check Actions tab for deployment status

4. **Clear browser cache:**
   ```
   Ctrl + Shift + Delete (Chrome/Edge)
   Cmd + Shift + Delete (Firefox)
   Cmd + Option + E (Safari)
   ```

### "404 Not Found"

- Repository is **private** → Make it **public**
- Wrong folder structure → Files should be in root directory
- Using `gh-pages` branch → Switch to `main` branch in Settings

### Styles/Scripts Not Loading

- Check file paths are relative:
  ```html
  ❌ Avoid: /styles.css
  ✅ Use: styles.css
  ```

- Check for 404 errors:
  - Open browser DevTools (F12)
  - Check Console tab for errors
  - Check Network tab for failed files

### Forms Not Working

- Contact forms need backend service
- Options:
  - [Formspree.io](https://formspree.io) - Free tier
  - [EmailJS](https://emailjs.com) - JavaScript-based
  - Your own backend server

---

## Performance Tips

1. **Optimize images:**
   ```bash
   # Use WebP format when possible
   # Compress JPG/PNG online: tinypng.com
   ```

2. **Minify CSS/JS (optional):**
   - Use online minifiers for production
   - May impact readability in development

3. **Lazy load images:**
   - Add `loading="lazy"` to `<img>` tags
   - Improves page speed

---

## Security Considerations

✅ **GitHub Pages is secure by default:**
- HTTPS enabled (requires GitHub Pages with custom domain)
- Static files only (no server vulnerabilities)
- Automatic HTTPS for `*.github.io` domains

⚠️ **Don't commit to Git:**
- API keys
- Passwords
- Private information
- Use `.gitignore` file

---

## Monitoring & Analytics

Add page tracking (optional):

### Google Analytics

1. Go to [google.com/analytics](https://google.com/analytics)
2. Sign up and create property
3. Get tracking ID
4. Add to `<head>` of `index.html`:
   ```html
   <script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
   <script>
     window.dataLayer = window.dataLayer || [];
     function gtag(){dataLayer.push(arguments);}
     gtag('js', new Date());
     gtag('config', 'GA_ID');
   </script>
   ```

---

## Advanced: GitHub Actions (CI/CD)

Automatically test/build on every push:

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Deploy
        run: echo "Site deployed!"
```

---

## FAQ

**Q: Can I use a subdomain?**
A: Yes! Use: `subdomain.YOUR_USERNAME.github.io`

**Q: How often can I update?**
A: Unlimited! Update whenever you want.

**Q: Is there a bandwidth limit?**
A: No bandwidth limits for GitHub Pages.

**Q: Can I use a database?**
A: No, GitHub Pages is static only. Use serverless (Firebase, Vercel) for backend.

**Q: Can I use PHP/Node.js?**
A: No, GitHub Pages doesn't support backends. Use static site generators instead.

**Q: How do I delete the site?**
A: Delete the repository or disable Pages in Settings.

---

## Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [GitHub Pages Troubleshooting](https://docs.github.com/en/pages/getting-started-with-github-pages/troubleshooting-common-issues-with-github-pages)
- [How to Create a GitHub Pages Website](https://www.youtube.com/results?search_query=github+pages+tutorial)

---

**Questions?** Check your repository's Actions tab to see deployment logs!

Happy deploying! 🚀
