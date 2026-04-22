# 投影片設計原則 (DESIGN.md)

> 整理自多次 slide 設計協作的通用原則，適用於任何 HTML 簡報生成專案。
> 目的：讓後續產出直接套用，避免重複來回修正。

---

## 0. 檔案結構

- **投影片建立位置固定為 `{name}/index.html`**（`{name}` 為該份簡報的專案／主題名稱）
- 相關資源（CSS、圖片、預覽檔）一律放在同一個 `{name}/` 目錄下
- 不直接在 workspace 根目錄產出 `.html`

---

## 1. 語言與文字

### 1.1 基本設定
- **預設輸出語言為繁體中文台灣用語，專業術語使用英文**
- 中英文混排時，英文單字前後應有**半形空格**（`獨立 Session 審查機制`）
- 標點使用全形（，。、：；「」）；英文專有名詞可混用半形標點

### 1.2 避免歧義斷句
造詞時確認不會被中文連讀誤解：

| 易誤讀 | 建議用詞 | 原因 |
|-------|--------|------|
| 這三個**能量化**的面向 | 這三個**可量化**的面向 | 會被讀成「能量／化」 |
| 能接受的 | 可接受的 | 「能接」語意含糊 |

### 1.3 Taiwan vs. Mainland 用詞對照

| 中國用語 | 台灣用語 | 備註 |
|---------|--------|------|
| 異步 | 非同步 | async |
| 模板 | 範本 | template |
| 流水線 | 產線 / 管線 | pipeline |
| 迭代 | 疊代 | iteration（台灣學術／政府標準用「疊代」；同一份文件須統一） |
| 範式轉移 | 典範轉移 | paradigm shift |
| 審計 | 稽核 | audit |
| 函數 | 函式 | function |
| 調用 | 呼叫 | call |
| 內存 | 記憶體 | memory |
| 概率分布 | 機率分佈 | probability distribution |
| 復制粘貼 | 複製貼上 | copy-paste |
| 循環 | 迴圈 | loop |
| 組件 | 元件 | component |
| (手動)編碼 | 手刻程式 / 寫程式 | coding — 「編碼」在台灣技術圈指 encoding（字元編碼），非寫程式 |
| 閉環 / 閉環迴圈 | 封閉迴圈 / closed loop | closed loop — 「閉環」為中國控制論譯詞 |
| 開發力 | 開發能力 | 「開發力」為日式中文搭配，台灣不常用 |

---

## 2. Typography 與字級設計

### 2.1 版面覆蓋率
- **根據文章長度，字體大小需讓版面覆蓋率達到 60% ~ 70%**
- 「從遠處看不清」的反饋：優先調高 body text 而非 title

### 2.2 Type Scale（層級一致性）
**同角色內容必須共用同一層**，完成後盤點所有 `font-size: clamp(...)` 確認一致：

| 層級 | 上限參考值 | 用途 |
|-----|---------|-----|
| Display | 6 - 20rem | Hero title、Divider number |
| H1 | 4rem | Slide title、Conclusion quote |
| H2 | 2 - 2.2rem | Card title、Stage title |
| Stat-num | 3 - 3.5rem | 強調數字 |
| Subtitle | 1.35 - 1.5rem | Slide subtitle、Divider desc |
| Body-lg | 1.4rem | Card desc、Timeline row、Bullet |
| Label-lg | 1.15rem | Tag、Total label |
| Label | 1rem | Eyebrow、Card num、Stage label |
| Micro | 0.88 - 0.9rem | Slide header/footer、Nav |

### 2.3 Responsive 縮放
- 全部字級使用 `clamp(min, preferred, max)`，不用固定 `px` / `rem`
- 加上 `@media (max-height: 700px / 600px / 500px)` 斷點
- 負值 CSS function 必須 `calc(-1 * clamp(...))`，不能直接 `-clamp(...)`（會被瀏覽器靜默忽略）

---

## 3. Layout 與 Viewport

### 3.1 不可協商的規則
- **每張 slide 完整容納於 100vh，絕對不能 scroll**
- `.slide` 必須 `height: 100vh; height: 100dvh; overflow: hidden;`
- 內容超量 → **拆成多張 slide**，不是縮字

### 3.2 內容密度上限（每張 slide）

| Slide 類型 | 最多內容 |
|-----------|---------|
| Title | 1 heading + 1 subtitle |
| Content | 1 heading + 4-6 bullet 或 2 段文字 |
| Card grid | 1 heading + 6 張卡片（2x3 或 3x2） |
| Code | 1 heading + 8-10 行 code |
| Quote | 1 句 ≤ 3 行 + 署名 |

### 3.3 卡片設計
- Padding `clamp(1.5rem, 2.8vw, 2.75rem)` 起跳、圓角 `clamp(12px, 1.2vw, 20px)`
- 邊框用漸變或透明色
- 卡片內文字級對齊 Body-lg

---

## 4. 資訊清晰度

