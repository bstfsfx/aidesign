---
description: 從 Figma 設計稿萃取 Design Tokens 並寫入 tokens.css
---
請使用 Figma MCP 讀取此設計系統頁面或色票/字體規範：$ARGUMENTS

執行任務：
1. 將讀取到的顏色、字型、間距、圓角、陰影轉換為語意化的 CSS Custom Properties（例如 `--color-primary-500`、`--font-size-md`、`--spacing-4`、`--radius-sm`）。
2. 將這些變數整齊分類並寫入 `src/styles/tokens.css` 的 `:root { ... }` 區塊中（若檔案已有內容，請執行合併更新而非覆蓋刪除舊變數）。
3. 確認所有變數名稱皆具備高可讀性與語意化，完成後向我列出新增或更新的 Token 清單。
