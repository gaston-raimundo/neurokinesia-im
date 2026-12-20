This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Repos: GitHub y Gitea

- **GitHub** (`origin`, `gaston-raimundo/neurokinesia-im`) es el repo principal: el CI y la
  publicación (`.github/workflows/deploy.yml`) corren en GitHub Actions.
- **Gitea del homelab** (`gitea`, `tonga03/neurokinesia-im`) es solo una copia de respaldo
  (`git push gitea`). Ahí Actions está desactivado y no hay runner (2026-12-01): el
  workflow no corre en Gitea. Si alguna vez el CI pasa a Gitea, hay que activar Actions
  en el repo y agregar un runner de repo en la VM 201 (homelab:
  `proxmox/pve-b/vm-201-gestion/act-runner.md`).
