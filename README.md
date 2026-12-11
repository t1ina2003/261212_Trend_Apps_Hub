# 趨勢 App 三選一 Hub

三個 AI 協作的趨勢 App 總覽：比較表、手機測試連結、協作方法展示。

## 📱 手機測試
https://t1ina2003.github.io/261212_Trend_Apps_Hub/

## 趨勢與稀缺證據
彙整三個專案的趨勢證據（詐騙財損、寵物多於孩童、小家庭過半），來源見首頁。

## 功能
純前端 MVP（HTML/CSS/JS 單檔），手機優先，資料存 localStorage，不需註冊、無後端、無 API key。打開上方連結即可互動測試，含範例資料。

## 三個 AI 分工
Claude（防詐）、Codex（毛孩）、Antigravity（分購）各主導一個專案設計並交叉評選；Muse 協調者研究、實作、gitflow 與發布。詳見 orchestration.html。
協調者（Muse）先做 Threads/Facebook/Dcard 與新聞趨勢研究，整理同一份 brief，以非互動模式呼叫 Claude Code（`claude -p`）、Codex CLI（`codex exec`）、Antigravity（`agy -p`），要求回傳：三方向核心功能、最推薦方向、差異化點子；再收斂實作。

## Gitflow
- `main`：穩定版，GitHub Pages 從此發布
- `develop`：整合分支
- `feature/mvp`：主要功能開發，完成後 merge 回 `develop`，再 merge 到 `main`

## 後續可發展
帳號與多人同步、即時資料串接、分享連結、推播提醒、變現模式驗證（訂閱／媒合／抽成）。
