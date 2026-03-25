# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A static Korean-language marketing/enrollment landing page for "바이브 코딩" (Vibe Coding), an AI-focused 12-week programming course. Zero dependencies, no build process.

## Running the Project

Open `index.html` directly in a browser, or serve with any static file server:

```bash
npx http-server
# or
python -m http.server
```

## Architecture

Three files, all in the root:

- **`index.html`** — Full page content in Korean. Sections: nav, hero, about, features, curriculum, testimonials, CTA, footer. Enrollment links to a Google Form.
- **`style.css`** — Dark theme with CSS variables, gradient accents (purple/pink/cyan), glassmorphism effects, responsive grid layouts, and custom animations. Mobile breakpoint at 768px. Font: Pretendard.
- **`main.js`** — Two features: scroll-reveal via IntersectionObserver, and active nav highlight based on scroll position.

No module system, no bundler, no framework — vanilla HTML/CSS/JS only.
