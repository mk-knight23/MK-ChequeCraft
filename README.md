![MK-ChequeCraft — project banner](assets/banner.svg)

# MK ChequeCraft

**Privacy-first cheque & financial printing**

Generate and print bank cheques privately in the browser. No data leaves your device.

**Live:** https://23-web-financial-printing.vercel.app

## What it does

- Cheque generator form with live preview
- PDF export via jsPDF
- Privacy-first: everything renders client-side
- Settings panel with persisted preferences
- Keyboard shortcuts and audio feedback

## Stack

Angular 21 · TypeScript · Tailwind CSS 4 · jsPDF

## Getting started

```bash
npm install
npm start          # Angular dev server (ng serve)
npm run build
```

## Scripts

| Script | Runs |
|---|---|
| `production` | npm run build && npm start |
| `ng` | ng |
| `start` | ng serve |
| `build` | ng build && mkdir -p dist/output && cp -r dist/bank-cheque-generator/browser/. dist/output/ |
| `watch` | ng build --watch --configuration development |
| `test` | ng test |
| `lint` | eslint . |
| `lint:fix` | eslint . --fix |
| `format` | prettier --write . |
| `format:check` | prettier --check . |
| `type-check` | tsc --noEmit |
| `test:coverage` | vitest run --coverage |
| `test:ui` | vitest --ui |

## Testing

```bash
npm test
npm run test:coverage
```

## Why this is here

Sensitive data (account numbers, amounts) never leaves the browser — a deliberate constraint that makes the PDF rendering path the interesting engineering.

## License

MIT — see [LICENSE](LICENSE).

---

Built by **Kazi Musharraf** — [mkazi.live](https://mkazi.live) · [AI engineering portfolio](https://devtools.mkazi.live) · [GitHub](https://github.com/mk-knight23)
