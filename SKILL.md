---
name: research-pack-skill
description: NotebookLM-powered research → visual HTML report. Auto source discovery + grounding + pattern-matched visualisation. CLI or GUI.
triggers:
  - research pack
  - source-backed research
  - 研究包
  - 資料研究包
  - 幫我做 research
metadata:
  hermes:
    tags: [research, notebooklm, source-grounded, visual-report]
    maturity: beta
    version: 1.0
    validated_cases: 3  # AI Agent comparison · YouTube mic · Attention span
    pipeline_edges:
      line: research-pack
      role: 研究
      upstream: [notebooklm-py]
      downstream: [dacdic-copywriting, knowledge-video-pipeline]
      produces: "HTML visual report + markdown research pack folder"
      do_not: "Do not write YouTube scripts; do not publish; do not replace copywriting phase"
---

# Research Pack Skill

## Purpose

**NotebookLM handles all source discovery and grounding.** The agent's job is to frame the research question, write the NotebookLM question list, and compile answers into a visual HTML report.

No web scraping. No API keys. No 403 debugging. NotebookLM finds sources, extracts content, and grounds every answer with citations.

Two paths:
- **CLI** (`notebooklm-py-research` skill) — fully automated
- **GUI** — agent provides source URLs + question list; user manually operates notebooklm.google.com

Two deliverables:
- **Markdown pack** — for agent continuability
- **Visual HTML report** — charts, matrix, cards, `[Sn]`-clickable citations, confidence-level colour coding

## When to use

- Research that needs 3+ sources
- Comparison, landscape review, decision support
- Output will become article, video, proposal, or internal reference

---

## Step 0 — Language choice

> "What language? (English / 繁體中文 / 简体中文 / 其他)"

---

## Step 0.5 — Tone

### Writing tone

| Tone | For | On-screen language |
|------|-----|-------------------|
| **專業報告**（default） | Internal decision, client proposal, publish | 台灣繁中書面語 |
| **內容創作** | YouTube script, blog, social | 台灣繁中書面語（可輕鬆但保持書面） |
| **教學/新手** | Onboarding, tutorial | 台灣繁中書面語（避免 jargon） |

**Language discipline**: 
- HTML on-screen text = 台灣繁體中文書面語（不是廣東話口語、不是純英文）
- Minimize English acronyms in headings and labels
- Narration（旁白）can be Cantonese or Mandarin depending on voice selection
- Never Cantonese on screen — narration only

### Accuracy tone

Every claim must carry a confidence tag:

| Tag | Meaning |
|-----|---------|
| `[Sn]` | NotebookLM-verified |
| `[judgment]` | AI interpretation |
| `(tentative)` | Weak or conflicting sources |
| `⚠️ 未驗證` | Not yet verified — remove or verify |

---

## Step 0.7 — done_when（MANDATORY · before any research）

**Ask before source collection:** define what "done" means.

> "In one sentence, what would make this research 'done'?"

Record in MANIFEST.md. This is the stop signal — do not keep collecting past sufficiency.

---

## Step 1 — NotebookLM（source discovery + grounding）

> ⚠️ **VPN 提示**：部分地區可能無法訪問 notebooklm.google.com。你可能需要 VPN。

### 1A：CLI-first（推薦 · v0.5.0+ · 全自動）

**Pre-flight check（MANDATORY）**：

Agent 先問用戶兩個問題：

> 1. 「你而家使用緊邊個 AI Agent？（例如：ChatGPT、Claude Desktop、Cursor、VS Code Copilot、Hermes Agent、Terminal Claude Code）」
> 2. 「你個環境有冇安裝 Python 3.10+？（可以喺 terminal 輸入 `python3 --version` 檢查）」

**Compatibility matrix**：

| AI Agent | 可以 run CLI？ | 需要咩？ |
|----------|:---:|------|
| Hermes Agent | ✅ | 已內建 terminal |
| Claude Code (terminal) | ✅ | `pip install notebooklm-py` |
| Cursor / VS Code Copilot | ✅ | 開 terminal panel |
| ChatGPT Web / App | ❌ | → 直接跳 GUI fallback |
| 其他 Web-based agent | ❌ | → 直接跳 GUI fallback |

**如果 compatible + 已裝 Python**：

1. Agent 先 probe PATH：`which notebooklm` → 記錄 working path。唔同系統 PATH 唔同，唔好 hardcode `/opt/homebrew/bin/notebooklm`。
2. Agent 幫裝：`pip install notebooklm-py`（如未裝）
3. Agent 叫用戶喺 terminal 執行：`notebooklm login`（用 step 1 probe 到嘅 path）
3. 用戶喺彈出嘅 browser login Google → 去 notebooklm.google.com
4. CLI detect 到 login → 用戶**按 Enter** 返 agent
5. Agent 行 `notebooklm auth check --test` 驗證登入成功 + cookie 可讀
6. ✅ → 繼續行 CLI research flow
7. ❌ → fallback GUI

**CLI research flow**（全自動）：

```bash
notebooklm create "Research Topic"
notebooklm source add-research "keywords" --mode fast --import-all
notebooklm ask --new --json "Q1" > q1.json
notebooklm ask --json "Q2" > q2.json
# ... repeat for all questions
notebooklm source list --json > sources.json
```

`--json` flag（v0.5.0+）：`references[]` array 有 `source_id`、`citation_number`、`cited_text`。Agent programmatically map → per-claim `[Sn]` tags in HTML。

> ⚠️ 使用未公開 Google API，非官方項目，可能失效，有 rate limit。

