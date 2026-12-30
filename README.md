# Han Qiu — Personal website

Minimal static Astro site. No blog posts, biography, or research content have been added.

## Local development

Requires Node.js 22.12 or later.

```sh
npm ci
npm run dev
npm run build
npm run preview
```

The shared layout is in `src/layouts/Frame.astro`; styling lives in `src/styles/site.css`.
When ready to add writing, Astro supports Markdown pages in `src/pages/writing/` or content collections. Add navigation only when desired.

## Hosting

This private repo can build for GitHub Pages. The deployment workflow is manual-only, and Pages must be explicitly enabled in Settings > Pages (requires an eligible GitHub plan for private repos). GitHub Pages output is publicly visible even though the source repository is private. Do not include private notes, credentials, or unpublished articles in the static output. The site can also be deployed on another static host without changing the source.
