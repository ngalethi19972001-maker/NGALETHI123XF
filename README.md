# 覓食 MISHI — 今天吃什麼？北北基美食推薦與地圖

輸入口味、時段、飲食習慣、預算與城市，從 **100 家北北基真實店家**（台北 40、新北 37、基隆 23）的招牌菜中推薦今天吃什麼，告訴你**在哪裡買得到**（地址、價格、營業時間、網路評價），並在**互動式地圖**上直接看到位置。

## 功能特色（互動功能 5 項）

1. **附近美食推薦**：按下「推薦今天吃什麼」時先請求瀏覽器定位，用 Haversine 公式計算你到每家店的直線距離。**口味、用餐時段、預算、城市與飲食習慣為硬篩選**：早餐只給早餐店，午餐不會推薦只在晚上營業的芋圓或冰品；預算三區間（未滿 200 元／200–350 元（含）／超過 350 元，邊界 200 元與 350 元整都算中價位）都對得上實際店家價格。再依口味與距離計分。**不喜歡再按一次「推薦今天吃什麼」（或按結果卡上的「換一個推薦」），會依序換到符合條件清單中的下一家**，全部輪完才回到第一家，不會連續兩次拿到同一家；條件一改就重新開始。若只有一家符合，會如實說明換不了；若沒有完全符合的店家，會放寬條件並如實說明；拒絕定位時退回純條件推薦。
2. **店家搜尋與篩選**：依台北／新北／基隆分類、關鍵字搜尋、評價或價格排序。
3. **收藏店家**：點擊愛心收藏，狀態保存在瀏覽器，可用「收藏」頁籤只看自己的清單。
4. **互動式地圖**：Leaflet + Esri World Street Map 圖磚（標註 OSM），標記可點擊顯示店家資訊；地圖與店家清單連動，支援「定位我的位置」與「查看全部店家」。
5. **店家詳情視窗**：照片、招牌菜、地址、營業時間、評價，以及「在地圖上查看」與「開啟 Google 地圖」連結。

其他：響應式版面、手機選單、鍵盤 Esc 關閉、焦點樣式、減少動畫偏好、Toast 提示。

## 店家資料來源

全部為北北基真實店家，整理自下列公開資料（查詢時間：2026 年 12 月）：