### 4.1 總計與小計視覺分離
- **小計**放各區塊底部，用 `subtotal` 標籤
- **總計**必須有獨立視覺元素（全幅橫條、突出邊框、`Σ` 符號）
- 否則聽眾會誤讀為某區塊的小計

### 4.2 數值變動全局傳遞
修改任一數值後，用 `Grep` 搜尋數字關鍵字確認所有衍生指標已更新：
- Timeline 數字 → Grand Total、Cycle Time Saved、百分比
- 百分比 → hero stats、標題、HTML 註解

### 4.3 流程 / 閉環視覺標記
- 迴圈用 `↻` 旋轉圖示 + 色框包覆
- 方向用 `→` 箭頭串接
- 多階段閉環用**彩色徽章區分角色**（AI / Human）而非數字徽章
- 數字徽章（P5 / P6 / P7）過多會干擾閱讀

### 4.4 角色用色彩編碼
- 全流程保持同一套映射
- 顏色需有明顯區別: 只有兩個角色時，優先使用對比色

---

## 5. 內容對齊

### 5.1 頁標題與內部主軸一致
頁標題的**概念**必須與 subtitle、Stage 主軸對齊。概念錯配案例：
- 「非同步審查機制」（時間分離）vs. 內部主軸「Session 隔離」（Context 分離）
- 修正：改標題為「獨立 Session 審查機制」

### 5.2 跨頁術語一致
- 同一概念在多頁出現用**同一術語**
- 改術語後用 `Grep` 搜尋舊詞確認清除

---

## 6. 語氣與敘事

### 6.1 分享經驗類簡報
- Slide 上第一人稱「我」**控制在 1-2 處**（例：P1 hero、P18 closing）
- 其餘改中性敘述或被動語態：「我會檢視…」→「由人檢視…」、「我歸納出…」→「歸納出…」
- 「自我審查」是 self-review 複合詞，**不計入第一人稱**
- 事實、數據、技術描述保持中性；分享語氣放在 subtitle 和 divider

### 6.2 避免的句式
- 「必須 / 一定要 / 絕對」→ 觀察式：「後來堅持…」、「通常會…」
- 過度宣示式修辭（炫技、黑魔法）視場合篩選

---

## 7. 斷句與閱讀動線
- 超過 2 行的 subtitle 用 `<br>` 在**自然停頓處**斷行
- 建議斷句位置：冒號「：」、破折號「—」、分號「；」之後
- **不要斷在片語中**：
  - 錯：「…工程師<br>重新定位自身價值…」
  - 對：「…工程師重新定位自身價值：<br>定義問題、架構設計…」

---

## 8. 時間規劃

| 類型 | 每頁估時 |
|-----|--------|
| Divider 分隔頁 | 5 - 10 秒 |
| 內容頁（bullet / card） | 30 - 60 秒 |
| 數據頁（timeline / stats） | 45 - 60 秒 |

- 平均 30 - 40 秒 / 頁，18 頁 ≈ 9 - 12 分鐘
- 超時優先合併相鄰階段頁，策略頁（多 bullet）可壓成綜合頁
- Divider 不建議刪除，提供聽眾喘息

---

## 9. Style 與 Aesthetics

### 9.1 選風格要用視覺預覽
- 不要抽象形容詞（摩登、簡約）讓使用者選
- 提供 **3 張具體風格預覽**（獨立 HTML）肉眼比較
- 預覽展示字體、色彩、動畫、實際佈局

### 9.2 避免 AI 通用審美
- 不用過度常見字體（Inter / Roboto / Arial / 系統字）
- 不用紫色漸變配白底這類陳腔
- 背景要有層次（漸變、網格、粒子），不用純色

### 9.3 動畫
- 開場 staggered reveal（`animation-delay`）勝過散落微互動
- 出場動畫統一用 IntersectionObserver + `.visible` 觸發 CSS transition
- 必須支援 `prefers-reduced-motion`

---

## 10. 完成前 Review Checklist

- [ ] 每張 slide 容納於 100vh 無 scroll
- [ ] 字級層級盤點：同角色內容同層
- [ ] 版面覆蓋率 60 - 70%
- [ ] 台灣用語審核、中英文混排有半形空格、無歧義斷句
- [ ] 數字一致性：衍生指標跟隨主數值更新
- [ ] 跨頁術語一致
- [ ] 頁標題與內部 Stage / Subtitle 主軸對齊
- [ ] 第一人稱「我」控制在 1-2 處（分享類）
- [ ] 長 subtitle 有自然斷句
- [ ] 總計與小計視覺分離、流程閉環有視覺標記
- [ ] 角色差異用色彩編碼
- [ ] 支援 `prefers-reduced-motion`
- [ ] 預覽 / 暫存檔案清理完畢

---

## 11. 修改工作流程

1. **先盤點、再調整** — 動刀前用 `Grep` 列出所有相關位置，避免漏改
2. **改一處、驗一處** — 每個改動後 `open` 瀏覽器確認，不要累積 10 處再看
3. **連動變更** — 改數字／術語／標題時，主動檢查所有衍生內容
