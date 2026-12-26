# Lumen Lens 寶石透鏡 — 開發交接文件 (CLAUDE.md)

> 給未來 session：這是**目前實作狀態**的交接。原始提案在 `Lumen_Lens_Vibe提案表.md`（不要改，當願景參考）。
> 前作（架構複用來源）：`C:\Users\yu2_7\Downloads\isekai_gemcraft_claude\`（v1=切割幾何；本作 v2=內部結構與光學現象）。
> 本檔是總表，標本交接檔在 `docs/handoff/`，開工流程見第 7 節。

---

## 0. 一句話

黑底寶石光學現象觀察台：切片放光桌上透光看，拖曳旋轉/傾斜，彩虹瑪瑙傾到對的角度才出彩虹；達碧茲與星光藍寶另有暗室場景（投影、連體星）。單一 `index.html`，Three.js r128 CDN，全程序化零外部資產。

### 0.1 為什麼是 shader 模擬，不是「騙眼睛」（2026-07-17，【人類決】）

內部結構沒有對應的立體 mesh，是像素級算出來的——這是效能取捨，不是要唬弄誰。寶石不像機械零件能 3D 印出來練手感，真要學等比例的內部光學現象，得買研磨機或真的達碧茲標本、架顯微鏡，鑑定師課程又貴又要熬年資（30–40 歲才有機會拿到證照，還要英文好）。這筆錢跟時間拿來在 20 幾歲用 vibe coding 探索興趣，門檻低很多。**程序化 shader 逼近物理公式，是在「印不出寶石」這個現實限制下最接近的替代方案，不是取巧**——這決定了整個專案的技術路線，別因為外部質疑就懷疑這個方向。

## 1. 怎麼跑 / 怎麼驗

- **跑**：雙擊 `index.html`（需連網載 Three.js CDN）。
- **Claude Code 自動驗證**：`.claude/launch.json` 有 `lumenlens`（python http.server, port 8737）→ preview 工具開 `http://localhost:8737`。
  - **Browser pane 若 hidden（截圖逾時、rAF 停擺）**：改用 headless Chrome 截圖（批次腳本模板在 session scratchpad `shoot.ps1`，要點：每張獨立 `--user-data-dir`、45s 逾時 kill、**`--virtual-time-budget=1500` 別調高**——SwiftShader 下 rAF 會連跑 budget÷16ms 幀，iris shader 最慢，5000 會爆 45s；`#maxframes=N` 停 rAF 的方案不可行，headless compositor 會把停掉的 canvas 變黑）。逾時是隨機的，重試即可。
  - **數值驗證**：`#debug` 下有 `window.__ll`（renderer/scene/state/sliceMats + `probe([[x,y],..])` 同步 render+readPixels），Browser pane 隱藏也能用，比截圖快，適合「哪個 mesh 沒畫/顏色對不對」。
  - 蛋面驗證見 `docs/handoff/dome-shared.md`。
- **狀態直達 URL**（hash 參數，自動驗證核心）：
  `#debug&slice=iris&tilt=25&spin=40&backlight=1.2&zoom=1.1`
  - `debug`＝左上 fps overlay＋每 5 秒 console `[fps]`；`shot`＝隱藏全部 UI（宣傳截圖/錄屏）；`auto`＝傾角自動正弦掃＋緩慢自旋（錄屏用）
- 手機版：preview mobile preset（375×812）模擬。

### 1.1 視覺批改流程（2026-12-26 起，**優先於各 handoff 檔的「不截圖」舊規則**）

**用戶只選圖，不負責解釋哪裡不對。** 舊流程「用戶寫批改 → AI 猜 → 又不對」太燒 token，停用。

