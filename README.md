# Wang 估計兩週做出 Muse 原型，七個月才上線：Alexandr Wang 談梗圖行銷與扁平的研究團隊

David Senra 頻道訪談 Alexandr Wang（Meta Chief AI Officer）的非官方深度導讀，繁體中文。

**本導讀由 AI 模型完成，不是人類分析，未經人工逐句校稿。** 字幕為機器產生再經 AI 處理，中文有少數句依聽音修正，仍可能有誤。

## 檔案
| 檔案 | 內容 |
|---|---|
| `index.html` | 深度導讀 |
| `alexandr-wang-meta-muse.md` | 導讀 Markdown 主文 |
| `translation-zh.html` | 全文繁中譯文（18 章） |
| `player.html` | 中英雙語字幕播放器 |
| `images/` | 手寫 SVG 示意圖 8 組（桌面／手機版共 16 檔：timeline、criteria、steps、scale、prelude、agency、flat、metaphor；prelude、agency 為動態，其餘靜態）、codex gpt-6.3-astra 生圖 PNG 4 檔（hero-16x9／hero-9x16 封面、fig-memes-16x9／fig-memes-9x16 於 §四，圖內無字）、og-hero.jpg（HTML 截圖，非生圖） |
| `research/`、`qa/` | 研究與查證紀錄、`cues_final.json`、QA 截圖與結果、`workflow-log.md` |

## 來源
- 影片：<https://www.youtube.com/watch?v=S6l3aRsecuE>（David Senra，2026-10-11 上傳，1:12:17），版權屬原節目與頻道。
- 其他來源見導讀文末〈來源清單〉。

## AI 分工
| 工作 | 模型 |
|---|---|
| 統籌、撰稿、修詞、審稿、SVG、建置與 QA | Claude Sonnet 5.5 |
| 通讀、字幕初譯、部分查證 | Claude Haiku 5.5 |
| 查證與審稿 | Codex gpt-6.3-astra |
| 生圖（封面、§四，共 4 檔 PNG，圖內無字） | Codex gpt-6.3-astra（呼叫用 `-s danger-full-access`，經 codex-safe 包裝，在中性目錄執行） |
| 聽音複核（僅此用途） | agy Gemini 4 Hydrogen |

未使用 Opus（含 advisor）。生圖僅封面與 §四 共 4 檔 PNG，其餘圖為手寫 SVG。聽音複核另以 Whisper 作第三方比對線索（見 `research/workflow-log.md`）。查證原則：外部事實以官方一手頁面為準，AI 審稿意見經開頁或對照逐字稿後才採用。

## 版本狀態
已發布：https://lushinshang.github.io/alexandr-wang-meta-muse/（2026-12-12）。

## 已知限制
- 外部連結 2026-12-12 檢查：建置時 urllib 回報 9 條皆 200（meta.com 人物頁轉址到 zh-tw）；事後獨立驗收以同一 UA 重測，Meta 財報頁（investor.atmeta.com）回 403，兩次結果不一致，原因未釐清（疑為對自動化請求的阻擋，需人工開頁確認）。帳本 #4 記錄查證階段 Haiku、Codex、Sonnet 三方先前讀到該頁並一致；2026-12-12 另以網路搜尋複核：搜尋結果收錄同一官方網址，內容為 Q3 2026 財報新聞稿，且 PR Newswire 轉載稿（Morningstar、Seeking Alpha 等）一致寫 2026 年 9 月 Family DAP 3.64B、年增 3%。判定為對自動化請求的 403，頁面與數字無誤；仍未以瀏覽器開頁。
- QA 用 Playwright 墊片（`research/pwshim`，指向快取的 Chrome for Testing），並以 file:// 開頁（本機 http.server 被環境擋下）。
- player.html 在 file:// 下 YouTube 嵌入顯示錯誤 153，屬 file:// 來源限制；https 下的播放與字幕同步未驗證。
- 版面與字型只在 macOS 驗證；全頁截圖縮圖僅供概覽。
- player 頁的版權說明為模板文字，其「未對照原音逐句核對」指未逐句全部聽音，與少數句聽音修正並不矛盾。
