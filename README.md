<div align="center">

<h1>柴犬寶寶集合連結頁 🐕</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%E7%B6%B2%E9%A0%81-%E4%B8%80%E5%80%8B%20HTML%20%E6%AA%94-f59e0b?style=for-the-badge" alt="網頁: 一個 HTML 檔">
  <img src="https://img.shields.io/badge/%E5%A4%96%E9%83%A8%E4%BE%9D%E8%B3%B4-%E6%B2%92%E6%9C%89-2c7a4b?style=for-the-badge" alt="外部依賴: 沒有">
  <img src="https://img.shields.io/badge/%E8%A8%AD%E8%A8%88-%E6%89%8B%E6%A9%9F%E5%84%AA%E5%85%88-b45309?style=for-the-badge" alt="設計: 手機優先">
</p>

<h3><a href="README.en.md">English</a> | 繁體中文</h3>

遊戲、影片和社群連結，<b>全部放在一頁</b>。

<h3><a href="https://jackychenlu.github.io/links/">▶ 打開連結頁</a></h3>

<img src="docs/phone.png" width="360" alt="手機上的連結頁：頭像、自我介紹，下面是遊戲卡片">

</div>

## 功能特色 🎯

- [x] **單檔 `index.html`**，沒有外部依賴，打開就能看
- [x] **手機優先**，電腦上也能看
- [x] **中英對照**，遊戲和說明文字都有兩種語言
- [x] **GitHub Pages 直接部署**，不用建置

## 頁面上有什麼 📺

| 區塊 | 連到哪裡 |
| :-- | :-- |
| 遊戲 | itch.io 首頁，以及 12 款遊戲：2 款免費完整版、10 款免費試玩 |
| 影片 | YouTube |
| 社群 | Instagram、Threads |
| 程式 | GitHub |
| 其他 | Muse 邀請碼 ZLLPZA |

<details>
<summary>整頁的樣子</summary>

<img src="docs/page.png" width="480" alt="整頁截圖：遊戲卡片分成免費完整版和免費試玩，下面是影片、社群、GitHub 和邀請碼">

</details>

## 環境需求 📦

看頁面只要瀏覽器。修改用文字編輯器，部署用 GitHub Pages。

## 快速開始 🚀

```sh
git clone https://github.com/jackychenlu/links.git
cd links
```

用瀏覽器打開 `index.html` 就看得到，不用裝任何東西。

## 部署方式 🧭

```mermaid
flowchart LR
    A["修改 index.html"] --> B["推到 main"]
    B --> C["GitHub Pages<br>main 分支、根目錄"]
    C --> D["網頁更新"]
```

第一次設定：repo 根目錄放 `index.html`，到 **Settings → Pages → Deploy from a branch**，選 `main` 和 `/ (root)`。

## 常見問題 🤔

### ❓ 要怎麼加一款遊戲？

在 `index.html` 裡複製一張遊戲卡片，改連結、名稱和說明，放進「免費完整版」或「免費試玩」那一區。

### ❓ 推上去了，網頁還是舊的

GitHub Pages 要一點時間才會更新，瀏覽器也可能留著舊的內容，重新整理看看。
