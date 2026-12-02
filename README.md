# Muziris Post.

Static site for muzirispost.com (GitHub Pages).

## Publish
1. Create a GitHub repo and upload everything in this folder to the main branch.
2. Repo > Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Under Custom domain enter `muzirispost.com` (the `CNAME` file already contains it) and tick "Enforce HTTPS" once available.

## DNS (at your domain registrar)
A records for `@`:
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153

CNAME record: `www` -> `<your-github-username>.github.io`

DNS can take from a few minutes up to 24 hours to update.

## Adding a new story
Copy the `<article class="lead">` block in `index.html`, change the image, headline and text, and upload the new poster image next to it.
