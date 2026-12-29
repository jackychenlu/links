<div align="center">

<h1>Shiba Baby links page 🐕</h1>

<p align="center">
  <img src="https://img.shields.io/badge/page-one%20HTML%20file-f59e0b?style=for-the-badge" alt="page: one HTML file">
  <img src="https://img.shields.io/badge/dependencies-none-2c7a4b?style=for-the-badge" alt="dependencies: none">
  <img src="https://img.shields.io/badge/design-mobile%20first-b45309?style=for-the-badge" alt="design: mobile first">
</p>

<h3>English | <a href="README.md">繁體中文</a></h3>

Games, videos and social links, <b>all on one page</b>.

<h3><a href="https://jackychenlu.github.io/links/">▶ Open the links page</a></h3>

<img src="docs/phone.png" width="360" alt="The links page on a phone: avatar, short bio, then the game cards">

</div>

## Features 🎯

- [x] **One `index.html`** with no external dependencies. Open it and it works
- [x] **Mobile first**, and fine on a computer too
- [x] **Chinese and English side by side**, for the games and the descriptions
- [x] **Served straight from GitHub Pages**, with no build step

## What's on the page 📺

| Section | Where it goes |
| :-- | :-- |
| Games | The itch.io home page and 12 games: 2 free full games and 10 free demos |
| Videos | YouTube |
| Social | Instagram, Threads |
| Code | GitHub |
| Other | Muse invite code ZLLPZA |

<details>
<summary>The whole page</summary>

<img src="docs/page.png" width="480" alt="Screenshot of the whole page: game cards split into free full games and free demos, then videos, social links, GitHub and the invite code">

</details>

## Requirements 📦

A browser is enough to view the page. To change it you need a text editor, and GitHub Pages to publish it.

## Quick start 🚀

```sh
git clone https://github.com/jackychenlu/links.git
cd links
```

Open `index.html` in a browser. There is nothing to install.

## Deployment 🧭

```mermaid
flowchart LR
    A["Edit index.html"] --> B["Push to main"]
    B --> C["GitHub Pages<br>main branch, root folder"]
    C --> D["Page updates"]
```

First-time setup: keep `index.html` in the root of the repo, go to **Settings → Pages → Deploy from a branch**, and choose `main` and `/ (root)`.

## FAQ 🤔

### ❓ How do I add a game?

In `index.html`, copy one of the game cards, change its link, name and description, and put it under "免費完整版 Free Full Games" or "免費試玩 Free Demos".

### ❓ I pushed, but the page still shows the old version

GitHub Pages takes a little while to update, and your browser may have kept the old page. Try refreshing.
