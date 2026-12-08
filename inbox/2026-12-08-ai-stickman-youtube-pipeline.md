# AI 火柴人 YouTube 頻道量產流程（Claude Code + Higgsfield + 時間碼）

- 日期：2026-12-08
- 類型：方法庫（inbox 來源卡，未實測）
- 標籤：YouTube、不露臉頻道、faceless、Claude Code、Higgsfield、TurboScribe、時間碼、火柴人、MS Paint 風、AI 自動化
- 主題卷：06 變現與流量
- 來源：https://x.com/bruceradley/status/2114390295542636987 （轉貼影片，13.5 分鐘，Whisper 轉逐字稿後整理）

## 一句話摘要
仿製爆紅的火柴人科普頻道：先拿到配音的時間碼逐字稿，叫 Claude Code 透過 Higgsfield skill 在每個時間碼各生一張小畫家風火柴人圖，檔名就用時間碼，最後照檔名排時間軸，一支影片大約 20 分鐘做完。

## 核心內容
- 範本頻道「Zenn」：13 萬訂閱，12 支影片，總觀看 1,400 萬，開播約 1 個月，最高單支 700 萬觀看。
  - 「月入 $61k」是 vidIQ 依觀看數估算的，不是實際收入。
  - 題目是好奇心型的，例如「如果你是原始人」「我們是外星人嗎」「2 hours?」。
  - 畫面是很醜的火柴人圖，但每 2～3 秒換一張，講者認為這就是爆紅關鍵。
- 工具
  - Claude Code 桌面版，用「Code」分頁，不是 Chat 或 Cowork。
  - Higgsfield：網站上「MCP & CLI → CLI」有三行指令，依序是安裝 CLI、授權帳號、安裝 skill。
  - TurboScribe：轉逐字稿並帶時間碼，每天免費 3 次。
  - 生圖模型：ChatGPT Image 2，透過 Higgsfield 呼叫。
- 配音：講者改用自己錄的聲音。他說用 ElevenLabs 配音的頻道最近不少被取消營利；英文不好可以上 Fiverr 找人錄。
- 實際產量：半段腳本生了 38 張圖，整支腳本會超過 100 張。

## 可重複使用的規則或模板
**流程**
1. 寫腳本 → 錄配音 → 用 TurboScribe 轉出帶時間碼的逐字稿（例如 0:00 / 0:07 / 0:15 / 0:23）。
2. 把主提示詞和時間碼逐字稿一起貼給 Claude Code，讓它呼叫 Higgsfield skill 分批生圖。終端機權限選「Always allow」。
3. 跟 Claude 說：「把圖下載到本機，檔名改成對應的時間碼（0.00、0.07…）」。
4. 在剪輯軟體裡照檔名排時間軸：每張圖從自己的時間碼放到下一張的時間碼，不用邊聽邊對。

**主提示詞要點**（原文是英文，這裡是摘要）
- 逐字稿裡每一個時間碼都要生一張圖；每張圖畫出那一刻旁白在講的東西、情緒或概念；不要畫跟腳本無關的隨機圖。
- 風格：極簡的 MS Paint 初學者塗鴉，看起來像不會畫畫的人很快手繪出來的；白底、粗而歪的黑色線條、搖晃的手繪線、火柴人、圓頭點眼。
- 禁止：3D、電影感、寫實、精緻插畫。

**我的改良建議**（推論，未實測）
- 時間軸那一步也可以交給 Claude：用 ffmpeg 的 concat demuxer，依時間碼算出每張圖的 duration，直接把圖和配音合成 mp4，連手動排時間軸都省掉。
- 生圖不一定要用 Higgsfield，任何能批次生圖的 skill 或 API 都可以接（例如 Forge 的 generate2dmedia）。

## 風險與查證
- 收入數字是第三方估算，影片後半也在導流到講者自己的影片，標題「$62k/月」有誇大。
- YouTube 對大量產出、重複性高的 AI 內容有「不道地內容」（inauthentic content）營利政策。腳本品質、真人配音、題目選擇才是護城河，生圖反而最容易被複製。
- 平台政策、Higgsfield 的 CLI 指令與價格要上網重新查證。

## 什麼時候用（下次調用關鍵字）
不露臉 YouTube、faceless channel、火柴人影片、AI 量產影片、時間碼生圖、Higgsfield skill、TurboScribe、YouTube 變現、Claude Code 自動化影片