1. **AI 先自己看圖**：雲端 session 用 headless Chromium 截圖，**真的打開圖看**，不能只報 `probe()` 數字。數值過關不等於好看（瑪瑙 v4 數值全過，畫面仍像塑膠玩具）。
2. 掛私人 repo `lumen_lens_refs`，跟錨點照並排看，先自問三題：像不像石頭（還是塑膠／貼紙）？透不透？一眼最假的是哪裡？自己改到過得去才交件。
3. **每次交三個方向明顯不同的版本，並排成一張圖**，標 1／2／3，每張一句話說差在哪。不要三張只差一點點。
4. 用戶只回「1」「2」「3」或「都不要」。**不追問原因**；「都不要」＝自己換方向再出三張，連兩次都不要就停，回報卡在哪。
5. 選定後才整理程式、更新 handoff。沒選的版本不留在程式裡。

- `probe()` 用途：防破圖、確認其他標本沒被動到。不當作好不好看的依據。
- 用戶電腦弱：**本機 session 不截圖、不跑 headless**，視覺工作一律在雲端做。
- 三張圖存 session 暫存區直接傳給用戶，不進本公開 repo。

**這套流程實際有效的作法**（2026-12-26 達碧茲、星光各一輪就過）：
- 截圖：Playwright 開 `index.html#debug&shot&maxframes=4&slice=…`，cdnjs 攔截改餵本機 `three@0.128.0`（`npm pack`），`__ll.frame()` 後 `canvas.toDataURL()` 取圖；一張約 2–3 秒。蛋面在雲端也截得出來，不必走舊的隱藏分頁作法。
- **會動的東西要整圈看**：自旋 8 個角度 × 至少 2 種傾斜排成一張。只看正面會漏（連體星星心埋進接縫、光柱跟落點脫開，都是用戶轉出來的）。
- 用戶貼截圖回報時，先用**她畫面上的滑桿數值**重現再修。
- 每次改完，其他標本跟改前逐像素比對。標本代號以 `SLICES` 的 id 為準：`trapiche`／`star`／`alex`／`liddicoatite`／`iris`；**打錯會默默退回達碧茲＝白測**（踩過）。
- 讓石頭變真的三件事：暗背景、深淺不均（扇區／雲霧／細絲）、小而利的反光。綠、藍別調亮，tonemap 會洗成牙膏色。

## 2. 架構決策（別推翻）

- **拖曳轉切片，不是 OrbitControls**【人類決】：相機固定微俯視（`CAM_BASE=(0,-0.75,3.25)`），水平拖=自旋、垂直拖=傾斜（clamp ±40°）、pinch/滾輪=縮放（0.6–1.8）。目標值+lerp 慣性（鬆手彩虹滑一小段，是 Iris 體感的一部分）。
- **全部光都是 shader uniform，場景零 THREE.Light**：背光=`uBacklight` 同時餵光桌/切片/光暈三材質。
- **切片外形不建 mesh**：單一 2.2×2.2 quad，fragment 內 `shapeSD()` SDF 裁形＋磨邊亮線。光桌模式 draw call 恆定 3（光桌/切片/光暈）；暗室場景例外（蛋面＋背景，光柱另疊 41–56 層霧）。
- **一份 GLSL 模板 + defines 編三份材質**（`SLICE_TRAPICHE`/`SLICE_LIDDI`/`SLICE_IRIS`），啟動 `precompile()` 全編譯，切換零卡頓。不用 uniform 動態分支。
- **視角相關性**：JS 每幀把切片 quaternion 逆轉成 `uInvRot`（mat3），fragment 把 viewDir 轉進切片局部空間。物理項用真 viewDir，藝術調校用純量 `uTilt`。
- **嵌入式視口坑（踩過）**：Browser pane / in-app WebView 載入瞬間 `innerWidth=0` 且之後不發 resize → `animate()` 每幀比對視口尺寸，變了呼叫 `onResize()`（`onResize` 對 0 尺寸直接 return）。
- **渲染順序三連坑（都踩過，2026-07）**：
  1. `precompile()` 換材質編譯後**必須還原**當前選片材質，否則永遠畫最後一份（症狀：選什麼都是 iris）。
  2. 光暈材質**刻意 `transparent:false`**：transparent 會進透明 pass 畫在所有不透明物之後，把切片洗白；不透明 pass 的 additive 才吃 renderOrder（table 0 → glow 1 → slice 2，painter's order）。
  3. 光桌/發光類 shader 的尾巴要壓到線性 <0.01：tonemap+gamma 會把 0.03 放大成 52/255 的整螢幕灰霧。發光 quad 的 dither 用乘法（`a*=1+n`）不用加法，否則 quad 邊界在黑底上浮出灰框。

