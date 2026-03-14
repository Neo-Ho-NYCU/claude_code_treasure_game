# 部署到 Vercel

此命令將本地專案建置並部署到 Vercel。

## 前置作業

1. 確保已安裝 Vercel CLI：`npm install -g vercel`
2. 確保已登入 Vercel：`vercel login`

## 部署步驟

### 1. 執行專案建置
執行以下命令以生成生產環境的檔案：
```bash
npm run build
```

### 2. 部署到 Vercel
執行以下命令進行部署：
- 若為初次部署或測試：`vercel`
- 若要直接部署到生產環境：`vercel --prod`

### 3. 提供部署網址
部署成功後，請確認輸出訊息中的網址（URL），並提供給使用者。

## 注意事項
- 部署過程中，Vercel CLI 可能會詢問一些設定問題，請依照提示進行。
- 確保所有變更都已存檔。
