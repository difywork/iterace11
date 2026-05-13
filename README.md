# VŠ efektivně static deploy

Tato verze je již předem sestavená statická verze webu pro Vercel. Neobsahuje `package.json`, takže Vercel nemá instalovat žádné npm/pnpm balíčky.

Důležité: pokud tento ZIP nahráváte do starého GitHub repozitáře, odstraňte z repozitáře staré soubory `package.json`, `package-lock.json`, `pnpm-lock.yaml`, `src`, `App.jsx`, `main.jsx`, `vite.config.js`, `tailwind.config.js`, `postcss.config.js` a podobné zdrojové soubory. Jinak se Vercel může znovu pokusit spustit instalaci balíčků.
