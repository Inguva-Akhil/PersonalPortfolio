# Personal Portfolio

This is my Personal Portfolio repository — my portfolio page, photo and resume, so anyone can view it or download my CV.

**Live site:** https://inguva-akhil.github.io/PersonalPortfolio/

## How updates go live

Every push to `main` runs the **Deploy portfolio to GitHub Pages** workflow (`.github/workflows/deploy.yml`), which publishes the site automatically — usually within a minute or two. The footer shows a "Last updated" time so you can confirm the new version is live.

One-time setup: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## Files

| File | What it is |
|---|---|
| `index.html` | The portfolio page |
| `portfolio.css` | Styles |
| `portfolio.html` | Redirect so the old `/portfolio` link still works |
| `self.jpg` | Profile photo |
| `Akhil_latest_resume.pdf` | Resume (the "Download CV" button). Replace this file and push to update it. |
