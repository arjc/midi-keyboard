# AKAI MPK mini mk3

A browser-based simulator for the AKAI Professional MPK mini mk3, built with React, Vite, and Tailwind CSS. The instrument keeps its custom skeuomorphic styling and uses the Web Audio API for synthesized keyboard and drum sounds.

## Development

```sh
npm install
npm run dev
```

## Checks

```sh
npm run lint
npm run build
```

Tailwind CSS is integrated through `@tailwindcss/vite`; project styles import it from `src/index.css`.

## Instrument components

The board is composed from individual React components in `src/components/`. Controls receive their absolute `x`/`y` coordinates and dimensions as props; the button, pad, and knob layouts are configured in `Instrument.jsx`. The audio and interaction lifecycle is managed by `App.jsx`.
