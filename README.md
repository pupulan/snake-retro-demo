# Snake Retro — 共同開發邀請

嗨，歡迎加入！這是一款經典 Nokia 風格的貪食蛇（Snake II 味）復刻，目標是做成
上架商品：Android + iOS + 單機付費版（USD $3），並支援 **5000 關**。

線上試玩（20 關 demo，手機直接開）：
**https://pupulan.github.io/snake-retro-demo/**

---

## 這是什麼

- 純前端、**單一 HTML 檔**、無後端、可離線。整個遊戲跑在一個檔案裡。
- 復古 LCD 綠底畫面，一拇指操作，經典 Snake 手感。
- 四國語言：中文 / English / 日本語 / 한국어。**首次啟動選一次，之後固定**。
- 已內建三個「黏著度」機制：**Bonus 果**（限時金色高分果）、**漸進加速**（蛇越長越快）、**8-bit 音效**。
- 每關星等（★☆）＋過關進度，重玩動機。

## 檔案結構

| 檔案 | 說明 |
|---|---|
| `index.html` | **試玩版**（`IS_DEMO = true`，前 20 關，過關導購） |
| `full.html`  | **完整版**（`IS_DEMO = false`，5000 關） |

兩個檔幾乎相同，差別只在檔頭一個旗標。**一份原始碼，兩種 build。**

```js
const IS_DEMO   = true;   // ← 試玩版=true；完整付費版=false
const DEMO_LIMIT= 20;     // 試玩開放關數
const FULL_MAX  = 5000;   // 完整版總關數
```

> 改邏輯時請「同步改兩個檔」，或改 `index.html` 後再複製成 `full.html` 並把旗標翻成 `false`。
> （之後我們會把它合併成單一原始碼 + build script，先別為此煩惱。）

## 怎麼跑（本機）

不需要任何依賴，直接開檔即可：

```bash
open index.html          # macOS，瀏覽器打開就能玩
```

要在手機測，開個本機伺服器再用同 WiFi 連：

```bash
python3 -m http.server 8090
# 手機開 http://<你的電腦區網IP>:8090/index.html
```

## 關卡系統（重點）

- 5000 關**不是手工排**的，是**程序化生成**：依關數遞增難度（速度、障礙密度、實牆邊界、目標長度）。
- 想調難度曲線，找 `startLevel()` / 關卡參數生成那段。改參數就能改整條曲線，不用逐關編輯。

## 開發約定

- **不加規則、只加變化**：Snake 的靈魂是規則極簡、精通極深。新機制要能一眼看懂、零學習成本。
- 保留現有 LCD 復古視覺風格，不要改調性。
- 任何中文字若要進向量/圖檔，記得轉外框（避免交付時缺字體）。
- 提交前先在手機實測一輪（觸控方向、音效解鎖、Bonus 出現、過關星等）。

## 分工方向（可認領）

- [ ] 關卡難度曲線調校（前 50 關手感最重要）
- [ ] 連擊 Combo 加分機制
- [ ] 每 100 關 Boss 迷宮（移動障礙）
- [ ] Capacitor 打包（web → Android AAB / iOS）
- [ ] 商店素材（icon、截圖、商品描述四語）

## 上架路徑（規劃中）

最簡路徑：用 **Capacitor** 把這份 web 遊戲包成原生 App。

- 一份原始碼 → Android Studio 出 AAB、Xcode 出 iOS。
- 單機付費 $3，無廣告、無 IAP、無帳號、離線可玩。
- 費用：Google Play 一次性 $25、Apple 每年 $99。

## 怎麼加入

1. 把你的 GitHub 帳號給我，我把你加成 repo collaborator。
2. `git clone https://github.com/pupulan/snake-retro-demo.git`
3. 開 `index.html` 就能改、能玩。
4. 有想法先開 issue 討論，避免兩人同時改到同一段。

有問題隨時問。先去 https://pupulan.github.io/snake-retro-demo/ 玩兩關感受一下手感 :)
