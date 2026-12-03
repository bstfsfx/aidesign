# React + OpenCode + Figma MCP 自動化 Design System 實戰手冊

本指南將協助你在 **純 CSS（無 Tailwind）** 的 React 專案中，從零初始化 Storybook，並透過 **OpenCode** 與 **Figma MCP** 建立自動化設計系統工作流。

---

## 第一階段：環境初始化與 Storybook 安裝

在 VS Code 中開啟專案終端機（`Ctrl + ~`），依序執行以下步驟：

### 1. 初始化 Storybook
在你的 React 專案根目錄執行以下指令，系統會自動偵測你的 React 版本（Vite 或 Webpack）並完成安裝：
```bash
npx storybook@latest init
```

### 2. 設定全域 CSS 載入
開啟你的專案入口檔案（通常是 `src/main.tsx` 或 `src/index.tsx`），以及 Storybook 的預覽設定檔 `.storybook/preview.ts`（或 `.tsx`），在最上方引入 `tokens.css`：
```typescript
import '../src/styles/tokens.css';
```

---

## 第二階段：設定 Figma MCP 與 OpenCode 專案規則

### 1. 取得 Figma Personal Access Token
1. 登入 Figma，點擊左上角頭像進入 **Settings**。
2. 切換至 **Security** 分頁，找到 **Personal access tokens**。
3. 點擊 **Generate new token**，勾選 `File content (Read-only)` 權限，複製產生的 Token（格式為 `figd_...`）。

### 2. 更新 `opencode.json`
開啟壓縮檔提供的 `opencode.json`，將 `請替換為你的FIGMA_TOKEN` 替換為你剛產生的 Figma Token。

---

## 第三階段：日常自動化工作流執行步驟

1. **啟動工具**（建議開兩個終端機分頁）：
   * **終端機 1**（啟動 Storybook 預覽）：執行 `npm run storybook`
   * **終端機 2**（啟動 AI 工作流）：執行 `opencode`
2. **盤點設計稿**：
   ```text
   /1-audit https://www.figma.com/design/xxxx...
   ```
3. **建立 Design Tokens**：
   ```text
   /2-tokens https://www.figma.com/design/xxxx...
   ```
4. **批次生成元件與 Storybook**：
   ```text
   /3-component https://www.figma.com/design/xxxx...
   ```
5. **組裝完整產品頁面**：
   ```text
   /4-compose https://www.figma.com/design/xxxx...
   ```
