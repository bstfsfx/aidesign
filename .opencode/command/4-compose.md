---
description: 只使用既有元件庫組裝出新產品頁面
---
請參考以下頁面設計連結或需求描述：$ARGUMENTS

執行任務：
1. 先掃描 `src/components/` 目錄下目前所有可用的元件與它們的 `index.tsx` Props 介面。
2. 在 `src/pages/[PageName]/` 下建立 `index.tsx` 與 `[PageName].module.css`。
3. **嚴格限制**：頁面中的 UI 互動元素（按鈕、輸入框、卡片、標籤等）**必須直接引入並組合 `src/components/` 中的現有元件**；頁面級的 `.module.css` 僅能用於處理 Flexbox/Grid 排版佈局，且間距必須引用 `tokens.css`。
4. 若發現設計稿中有專案尚未建立的基礎元件，請先暫停並列出缺少的元件清單向我回報，不要擅自用原生 `<button>` 或 `<div>` 硬寫替代。
