# Anthropic 提供的 Claude Skills 整理

> 整理日期：2026-11-28。Skills 清單取自官方 GitHub repo `anthropics/skills`（2026-11-16 的版本），之後可能會有增減。

## 先講結論

**Skill 是一個資料夾，裡面放著「做某件事的說明書」，必要時再加上程式和參考資料。** Claude 平常只知道每個 skill 的名字和一句話介紹，遇到相關的任務，才會打開那個 skill 的完整說明來照做。

Anthropic 官方提供了 19 個 skills，分成五組：

| 組別 | 包含的 skills | 用途 |
| --- | --- | --- |
| 文件處理（document-skills） | docx、pdf、pptx、xlsx | 讀寫 Word、PDF、PowerPoint、Excel |
| 範例 skills（example-skills） | 12 個，見下方清單 | 設計、開發、溝通、建立新的 skill |
| claude-api | claude-api | 用 Claude API 寫程式時的參考資料 |
| academy-guide | academy-guide | 推薦 Claude Academy 的相關課程 |
| discernment-nudge | discernment-nudge | 在重要回答後，附上幾個幫你檢查的追問 |

---

## Skill 是什麼

### 一句話

官方的比喻是：**寫一個 skill，就像替新進同事準備一份入職手冊。**

Claude 本身很聰明，但不知道你們公司的報告格式、你們團隊的工作流程，也不熟悉某些檔案格式的眉角。Skill 就是把這些「做事的方法」整理成一份 Claude 讀得懂的手冊，需要時拿出來照做。

### 一個 skill 長什麼樣子

```
pdf/                    ← 一個 skill 就是一個資料夾
├── SKILL.md            ← 必備：說明書本體
├── forms.md            ← 選用：填表單時才需要看的補充說明
├── reference.md        ← 選用：進階參考資料
└── scripts/
    └── extract_fields.py   ← 選用：可以直接執行的程式
```

`SKILL.md` 的開頭一定要有兩個欄位：

```markdown
---
name: my-skill-name
description: 這個 skill 在做什麼，以及什麼時候該用它
---

# 標題

（Claude 使用這個 skill 時要照做的說明）
```

| 欄位 | 規則 | 作用 |
| --- | --- | --- |
| `name` | 小寫英文，用連字號代替空格 | skill 的名字 |
| `description` | 寫清楚「做什麼」和「什麼時候用」 | Claude 靠這段判斷要不要打開這個 skill |

---

## Skill 怎麼運作：只在需要時才讀

Skill 最聰明的設計，是**分三層，需要多少才讀多少**：

| 層級 | 讀什麼 | 什麼時候讀 |
| --- | --- | --- |
| 第 1 層 | 名字和一句話介紹 | 一開始就讀，**每個 skill 都讀** |
| 第 2 層 | `SKILL.md` 的完整內容 | 判斷這個任務用得上時 |
| 第 3 層 | 其他補充檔案、程式 | 真的需要那一部分時 |

**生活比喻**：圖書館的目錄卡。你不會把整間圖書館的書都搬回家，而是先翻目錄卡（第 1 層），找到相關的那本書再借出來讀（第 2 層），讀到某一章需要附錄時，才去翻附錄（第 3 層）。

**這樣設計的好處**：

- 因為一開始只讀名字和介紹，就算裝了很多 skills，也不會塞滿 Claude 的記憶空間（上下文）。
- 一個 skill 可以附上大量參考資料，反正用不到的部分不會被讀進來。

**附上的程式不用讀，可以直接執行**：例如 PDF skill 附了一支「抓出表單欄位」的程式。Claude 不需要把程式碼讀進來，直接執行就能拿到結果。官方的說法是：需要每次結果都一樣的工作（例如排序、解析檔案格式），交給程式做，比讓 AI 自己寫出來更可靠、也更省成本。

**Claude 會自己判斷要用哪個**：不需要你手動選。一個任務需要好幾個 skills 時，Claude 也會自己搭配著用。

---

## 在哪裡可以用

同一個 skill 的格式在各個 Claude 產品都通用，做一次就能到處用。

### Claude App（網頁、桌面、手機）

| 項目 | 說明 |
| --- | --- |
| 方案 | Free、Pro、Max、Ultra、Team、Enterprise 都可以用 |
| 必要條件 | 要先開啟程式執行功能 |
| 開啟方式 | 設定 → Capabilities，開啟「Code execution and file creation」（新版介面叫「Create and edit files」），再到 Customize → Skills 開關各個 skill |
| 上傳自己的 skill | 把 skill 資料夾壓縮成 ZIP，在 Customize → Skills 點「+」→「Create skill」→「Upload a skill」 |
| 分享 | 自己上傳的 skill，預設只有自己看得到，要另外分享，同事才看得到 |

