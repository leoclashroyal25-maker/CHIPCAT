# CHIPCAT

A polished, non-transactional fictional character/brand showcase built with React + Vite + Framer Motion.

## GitHub Pages

This project is preconfigured for GitHub Pages with a GitHub Actions deployment workflow.

See `GITHUB-PAGES-SETUP.md` for the upload and Pages steps.

## Local development

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

The site contains no wallet connection, purchase flow, contract address, price/market data, or trading links.

## Trading indicator (separate from the site)

`indicators/chipcat-flow/` holds **ChipCat Flow**, a TradingView Pine Script indicator and strategy. It is not part of the website build. See `indicators/chipcat-flow/README.md` for setup and testing.
