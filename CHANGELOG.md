# Changelog

## v3.1 — November 2026

Fixes from a cross-device check and a design critique.

- **Fly-through on phones:** each room now fits the screen; the table, figures and labels are no longer cut off
- **No ghost room:** the next room only appears as the camera approaches it, so nothing shows through the current one
- **Tablets:** sections reveal sooner and faster while scrolling
- **Contrast:** the error cells in the messy spreadsheet are readable in the light theme
- **Touch:** the Copy button for the email is now 44px tall on touch screens

## v3.0 — November 2026

An editorial redesign with a scroll-driven camera fly-through. Earlier versions stay online: [v1](v1.html) and [v2](v2.html).

### New
- **Fly-through:** one scene replaces the v2 data-wash and Impact scenes. As you scroll, the camera moves through five rooms: the raw sheet, the clean-up, the dashboard, 45+ stores, and faster reporting. A glass caption card for each room explains it in plain words
- **Editorial type:** Instrument Serif for the name and headings, with the last word of each heading in warm italic
- **Warm and cool light:** warm amber accents and room light against the cool night background
- **Version links** in the footer; `v1.html`, `v2.html` and `v3.html` are kept side by side, and `index.html` is v3

### Faster
- The 55-cell animated chart and its per-frame layout work are gone. The fly-through moves five panels using only transforms and opacity, with scroll smoothing
- The two scroll scenes (520vh of scrolling) became one (560vh on desktop, 480vh on phones) and are no longer turned off on phones
- About 140 lines of scene CSS and JavaScript removed

## v2.0 — November 2026

A motion redesign, then a fix of every issue from a design critique (Impeccable: 23/32 before the fixes).

### New
- **Hero:** giant two-line name with echo trails, portrait landing with tool chips; "View my work" as the main action and a resume download link
- **Data wash scene:** a messy spreadsheet (`#N/A`, duplicates, five date formats) becomes a clean dashboard as a scan bar sweeps across with scroll; the result shows 9 errors fixed, 2 duplicates removed, 5 → 1 date formats, on a chart with week labels and a target line
- **Impact scene:** scroll-driven; bars rise, then 45+ stores, ~50% and ~35% each count up with a plain-English explanation
- **"Let's talk" panel:** pick a role and position type, and your email app opens with the message already written; nothing is stored
- **Resume PDF:** one page, generated from the print stylesheet
- **Scroll motion:** headings rise, project cards settle, the timeline draws itself, skills pop in, "Let's talk." assembles

### Fixed (from the critique)
- Work section leads with the two LTIMindtree analytics programs, each with a Result block and a labelled chart; side builds follow
- Career figures live in one place instead of six; shorter scroll-driven scenes
- "Let's talk" stays in the header on phones and tablets; name above the photo on phones
- Gradient text, section eyebrows and numbers, and glow halos removed; 12 px minimum for small labels; contrast fixes; heading order; Inter replaced with Hanken Grotesk
- Plainer language ("M.S. in IT Management", "programs"), corrected timeline order, honest feedback in the contact panel
- Detector findings: desktop 49 → 2, phone 112 → 3 (the remaining ones are intentional)

### Look
- Frosted glass with real backdrop blur, glossy sheens and crisp edges; solid glossy teal for buttons, bars and selected chips; themed scrollbars and caret

## Earlier changes after v1.1

### Hero
- The results card is now an interactive "My impact at LTIMindtree" panel: each result opens to explain what it means and how it was achieved, in plain words
- 45+ stores shown as one square per store; ~50% and ~35% shown as before/after bars
- Decorative window dots removed

### Phone layout
- Tighter section spacing and type sizes; the page is about 20% shorter to scroll on a phone
- Hero results start closed on phones, so the first screen stays short
- Name stays visible in the nav; About photo smaller, facts two-up
- Skills filter as a tidy 2 x 2 grid; compact skill groups and timeline
- Resume controls on one row; Contact actions as three full-width buttons
- All links and buttons at least 44 px tall on touch screens
- Static background and lighter blur on phones for smoother scrolling; quicker section reveals

## v1.1 — November 2026

First published version of the redesigned portfolio.

### Design
- New "aurora glass" theme: frosted, translucent panels over slowly drifting teal, sky and amber light
- Light and dark modes, with a circular reveal when switching
- Sora headings and Inter body text
- Equal content edges across the nav, every section and the footer at all widths

### Landing page
- Headline-led hero with profile photo, availability badge and two clear actions
- Results card with the three headline outcomes from LTIMindtree (45+ stores, ~50% less weekly reporting effort, ~35% faster financial reporting)

### Sections
- **Work** moved directly after the hero; four project cards, each opening a full case study in a native popover panel
- **About** reduced to a photo, a short bio and four facts
- **Journey** timeline of experience and education
- **Skills** shown as pills tagged by evidence (production, project, academic), with filters and a "Show evidence" switch
- **Resume** shows the Data / BI version, with "Quantified only" and "Save as PDF" (prints just the resume)
- **Contact** with email, LinkedIn and GitHub buttons and a copy-email control

### Content fixes
- Availability updated to "Available now"
- Experience stated accurately as 2 years 7 months
- First-person voice throughout; internal notes removed from the page
- Claims without evidence removed (React, the "Role fit" scores and gaps)
- Phone number removed from the public page; long LinkedIn address replaced by a short link

### Behaviour and quality
- Native scrolling, no preloader, no custom cursor
- One-time entrance on load and gentle section reveals; everything rests under `prefers-reduced-motion`
- Mobile menu, skip link, visible focus states, labelled controls
- Page title, description, favicon and link-preview tags
- Checked with no horizontal overflow at 1440, 1024, 768, 390 and 320 px