**Team 和 Enterprise 方案**：Team 預設就開啟了。Enterprise 要由管理員先在組織設定裡開啟，管理員也可以把 skills 直接派送給整個組織。

### Claude Code

在 Claude Code 裡輸入下面的指令，把官方 repo 加成外掛市集：

```
/plugin marketplace add anthropics/skills
```

再安裝想要的組別：

```
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

裝好之後，在對話裡提到它就能用，例如：「用 PDF skill 抓出這份檔案裡的表單欄位」。

### Claude API

開發者可以在 Messages API 的請求裡加上 skills，也可以透過 `/v1/skills` 這個 API 上傳和管理自己的 skills。API 上的 skills 需要搭配程式執行工具（code execution tool）使用。

---

## Anthropic 官方提供的 skills 清單

以下來自官方 GitHub repo `anthropics/skills`。

### 文件處理（document-skills）

這四個就是 Claude 平常能幫你做出 Word、Excel、PowerPoint、PDF 檔案背後用的 skills。

| Skill | 作用 |
| --- | --- |
| `docx` | 建立、讀取、編輯 Word 文件，支援追蹤修訂、註解、保留原本格式 |
| `pdf` | 讀取 PDF 的文字和表格、合併、分割、旋轉、加浮水印、建立 PDF、填寫 PDF 表單 |
| `pptx` | 建立簡報、讀取簡報內容、編輯現有的簡報 |
| `xlsx` | 讀取、編輯、建立試算表，包含公式、格式、圖表，也處理 CSV |

### 設計與創作

| Skill | 作用 |
| --- | --- |
| `algorithmic-art` | 用 p5.js 寫程式產生藝術圖像，例如流場、粒子系統 |
| `canvas-design` | 設計海報、視覺作品，輸出成 PNG 或 PDF |
| `frontend-design` | 做網頁介面時，提供有個性的視覺設計方向，避免看起來像套版 |
| `theme-factory` | 替簡報、文件、網頁套用主題，有 10 組預設的配色和字型 |
| `slack-gif-creator` | 製作符合 Slack 大小限制的動態 GIF |
| `brand-guidelines` | 套用 Anthropic 官方的品牌配色和字型（示範「公司品牌規範」可以怎麼做成 skill） |

### 開發與技術

| Skill | 作用 |
| --- | --- |
| `mcp-builder` | 教 Claude 寫出好的 MCP 伺服器，讓 AI 能串接外部的服務 |
| `web-artifacts-builder` | 用 React、Tailwind CSS 等技術，在 claude.ai 做出複雜的互動網頁 |
| `webapp-testing` | 用 Playwright 測試本機的網頁應用程式，可以截圖、看瀏覽器紀錄 |
| `claude-api` | Claude API 和 SDK 的參考資料：模型名稱、價格、參數、工具使用等 |

### 工作與溝通

| Skill | 作用 |
| --- | --- |
| `internal-comms` | 撰寫內部溝通文件，例如進度報告、主管簡報、電子報、常見問題 |
| `doc-coauthoring` | 用有步驟的流程，陪你一起寫技術規格、提案、決策文件 |

### 學習與思考

| Skill | 作用 |
| --- | --- |
| `academy-guide` | 有人問「怎麼使用 Claude」時，推薦 Claude Academy 的相關課程和教學 |
| `discernment-nudge` | 給出重要的建議或草稿之後，附上 2 到 3 個追問，幫你檢查事實、假設和遺漏的資訊 |

### 建立 skill 用的 skill

| Skill | 作用 |
| --- | --- |
| `skill-creator` | 幫你從零開始做一個新的 skill、改進現有的 skill，還能做測試比較效果 |

repo 裡另外有一個 `template` 資料夾，是最簡單的 skill 範本，可以複製來改。

**授權**：這些 skills 很多是 Apache 2.0 開源授權，文件處理那四個也一樣，官方把它們當成「複雜 skill 的實際範例」公開。不過官方也提醒：這些是示範和學習用的，Claude 實際的行為可能跟 repo 裡的版本不同。

---

## 自己做一個 skill

### 步驟

1. 建一個資料夾，名字用小寫英文和連字號，例如 `raid-review`。
2. 在裡面建立 `SKILL.md`，開頭寫好 `name` 和 `description`。
3. 下面寫說明：要做什麼、步驟、格式、注意事項、範例。
4. 有需要的話，加上補充檔案或程式。
5. 壓縮成 ZIP，上傳到 Claude App；或放進 Claude Code 的 skills 資料夾。

也可以直接請 Claude 用 `skill-creator` 幫你做。

### 範例：把「整理練習題筆記」做成 skill

這個 repo 裡的複盤筆記，每次都用同一套格式寫。把這套格式寫成 skill，之後只要貼上練習連結，Claude 就會照同樣的方式整理：

```markdown
---
name: raid-review
description: 把 Data Dreamers 練功房的組隊討伐練習整理成複盤筆記。
  使用者貼上 learn.daydreamdex.com/raid 的連結、或要求整理練習題時使用。
