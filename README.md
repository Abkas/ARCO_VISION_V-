<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset=".github/readme/phone-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset=".github/readme/wide-still.svg">
  <source media="(max-width: 600px)" srcset=".github/readme/phone.svg">
  <img src=".github/readme/wide.svg" width="100%" alt="ARCO STUDIO: Website of a video production agency">
</picture>

# ARCO Studio

Website for ARCO Studio, a video production agency. It shows the work, the services and the prices, and has a contact form that sends email.

**Open it:** [arco-vision-v.vercel.app](https://arco-vision-v.vercel.app)

## Run it

```bash
cd Frontend
npm install
cp .env.example .env    # EmailJS keys for the contact form, plus the site address
npm run dev
```

`npm run build` rebuilds the list of work items first (`Frontend/scripts/generate-workitems.cjs`), then builds the site.

Built with React, TypeScript and Vite. A second version on TanStack Start is in `arco-vision-forge`.
