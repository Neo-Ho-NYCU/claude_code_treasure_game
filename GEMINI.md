# GEMINI.md - 互動尋寶遊戲 (Interactive Treasure Hunt Game)

本文件為專案的開發與執行指南，供 Gemini CLI 未來互動參考。

## 1. 專案概述 (Project Overview)
本專案是一個基於 React 的尋寶遊戲，使用者點擊三個神祕寶箱，目標是找到藏有金幣的寶藏（+$100），若點中骷髏則扣分（-$50）。

### 核心技術棧 (Tech Stack)
- **Frontend**: React 18 (TypeScript)
- **Build Tool**: Vite 6
- **Styling**: Tailwind CSS, Lucide React (Icons)
- **Animation**: motion (framer-motion)
- **UI Components**: Radix UI (shadcn/ui 架構)

## 2. 目錄結構 (Directory Structure)
- `src/App.tsx`: 遊戲的核心邏輯與主介面。
- `src/components/ui/`: 基礎 UI 元件庫（shadcn/ui）。
- `src/assets/`: 寶箱圖片、鑰匙圖示等。
- `src/audios/`: 遊戲音效（寶箱開啟、骷髏笑聲等）。
- `src/styles/`: 全域樣式定義。

## 3. 核心功能與狀態 (Core Functionality & State)
- **遊戲初始化**: 隨機在三個寶箱中分配一個寶藏。
- **點擊行為**: 
  - 點擊未開啟的寶箱會觸發翻轉動畫。
  - 顯示內容：寶藏（+$100）或骷髏（-$50）。
  - 更新當前分數。
- **遊戲結束**: 找到寶藏或所有寶箱都已開啟時，遊戲結束並顯示最終分數。

## 4. 構建與開發指令 (Building & Running)
- **安裝依賴**: `npm install`
- **啟動開發伺服器**: `npm run dev` (預設埠號 3000)
- **構建專案**: `npm run build` (輸出至 `build/` 目錄)

## 5. 開發慣例與指南 (Development Conventions)
- **繁體中文指令**: 
  - 所有註釋必須使用繁體中文。
  - 每一項新功能的頂部必須有一行總結用途的註解。
  - 必須詳細記錄函數的輸入與輸出參數。
- **程式碼風格**:
  - 優先使用 Flexbox 和 Grid 進行響應式佈局。
  - 保持檔案體積精簡，將輔助函數與子元件拆分至獨立檔案。
  - 採用絕對定位（absolute positioning）前需審慎考慮必要性。

## 6. 待辦事項與未來擴展 (Future Tasks)
- [ ] **音效整合**: 目前 `App.tsx` 已匯入音效檔案，但尚未在寶箱開啟時實際撥放。
- [ ] **懸停效果**: 當滑鼠懸停在封閉寶箱時，游標應更換為 `src/assets/key.png`。
- [ ] **SQLite 整合**: 實作註冊/登入流程，並儲存每位使用者的遊戲分數。
- [ ] **多語言支持**: 將目前寫死的英文字串（如 "Treasure Hunt Game"）提取至翻譯檔。
- [ ] **部署**: 配置 Vercel 或 GitHub Pages 的部署腳本。

## 7. 注意事項 (Important Notes)
- `vite.config.ts` 中包含大量的 `alias` 設定，處理依賴版本對應，開發時應確保依賴一致性。
- 使用 `motion/react` 套件進行動畫處理，與舊版的 `framer-motion` 匯入方式略有不同。
