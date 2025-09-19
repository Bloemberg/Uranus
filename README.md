# UranusCoin Site (Next.js + Tailwind)

## Snel starten
```bash
npm install
npm run dev
# open http://localhost:3000 (of 3001 als 3000 bezet is)
```

## Bestanden
- `app/page.tsx` => laadt `src/UranusCoinSite.tsx`
- `src/UranusCoinSite.tsx` => volledige landing page (zonder planeet-animatie)
- `app/layout.tsx` => globale layout + Tailwind CSS import
- `app/globals.css` => Tailwind styles
- `tailwind.config.js`, `postcss.config.js` => Tailwind config
- `package.json` => scripts en dependencies

## Veelvoorkomende issues
- **Port 3000 in use**: Next.js wijkt uit naar 3001. Of start met `npm run dev -- -p 3000` nadat je het andere proces stopzet.
- **Geen styles**: Controleer dat `app/globals.css` in `app/layout.tsx` wordt geïmporteerd en dat `tailwind.config.js` de `content` paths bevat.
- **TypeScript fouten**: De configuratie is mild (`strict: false`). Draai `npm run dev` opnieuw na installatie.

## Animatie inbouwen
Vervang de `div#planet-canvas` in `src/UranusCoinSite.tsx` met jouw eigen animatiecomponent (bijv. Three.js).

Succes! 🚀
