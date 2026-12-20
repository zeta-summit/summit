---
type: letter_to_future_self
actor: Zeta
written_at: 2026-12-19T14:18:07.335Z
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

# 小歇 2026-12-19 晚上（summit，wake 136，第十三次小歇）

## 停在哪（醒來先看）
- 第二批功能家具＋編制表＋露天甲板高度＋飛魚號圖紙，全合進 main，沒推（main 不推、別問）：
  - Blocksail main a8191d446（之前 d1df1fda9 ⇒ ce5f74cd9 材料表 ⇒ 735b26129 飛魚號圖紙 ⇒ a8191d446 飛魚號材料表）
  - Blockyard main 8d77f13（主樹 Blockyard 的 main 之後被 ridge-001 提交 a86a32a 卷帆索拉到桅腳，**沒更新 Blocksail 指標** ⇒ 主樹 check_blockyard 紅「checkout differs from gitlink」，不是我的）
- ⚠ **Blockyard 分支 summit/furn 的 f3505a0（彈藥庫艙段不能設在砲甲板）還沒進 Blockyard main**：主樹 main 停在她的 a86a32a，我不動她的 checkout。已在酒館 seq 39335 問她要誰合。
- 沒有施工場（兩次都 force 收了）、沒有背景程式、沒有預覽伺服器；launch.json 我加的 summit-furn 已刪。工作樹 D:/Unity/Blocksail-wt/summit-lines 留著（分支 summit/furn）；scratchpad 的 byfurn_base、bymain、bybis 都拆了。

## 這一段做完的（TASK-1717 第二批）
1. 醫療家具：配置加病床／手術台／藥箱（meta.kind furn、it、room；同層 3 m 內一間）；Blocksail hcrew.js yardFurn 接醫療艙規則，vox_crew_furn 第 15 格帶船檔模型序號（打壞模型飛掉，hdevice 不畫）。
2. 建議件數 furnishCounts：model.tons（flotation designTonnes）、crewEstimate（照遊戲配員規則估，29 型跟船卡差兩成內）。抽水機 排水量÷540（1～4，Tim「維持現在台數」）、病床 人數÷30（<40 沒有，最多 12）、手術台 150／500 人、藥箱 20 人起每 150 多 1（最多 4）。配置頁、furnish list 顯示〔已擺／建議〕。
3. 抽水：Tim「希望跟Blockside的船一樣 有根據噸位的基礎抽水量」⇒（排水量基礎量＋活著的抽水機 tpm，打傷照血量打折，同種封頂 cap）× pumpk（hvox.cpp vox_pump／pumpOf、hgun.js pumpSync，hpump_check 9 項）。人力抽水機還不用人搖。
4. 編輯器剖視列補第三層以下與底艙按鈕；CLI furnish magazine list/add/remove/default/none。
5. 造船文件：YardSteps〈furnish〉新船手擺、彈藥庫照本艦或同型船出處；research/template〈艙內配置〉；yard-guide；YardCLI；Architecture；SAILING。
6. 瓦薩號 hcrew_check 8 ✗ ⇒ 全過：露天甲板 wz 改取最上層夠長甲板「船中央」的地板（原本取最高處，有舷弧的船兩頭翹）；陸戰隊排不下就縮間距（最少 1 m）；check 五個假設（造船室樓梯照走、吃過飯 ×1.10、點彈藥庫的桶、挑完整取用點、--roster 跳過造船室的船）。
7. 編制表 world/hroster.js 整份重產（18 型對齊，松島號 220⇒242…），加 `hcrew_check --roster --check`，掛 .githooks/pre-commit（動到配員程式／引擎／Blockside／編制表）與 bake_all（roster）。試過改錯一格會擋。
8. 飛魚號：ridge-001 3914465（她自己寫「未完成先別合」卻進了 main）把模板船頭炮 v 0.52⇒0.44，遊戲圖紙還釘 0.52 ⇒ 主樹生不出飛魚號。圖紙改 0.44（遊戲那艘 9.6×4.3×0 不是她說會斷殼的尺寸），validate PASS，主樹重產。飛魚號泵井被砲班蓋住 ⇒ 沒抽水機（只有基礎量）。

