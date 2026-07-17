# Phuthuma Mavuso — Developer Portfolio (CDV05)

A clean, responsive developer portfolio built with semantic HTML5, custom CSS, and vanilla JavaScript — no frameworks, no dependencies.

---

## 🚀 Viewing locally

1. Clone or download this repository
2. Open `index.html` in any modern browser

No build step, no npm install, no server required. The entire site is a single `index.html` file.

```bash
git clone https://github.com/PhuthumaMavuso/cdv05-portfolio.git
cd cdv05-portfolio
open index.html   # macOS
# or: start index.html  (Windows)
# or: xdg-open index.html  (Linux)
```

---

## 📁 Project structure

```
/
├── index.html   # Complete site — HTML, CSS, and JS in one file
└── README.md    # This file
```

---

## 🎨 Design decisions

| Token | Value |
|-------|-------|
| Background | `#0F1923` (deep slate) |
| Accent — teal | `#00C9A7` |
| Accent — amber | `#E8A838` |
| Display font | Space Grotesk |
| Body font | Inter |
| Mono font | JetBrains Mono |

**Signature element:** A terminal-style typewriter in the hero section cycles through shell-command phrases (`whoami`, `npm run dev`, etc.) to reflect the intersection of analytical and developer identity.

---

## ✅ Criteria checklist

### Design & UX
- [x] Clean, professional dark-theme design with consistent spacing
- [x] Fully responsive — tested at 320px, 768px, and 1280px viewports
- [x] Keyboard-navigable with visible `:focus-visible` outlines
- [x] `prefers-reduced-motion` respected for all animations
- [x] Smooth scroll between sections
- [x] Active nav highlighting on scroll

### Project showcase
- [x] 4 projects included (exceeds minimum of 2)
- [x] Each has: title, description, technologies used, and GitHub link
- [x] Visual ASCII-art previews representing each project's interface

### Content quality
- [x] Clear, concise descriptions throughout
- [x] Consistent professional tone
- [x] No placeholder "lorem ipsum" — all real content

### Technical proficiency
- [x] Semantic HTML5 (`<nav>`, `<section>`, `<article>`, `<footer>`, `aria-*`)
- [x] CSS custom properties (design tokens)
- [x] CSS Grid and Flexbox layout
- [x] Vanilla JavaScript only — typed text, scroll reveal, mobile nav
- [x] Well-commented CSS and JS
- [x] SEO meta tags: `description`, `keywords`, `author`, Open Graph
- [x] Single `index.html` — no external dependencies except Google Fonts

---

## 🔧 Customisation

Before submitting, update the following in `index.html`:

| Item | Where to update |
|------|----------------|
| Email address | `#contact` section → `href="mailto:..."` and display text |
| GitHub URL | All project card links + contact section |
| LinkedIn URL | Contact section |
| University name | Experience / Education timeline item |
| Project GitHub links | Each `<article>` card's `.project-links` |
| Degree dates | Timeline items |

---

## 📦 Deployment options

**GitHub Pages (recommended)**
1. Push to a public GitHub repo
2. Go to Settings → Pages → Source: `main` branch, `/ (root)`
3. Your site will be live at `https://yourusername.github.io/repo-name`

**Netlify (drag & drop)**
1. Go to [netlify.com/drop](https://app.netlify.com/drop)
2. Drag the `index.html` file into the browser
3. Live in under 30 seconds

---

## 📄 License

MIT — free to adapt for your own portfolio.
