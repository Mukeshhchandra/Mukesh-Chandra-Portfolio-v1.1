# Mukesh Rudravaram — Portfolio

**Version 3.0** · [v1](https://mukeshhchandra.github.io/Mukesh-Chandra-Portfolio-v1.1/v1.html) · [v2](https://mukeshhchandra.github.io/Mukesh-Chandra-Portfolio-v1.1/v2.html) · [Changelog](CHANGELOG.md) · [License](LICENSE) · [Resume (PDF)](resume.pdf)

Personal portfolio of **Naga Mukesh Chandra Naidu Rudravaram**, a Data & BI Analyst in the San Francisco Bay Area. SQL, Python and Power BI across retail, supply chain and sales analytics.

**Live site:** https://mukeshhchandra.github.io/Mukesh-Chandra-Portfolio-v1.1/

![Portfolio home page](docs/preview.jpg)

## About the project

A single, self-contained web page: no framework, no build step, no tracking. Everything (markup, styles and scripts) lives in [`index.html`](index.html), so it loads fast and can be hosted anywhere that serves static files.

### Sections

| Section | What it shows |
|---|---|
| **Hero** | Name with an echo-trail entrance, portrait, role, and links to work, impact and the resume PDF |
| **Fly-through** | Scroll moves a camera through five rooms: messy sheet, clean-up, dashboard, 45+ stores, faster reporting; a glass caption explains each one |
| **Work** | The two LTIMindtree analytics programs first, with results and labelled charts, then two side builds; each opens a full case study |
| **About** | Short bio and key facts |
| **Journey** | Timeline of experience and education that draws itself as you scroll |
| **Skills** | 44 skills tagged by where they were used: production, project or academic, with filters and a "Show evidence" switch |
| **Resume** | Full resume with a "Quantified only" filter and a one-page **PDF download** |
| **Contact** | A "Let's talk" panel that writes the email for you, plus LinkedIn and GitHub |

### Design and engineering

- **Frosted, glossy glass:** real backdrop blur, light sheens and crisp edges over slowly drifting colour light, in dark and light modes. Switching themes uses the View Transitions API for a circular reveal.
- **Editorial type:** Instrument Serif headings with warm italic accents over a cool night palette.
- **Scroll-driven fly-through:** GSAP ScrollTrigger maps native scroll position to a 3D camera path; only transforms and opacity change per frame, and scrolling is never hijacked.
- **Case studies and the contact panel need no JavaScript to open:** both are native popovers, with `@starting-style` for the slide and fade.
- **Accessible:** skip link, visible focus rings, labelled controls, a keyboard-friendly mobile menu, and full support for `prefers-reduced-motion`.
- **Works without JavaScript:** every section is readable with scripts off; JavaScript only adds filters, the theme switch and transitions.
- **Responsive:** checked at 1440, 1024, 768, 390 and 320 px with no horizontal overflow and equal content edges.
- **Resume PDF:** [`resume.pdf`](resume.pdf) is generated from the page's own print stylesheet, so the PDF and the page never disagree.
- **Light:** about 145 KB of HTML plus one WebP photo; outside requests are Google Fonts (Instrument Serif, Sora, Hanken Grotesk, JetBrains Mono) and GSAP from jsDelivr.

### Tech

HTML5 · CSS (custom properties, `color-mix()`, `backdrop-filter`, `@starting-style`, responsive grid) · vanilla JavaScript · GSAP + ScrollTrigger · Popover API · View Transitions API · IntersectionObserver

## Run it locally

```bash
git clone https://github.com/Mukeshhchandra/Mukesh-Chandra-Portfolio-v1.1.git
cd Mukesh-Chandra-Portfolio-v1.1
python -m http.server 8765
```

Then open http://127.0.0.1:8765/index.html.

## Deploy with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch **`main`**, folder **`/ (root)`**, and save.
3. The site goes live at `https://mukeshhchandra.github.io/Mukesh-Chandra-Portfolio-v1.1/` within a minute or two.

The `.nojekyll` file tells GitHub Pages to serve the files exactly as they are.

## Repository structure

```
index.html                  the live site (v3): markup, styles and scripts
v3.html                     the same page, kept under its version name
v2.html, v1.html            earlier versions, kept as they were
images/mukesh-studio.webp   portrait used in the hero and About
resume.pdf                  one-page resume, printed from the page
docs/preview.jpg            screenshot used in this README
docs/share.jpg              link-preview image for LinkedIn and other sites
CHANGELOG.md                what changed in each version
LICENSE                     MIT for the code; personal content reserved
.nojekyll                   serve files as-is on GitHub Pages
.gitignore                  files kept out of the repository
```

## Contact

- Email: [mukeshhchandra@gmail.com](mailto:mukeshhchandra@gmail.com)
- LinkedIn: [Mukesh Rudravaram](https://www.linkedin.com/in/naga-mukesh-chandra-naidu-rudravaram-813298397)
- GitHub: [@Mukeshhchandra](https://github.com/Mukeshhchandra)

## License

The code is released under the MIT License. Photographs, screenshots and personal content (name, biography, resume and project descriptions) are not covered and remain all rights reserved. See [LICENSE](LICENSE).
