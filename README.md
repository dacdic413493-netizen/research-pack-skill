# Research Pack Skill

Turn any research question into a **reusable, source-backed, visual research report** that both humans and AI agents can consume — using **NotebookLM** as the grounding engine.

No web scraping. No API keys. No hallucinations from comparison-table checkmarks.

[English](#english) | [繁體中文](#繁體中文)

---

## English

### What is this?

A reusable AI agent skill that:
1. Uses **NotebookLM** to auto-discover sources + ground every answer with citations
2. Asks a structured question list to cover all research dimensions
3. Compiles answers into a **visual HTML report** — pricing charts, feature matrices, recommendation cards, clickable `[Sn]` citations

### Why not just use AI Deep Research?

| | AI Deep Research | Research Pack |
|---|---|---|
| Source traceability | References at the end — can't map claim to source | Every claim has `[Sn]` — click to jump to source |
| Fact vs judgment | Mixed together | `[Sn]` = evidence · `[judgment]` = interpretation |
| Agent handoff | One report, can't resume | 6 structured markdown files for any agent to continue |
| Visual output | Text report | **HTML**: charts, matrix, cards, colour-coded confidence |
| Hallucination risk | Can hallucinate subtle errors | NotebookLM grounds every answer to source passages |

### Quick Start (30 seconds)

```
You: "Use Research Pack Skill for 'best microphones for YouTube 2026'"

Agent: What language? → English
Agent: What tone? → Professional
Agent: In one sentence, what makes this "done"? → "I can pick a mic in 2 minutes"
Agent: [guides you through NotebookLM setup]
Agent: [compiles visual HTML report]
```

### Two Paths

**CLI (5 min, fully automated):** `notebooklm create` → `source add-research` → `ask --json` → HTML

**GUI (manual, step-by-step):** Agent provides source URLs + numbered question list. You copy-paste into notebooklm.google.com, paste answers back.

### Prerequisites

- Python 3.10+ (CLI path only)
- `pip install notebooklm-py` — [GitHub](https://github.com/teng-lin/notebooklm-py)
- VPN may be needed to access notebooklm.google.com in some regions

### Demo Reports

Open any of these in your browser:

- `demos/ai-agent-comparison.html` — AI Agent pricing comparison (7 tools)
- `demos/microphone-recommendation.html` — YouTube microphone guide 2026
- `demos/attention-span-research.html` — Is human attention span really declining?
- `demos/deep-research-vs-research-pack.html` — Why not just use AI Deep Research?

---

## 繁體中文

### 這是什麼？

一個可重複使用的 AI Agent 技能：
1. 使用 **NotebookLM** 自動搜尋資料來源，每句答案標明出處
2. 透過結構化問題清單覆蓋所有研究維度
3. 將答案整合成**視覺化 HTML 報告**——定價圖表、功能矩陣、推薦卡片、可點擊的 `[Sn]` 來源標籤

### 為什麼不直接用 AI Deep Research？

| | AI Deep Research | Research Pack |
|---|---|---|
| 來源可追溯 | 參考資料列在最後——無法對應每句話的來源 | 每句話有 `[Sn]`——點擊跳轉到來源 |
| 事實與判斷 | 全部混在一起 | `[Sn]` = 證據 · `[judgment]` = 判斷 |
| 交接給其他 Agent | 一份報告，無法繼續 | 6 個結構化 Markdown 檔案，任何 Agent 都能接手 |
| 視覺輸出 | 文字報告 | **HTML**：圖表、矩陣、卡片、顏色標籤 |
| 幻覺風險 | 可能悄悄出錯 | NotebookLM 將每句答案對應到來源段落 |

### 30 秒快速開始

```
你：「用 Research Pack Skill 研究『2026 年 YouTube 拍片咪高峰推薦』」

Agent：什麼語言？→ 繁體中文
Agent：什麼語氣？→ 內容創作
Agent：做到什麼程度算完成？→「我可以 2 分鐘內決定買哪一支」
Agent：[帶你設定 NotebookLM]
Agent：[產出視覺化 HTML 報告]
```

### 兩種操作方式

**CLI（5 分鐘，全自動）：** `notebooklm create` → `source add-research` → `ask --json` → HTML

> 本技能的 CLI 路徑依賴於 **notebooklm-py**（[GitHub](https://github.com/teng-lin/notebooklm-py)），由 [teng-lin](https://github.com/teng-lin) 開發。這是一個社群維護的開源工具，使用未公開的 Google API，與 Google 無關。感謝作者的貢獻。
>
> 如不想安裝 CLI，可使用 GUI 手動路徑（下方說明），無需 notebooklm-py。

**GUI（手動，逐步教學）：** Agent 提供資料來源網址 + 編號問題清單。你複製貼上到 notebooklm.google.com，把答案貼回來。

### 環境需求

- Python 3.10+（僅 CLI 路徑需要）
- `pip install notebooklm-py` — [GitHub](https://github.com/teng-lin/notebooklm-py)
- 部分地區可能需要 VPN 才能訪問 notebooklm.google.com

### 示範報告

在瀏覽器中打開以下任一檔案：

- `demos/ai-agent-comparison.html` — AI Agent 工具性價比比較（7 款）
- `demos/microphone-recommendation.html` — 2026 年 YouTube 拍片咪高峰推薦
- `demos/attention-span-research.html` — 現代人的專注力真的下降了？
- `demos/deep-research-vs-research-pack.html` — 為什麼不直接用 AI Deep Research？
