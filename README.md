# MY ROUTINE

Personal daily task management and discipline tracking app. Data stays in the visitor's browser using LocalStorage; the app has no backend or account system.

## Run locally

```sh
npm install
npm run dev
```

Create a production build with `npm run build`.

## Deploy with Cloudflare Pages

Connect the GitHub repository to Cloudflare Pages and use these settings:

- Framework preset: **Vite**
- Build command: `npm run build`
- Build output directory: `dist`
- Root directory: `/`

Cloudflare will build and deploy each push to the production branch. This project needs no environment variables. Keep the GitHub repository private unless you explicitly want the source code public; the deployed website itself is public to anyone with its URL.