### 1B：GUI fallback（以下情況自動切換）

| Trigger | Action |
|---------|--------|
| 用戶用 ChatGPT Web / web-based agent | → 跳去 GUI |
| 用戶話「唔識 terminal」/「冇 Python」 | → 跳去 GUI |
| `pip install` 失敗 | → GUI + 記低 error |
| `notebooklm login` 失敗（3 次） | → GUI |
| `auth check --test` fail | → GUI |

GUI 教學見下方 Block 1-3。

**Block 1 — Source URLs（一段過，一次貼）**

Agent 提供所有 source URLs，用戶 select all → paste。如果冇特定 URLs（大家都唔熟個 topic），可以 skip Block 1，直接用 Block 2。

**Block 2 — 搜尋新來源（keywords）**

提供 research topic + keywords，用戶喺 NotebookLM 按「搜尋新來源」。

> ⚠️ Deep Research 需時較長（5-15 分鐘）。趕時間揀 Fast Research，分開多次新增（每次 3-5 keywords），總覆蓋率一樣。

> ⚠️ 付費牆：NotebookLM 無法訪問 Medium、付費新聞等。遇到跳過，改為人手提供（見 Step 5）。

記得提醒用戶按「匯入」。

**Block 3 — 問題清單（一次過貼，編號）**

可以一次過貼。必須包最後一條問 source URLs 嘅 question。

**用戶操作流程**：開新 Notebook → 貼 sources（或搜尋）→ 貼問題 → 抄答案 → paste 返俾 agent → agent compile HTML。

---

## Step 2 — Visualisation pattern

Classify the research question → confirm with user:

| Pattern | For |
|---------|-----|
| **comparison** | 3+ options vs price/features |
| **timeline** | Evolution, history, roadmap |
| **landscape** | Market map, categories |
| **pros-cons** | Single decision tradeoffs |
| **how-to** | Step-by-step guide |

---

## Step 3 — Output

NotebookLM handles source discovery + grounding, so there's only one output tier:

```
research-pack/
  MANIFEST.md
  SOURCES.md
  NOTES.md
  SYNTHESIS.md
  CLAIMS_AND_GAPS.md
  NEXT_STEPS.md
  RAW_QA/qa_log.md            ← NotebookLM Q&A log
  research-pack.html          ← VISUAL REPORT (MANDATORY)
```

### File shape contracts

**RAW_QA/qa_log.md** — Each Q&A entry:
```
## Q1: <question>
**Answer**: <NotebookLM response>
**Sources**: <URLs cited>
```

**SOURCE_MAPPING.md** — Claim-to-source table:
```
| Claim | Source IDs | Confidence |
|-------|-----------|------------|
| "Claude Free does not include Claude Code" | S1, S8 | Verified |
```

For other file contracts (MANIFEST, SOURCES, NOTES, SYNTHESIS, CLAIMS_AND_GAPS, NEXT_STEPS): see `references/file-contracts.md`.

## Step 4 — HTML contract（HARD）

Pattern-matched sections. `[Sn]` tags MUST be clickable (jump to source list). Source URLs MUST be `<a target="_blank">`.

### comparison pattern:
Hero → KPI cards → Pricing chart → Feature matrix → Recommendation cards → Key insights → Gaps → Sources

Plus: **learning curve row** in matrix. **NotebookLM grounding note** near top.

### teaching pattern（教學語氣專用）:
Hero → Key numbers → Myth/Fact boxes → Timeline → Finding blocks → Tip cards → Bottom line → Sources

Use this when tone = 教學/新手. Structure: bust a myth first → show real data → explain why → give actionable tips. No jargon.

### Citation modes

See `references/citation-modes.md` for full guide. Quick summary:

- **Mode A (per-claim)**: each claim has inline `[Sn]` tags. Use when NotebookLM maps facts to specific sources.
- **Mode B (per-section)**: each section ends with 📎 row listing relevant `[Sn]` tags. Use when NotebookLM Q&A is batched (Q1→[URLs], Q2→[URLs]).
- **Keyword-only discovery**: when no source URLs are known, skip Block 1 entirely. NotebookLM auto-discovers from keywords. Sources extracted from Q8.

**Source list always MUST have**: `id="source-Sn"` anchors + clickable external links + `scroll-margin-top` CSS.

---

## Step 5 — Human fallback

If any source fails extraction, present URL + what we need to user. NEVER silently discard.

---

## Step 6 — Dry-run

1-2 sources, mini synthesis, confirm format. Then full research.

---

## Verification checklist

- [ ] Language + tone confirmed
- [ ] NotebookLM path chosen (CLI / GUI)
- [ ] GUI: user given step-by-step teaching + 3 blocks (URLs, search keywords, questions)
- [ ] Pattern confirmed
- [ ] `done_when` recorded
- [ ] **HARD: Every factual claim in HTML traceable to a NotebookLM Q&A entry**
- [ ] HTML: all 8 sections present, [Sn] clickable, source URLs linked
- [ ] No unverified claims → mark `⚠️` or remove

## Do not

- Do not start without language + tone
- Do not web-scrape for final claims — NotebookLM is the grounding engine
- Do not skip CLI-first offer — always ask user if they want CLI before defaulting to GUI
- Do not assume `notebooklm` is on PATH — probe with `which notebooklm` first, fallback to common locations
- Do not produce prose-wall HTML
- Do not silently discard failed sources
- Do not trust comparison table checkmarks — verify via NotebookLM Q&A
