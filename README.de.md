# rajahammadnaseer.com

[English](README.md) · **Deutsch**

Der Quellcode meiner Portfolio-Website: **[rajahammadnaseer.com](https://www.rajahammadnaseer.com/)**

Die Startseite ist eine interaktive Karte. Jedes Thema ist ein Punkt, und jeder Punkt öffnet die zugehörigen Projekte. Unter `/cv` gibt es außerdem einen druckbaren Lebenslauf.

**Technik:** Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, gehostet auf Vercel

## Starten

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # Produktionsversion
```

## Aufbau

| Pfad | Inhalt |
|---|---|
| `lib/constellation.ts` | alle Texte, Projekte und Links |
| `components/constellation/` | Karte, Detailansichten und Bilder |
| `app/` | Seiten, Metadaten, Sitemap |
| `public/projects/` | Projektbilder |
