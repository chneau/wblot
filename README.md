# wblot

Web-based Western blot image analyser.

Load a blot image, draw rectangles over lanes and bands, and keep the measurements in a table. React context (`BlotProvider`) holds the image and rectangle state; the canvas, table and settings views are separate layouts.

## Usage

```bash
npm install
npm run dev
```

`npm run build` produces `dist/`, and `npm run deploy` publishes it to GitHub Pages.

## Layout

- `src/components` — canvas and rectangle rendering
- `src/layouts` — canvas, table and settings views
- `src/contexts` — shared blot state

## License

MIT
