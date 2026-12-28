# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running Locally

No build step — open `index.html` directly in a browser, or serve with:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

VS Code Live Server extension also works (right-click `index.html` → Open with Live Server).

## Architecture

Pure static site — no framework, no bundler, no package manager.

**CSS split:**
- `css/style.css` — global tokens (CSS variables), navbar, footer, buttons, cursor, particles, animations
- `css/pages.css` — layout primitives (`.grid-2/3/4`, `.section`, `.page-hero`), card variants (`.service-card`, `.project-card`, `.stat-card`), contact form, timeline, CTA strip

Every page imports both files. All design tokens live as CSS custom properties in `:root` inside `style.css` — always change colors/spacing there, never inline.

**JS:** `js/main.js` handles navbar scroll-hide/show, the mobile menu, active link detection and in-page smooth scrolling.

**External CDNs (no local copies):**
- `https://unpkg.com/lucide@latest` — icon library (`<i data-lucide="icon-name">` + `lucide.createIcons()` inline script on each page)
- Google Fonts Hanken Grotesk

**Page map:**
- `index.html` — homepage with hero, services preview, projects preview, CTA
- `about.html` — stats, timeline, tech stack
- `services.html` — 4 service cards linking to detail pages
- `projects.html` — project grid
- `contact.html` — contact form + info cards
- `descriptions/` — detail pages for each service (ai-sales-agent, ai-receptionist, rag-chatbot, workflow-automation)
- `service-*.html` — alternate service landing pages (root level)

## Conventions

**Adding a new page:** Copy the nav + mobile-menu + footer block from any existing page verbatim. Add `class="active"` to the correct nav link. Include both CSS files and both CDN scripts plus the `lucide.createIcons()` inline call before `main.js`.

**Icons:** Use `<i data-lucide="icon-name"></i>` — icon names come from the Lucide icon set.

**Active nav link:** `main.js` auto-detects the active page by filename, but each page also hard-codes `class="active"` on its own nav link as a fallback for direct-open (non-server) scenarios.

**Color palette (`:root` in style.css):** white background, `--accent: #0f56b3`, `--text-main: #142033`, `--text-muted: #526074`, `--surface: #f4f7fa`, `--border-color: #d9e0e8`. `--accent-cyan` and `--accent-blue` are aliases of `--accent`, kept for inline styles.

**Contact form:** `contact.html` posts to FormSubmit, which forwards to the inbox. On failure it shows an error with a mailto link.

**Unlinked pages:** `services.html`, `service-*.html` and `descriptions/` are kept but not linked, and are marked noindex.