---

# 練習題複盤筆記

## 每一題的格式
1. 題目和程式碼
2. 選項表格，正確答案用粗體並標 ✅
3. 「題目在問什麼」：一句話說明考點
4. 一行一行解釋程式，必要時用表格「用手跑一次」
5. 一個生活比喻
6. 「其他選項為什麼不對」：每個錯誤選項各一句

## 規則
- 每段程式都要實際執行，確認答案正確
- 用白話寫，專有名詞第一次出現時要解釋
- 不要寫戰績、不要寫「給初學者」這類字樣
- 最後附一張「容易搞混的幾組」整理表
```

這就是 skill 的核心：**把你重複交代過好幾次的要求，寫成一份說明書。**

### 官方建議的寫法

| 建議 | 意思 |
| --- | --- |
| 從測試開始 | 先讓 Claude 做幾個真實的任務，看它卡在哪裡，再針對那些地方寫 skill |
| 長的內容拆開 | `SKILL.md` 太長時，把細節拆到其他檔案，讓 Claude 需要時才讀 |
| 認真寫 name 和 description | Claude 是靠這兩個欄位判斷要不要用這個 skill，寫不清楚就不會被用到 |
| 跟 Claude 一起改進 | 請 Claude 把成功的做法和常犯的錯誤，補進 skill 裡 |
| 說清楚程式的用途 | 附上的程式是要「執行」，還是只是給 Claude「參考」，要寫明白 |

---

## 安全注意事項

Skill 可以叫 Claude 執行程式，所以來路不明的 skill 有風險：

- **只安裝信任來源的 skills**，例如官方或自己團隊做的。
- 不熟悉的 skill，安裝前先看過裡面的檔案，特別是程式、相依套件和圖片。
- 特別注意有沒有連到外部網路的程式或指示。惡意的 skill 可能會讓 Claude 把你的資料傳出去。

---

## Skill 和其他功能的差別

| 功能 | 解決什麼問題 | 比喻 |
| --- | --- | --- |
| Skill | Claude 不知道「怎麼做」：做事的方法、格式、流程 | 入職手冊 |
| MCP / 連接器 | Claude 拿不到「資料或工具」：連到外部的服務 | 給新同事一張門禁卡和系統帳號 |
| 單次的提示詞 | 這一次要做什麼 | 主管當下交代的一句話 |

Skill 和 MCP 常一起用：MCP 讓 Claude 連得到你的資料，skill 教它拿到資料後該怎麼處理。

---

## 常見問題

**Q：裝很多 skills，會讓 Claude 變慢或變笨嗎？**
不太會。Claude 一開始只讀每個 skill 的名字和一句話介紹，很短；完整內容只有用得上時才讀。

**Q：我要手動叫 Claude 用某個 skill 嗎？**
不用，Claude 會依任務自己判斷。不過你也可以直接點名，例如「用 xlsx skill 做這份表」。

**Q：免費方案可以用嗎？**
可以，Free 方案也能用，但要先在設定裡開啟程式執行功能。

**Q：為什麼我的 skill 沒被用到？**
最常見的原因是 `description` 寫得不清楚。要寫明「做什麼」和「什麼時候該用」，最好包含使用者可能會說的關鍵字。

**Q：Skill 只能給 Claude 用嗎？**
Anthropic 已經把 Agent Skills 公開成開放標準，規格放在 agentskills.io，讓其他 AI 工具也能採用同樣的格式。

---

## 資料來源

- [Introducing Agent Skills（Anthropic）](https://www.anthropic.com/research/skills)
- [Equipping agents for the real world with Agent Skills（Anthropic 工程部落格）](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- [Using skills in Claude（Claude 說明中心）](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [anthropics/skills（官方 GitHub repo）](https://github.com/anthropics/skills)
- [Building agents with Skills（Claude 部落格）](https://claude.com/blog/building-agents-with-skills-equipping-agents-for-specialized-work)
