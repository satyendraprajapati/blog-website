# ✍️ Data Analyst Blog

> A fast, SEO-friendly blog and portfolio about **data analysis, dashboards and the tools behind them**: Excel, Power Query, Power BI, SQL and Python.

**🔗 Live site:** <https://blog-website-navy-one.vercel.app> · **Status:** Live, with new posts added regularly

![React](https://img.shields.io/badge/React-0D1117?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-0D1117?style=flat-square&logo=vite&logoColor=646CFF)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0D1117?style=flat-square&logo=tailwindcss&logoColor=06B6D4)
![CI](https://github.com/satyendraprajapati/blog-website/actions/workflows/ci.yml/badge.svg)

## ✨ What's inside

- **600+ practical articles** written in Markdown (`content/posts/`): Excel formulas, Power Query, Power BI, SQL, Python and data storytelling
- **Portfolio case studies** (`content/projects/`) with problem → approach → result
- **Tag pages and instant search** across all posts
- **SEO built in:** per-page meta tags, auto-generated `sitemap.xml` and `rss.xml`, and pre-rendered HTML pages
- **Dark / light theme**, newsletter signup and a contact form
- **CI on every push:** lint + production build run in GitHub Actions

## 🛠️ Tech stack

| Layer | Technology |
| --- | --- |
| UI | React 19, React Router, Tailwind CSS, lucide-react icons |
| Content | Markdown + front-matter (`gray-matter`), `react-markdown`, `rehype-highlight` |
| Build | Vite, custom Node scripts for sitemap, RSS and pre-rendering |
| Quality | Oxlint, GitHub Actions CI |
| Hosting | Vercel |

## ▶️ Run locally

**Prerequisite:** Node.js 20+

```bash
git clone https://github.com/satyendraprajapati/blog-website.git
cd blog-website
npm install
cp .env.example .env      # optional: add your own contact-form key
npm run dev               # http://localhost:5173
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the local dev server |
| `npm run build` | Generate sitemap + RSS, build, then pre-render pages |
| `npm run lint` | Check code with Oxlint |
| `npm run preview` | Preview the production build |

## 📝 Add a new post

Create a file in `content/posts/` (the filename becomes the URL):

```markdown
---
title: "Your Post Title"
date: "2026-12-16"
tags: ["excel", "power-bi"]
excerpt: "One-sentence summary shown on cards and in search."
---

Your content in Markdown...
```

## 📁 Project structure

```text
blog-website/
├── content/
│   ├── posts/        # blog articles (Markdown)
│   └── projects/     # portfolio case studies (Markdown)
├── public/           # robots.txt, generated sitemap.xml and rss.xml
├── scripts/          # sitemap, RSS and pre-render scripts
├── src/
│   ├── components/   # Header, Footer, PostCard, SearchModal, ThemeToggle...
│   ├── lib/          # post loading, search, SEO helpers
│   └── pages/        # Home, Blog, Post, Portfolio, About, Contact...
└── .github/workflows/ci.yml
```

## 🤖 How it was built

Built with AI-assisted development (Claude Code). I planned the features and content, reviewed and tested the code, and own the project end to end.

---

**Author:** [Satyendra Prajapati](https://github.com/satyendraprajapati) · [LinkedIn](https://www.linkedin.com/in/satyendra-prajapati-621927215)
