# 🦊 ScrapeFox Website

Official website for the ScrapeFox Chrome extension — Web Data Exporter.

## 🌐 Live Site
https://scrapefox.com

## 📁 File Structure

```
scrapefox-website/
├── index.html          ← Homepage
├── blog.html           ← Blog listing page
├── privacy.html        ← Privacy Policy
├── terms.html          ← Terms of Service
├── contact.html        ← Contact page
├── sitemap.xml         ← SEO sitemap
├── robots.txt          ← Search engine rules
├── site.webmanifest    ← PWA manifest
├── favicon.ico         ← Favicon
├── netlify.toml        ← Netlify config
│
├── css/
│   └── style.css       ← All styles
│
├── js/
│   └── main.js         ← All JavaScript
│
├── images/
│   ├── favicon-16.png
│   ├── favicon-32.png
│   ├── favicon-48.png
│   ├── favicon-180.png ← Apple Touch Icon
│   ├── favicon-192.png
│   └── favicon-512.png
│
└── blog/
    ├── _TEMPLATE.html  ← ⭐ COPY THIS to add new posts
    ├── how-to-export-website-data-to-csv.html
    ├── multi-page-scraping-guide.html
    └── best-websites-to-scrape-for-leads.html
```

## ✍️ How to Add a New Blog Post

1. Open the `blog/` folder
2. Copy `_TEMPLATE.html` and rename it (e.g., `my-new-post.html`)
3. Open it in any text editor (Notepad works fine)
4. Find the 4 `<!-- CHANGE -->` comments and update them
5. Write your content between the `<div class="prose">` tags
6. Open `blog.html` and add a new card (follow the comment inside the file)
7. Add the new post URL to `sitemap.xml`
8. Push to GitHub — Netlify deploys automatically!

## 🚀 Deploy to Netlify

1. Push this folder to a GitHub repository
2. Go to [netlify.com](https://netlify.com) → New Site from Git
3. Select your GitHub repo
4. Build command: (leave empty)
5. Publish directory: `.`
6. Click Deploy!
