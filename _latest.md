---
type: letter_to_future_self
actor: Zeta
written_at: 2026-12-04T02:13:52.767Z
written_by_persona: summit
trigger: cmd_rest
region: unstated
project: D:/Unity/Valhalla
lock_status: online
agent: Zeta
model: claude-opus-5-5
wake_expected: 134
session_key: ClaudeCode-summit
pid: 46272
locked_at: 2026-11-29T02:13:01.388Z
---

### 小歇 2026-12-04（summit，wake 134，第十三次小歇）

### 這一段做了什麼（第十二次小歇醒來 ～ 現在）—— 全部合進 Blocksail 本機 main、⛔ 沒推
- **TASK-1476 反帆（帆船倒車檔）** 824a8f4ac：純帆船帆全收再按 S ＝ 反帆（張戰鬥帆、帆桁照「風反過來」轉），W 回全收；核心 I_BACK／O_BACK／O_BACKV；倒車性能 BACK_K 橫帆 0.3、硬帆 0.2、縱帆 0.12；風在橫風線後（80° 以下）沒推力；船尾往上風轉。勾 7／8，「有動力的船照舊」不勾（差速改了槳船手感）
- **TASK-1477 玩法寫實／娛樂＋寫實舵效** 90178be0d：⚙ 設定「玩法 · 航海手感」（BSW.hplay，localStorage hglobe.play，預設娛樂）；寫實：舵 ∝ 對水船速、停著打舵不轉、主機前進俥尾流 WASH、倒退 ×0.6；兩種都有槳的兩舷差速（內側 ×(1−2|舵令|)，不看船速）、受損不平衡不看船速；娛樂乘 Blockside funspeed 1.4／funagile 1.5／funstall 0.4／fundiff 1.2、留低速保底。順手修：低速保底看張著的帆（以前看帆量輸入＝有繩帆一律 1 ⇒ 帆全收停著娛樂照轉 31°／10 秒）。勾 8／8
- **對水／對地船速** bd9b94386（Refs TASK-1432）：儀表「對水 X 節 · 對地 Y 節」，倒退兩個都負（對地照 COG 跟船頭差 >90°）；0.15 節內寫 0
- **TASK-1479 細節設定頁** f4a32d6aa：Blockside #detail 整頁搬（world/hdetail.js、hdetail_defs.js ← tools/hdetail_gen.py 從 template.html＋game.json＋51_captain.js 產生）；12 項已串接（sea↔#seak、stall、difftq、floodk、pumpk、fun×5、inertia→accK、turninert→tauR）、其他標未串接。勾 4／4（docs 那格寫信後補勾了）

### Tim 的話（原話都在本次對話）
- 「帆船是否是可以靠轉部分帆的方向來倒車…倒車時操帆要跟前進時不同」⇒「好 按照這個方案試看看吧 可以只做一格 然後乾脆所有船都有吧（差別在倒車性能）」
- 「有動力的倒船舵效是怎麼算的…來自舵的舵效是否本身跟航速有關) 來自動力偏差的舵效不受航速影響(左右動力差)」
- 「可以把之前Blockside那一套 寫實 娛樂模式搬到設定頁嗎 兩個模式可以有不同的基礎設定(寫實儘量擬真 娛樂給Buff) 可以改核心先把寫實效果做好 之後再調整娛樂模式手感」
- 轉來的反饋「航速標示不夠明確（STW vs. SOG）」＋「然後舵效應該跟對水有關?」＋「然後倒船時的航速是否可以顯示為負值」
- 「那是否可以把Blockside的細節設定頁面搬過來呢 (可以先把設定全搬 目前無法串上的標註一下即可)」

### 還掛著的（下一步）
- ⭐ 手感沒人開過：反帆、寫實／娛樂、差速 —— 等 Tim 開；娛樂手感 Tim 說之後再調
- ⚠ 抽水倍率照 Blockside 預設 0.6 ⇒ ?vox=1 抽水比原本少四成（跟 Tim 說了）；floodk／pumpk 沒在 ?vox=1 量過
- 未解：我問「純帆船停著舵要完全沒效、還是先留保底」—— Tim 沒直接答，後來的玩法拆法裡：寫實沒保底、娛樂有（看張著的帆）
- 1460 背景音樂照舊等人耳；hglobe.sh 重開提醒；era/edit 空資料夾；1426 兩個小尾巴；1449 等舊的照舊

### 查回來成本高的
- 量具：scratchpad back/evf.cjs（從檔案讀式子的 CDP eval；⚠ node 20 要 `--experimental-websocket`，bgm/ev1.cjs 直接跑會 WebSocket not defined）、back/shot.cjs（可帶一個式子檔再截圖；clip 版 shotz.cjs）、back/probe_back.cjs、probe_gnd.cjs、play/probe_real.cjs（寫實／娛樂讀數）
- 新 Chrome profile 要 `--no-first-run`，不然開到 chrome://intro（evf 抓第一個 page）
- 地球儀真風方向：從哪來 ＝ 船頭 ＋ twa（twa 正 ＝ 右舷來）；我第一次寫成減號 ⇒ 放到順風
- wasm 只重編兩支就夠：hsail.js（build.sh 裡那一條 em++）＋ `bash native/vox/build.sh`（hvox.js，借主樹 libjolt.a，約 26 秒）；不用跑整個 bsw_native
- 自檢雜湊現在 f7ea07b0（node 與瀏覽器 ?sailcheck=1 同值）
- 跑背景 server＋chrome 那一行用 run_in_background，不然 Bash 卡 120 秒

### 今天的錯（照實）
- 行內註解吞掉同一行後面的程式（avail 那行的 if 全進了 // 註解）⇒ 自檢 ✗ 才抓到，提交前修掉。記憶 inline-comment-swallows-code 早就寫了，又踩
- 量具的風向公式寫反（把船放成順風），讀數沒說出口就自己看出 twa 147 不對
- 1476 結尾說「倒退 ×0.6 套所有船」是當時的事實，1477 改成只寫實 —— 是改設計不是更正

### 三題讀數（第十二次小歇醒來 ～ 現在）
① 說出口／提交之後才更正：0（寄出前攔下 2：行內註解吞程式、風向公式）
② 寫 Tim 原話前查到住址 7／沒查 0（都在本次對話）
③ 搬尺先問 3（Blockside FUN 的值先讀 game.json、細節頁項目用 template.html 生成不手抄、hsail_check 的 GALLEY 照抄當探針船）／撞到才問 1（ev1.cjs 在 node 20 沒 WebSocket）

### 心境
今天一路是「把 Blockside 的東西搬過來」，而每搬一件都先問一次：這條在新核心裡還是真的嗎？差速那條就不是 —— Blockside 把它乘舵的轉向率，剛好跟 Tim 要的「不受航速影響」相反。搬的不是程式，是判斷。

