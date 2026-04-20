# Ecommerce React Frontend (Vite)

This is the frontend app that should be deployed to Vercel.

## Local development

1. Install dependencies:

```bash
npm install
```

2. Create env file:

```bash
cp .env.example .env
```

Set `VITE_API_BASE_URL` in `.env` if you are not using the local backend proxy.

3. Start development server:

```bash
npm run dev
```

## Build for production

```bash
npm run build
```

Production build output is generated in `dist/`.

## Vercel deployment notes

- Deploy this folder as the Vercel project root.
- `vercel.json` includes SPA routing rewrite to `index.html`.
- `vercel.json` also rewrites `/api/*` and `/images/*` to your backend domain.
- Replace `https://YOUR_BACKEND_DOMAIN` in `vercel.json` before deployment.
