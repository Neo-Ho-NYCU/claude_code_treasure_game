# 部署到 GitHub Pages

此命令將引導您完成從登入 GitHub 到實際部署 GitHub Pages 的流程。

## 核心功能

1. **環境檢查**：自動檢查 `git` 與 `gh` (GitHub CLI) 是否已安裝。
2. **自動登入引導**：若尚未登入 GitHub，會引導您執行 `gh auth login`。
3. **儲存庫建立**：若專案尚未關聯至遠端，會協助使用 `gh repo create` 建立 GitHub Repository。
4. **自動化部署設定**：自動安裝 `gh-pages` 並在 `package.json` 中配置所需的部署腳本。
5. **一鍵部署**：執行建置並推送到 `gh-pages` 分支。

## 執行命令

在 Gemini CLI 中輸入：
```bash
/deploy_github_page
```

## 注意事項

- 請確保已完成所有程式碼的變更並存檔。
- 若專案為 Vite 專案，請檢查 `vite.config.ts` 中的 `base` 路徑是否設定為 `/<REPO_NAME>/`。
- 部署成功後，GitHub 可能需要 1-2 分鐘來準備您的 Pages 網址。
