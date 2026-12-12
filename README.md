# ownthecode

一個 Claude skill：把一份你沒讀過、或是 AI 幫你寫但你看不懂的程式碼，做成一份視覺化的導覽 HTML。

導覽頁固定包含：架構圖、先讀哪裡、檔案地圖、關鍵流程的循序圖、資料與狀態、方法關係圖與可搜尋的函式索引、關鍵函式導讀、規則與防線、「你可以改哪裡」的改動食譜、觀察與疑點、自我檢測、名詞表。每個說法都標上 `檔名:行號`。

這個 skill 只讀不改目標程式碼。

## 安裝

- **Claude Code**：把 `SKILL.md` 放到 `~/.claude/skills/ownthecode/SKILL.md`。
- **claude.ai**：把這個資料夾打包成 zip，在 skill 設定裡上傳。

## 用法

對 Claude 說「ownthecode 這個 repo」、「幫我看懂這份程式」或「做一份程式導覽」，並給它程式碼的路徑或 repo。

## 狀態

v1。第一次試跑的對象是一個約 800 行的 Python MCP server。

## 授權

MIT，見 [LICENSE](LICENSE)。