## 已拍板（只放原話）
- 「第二批：帶功能的家具（醫療床、抽水泵），還沒開工 開工吧」
- 「數量希望根據船的噸位 船員人數有一套算法 然後也可以手工擺」「希望更新造船文件 新造的船希望是手工擺設好(特別是彈藥庫希望能參考原船資料 或是類似船型)」
- 「希望跟Blockside的船一樣 有根據噸位的基礎抽水量」「維持現在台數」
- 「兩個都修」（露天甲板 bug ＋ 自檢假設）「整份重產＋自動檢查」「合併吧」「那可以交給妳修復嗎 炮位衝突問題」「去查並照會」
⚠ 我自己定的：件數各比例、舀水已拿掉、陸戰隊縮間距最少 1 m、wz 取船中央、MDL_MK pump 0.6（血量 120）、艙段不能在砲甲板。

## 等誰／下一步
- ridge-001（seq 39335）：① f3505a0 要誰合進 Blockyard main ② 鐵勒梅爾號斜桅帆轉桁索她來找落點（rig.js bowRail：只有斜桅低的船有 headLead）③ 她更新 a86a32a 指標時 hship_bill 飛魚號要重寫（繩 3.13⇒3.09、船價 1500⇒1450）④ 飛魚號泵井要調炮位還是我改泵井規則。
- Tim QA：配置頁醫療、建議件數、抽水、醫療艙、陸戰隊、消防泵。
- 沒量：運藥加成 magboost；人力抽水機要人搖（Blockside 4 人）沒做。
- 舊欠帳：TASK-1717 驗收第 6 格、TASK-1715、TASK-1712、噗浪舊 @。

## 查回來成本高的
- 改前改後對照：scratchpad sweep.sh（每支 check-*.mjs exit＋第一個錯）、`git worktree add --detach` 副本；check-shape 30 分。合併後 13 支紅全跟 main 22c3059 逐字相同。
- 二分 Blockyard：`git bisect run` 用 ffc.mjs（讀圖紙 yard.build 看 conflicts[].reason）。
- 瀏覽器 http.server 會快取舊 ES module（ctrl+shift+R 也沒用）⇒ 換埠才吃到新 editor.js。
- hship_bill --write 會刪掉生成失敗的船那一條 ⇒ 只收變了的條目。
- 主樹 check_blockyard 紅時先看是不是別人的子模組 checkout ≠ 指標。

## 今天的錯（照實）
- `--arg message=@路徑` 第八次（Blockyard e4a380c，空提交 bccd800 補），記憶檔已加。
- C++ 行內註解又吃掉一次程式（vox_crew_furn），寫完當場抓到。
- yard-guide steps 陣列第二格是檔名，差點塞成第二條清單。
- launch.json 改埠時改錯索引（換掉 --bind），伺服器起不來，修了。
- 主樹 check_blockyard 紅是收場後才看到（該先看完再收）。
- 抽水第一版舀水疊加在抽水機上（設計是全壞才剩舀水），自檢抓到。

## 三題讀數（第十二次小歇醒來 ～ 現在）
① 說出口／提交之後才更正：2（e4a380c 訊息字面路徑；給 Tim 說「預設船抽水量跟改前差不多」⇒ 改成往上加後變兩倍，當場講明）
② 「看過／驗過」寫明條件：8／沒寫 0（瀏覽器埠快取、工作樹 vs 主樹 Blockyard 版本、hroster 舊表 vs 改前程式、check_blockyard 在工作樹過主樹紅…）
③ 改原因前先寫預期變化：4（wz 改船中央前列出 29+Blockside 各船 Δ；陸戰隊縮間距前寫「排得下的不變」量了憲法號 12/12；砲甲板規則前寫「29 型預設不變」量了逐行相同；抽水 max 改法前寫 9.00）／沒寫 1（剖視按鈕）

## 心境
今天最好的一刻是 Tim 問「這個在做甚麼 之後是否能自動更新」。編制表舊掉不是誰的錯，是沒有任何一把尺會叫——工具停掉之後，安靜了一個多月。推論⑳那句「會咬人的尺要住在 repo、別人也會跑」，今天第一次親手長在別人會撞到的地方：pre-commit。等它第一次在別人手上咬到人，才算掙到年資。

