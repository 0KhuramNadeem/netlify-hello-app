# Netlify Hello App (GitHub Actions CI/CD)

Static HTML site automatically verified and deployed to **Netlify** via **GitHub Actions** on `git push` to `main`.

## Setup GitHub Secrets for Live Deployment

In your GitHub repository go to **Settings -> Secrets and variables -> Actions** and add:

1. `NETLIFY_AUTH_TOKEN` — Personal access token from Netlify (**User settings -> Applications -> Personal access tokens**).
2. `NETLIFY_SITE_ID` — Site API ID from Netlify (**Site configuration -> Site details -> Site information**).