| 來源 | 使用內容 |
|---|---|
| [米其林指南 2026 必比登推介](https://guide.michelin.com/tw/zh_TW) | 台北 37 家、新北 18 家名單、必比登標記 |
| [新北市觀光旅遊網](https://newtaipei.travel/zh-tw/diary/detail/3643) | 新北店家與招牌菜（2025 名單頁） |
| [食尚玩家：雙北必比登完整名單](https://supertaste.tvbs.com.tw/food/355946) | 新北店家地址、市場推薦 |
| [食尚玩家：基隆美食攻略](https://supertaste.tvbs.com.tw/special/347174) | 基隆店家、Google 評價、價格 |
| [愛食記](https://ifoodie.tw/)、[fonfood](https://www.fonfood.com/) | 地址、營業時間、均消、Google 分數 |
| [OpenStreetMap Nominatim](https://nominatim.openstreetmap.org/) | 部分店家地圖座標（其餘為路段或商圈近似值，見下方說明） |
| [Esri World Street Map](https://www.arcgis.com/home/item.html?id=8b3d38c0819547faa83f7b7aca80bd76) | 地圖圖磚（OSM 官方圖磚伺服器對一般網站會回傳 Access blocked；CARTO 免費圖磚現也已要求 API Key，故改用 Esri 公開圖磚，並保留 Esri 與 OSM 標註） |
| [Wikimedia Commons](https://commons.wikimedia.org/) | 與招牌菜對應的菜色照片，逐張標註作者、授權與來源，詳見 `photos.html` |
| [Unsplash](https://unsplash.com/) | 首屏餐桌照片 |

> **座標說明**：地圖座標以 OSM／Nominatim 查到的門牌為主；部分攤位、巷弄門牌或 OSM 未建檔的店家，以街道或商圈位置近似（例如基隆廟口各攤位、板橋雙十路與實踐路門市、敦化北路 155 巷），頁面上仍以真實地址與 Google 地圖連結為準。
>
> **資料時效**：營業時間與價格可能變動，出發前請以 Google 地圖或店家公告確認。菜色照片已換成與招牌菜對應的實際料理照片（取自 Wikimedia Commons，為菜色示意，非該店拍攝；部分為同類餐點或同店網路照片）；作者、授權與來源列在 `photos.html`。
>
> **座標補充**：光興腿庫 2026 年 11 月實訪已搬到新北市三重區仁愛街 124 號 1 樓（原光興街 223 號），頁面地址、營業時間與座標都已更新。

## 價位分級與價格說明（2026 年 12 月重新查證）

預算篩選只有三段，程式以 `price` 欄位（新台幣整數）判斷，`priceLabel` 開頭的數字與 `price` 落在同一段：

| 級別 | 按鈕文字 | 判斷條件 | 家數 | 分布 |
|---|---|---|---|---|
| 低價 | 未滿 200 元 | `price < 200` | 53 | 台北 19、新北 19、基隆 15 |
| 中價 | 200–350 元（含） | `200 <= price <= 350` | 24 | 台北 11、新北 9、基隆 4 |
| 高價 | 超過 350 元 | `price > 350` | 23 | 台北 10、新北 9、基隆 4 |

- 中價例子：林東芳牛肉麵 $330、ICE MONSTER $250、天下三絕 $290、拉麵公子 $320、屯京拉麵 $325、麵屋三郎 $300、肉多多火鍋 $349、石二鍋 $299、錢都 $259。
- 高價例子：饗食天堂 $958（另加 10%）、漢來海港 $990（另加 10%）、和牛涮 $458 起、涮乃葉 $500 起、金賞軒 人均約 $1200、教父牛排 人均約 $2200、瓦城 $650、長榮桂冠自助餐 $990、SEN 餐酒館 人均約 $1200。
- 200 元整與 350 元整依使用者定義屬於中價位，因此低價是「未滿 200 元」、高價是「超過 350 元」；目前沒有店家剛好訂在 200 或 350 元。
- `price`／`priceLabel` 有兩種意思，標籤都會寫清楚：**招牌餐點單價**（例如永康牛肉麵「$370 / 大碗」、阜杭豆漿「$70 / 厚餅夾油條」），或**估算的每人消費與套餐價**（鼎泰豐「人均約 $450」、金山鴨肉「合菜人均約 $400」、梁記「套餐約 $130」）。這類數字是依菜單與食記估算的典型消費，不是店家公告的固定價格。
- 推薦結果的原因文字會引用同一個 `priceLabel`，例如「價位 $250 / 碗 落在你設定的『200–350 元（含）』」；若條件放寬，只會如實顯示「價位為 $220 / 碗」，不會說成符合預算。
- 上一版部分價格沿用較舊的食記，這版依 2026 年菜單與實訪更新，例如鼎泰豐小籠包 10 顆已 $290、林東芳半筋半肉大碗 $330、阿宗麵線大碗 $85、連珍芋泥球 4 入 $60、王水成臭豆腐一份 2 塊 $90、臭老闆一份 $100。價格為 2026 年 12 月查證，之後仍可能調漲。
- 新增的 60 家中有部分標的是「人均約」或「約」的估算（例如超人鱸魚、碧潭橋頭鵝肉、珍品餐飲坊、阿妹茶樓、教父牛排），來源是必比登名單、官方菜單或 2026 年食記的價位帶；標「約」的數字不是店家公告的固定價。
- 少數連鎖門市（例如板橋雙十路、實踐路、莒光路門市）地址只查到巷弄，實際門牌以店家公告為準。

### 價格查證來源（2026 年 12 月）

- 台北：鼎泰豐與阜杭豆漿（[baliman 鼎泰豐菜單](https://baliman.tw/blog/post/dintaifung-menu)、[baliman 阜杭豆漿菜單](https://baliman.tw/blog/post/fuhang-menu)）、永康牛肉麵與蔡家牛肉麵（[Menu Check 永康](https://alpha-0619.github.io/taiwan-menus/yong-kang-beef-noodles)、[Menu Check 蔡家](https://alpha-0619.github.io/taiwan-menus/cai-jia-beef-noodles)）、林東芳（[zanzan](https://zanzan.tw/archives/a00266)）、劉山東（[panpanlife](https://panpanlife.com/liushandong)）、杭州小籠湯包（[Nash](https://nash.tw/herewegohangzhou202610/)）、富霸王（[Nash](https://nash.tw/herfubawang2026)）、梁記（[mibaoma](https://mibaoma.tw/liangji)）、賣麵炎仔（[alinalife，2026-11-18](https://alinalife.tw/maimianyanzai)）、臭老闆（[saydigi，2026-12-08](https://www.saydigi.com/2026/12/1456673.html)）、老牌阿給（[ladymoko](https://ladymoko.com/laopai-agei/)）
- 新北：油庫口（[官方網站菜單](https://ukuko.com.tw/menu)）、光興腿庫（[icecreamcat，2026-11-22 實訪](https://icecreamcat.tw/guangxing-tuiku/)）、金山鴨肉（[hamibobo，2026-07-25](https://hamibobo.tw/jinshan-duck/)、[lordcat，2025-12-25](https://lordcat.net/archives/3483)）、王水成老店（[kkmurmur，2026-04-28](https://kkmurmur.com/wang-shui-cheng)，2026 年 3、4 月多篇食記同為一份 2 塊 $90）、賴岡山羊肉（[goodeat，2026-10](https://goodeat.tw/food/lai-gangshan-lamb/)）、天盛舖（[icecreamcat](https://icecreamcat.tw/father-ice/)）、魚丸伯仔（[blake](https://blake.com.tw/blog/post/yu-wan-bo-zi-2509)）
- 基隆：李鵠餅店（[Nash，2026-09-27 現場價目](https://nash.tw/liko/)）、連珍（[petit-tw，2026-11](https://petit-tw.jp/lian-zhen-pastry-shop)）、基隆孝三大腸圈（[Nash](https://nash.tw/3dachang2026)）
- 其餘店家（阿宗麵線、店小二、大碗公、阿爸の芋圓、明月湯包、楊記大餛飩、ICE MONSTER、永和佳香豆漿、上好雞肉、葉家藥燉排骨、宋朝、藍家割包、福州世祖胡椒餅、阿柑姨芋圓、王記天婦羅、遠東泡泡冰、阿華炒麵、天一香肉羹順）沿用 2026 年食記與菜單查到的價格；楊記大餛飩 2026 年查不到該店地址的正式價目，標為「約 $80」的保守估計。
- 新增 60 家的名單與價位：台北 2026 必比登（[starredbill 價格表](https://starredbill.com/zh/taiwan/taipei/bib-gourmand/)、[meneiji 37 家介紹](https://meneiji.tw/taipei-bib-gourmand)、[margaret 名單](https://margaret.tw/taipei-bib-gourmand-2018/)）、新北 2026 必比登 18 家（[whitneyblog](https://whitneyblog.com/bib-gourmand-newtaipei-2026/)、[食尚玩家](https://supertaste.tvbs.com.tw/food/360515)、[米其林官方名單](https://guide.michelin.com/tw/zh_TW/article/michelin-guide-ceremony/taiwan-2026-bib-gourmand-list)）、基隆廟口攤號與價格（[阿新 2026 廟口地圖](https://shin.tw/keelung-nightmarket/)、[基隆海嗨](https://keelunghihi.com.tw/46492)、[Traple](https://www.traple.co/keelung-food/)、[廟口 60 攤](https://www.gliserland.com/)）。
- 吃到飽與連鎖餐價：[八家自助餐 2026 價目](https://baliman.tw/blog/post/buffet-price)、[台北火鍋與吃到飽 2026-12](https://madestudio.com.tw/zh/blog/taipei-hot-pot/)、[石二鍋菜單](https://12hotpot.com.tw/menu-list.php)、[定食8 菜單](https://www.sushiexpress.com.tw/teishoku8/menu)、[錢都](https://chientu.com.tw/)。
- 拉麵與其他新店家：[美麗佳人 20 間拉麵 2026-11](https://www.marieclaire.com.tw/lifestyle/taste/78597)、[愛食記濃郁拉麵](https://ifoodie.tw/explore/台北市/list/濃郁拉麵)、[麵屋三郎](https://www.tony60533.com/ramen-xinzhuang/)、[拉麵公子](https://chobebe.com/the-ramen-boy/)、[河豚很多](https://www.walkerland.com.tw/subject/view/418494)、[香川鐵板燒 2026-10](https://taipeixcity.pixnet.net/blog)、[SEN 餐酒館](https://keelunghihi.com.tw/95990)、[阿妹茶樓](https://www.a-meiteahouse.com/)。
- 鼎泰豐、添好運、瓦城、西堤、陶板屋、藏壽司、福容大飯店等連鎖與飯店，價格取自官方菜單或 2026 年報導；標「約」或「人均約」者為估算。

### 新增 13 家查證來源（2026 年 12 月）

- 台北：梁記嘉義雞肉飯（[mibaoma](https://mibaoma.tw/liang-ji-chicken-rice)、[PEKO](https://pekoblog.tw/liangji)）、賣麵炎仔（[ringring](https://ringring.com.tw/ringring3591)、[apple trees](https://appletrees.tw/blog/post/michelin-guide-taipei-noodles)）、藍家割包（[Nash](https://nash.tw/lan-202512)、[食尚玩家](https://supertaste.tvbs.com.tw/infocard/14752)）、臭老闆現蒸臭豆腐（[RLai](https://rlaidiary.com/stinkytofuboss)）、福州世祖胡椒餅（[mibaoma](https://mibaoma.tw/fuzhou-pepperbun)、[ifoodie](https://ifoodie.tw/restaurant/559da329c03a103ee86c935c-%E7%A6%8F%E5%B7%9E%E4%B8%96%E7%A5%96%E8%83%A1%E6%A4%92%E9%A4%85)）
- 新北：阿柑姨芋圓（[aball](https://aball.tw/agan)、[波比看世界](https://bobbytravel.tw/agan-yi)）、老牌阿給（[約翰走路的筆記](https://yuann.tw/tamsui-ageh)）、油庫口蚵仔麵線（[官方網站](https://ukuko.com.tw/menu)）、金山鴨肉（[mecocute](https://mecocute.com/jinshan-duck)、[hamibobo](https://hamibobo.tw/jinshan-duck)）、王水成老店（[shotfunlady](https://shotfunlady.com/wang-shui-cheng)）
- 基隆：基隆孝三大腸圈（[Nash](https://nash.tw/3dachang2026)）、王記天婦羅（[tutufoodaholic](https://tutufoodaholic.tw/wang-tempura)）、天盛舖營養三明治（[hamibobo](https://hamibobo.tw/tsp-sandwich)）

## 檔案結構

```
food-web/
├── index.html
├── assets/
│   ├── css/style.css
│   ├── js/app.js            # 店家資料、推薦邏輯、地圖與互動
│   └── images/              # 55 張餐點照片與 1 張首屏照片
├── preview/                 # 桌面與手機版面預覽
├── photos.html              # 照片作者與授權清單
├── .nojekyll
└── README.md
```

## 本機預覽

直接開啟 `index.html`，或：

```bash
cd food-web
npx serve .
# 或 python -m http.server 8000
```

地圖需要網路連線以載入 Leaflet 與 Esri 圖磚；若圖磚載入失敗，頁面會顯示提示，仍可使用店家清單與 Google 地圖連結。

## 上架 GitHub Pages

1. 建立公開 repository，例如 `mishi-food-web`。
2. 上傳本資料夾內容到 `main` 分支。
3. **Settings → Pages → Deploy from a branch → main / (root) → Save**。
4. 等待幾分鐘後取得 `https://<帳號>.github.io/<repo-name>/`。

所有路徑皆為相對路徑，放在子路徑也能正常運作；`.nojekyll` 避免靜態檔案被過濾。

## AI 指令紀錄（可供簡報使用）

```
請建立「今天吃什麼」美食推薦網站，繁體中文，單頁 HTML/CSS/JS，
含首屏、推薦表單、店家列表、互動地圖與資料來源區塊。
```

```
請設計餐飲主題視覺：暖色系、真實食物照片、大字標題、
卡片式店家資訊，並支援手機響應式。
```

```
請實作推薦邏輯：依口味、時段、飲食習慣、預算與城市五個條件
為每家店計分，回傳推薦店家、原因與兩個替代選項。
```

```
請用 Leaflet 與 OpenStreetMap 建立互動地圖，加上店家標記、
點擊彈出資訊、清單連動、定位與重置視圖功能。
```

```
請上網查北北基真實店家資料（名稱、地址、招牌菜、價格、
營業時間、Google 評價），並整理來源連結放進頁面。
```

```
按下推薦時請呼叫 navigator.geolocation.getCurrentPosition 取得目前位置，
用 Haversine 公式算與每家店的距離，把距離放進推薦分數並顯示公里數；
若使用者拒絕定位或超時，改回原本的偏好推薦並提示。
```

```
請把「推薦今天吃什麼」改成：不喜歡再按一次，就會換到其他推薦店家，不要一直跳回同一家。
```

```
請再增加 13 家北北基真實店家，同樣查證地址、營業時間、價格與招牌菜，照片要對應菜色並列出來源與授權。
```

```
價錢變更為 3 種就好：200 以下、200（含）～350（含）、350 以上；同步調整美食的合理價格
（實際查 2026 年菜單，人均消費的標籤要寫清楚，預設選最便宜的區間）。
```

請再增加 60 家北北基真實店家，讓平價、中價、高價三個價格區間各有約 20 家，
價位平均分散；每家的地址、價格、營業時間、招牌菜都要查證，照片要對應菜色並列出來源與授權。
```

## 期末簡報大綱（5–7 分鐘）

1. **主題與動機（1 分鐘）**：今天吃什麼？重點不只是推薦菜色，還要告訴你在哪裡買得到。
2. **網站目的與受眾（1 分鐘）**：北北基的外食族、旅客，想快速決定並找到店家位置。
3. **AI 指令與設計過程（1.5 分鐘）**：展示提示詞、真實資料查證過程、人工調整（例如把購物車改成「推薦→哪裡買→地圖」、把重複推薦改成每次換下一家、把預算從三段改為未滿 200／200–350（含）／超過 350 元並重新查價）。
4. **功能展示（2 分鐘）**：允許定位→按推薦→看到附近店家與距離→不喜歡再按一次換下一家；改條件再推薦一次；城市/搜尋/距離排序；收藏；點店家→地圖定位→導航。可再示範拒絕定位的降級行為。
5. **資料來源與可信度（0.5 分鐘）**：米其林、新北觀光網、食尚玩家、愛食記、店家官網與食記；價格是 2026 年 12 月查證的招牌單價或人均消費（例如鼎泰豐人均約 $450、永康大碗 $370、金山鴨肉合菜人均約 $400），並標示座標近似與資訊異動提醒。
6. **組員分工（0.5 分鐘）**：依實際情況填寫，例如資料查證與文案、版面設計、推薦與地圖程式、測試與部署簡報。

## 注意事項

- 本站為課堂專題示範，無任何交易功能；先前版本的購物車與結帳已完全移除。
- 收藏使用 `localStorage`，更換瀏覽器或清除資料後會重置。
- 推薦為前端規則式計分，未串接真實 AI API；可於 `app.js` 的 `rankStores()` 替換為 API 呼叫。

