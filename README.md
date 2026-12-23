# rajahammadnaseer.com

**English** · [Deutsch](README.de.md)

The source code of my portfolio website: **[rajahammadnaseer.com](https://www.rajahammadnaseer.com/)**

The start page is an interactive map. Every topic is a point, and each point opens the projects that belong to it. There is also a printable CV page at `/cv`.

**Stack:** Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, hosted on Vercel

## Run it

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # production build
```

## Structure

| Path | Content |
|---|---|
| `lib/constellation.ts` | all texts, projects and links |
| `components/constellation/` | map, detail pages and images |
| `app/` | pages, metadata, sitemap |
| `public/projects/` | project images |
