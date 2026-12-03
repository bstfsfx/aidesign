---
description: 讀取 Figma 元件並產出 React 元件、CSS Modules 與 Storybook
---
請使用 Figma MCP 讀取這個元件的規格與變體：$ARGUMENTS

執行任務：
1. 在 `src/components/[ComponentName]/` 下建立三個檔案：
   - `index.tsx`：使用 TypeScript 定義清晰的 Props 介面（包含 variant、size、disabled 等狀態）。
   - `[ComponentName].module.css`：撰寫純 CSS 樣式，**所有數值必須使用 `var(--...)` 引用 `src/styles/tokens.css` 的變數**，並實作 `:hover`、`:active`、`:disabled` 等互動偽類。
   - `[ComponentName].stories.tsx`：使用 Storybook CSF3 格式撰寫（`import type { Meta, StoryObj } from '@storybook/react'`），必須涵蓋 Figma 中定義的所有變體狀態與互動測試控制項（argTypes）。
2. 檢查 `src/styles/tokens.css`，若該元件用到了尚未定義的變數，請一併補充進 `tokens.css`。
