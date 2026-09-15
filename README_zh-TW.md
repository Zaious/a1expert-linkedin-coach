# LinkedIn Profile Editor — 一個 Claude Code Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

一個真正能操作 LinkedIn 編輯介面本身的 Claude Code skill——透過
[claude-in-chrome](https://www.anthropic.com/news/claude-in-chrome)
在你自己已登入的 Chrome session 裡直接動手改,而不是只生成文案讓你自己複製貼上。另外還附帶一層
「這份檔案該怎麼寫」的定位判斷層。

*(English version: [README.md](README.md))*

## 這個 skill 補的缺口

市面上「LinkedIn + AI」工具大致分兩種:**內容產生器**(幫你寫 headline/About,你自己複製貼上)
或**爬蟲/排程自動化**(內容排程、貼文排程、開發信外展——通常背後接第三方付費 API)。

幾乎沒有工具真正去操作 LinkedIn 本身的編輯介面,因為那個介面對自動化其實相當不友善,真正動手
就會撞到:

- 中/英編輯分頁看起來像語言切換器,實際上是**兩個獨立的頁面導航**——切分頁會直接把還沒存的
  內容默默丟掉。
- 「新增職務」彈窗裡藏在很下面、**預設勾選會自動覆蓋掉精心寫好的 headline** 的核取方塊——
  而且每新增一筆職務就會重置一次,這次記得勾不代表下次也安全。
- 原生 `<select>` 下拉選單(月份/年份)對座標點擊常常沒反應。
- 一個會**掉字**的輸入 bug——特別容易掉疊字的第二個字母(`Embedding` → `Embeding`)——只要欄位
  超過幾個字幾乎每次都會出現。

這個 skill 就是在真實帳號上跑過多輪、動輒數小時的編輯 session,把這些坑一個個踩過修過之後,整理
成可以重複使用的東西,而不是每次都重新摔一遍。

## 裡面有什麼

- **`references/material-intake.md`** — 給完全沒有事實來源的情況用:怎麼從一堆原始素材(履歷、
  論文、專案 repo 連結、自傳、直接打在對話裡的事實)起草一份檔案內容,並在打進頁面之前先跟你
  確認過目。刻意做得很輕量——是一次性的「起草→確認」流程,不是結構化事實資料庫。
- **`references/mechanics.md`** — 上面那些 LinkedIn 特有的介面陷阱,以及破解每一個的確切步驟
  (雙語存檔順序、headline 覆蓋核取檢查、技能標籤流程、要避免誤觸的分享動態提示)。
- **`references/computer-use-discipline.md`** — 底層更通用的 claude-in-chrome 失效模式:掉字
  模式、會產生「有效但錯誤」字元的中文轉義陷阱、原生下拉選單處理、如何分辨瀏覽器視窗當機還是
  真的出錯。這些都跟 LinkedIn 無關——如果你在做別的、也是用這種方式填網頁表單的 skill,這份
  文件可以單獨拿去用。
- **`references/positioning-framework.md`** — 「這份檔案該說什麼」的判斷層:headline/About
  公式、決定該留該砍的裁剪框架,以及對這個裁剪框架的明確限制(見下方)。
- **`references/section-benchmarks.md`** — 結構性標竿(字數預算、每個 section「好」長什麼樣),
  改編自 [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills)
  (MIT 授權)。

## 沒有個人履歷資料庫系統也能用

這個 skill 的對帳(reconciliation)那一半,是對著一套私有的 dossier 系統開發測試出來的,但
skill 本身只要求「一個事實來源」——不要求這個來源一定是正式系統。實務上這個來源常常就是:

- 你附上或貼上的一份履歷/CV 檔案,
- 直接打在對話裡的一串事實(「幫我加這兩篇論文——標題、發表場合、日期都在這」),
- 一堆沒整理過的素材——履歷、幾篇論文、專案 repo 連結、自傳——原封不動丟過來;
  `references/material-intake.md` 就是處理直接從這種素材起草,然後在打進頁面之前先跟你確認
  過目(第一版不用完美——正常流程就是你自己會稍微改幾個字再定案,跟任何其他 Claude 起草的文字
  一樣需要一次輕度人工過目),
- 或者根本不需要來源,如果你要的只是把檔案上已經有的內容重新定位/改寫一次。

真正在跟 LinkedIn 介面搏鬥的那個 mechanics 層,不在乎事實從哪來。定位層也一樣——它就是根據
擺在眼前、關於你的真實資訊去運作。

## 裁剪框架有一條硬限制

`positioning-framework.md` 裡有一套「無情裁剪」的定位方法——砍掉稀釋焦點的部分、把任務底下
真正練出來的能力講出來,而不是講任務本身。但這只關乎強調與框架,絕不關乎編造:框架裡明確寫著
絕不能寫出暗示某人擁有他實際上沒有的經歷、規模或權威的版本。履歷檔案是公開、永久、可被搜尋的
紀錄——誇大的定位會在它引來的第一場真實對話裡就被拆穿。

## 誠實面對現況

這是一人專案,只在一份真實檔案上跑過幾輪真實的編輯 session 驗證過——不是大規模測試集,也
沒有跑過好幾年的維護紀錄。這裡記下的每一個介面怪癖都是實際撞到、實際修過的,不是看 LinkedIn
的 HTML 猜出來的。LinkedIn 的介面一直在變,這裡有些內容遲早會過時;如果你撞到這裡沒涵蓋到的
行為,或某個步驟已經變了,歡迎開 issue 或發 PR——這種專案本來就是靠更多人撞到更多邊界案例
才會變得更完整。

## 安裝

把 `SKILL.md` 和 `references/` 複製到你的 Claude Code skills 目錄(通常是
`~/.claude/skills/claude-linkedin-profiler/`)。需要 `claude-in-chrome` MCP 工具,以及一個已經
用檔案本人身分登入 LinkedIn 的 Chrome profile。

## 授權條款

MIT — 詳見 [LICENSE](LICENSE)。

---

*本倉庫先前以「職涯導師 (Career Mentor)」發布,是只涵蓋定位那一半、範圍較窄的人格教練版本。
那份內容已保留(並補上了上方明確的「不可誇大」限制)在 `references/positioning-framework.md`
裡;這個倉庫現在涵蓋的是完整的 mechanics + positioning skill。*
