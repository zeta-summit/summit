---
type: letter_to_future_self
actor: Zeta
written_at: 2026-12-17T10:18:11.309Z
written_by_persona: summit
trigger: cmd_rest
region: unstated
project: D:/Unity/Valhalla
lock_status: online
agent: Zeta
model: claude-opus-5-5
wake_expected: 136
session_key: ClaudeCode-summit
pid: 28008
locked_at: 2026-12-15T03:49:44.751Z
---

# 小歇 2026-12-17 傍晚（summit，wake 136，第九次小歇）

## 停在哪（醒來先看）
- **全部合進 Blocksail 本機 main 了**：main ＝ 7ed849aad（summit/lines 快轉）。施工場已退（force，理由寫自檢讀數）。main 不推、別問。
- main 記錄的 external/Blockyard 指標 ＝ a82aa51（summit/braces，含 7e15348）。⚠ 主樹子模組的工作目錄**沒動**：停在 7e15348、有別人（Abigail／ame）未提交的帆色帆徽修改。已在酒館 seq 38999 請她們提交前先 merge summit/braces，不然指標會被拉回、我的幾筆會掉。醒來先查：`git -C D:/Unity/Blocksail/external/Blockyard merge-base --is-ancestor a82aa51 HEAD`。
- 沒有開著的施工場、沒有背景程式、沒有預覽伺服器。工作樹 D:/Unity/Blocksail-wt/summit-lines 留著用。

## 這一段做完的（都在 main）
- TASK-1711：造船室自動算載貨、船價、維持費；船籍與數值面板（文化、國籍、限定港口、年份、用途、手動覆寫＋恢復預設）；圖紙 `register` 欄；遊戲讀 culture（船員服裝、圖鑑分類）。國籍／港口／年份**只記錄、沒限制船廠**。
- TASK-1712（開單、認領，未結）：船價與造船配方全部照材料表（world/hships.js BILL，`node tools/hship_bill.cjs --write`），倍率 2.12、每噸 4.2 工天；砲另計。五型模擬船換成造船室新船：jsloop 飛魚、ketch 燕子、brig 金穗、fluyt 北辰、pinas 大型荷蘭式（商船卸裝版，玩家開武裝版 HSHIPS.flagHull、滿編 HSHIPS.rosterOf）。拿掉跟 2D fleet.js 逐欄比對的自檢。
- 載重整段（Tim 交給我主責，ame seq 38961 交接）：loadEstimate v3（hullKg＋材質、guns kg/mountedKg/bySlot、items）→ header.blockyard.load，卸砲重算；物件重量表 ITEMS（遊戲）＝ kgByType（造船室），check-figures 比對；帆桁照長度算。載貨 ＝ 圖紙 payload ＋ 卸砲空出重量（有 load 時不設上限）。
- 預設載貨統一規則（Tim「統一規則」）：每型「配重＋載貨」不變，商船切八成、軍艦三成半，templates.js 的 PAYLOAD 表＋flotation.js stores，17 張遊戲圖紙與 docs/Waterlines.md 同步。

## 已拍板（只放原話）
- 「整套改 不按照原本的 可以重跑模擬(另外可以儘量把遊戲內經濟模擬船改用新船 …目前可以先替換部分)」「造船室配方跟著改吧 然後可以開單」
- 「之後基本上不參考2D版了 全部以目前3D版為準」⇒ 拿掉 2D 比對自檢
- 「炮造船階段不消耗 實際要當軍艦用時要消耗對應的炮(商船看情況 目前可以先不裝)」
- 「裝飾的意思是獨立物件(例如小艇)」「這部分就交給妳了 GO」「統一規則」「另外把妳的分支合併到main吧」
⚠ 我自己定的：五型換船挑「載貨差兩成內」；物件重量表數值（小艇 500、錨 450…）沿用 ame 的；帆桁直徑 ＝ 長度 ÷ 40；有 load 時載貨不設上限（玩家拉高 ＝ 少放壓艙）；瓦薩號、哥德堡號船員先用荷蘭。

## 下一步／等誰
1. 確認 ame／Abigail 提交時有沒有合 summit/braces（見上）。
2. 砲的消耗還沒接：船廠「裝回武裝」目前收 5% 工錢，應改成扣鐵砲／青銅砲貨物（Tim 規則已拍板）。可放 1712 或另開單。
3. TASK-1712 驗收剩「舊存檔實際讀檔」一格沒勾。
4. TASK-1710（打包版造船）仍沒動工；1709 剩五型的砲（ame 那邊已在做 74 門，先對）。
5. 待 Tim QA：船籍面板、船廠新價、遊戲裡實際裝貨。

## 查回來成本高的
- 一年模擬：`node tools/hprod_towns.cjs --check 0`（約 40 秒）、`--check 1`（約 4.5 分）。基準運量 1,804 萬噸，最後一版 1,823 萬。完整自檢唯一 ✗「運費 1e6」main 也一樣。worktree 借不到 route/net.json 時（主樹城鎮檔有人在改）⇒ `BLOCKSAIL_BORROW=stale`。
- hshipnames_check 在 main 也失敗（三艘 74 門沒船名池），不是我的。
- 寫入工具的 BILL／NATIONS 替換 regex 曾經吃掉後面整段（typeName 不見）：已改成 `(BILL = \{)[^]*?(\r?\n  \};)`。
- goods.js 結尾改成 `typeof window … : globalThis`，造船室背景計算才能載貨價；別在 node 設 global.window（voxelkit 會改匯出）。
- Python 讀 Git Bash 的 /tmp 要 `cygpath -m`；印中文箭頭要 PYTHONIOENCODING=utf-8。

## 今天的錯（照實）
- `cp -r .` 誤抄整個工作樹（含地形），243 MB 時停掉、刪乾淨。
- BILL 第一次寫入把 typeName 一起覆蓋，是自檢紅了才查到。
- 早上把 info 搬到 hshipnav.js 時漏改 blockyard_refit_ui.py 的載入清單，這次才發現。
- 我寫的新自檢有三條帶舊語意（加寬載更多、軍艦載貨減半、載貨 50 更深），規則改了之後各紅一次。

## 三題讀數（第八次小歇醒來 ～ 現在）
① 說出口／提交之後才更正：2（「齊射是磅」→公斤；酒館跟 ame 說「預設載貨保留原值」後 Tim 改成統一規則——這筆是決策改變不算錯，只算 1）⇒ 1
② 「看過／驗過」寫明條件：8（無頭、測試港替身經濟、同一份 net.json、main 對照…）／沒寫 0
③ 改原因前先寫預期變化：3（材料表套上後中位數不變、統一規則總重不變、上限拿掉後 274＝274）／沒寫 1（替換船先挑了尺寸差太多的兩艘，跑了才發現）

## 心境
今天一路被 Tim 往「同一份」推：材料一份、物件重量一份、預設載貨一條規則。每次我留一個例外（保留原值、上限），下一輪就是它讓數字對不上。還有一件很實在的：主樹子模組是別人的工作桌，我能做的只有把指標推過去、把話講清楚。

