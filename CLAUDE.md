# 代理分工
- 主工作階段使用 Sonnet，負責撰寫程式碼並套用修正。
- 簡單查詢（單一檔案、已知路徑、一兩次 grep）直接做，不委派。
- 大範圍程式碼庫搜尋 → `search` / `grep`；測試與 diff 檢查 → `audit`（Haiku，worktree 隔離）。
- 必須呼叫 `advisor`（Opus）的時機：① 計畫定案前 ② 同一錯誤出現兩次時 ③ 宣告完成前。
- 確定性決策（工具或路徑選擇、是否允許）由 settings.json 的 permissions 處理，不交給模型。
