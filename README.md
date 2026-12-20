# Children Toy Foundation – Website Prototype
 
A responsive, fully navigable website prototype for **Children Toy Foundation (CTF)**, a Mumbai-based NGO (est. 1982) that runs community toy libraries, mobile Khel Vans, KhelVigyan STEM labs and educator play masterclasses.
 
Built as a pro bono website rebuild and internship project. The designs were created in Google Stitch and implemented as a React app.
 
**Live prototype:** _add your link here_
 
**Developer:** [Abhyudaya S. Raghuvanshi](https://github.com/abhyudaya918-create)

---
 
## Screens
 
| Page | Purpose |
| --- | --- |
| Home | "A World Built Through Play": the story, programmes and calls to action |
| About | The journey since 1982 |
| Programmes (Explore) | Toy libraries, Khel Vans, KhelVigyan STEM, educator masterclasses |
| Impact | The ripple effect of play, in numbers and stories |
| Gallery (Stories) | A scrapbook of play |
| Get Involved | Donate, volunteer and partner |
| Contact | Enquiry form with categories |
 
The original design exports live in [`/design`](./design) for reference.
 
## Features
 
- Responsive layout from phone to widescreen, with a collapsible mobile menu
- Seven pages with working navigation, section scrolling and deep links (e.g. `#programmes`)
- Pre-selected donation amounts and enquiry categories carried between pages
- Info modals, image fallbacks and accessible navigation (`aria-current`, labelled controls)
 
> Forms (contact, donation) are front-end only. There is no backend or payment processing yet.
 
## Tech stack
 
- [React 19](https://react.dev) + TypeScript
- [Vite](https://vite.dev)
- [Tailwind CSS 4](https://tailwindcss.com) with a custom design-token theme (`src/index.css`)
- [Motion](https://motion.dev) for animation
- [lucide-react](https://lucide.dev) and Material Symbols for icons
- Google Fonts: Epilogue, Lora, Plus Jakarta Sans, Space Grotesk
 
## Getting started
 
**Requirements:** Node.js 18 or newer
 
```bash
# install dependencies
npm install --legacy-peer-deps
 
# start the dev server at http://localhost:3000
npm run dev
 
# type-check
npm run lint
 
# production build
npm run build
```
 
The build uses `vite-plugin-singlefile`, so `npm run build` outputs a single self-contained `dist/index.html` (images included) that can be dropped onto any static host.
 
## Project structure
 
```
├── design/              Original Stitch design exports (HTML) and prompt
├── src/
│   ├── assets/images/   Photography
│   ├── components/      Header, Footer, InfoModal, ResilientImage, MaterialIcon
│   ├── data/assets.ts   Image registry with alt text
│   ├── pages/           Home, About, Programmes, Impact, Gallery, GetInvolved, Contact
│   ├── App.tsx          Page state, hash routing, scroll handling
│   ├── index.css        Tailwind theme (colours, spacing, typography)
│   └── types.ts
├── index.html
└── vite.config.ts
```
 
## Deployment
 
Because the build is a single HTML file, any static host works:
 
- **GitHub Pages:** push `dist/index.html` to a `gh-pages` branch, or use a Pages workflow
- **Netlify / Vercel:** import the repo with build command `npm run build` and output directory `dist`
 
## Roadmap
 
- [ ] Connect the contact and enquiry forms to a backend or email service
- [ ] Integrate a payment gateway for donations
- [ ] Replace placeholder photography with real CTF photos
- [ ] Move content into a CMS so the team can edit it
- [ ] Accessibility and performance audit
 
## Credits
 
Designed in Google Stitch and built as part of an internship project for [your company name].
Content and branding belong to Children Toy Foundation.
 
## License
 
_Choose a license (e.g. MIT) or note that the content is used with the NGO's permission._
 
