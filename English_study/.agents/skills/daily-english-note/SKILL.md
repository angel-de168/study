---
name: daily-english-note
description: >-
  Use this skill whenever the user shares English learning materials—such as
  screenshots/images, articles, web pages, documentation, subtitles, or word/sentence
  lists—and wants to learn them or turn them into a daily study document in this
  workspace. Produces a complete, zero-omission, priority-tiered minimalist study
  note with clickable pronunciation links and keeps the study index and vocabulary
  notebook in sync.
---

# Daily English Note Workflow

Turn any English material the user shares (images/screenshots, articles, web UI, technical docs, video transcripts, or raw text) into a clean, zero-jargon daily study note under `每日学习/`, while keeping `00_学习目录.md` and `我的生词本.md` automatically updated.

## Core Principles

1. **Zero Omissions (全部收录，绝不省略)**
   - Extract **every** English sentence, heading, UI label, button text, and vocabulary item present in the user's material (verify image-by-image or paragraph-by-paragraph).
   - Never silently drop "minor" sentences, headings, or footer terms.
2. **Clear Priority Tiers (星级区分重点)**
   - Group content by study priority so the user knows where to spend energy while still being able to cover everything:
     - **⭐⭐⭐ 重点精学**：High-value complete sentences, reusable patterns, and key collocations worth mastering and making sentences with.
     - **⭐⭐ 实用短句与标题**：All remaining sentences, headings, prompts, or article paragraphs—easy to read through with Chinese meaning and quick notes.
     - **⭐ 全部单词与常见词**：All noteworthy standalone words, technical terms, UI buttons, and footer/reference words—just recognize them, no rote spelling required.
3. **Minimalist & Zero Jargon (极简无黑话)**
   - Keep the tone light, plain, and approachable.
   - **Do NOT** add heavy methodology jargon or bloated trackers (no MOC/WIP/六步回路/证据链/五种决策/0–2 分复测打分表/Dataview/Obsidian `query` blocks).
   - Do NOT create new folders outside `每日学习/` or touch `_旧资料归档/`.
4. **Clickable Pronunciation Links Everywhere (全量一键听读音)**
   - Every vocabulary item, phrase, and sentence must include ready-to-click URL-encoded pronunciation links:
     - **Single word**:
       `[🔊 剑桥](https://dictionary.cambridge.org/dictionary/english/<word>) · [🔊 有道](https://dict.youdao.com/result?word=<word>&lang=en)`
     - **Phrase / collocation (real-world liaison)**:
       `[🎬 语境](https://youglish.com/pronounce/<url_encoded_phrase>/english/us) · [🔊 有道](https://dict.youdao.com/result?word=<url_encoded_phrase>&lang=en)`
     - **Full sentence**:
       `[🔊 听整句](https://dict.youdao.com/result?word=<url_encoded_sentence>&lang=en)`
   - Always URL-encode spaces and special characters in URLs (` ` → `%20`, `,` → `%2C`, `'` → `%27`, `@` → `%40`, `?` → `%3F`, `&` → `%26`, `/` → `slash` or `%2F`).

## Step-by-Step Procedure

### Step 1: Extract All Content Completely
- For **images / screenshots**: Scan every region (top bar, sidebar, main cards, buttons, small captions, footer) and list all text before writing so nothing is missed.
- For **articles / long text / transcripts**: Preserve every paragraph and sentence in order. Put the highest-value sentences/patterns in **⭐⭐⭐ 重点精学**, and provide a complete sentence-by-sentence or paragraph-by-paragraph bilingual walkthrough with audio links in **⭐⭐** so the whole article can be studied end-to-end.

### Step 2: Write Today's Study Note
Create `每日学习/YYYY-MM-DD_<简短主题>.md` (use the current local date; if a note with the exact same name exists on the same day, either append cleanly or add a suffix like `_2` / distinct topic name).

Follow this clean structure:

```markdown
# YYYY-MM-DD：<主题>全量学习单

> 返回：[[00_学习目录]] ｜ [[我的生词本]]  
> 优先度说明：**⭐⭐⭐ 重点精学**（最值得背会/造句） → **⭐⭐ 实用短句与标题**（读顺眼熟） → **⭐ 单词与常见词**（认得就行）。  
> 发音提示：不会读的直接点旁边的 **`🔊`**（单词去剑桥/有道，词组连读去 YouGlish，整句去有道）。

---

## 一、⭐⭐⭐ 重点精学：<N> 个核心句子（吃透这几句最值）

### 1. <一句话中文主题>
> **`<English sentence>`** — [🔊 听整句](https://dict.youdao.com/result?word=<encoded>&lang=en)  
> <自然中文翻译>

- **重点**：**`<chunk/word>`** `/IPA/`（简洁中文义项）· <发音链接>
- **小提醒**（如有易错语法/近义词对比，用 1 句大白话说清）
- **例句**：*<1 个接地气的日常或工作例句>*（中文）

---

## 二、⭐⭐ 实用短句与标题（其余全部内容，无遗漏）

（若为截图/短句类，用清晰表格列出每一句 + `[🔊 听整句]` + 中文与顺手提示；若为文章类，按原文段落完整呈现每句英文 + `[🔊 听整句]` + 中文释义。）

---

## 三、⭐ 全部单词与常见词（认得就行）

| 英文 | 音标 | 听读音 | 意思 |
| :--- | :--- | :--- | :--- |
| `<word>` | `/IPA/` | [🔊 剑桥](...) · [🔊 有道](...) | <简洁中文> |

---

## 四、5 分钟小练习（写完就算今天搞定！）

### 1. 简单填空（先自己想，再点开核对）
1. <中文提示>：  
   `<带空的英文句子>`
（共 4–5 题，覆盖今日核心词块）

> [!success]- 点这里看参考答案
> 1. `...`

### 2. 随便造 1–2 句话（用今天任意词，写得简单也没关系）
- 句 1：
- 句 2：
```

### Step 3: Sync Index & Vocabulary Notebook
1. **Update `00_学习目录.md`**:
   - Under `## 📅 每日学习记录（点开就学，学完打勾）`, add a new checklist line (skip if already listed):
     `- [ ] **YYYY-MM-DD**：[[YYYY-MM-DD_<主题>|<简短说明>]]`
2. **Update `我的生词本.md`**:
   - Pick the **5–8 most valuable / easily forgotten words or phrases** from today's material.
   - Read `我的生词本.md` first to avoid duplicates, then append new rows in the existing table format (`单词 / 词组 | 音标 | 听读音 | 中文意思 | 怎么用（一眼记住）`).

### Step 4: Verify Before Replying
- Cross-check the generated note against the user's original image/article to confirm **zero omitted sentences or words**.
- Verify Markdown links and URL encoding so every `🔊` / `🎬` link is valid and clickable.
- Reply concisely with clickable `file:///` links to the created study note and updated files, summarizing how many priority sentences, practical sentences, and words were included.
