# 個人作品集網站

一個現代化的個人作品集網站，展示您的開發技能和項目經驗。

## 📁 項目結構

```
portfolio/
├── index.html              # 首頁
├── about.html              # 關於我頁面
├── projects.html           # 專案列表頁面
├── project-details.html    # 專案詳情頁面
├── blog.html               # 部落格頁面
├── style.css               # 全局樣式表
├── script.js               # 全局 JavaScript
└── README.md               # 項目說明文件
```

## 🌟 功能特性

### 1. Header（標題區）
- 導航菜單（首頁、關於、專案、部落格）
- 深色模式切換按鈕
- 粘性導航欄，頁面滾動時保持可見

### 2. 首頁（index.html）
- Hero 部分：引人注目的開場
- About 區塊：個人簡介和技能標籤
- Featured Projects 區塊：精選項目展示
- Contact 部分：聯絡表單和社交媒體鏈接

### 3. 關於頁面（about.html）
- 個人傳記：詳細的背景介紹
- 職業經歷時間線（Timeline）
- 技能進度條顯示
- 教育背景信息

### 4. 專案頁面（projects.html）
- 項目卡片網格佈局
- 項目過濾功能（按技術分類）
- 響應式設計
- 項目詳情鏈接

### 5. 專案詳情頁面（project-details.html）
- 完整的項目信息展示
- 技術棧描述
- 功能特性列表
- 開發挑戰和解決方案
- 項目成果指標

### 6. 部落格頁面（blog.html）
- 文章卡片布局
- 分類標籤
- 閱讀時間顯示
- 分頁功能
- 電子報訂閱表單

### 7. 深色模式
- 一鍵切換深色/淺色模式
- 配色方案自動調整
- 用戶選擇會被保存在本地存儲

### 8. 響應式設計
- 完全響應式，適配所有設備
- 平板、手機、桌面都有優化

## 🎨 技術棧

### 前端技術
- **HTML5**: 語義化標記
- **CSS3**: 現代 CSS 特性（Grid、Flexbox、漸變等）
- **JavaScript**: 交互功能和動畫效果

### 功能實現
- 深色模式管理（使用 localStorage）
- 平滑滾動
- 表單驗證和提交
- 項目過濾
- Intersection Observer（懶加載效果）
- 返回頂部按鈕

## 🚀 快速開始

### 方式 1：直接打開（推薦）
1. 在文件夾中找到 `index.html`
2. 雙擊打開，或在瀏覽器中拖拽打開

### 方式 2：使用本地服務器
```bash
# 使用 Python 3
python -m http.server 8000

# 使用 Python 2
python -m SimpleHTTPServer 8000

# 使用 Node.js (http-server)
npm install -g http-server
http-server
```

然後在瀏覽器中訪問 `http://localhost:8000`

## 🎯 自定義指南

### 修改個人信息
1. 打開各個 HTML 文件
2. 修改標題、描述、項目信息等內容
3. 替換頁面中的佔位符文字

### 自定義樣式
- 編輯 `style.css` 文件
- 修改顏色方案，可改變 `:root` 中的 CSS 變量

### 添加新內容
1. 複製現有頁面結構
2. 修改 header 中的導航鏈接
3. 更新內容

### 顏色變量（在 style.css 中）
```css
--primary-color: #667eea;      /* 主色調 */
--secondary-color: #764ba2;    /* 次要色調 */
--text-color: #333;            /* 文字顏色 */
--bg-color: #fff;              /* 背景顏色 */
--bg-light: #f8f9fa;           /* 淺背景 */
```

## 📋 特色功能詳解

### 深色模式
- 自動保存用戶偏好
- 平滑的過渡動畫
- 支援深色/淺色模式切換

### 表單驗證
- 聯絡表單驗證
- 郵件訂閱驗證
- 成功/錯誤提示

### 項目過濾
- 按技術標籤過濾
- 實時顯示/隐藏項目
- 支援"全部"分類

### 動畫效果
- Fade In 淡入動畫
- Slide In 滑入通知
- 平滑的過渡效果
- Hover 互動效果

## 📱 瀏覽器相容性

- Chrome（最新版）
- Firefox（最新版）
- Safari（最新版）
- Edge（最新版）
- 移動浏览器

## 🔧 常見自定義

### 修改導航菜單
在 HTML 的 header 部分找到 `<nav class="nav">` 修改鏈接和標籤。

### 修改顏色主題
在 `style.css` 中修改 `:root` 部分的 CSS 變量值。

### 添加新頁面
1. 複製現有 HTML 文件
2. 修改內容
3. 在導航中添加新頁面的鏈接

### 集成社交媒體
在 Contact 部分的 `.social-links` 中修改鏈接 URL。

## 📊 SEO 優化建議

1. 修改各頁面的 `<title>` 標籤
2. 添加 `<meta name="description">` 元標籤
3. 確保語義化的 HTML 結構
4. 添加 Open Graph 元標籤
5. 優化圖像大小和格式

## 🎓 學習資源

### 相關技術文檔
- [MDN Web Docs](https://developer.mozilla.org/)
- [CSS Tricks](https://css-tricks.com/)
- [JavaScript.info](https://javascript.info/)

### 設計工具
- [Figma](https://figma.com) - 設計工具
- [Unsplash](https://unsplash.com) - 免費圖片
- [Pexels](https://pexels.com) - 免費圖片
- [Colordot](https://color.hailpixel.com/) - 顏色選擇器

## 📝 使用許可

此項目可自由使用和修改，用於個人或商業用途。

## 🤝 貢獻建議

如果您對改進有建議，歡迎提出改進想法。

## 📞 聯絡方式

- Email: your-email@example.com
- GitHub: [您的 GitHub 頁面](https://github.com)
- LinkedIn: [您的 LinkedIn 頁面](https://linkedin.com)

---

**最後更新**: 2024年12月31日

希望這個模板能幫助您創建令人印象深刻的個人作品集網站！🎉