## 3. Iris 繞射彩虹（本作技術核心）

→ `docs/handoff/iris.md`

## 4. 程式地圖（index.html 內用 [SEC:xxx] 註解區段劃界，Grep 定位）

| 想改什麼 | 找這個 |
|---|---|
| hash 參數/驗證旗標 | `[SEC:HASH]` |
| 中英雙語 | `[SEC:I18N]`（`UI_LANG`/`tx()`/`I18N_STATIC`/`applyStaticLang`；**加新 UI 文字一律走這套**） |
| 標本資料/滑桿定義（加新切片改這） | `[SEC:SLICES]` `SLICES` 陣列 |
| 切片/光桌/光暈 shader | `[SEC:GLSL]`（`FRAG`/`TABLE_FRAG`/`GLOW_FRAG`；切片外形=各 define 的 `shapeSD`） |
| 場景/材質建立 | `[SEC:SCENE]`（`sliceMats`/`precompile`） |
| 互動手感 | `[SEC:INPUT]`（pointer events，pinch）＋`[SEC:STATE]`（clamp 範圍） |
| 面板/標本卡/切換 | `[SEC:UI]`（全部由 SLICES 驅動：`setSlice`/`buildSliders`/`renderSpecimen`） |
| 玻璃降級 | `[SEC:GLASS]`（supports 偵測→fps 哨兵自動→手動 toggle，localStorage `lumenlens.glass`） |
| fps 哨兵/debug HUD | `[SEC:FPS]`（<45fps 連續 3 秒：先關玻璃、再降 pixelRatio 1.5） |
| 光暈染 UI 的顏色 | `[SEC:GLOWCOLOR]`（Iris 傾斜時 JS 端 `spectralJS` 跟 shader 同步光譜色） |
| P1/P2 擴充 | `[SEC:MODES]`（P1 星石=註冊新模式；P2=獨立 `octahedron.html`） |
| 暗室場景（投影／連體星／背景／鏡頭） | `[SEC:PROJ]`（`projFrame` 每幀切換；`state.proj` 達碧茲、`state.starView` 星光；標本卡按鈕＝`buildProjRow`；hash 都用 `proj=`） |
| 暗室版石頭上色 | `[SEC:GLSL]` 內 `PROJ_STONE`（達碧茲）／`STAR_PRO`（星光）；加 `LIGHTBOX`＝光桌亮度版 |
| 蛋面通用（DOME/色散/前光/法線雙軌制…） | → `docs/handoff/dome-shared.md` |
| 標本專屬 shader/滑桿 | → `docs/handoff/{trapiche,star,alex,liddi,iris}.md` |
| 主迴圈/姿態/uniform 更新 | `[SEC:LOOP]` |
| CSS：玻璃/LOGO/手機版 | `[SEC:CSS-GLASS]`/`[SEC:CSS-LOGO]`（LOGO SLOT 註解=可替換插槽）/`[SEC:CSS-MOBILE]` |

## 5. 狀態（隨開發更新）

