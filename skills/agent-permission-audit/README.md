# Agent Permission Audit Skill

給 Claude Code／Codex 用的 skill：檢查你的 AI Agent 權限設定，找出提示詞注入與過度授權風險。

## 安裝

把 `SKILL.md` 放進你的 skills 目錄（例如 `.claude/skills/agent-permission-audit/SKILL.md`），然後對 agent 說：「幫我檢查這個 agent 的權限設定。」

## 它會檢查

工具範圍、對外傳送確認、破壞性操作確認、資料隔離、外部指令防護、操作紀錄、帳號授權盤點，最後輸出風險等級和優先修法。

只讀檢查，不會自行修改你的設定。
