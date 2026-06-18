# Altitude Info — Privacy Policy

Static privacy policy page for the **Altitude Info** Android app, published via GitHub Pages.

**Live URL**: published automatically at `https://<your-username>.github.io/<this-repo>/`

## Setup

1. Create a **public** GitHub repository (e.g. `altitude-info-privacy`)
2. Push the contents of this directory to it
3. In the repo settings: **Settings → Pages → Source → GitHub Actions**
4. The workflow deploys automatically on every push to `main`/`master`

## Structure

```
index.html        ← Privacy policy page (served at the root URL)
README.md         ← This file
.github/
  workflows/
    deploy-pages.yml  ← GitHub Actions workflow for Pages deployment
```

## Updating the policy

Edit `index.html` and push — GitHub Actions redeploys within ~1 minute.
