# Larksfall Wiki

The official guide to [Larksfall](https://larksfall.vercel.app/), a free cozy pixel-art witch life game you play in your browser.

**Play the game:** https://larksfall.vercel.app/

## Before you upload: set the wiki's web address

The wiki pages use `https://larksfall-wiki.vercel.app/` as the wiki's own address. If Vercel gives your wiki a different address, replace it everywhere (VS Code: Ctrl+Shift+H, "Replace in Files"). Do not touch `https://larksfall.vercel.app/`, which is the game.

## Upload to GitHub, then Vercel

1. Unzip, open the folder, select every file inside it and drag them into the repository (Add file > Upload files), then Commit changes. `index.html` must be at the top level, not inside a folder.
2. In Vercel: Add New > Project, import this repository, Framework Preset "Other", press Deploy.
3. After it is live, submit `https://YOUR-WIKI-ADDRESS/sitemap.xml` in Google Search Console and Bing Webmaster Tools.

## What is in this folder

| File | What it does |
|---|---|
| `index.html` and 24 guide pages | The wiki. Every page has a "Play Larksfall free" button at the top |
| `404.html` | Shown for broken links, with links back into the wiki |
| `og-image.png` | Preview picture when a wiki link is shared |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | Icons |
| `robots.txt`, `sitemap.xml` | Tell search engines which pages to index |
| `llms.txt` | A list of every page with a summary, for AI assistants and answer engines |
| `vercel.json` | Vercel settings: caching and basic security headers |
