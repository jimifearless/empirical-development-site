# EmpiricalDevelopment.AI

Static Cloudflare Pages landing page for Empirical Development / Empirical AI Development.

## Drop-in deploy

### Option 1: Cloudflare Pages dashboard
1. Upload this folder to a GitHub repo.
2. Create a Cloudflare Pages project from the repo.
3. Build command: leave blank.
4. Build output directory: `/`

### Option 2: Wrangler Pages deploy

```bash
cd empirical-development-ai
npx wrangler pages project create empirical-development-ai
npx wrangler pages deploy . --project-name empirical-development-ai
```

## Edit fast

- Main content: `index.html`
- Styling: `styles.css`
- Domain: connect `EmpiricalDevelopment.AI` in Cloudflare Pages > Custom domains.

## Suggested first customizations

- Replace the email address in `index.html`.
- Add your Fearless logo into `/assets/`.
- Replace `assets/og-card.svg` with a branded image when ready.
- Start turning Field Notes into dated posts or links.
