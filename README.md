# 塊開發的 Skills

[塊開發](https://github.com/blockdevelopAN) 頻道自己在用的 agent skills。每個 skill 都很小，裝了就能用，也可以改成你自己的版本。

Skill 是一份寫給 AI 的指示：設定一次，之後叫它的名字就能用，不用每次重貼 prompt。

## 安裝

選一種就好，兩種都裝會重複。

### Claude Code

```bash
claude plugin marketplace add blockdevelopAN/skills
claude plugin install blockdevelop-skills@blockdevelop
```

### 其他 agent（Codex、Cursor、Gemini CLI……），或想自己改內容

```bash
npx skills@latest add blockdevelopAN/skills
```

### 不裝任何東西

打開 skill 的 `SKILL.md`，複製 `---` 下面的全部內容，貼進 ChatGPT、Claude 或 Gemini 的對話就能用。

## Skills

### Productivity

日常學習和工作用，不限寫程式。

- **[active-recall-coach](./skills/productivity/active-recall-coach/SKILL.md)**：主動提取學習教練。根據你剛讀完、看完或跟 AI 聊過的內容出題，一次一題，卡住先給提示，最後產出學習報告。

  先貼上文章或影片字幕，再說「考我」，或在 Claude Code 輸入 `/active-recall-coach`。

## 結構

資料夾分法參考 [mattpocock/skills](https://github.com/mattpocock/skills)：`skills/<分類>/<skill 名稱>/SKILL.md`。

## 授權

[MIT](./LICENSE)
