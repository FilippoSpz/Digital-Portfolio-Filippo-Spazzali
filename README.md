# Digital Portfolio

Personal portfolio of Filippo Spazzali. Bilingual (Italian and English), with a space theme.

Live: https://filippospazzali.com/

## Stack

- React 18 and TypeScript (strict), built with Vite (SWC).
- Tailwind CSS with a small set of design tokens. Space Grotesk for titles, Inter for body text.
- shadcn/ui (Button) on Radix UI, lucide-react icons.
- react-three-fiber and three.js for a WebGL background (starfield and planet). It is code-split and loaded only when WebGL is available; otherwise a 2D canvas fallback is used. `prefers-reduced-motion` is respected.
- Scroll reveals with IntersectionObserver.
- Small custom i18n (EN/IT) with `localStorage` persistence and browser language detection.

## Structure

```
src/
  main.tsx, App.tsx     entry point, providers and layout
  styles/index.css      design tokens and global styles
  components/
    layout/             orbital navigation, mobile dock, scroll to top
    background/         WebGL scene, 2D fallback
    sections/           Home, About, Experience, Skills, Certifications, Projects, Portfolio, Contact
    common/             shared pieces (section header, reveal, parallax)
    ui/                 button
  data/                 navigation, experiences, skills, certifications, projects, contact
  i18n/                 LanguageContext and translations (en, it)
  hooks/                useActiveSection, useSplitReveal
  lib/                  utilities
  pages/                Index
```

Content (experiences, skills, projects, certifications, contacts) is in `src/data/`. Text is in `src/i18n/translations/`.

## Run

```bash
npm install
npm run dev        # http://localhost:8080
npm run build      # production build
npm run preview    # serve the production build
npm run lint
npm run typecheck
```

## Deployment

Cloudflare Workers (static assets), built by Workers Builds on every push to main. The old filippospz.netlify.app redirects here (netlify.toml).

## Contact

- Email: spazzalifilippo@icloud.com
- LinkedIn: https://www.linkedin.com/in/filippospazzali/
- GitHub: https://github.com/FilippoSpz/