- M0–M5 完成並截圖驗證（2026-07-16）：場景/互動/三切片 shader/Iris 繞射彩虹（tilt −25° 光譜弧帶成立，符合「掃過」機制；相機基礎俯角 ≈12.6°，正傾 ~+13° 附近是彩虹死區、負傾出彩快——物理性質，不是 bug）
- M6 UI/i18n 實作完成（`#lang=en` 驗證 hash 可用）
- M7 直向自動退鏡頭（`_fitK`）已加；fps 哨兵/no-glass 降級已實作（`#debug` 下不自動降級）
- M8：README/LICENSE/.gitignore 已建；OG 文案是【人類決】佔位；已上 GitHub Pages：https://penny-yu10013.github.io/Lumen_Lens_Vibe/ （推 main 即自動部署）
- **錨點照第一輪調參已做**（2026-07-16，用戶已丟 21 張參考圖進 `參考圖\` 含【參照】筆記）：各標本錨點清單在對應 handoff 檔。**第二輪等用戶看成品後截圖標註再收斂**
- 星石×4、GIA×4 參考圖已在 `參考圖\`（P1/P2 開工直接用）
- 各標本（細節見 `docs/handoff/` 同名檔）：
  - 達碧茲 trapiche：**v7.1 已上線、用戶驗收通過**（光桌／絨布／布幕／光柱四景，炭筆毛邊）；光柱真機 fps 未驗
  - 星光藍寶 star：**v6 已上線、用戶驗收通過**（光桌／單星／雙星／三星／投影五景，深寶藍重做，石頭本體連體）；真機 fps 未驗
  - 亞歷 alex：v5.2 已推；**石頭質感還是舊的**，跟達碧茲、星光擺一起落差大，可比照升級（頭燈根除是用戶決定，別加鏡面點）
  - 蛋面通用 dome-shared：v5.1 已推；真機基準在檔內
  - 李迪 liddicoatite：P0 薄切片已推，質感是舊的；下一步厚牆＋質感升級
  - 瑪瑙 iris：**v5 已上線**（用戶 2026-12-26 自己併入：背光衰減、清乳紋帶、彩虹沿帶）；還沒跟錨點照正式對過，待用戶看線上版
- M9b 瑪瑙厚牆已做（現為 v5）；M9c 後處理/M9d 萬花筒未做（萬花筒緩議）。
- 【人類決】Logo：用戶滿意現有 placeholder 方向，**將自繪正式視覺**，現在不動
- 【懸置】Logo 正式視覺（CSS placeholder 在跑）；OG 文案（README/index.html 有插槽註解）

## 6. 用戶背景備忘

- 程式小白，但寶石礦物學/金工/Rhino 底子，3D 幾何講得通；寶石學術語當同行講。
- Vibe 工作法：Code 全包並自動驗證；給選項 A/B/C 不要開放式問題；繁中、結論先講。
- 用戶自己推送用 GitHub Desktop GUI（不走 git CLI）；雲端 session 由 AI 開分支推，**用戶說「上線」才併 main**；部署 GitHub Pages 純靜態。
- 視覺類決策（鏡頭/構圖）永遠先問；用戶的參考圖是正式答案。

## 7. 開工流程與順序

**雲端 session**：`參考圖/`、完稿標準、科研報告、討論稿都 gitignore，不在本 repo → 在私人 repo `Penny-Yu10013/lumen_lens_refs`，開工先 `add_repo` 掛上再 clone（內容同本機檔名；含第三方圖片，**絕不可複製進本公開 repo**）。

1. 先讀本檔 → 2. 再讀當前標本的 `docs/handoff/xxx.md` → 3. 蛋面工作另讀 `dome-shared.md` → 4. 光學標本開工前讀完稿標準。**完稿標準已立**：`完稿標準_光學標本.md`（gitignore 僅本機）＝後續光學標本案例（李迪蛋面/M9b 瑪瑙/P1 星光）的施工與驗收規範，開工先讀。

陣容定位：達碧茲（生長結構）/星光（asterism）/李迪（色帶）/瑪瑙（繞射）/亞歷（chatoyancy+變色）＝五現象零重複。開發順序：達碧茲→星石→亞歷→李迪→瑪瑙。達碧茲、星光已完成新質感；**下一批＝亞歷、李迪、瑪瑙的質感升級**（順序問用戶）→ P2 八面體（獨立 `octahedron.html`）。
