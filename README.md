# Muku Design System

![Muku Logo](./src/assets/images/logo.png)


## 🧠 Overview

**Muku** is a modern, responsive, scalable design system built for generating over millions of landing page templates. It provides clean, modular, production-ready typography, layout, and utility structure.

![HTML5](https://img.shields.io/badge/HTML5-%23E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-%231572B6?style=for-the-badge&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white)
![ChatGPT](https://img.shields.io/badge/Built%20with-ChatGPT-10a37f?style=for-the-badge&logo=openai&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-Enabled-success?style=for-the-badge&logo=responsive-design&logoColor=white)

---

## 📋 Table of Contents

- [Overview](#💠-overview)
- [Installation and Usage](#📦-installation-and-usage)
- [Typography System](#✍️-typography-system)
- [Color Tokens](#🎨-color-tokens)
- [Layout System](#🌎-layout-system)
- [Responsive Behaviour](#🌐-responsive-behaviour)
- [Universal Responsive Wrappers](#💚-universal-responsive-wrappers)
- [Best Practices](#🔧-best-practices)
- [Folder Structure](#📁-folder-structure)
- [Versioning](#🗓️-versioning)
- [Changelog](#📃-changelog)
- [Contribution Guide](#👥-contribution-guide)
- [License](#🌐-license)

---

## 📦 Installation and Usage

1. Include **Bootstrap 4** via CDN:

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css" rel="stylesheet" media="all">
```

2. Link the following inside your `<head>`:

```html
<link rel="stylesheet" href="src/assets/css/fonts.css">
<link rel="stylesheet" href="src/assets/css/typography.css">
<link rel="stylesheet" href="src/assets/css/layout.css">
```

3. Use the utility classes and responsive layout helpers in your templates.

---

## ✍️ Typography System

- **Primary Font**: Poppins (Sans-serif)
- **Secondary Font**: Playfair Display (Serif)
- **Font Sizes**: Defined using `rem` units for scalability
- **Font Weights**: 300 to 800 levels available
- **Line Heights**: XS, SM, BASE, LG
- **Letter Spacing**: Tight, Normal, Wide

### 📱 Responsive Scaling
- `h1`, `h2`, and `.lead` class text scale down on tablets and mobile.

---

## 🎨 Color Tokens

| Token | Hex |
|:--|:--|
| `--color-primary` | #00A2FF |
| `--color-secondary` | #007ACC |
| `--color-tertiary` | #005F99 |
| `--color-text-primary` | #212121 |
| `--color-text-secondary` | #757575 |
| `--color-background-primary` | #FFFFFF |
| `--color-background-secondary` | #F0F4F8 |
| `--color-alert` | #D32F2F |
| `--color-warning` | #FFA000 |
| `--color-success` | #4CAF50 |
| `--color-info` | #2196F3 |
| `--color-disabled` | #BDBDBD |

---

## 🌍 Layout System

- `.container`: max-width 1200px center wrapper
- `.row`, `.col`: flex-based grid system
- `.section-tight`, `.section-loose`: vertical spacing
- `.responsive-wrapper`: wrap media and tables on small screens
- Uses `rem`-based padding and margins

---

## 🌐 Responsive Behaviour

- Mobile-first responsive styles
- Font sizes, containers, and paddings scale
- Compatible with all devices using `@media` breakpoints

---

## 💚 Universal Responsive Wrappers

```html
<div class="responsive-wrapper">
  <iframe src="..."></iframe>
</div>
```

```html
<div class="responsive-wrapper">
  <table>...</table>
</div>
```

✅ Ensures wide elements scroll safely on mobile

---

## 🔧 Best Practices

- ✅ Use `rem` units instead of `px`
- ✅ Keep all tokens inside `:root` only
- ✅ Avoid hardcoded inline styles
- ✅ Use `.responsive-wrapper` for iframes/tables
- ✅ Use semantic HTML with utility classes

---

## 📁 Folder Structure

```
src/
├── assets/
│   ├── css/
│   │   ├── fonts.css
│   │   ├── typography.css
│   │   ├── layout.css
│   │   └── styles.css
│   ├── fonts/
│   │   ├── playfair-display/
│   │   └── poppins/
│   ├── images/
│   └── js/
│       └── scripts.js
├── index.html
├── README.md
├── docs/
│       └── changelog.md
└── snippets/
```

✅ Clean, modular and scalable layout.

---

## 🗓️ Versioning

| Version | Description |
|:--|:--|
| v1.0 | Initial Release — typography, layout, responsive wrappers complete |

---

## 📃 Changelog

All version changes are tracked in `/docs/changelog.md`.

---

## 👥 Contribution Guide

- Use existing tokens when styling
- Do not hardcode values
- Follow folder naming standards (kebab-case)
- Commit only scoped, tested changes
- Add snippets inside `/snippets/`

---

## 🌐 License

✨ Private — Muku Design System (Internal Use Only)

---

_Last updated: April 2025_

❤️ Built for scale, speed, and sustainability.