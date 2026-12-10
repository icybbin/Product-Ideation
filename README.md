# Mindust（碎碎念）— 0 到 1 產品概念孵化與商業驗證作品集專案

> **專案屬性**：0→1 獨立產品概念設計、商業可行性分析與品質驗證標準規劃（Product Concept & Validation Case Study）  
> **負責角色**：產品策劃與研究負責人（獨立完成市場洞察、用戶畫像、MVP 路線圖、單元經濟與 AI 成本風控模型、UX 內測驗證 SOP 及 UAT 測試基線）  
> **文件狀態**：Concept & Pre-Development Baseline（研發啟動前全流程需求與驗證閉環設計）

---

## 一、 專案概述與市場痛點洞察（Executive Summary）

### 1. 產品核心定位
* **產品名稱**：碎碎念（Mindust）
* **產品定位**：面向非線性思維創作者的極致輕量治癒系「有機靈感捕捉與碰撞」空間畫布。
* **目標受眾**：內容創作者與自媒體人、商業企劃與產品經理、視覺設計師與藝術創作者、以及具備整理焦慮的輕量化「懶人筆記」擁護者。
* **核心價值主張**：打破傳統線性筆記的「沉沒效應」與心智圖的「架構暴力」，透過 **2D 流體剛體物理引擎**、**多維度夢幻主題** 與 **限制條件下的 AI 語義聯想**，打造一個低壓力、零摩擦的「環境多巴胺創意流」沙盒，讓碎片化思緒像氣泡與雲朵般自然漂浮、演化與碰撞。

### 2. 市場結構性失衡與四大用戶痛點
現有數位效率工具高度偏向「理性、結構化、自上而下」的工程化管理邏輯，忽略了創作者在靈感爆發前夜「感性、混沌、無意識流浪（Mind-wandering）」的生理與心理需求：
1. **流沙沉沒效應（Sand-drift Effect）**：以 flomo、手機備忘錄為代表的線性時間軸工具，舊筆記隨新輸入迅速沉底掩埋，缺乏空間維度與主動召回機制，導致靈感「過期即忘」。
2. **架構暴力（Structural Violence）**：以 XMind、GitMind 為代表的樹狀導圖工具，強迫用戶在落筆第一秒就建立嚴謹的父子層級與分類，直接掐滅轉瞬即逝的直覺火花。
3. **高壓介面與啟動摩擦**：以 Heptabase、Miro 為代表的商務級無限白板載入時間長且介面嚴肅，易誘發完美主義與「提筆焦慮」；且卡片累積至數百個後，手動拖拽對齊會演變為巨大的視覺與認知災難。
4. **「閱後即焚」缺乏複利**：市面上部分情緒宣洩網頁（如 Thoughto）雖有粒子飄散特效，但數據發送即銷毀，無法為創作者累積知識資產或激發二次創作。

---

## 二、 核心產品設計與差異化機制（Core Mechanics）

Mindust確立了 **「零管理成本的動態流體沙盒」** 這一差異化生態位，核心包含五大產品機制：

| 產品機制模組 | 交互邏輯與技術實現 | 解決的核心痛點 |
| :--- | :--- | :--- |
| **1. 極速閃錄與主題發射器**<br>*(Zero-Friction Capture)* | 網頁免登入秒開（`< 1s`），底部常駐輸入框與發射器（預設為「童年條紋吸管」，占位符為 *"Drop a Mind Crumb here... 在這裡丟下一顆思緒碎屑"*）。輸入按 `Enter` 即化作獨立氣泡噴射升空，無需取標題或選資料夾。 | 徹底消除啟動延遲與分類阻力，在瞬時記憶消逝前完成無負擔捕捉。 |
| **2. 2D 物理引擎自動排版**<br>*(Fluid & Rigid-Body Physics)* | 底層採用 `HTML5 Canvas + Matter.js`。氣泡具備質量、體積、表面張力與浮力，在頂部天空自動推開、擠壓、排隊並隨微風輕晃；支援右鍵/單擊切換粉、藍、紫、黃、綠五色分類及自由拖曳。 | 以物理碰撞定律取代人工對齊排版，實現零維護成本的空間全景呈現。 |
| **3. 腦海漣漪與跨界融合**<br>*(Mind Ripples & Shake)* | **連線融合**：長按氣泡 A 觸發紅色發光選中態（Mind Ripples），再長按氣泡 B 拉出動態光束連線，手動或由 AI 融合成體積放大的回彈新思緒球（亦探索「投石入水同心圓漣漪」隱喻）。<br>**靈感搖晃（Shake）**：搖晃手機或點擊按鈕將所有氣泡重新洗牌流動。 | 打破固定空間鄰近性，透過物理碰撞與隨機洗牌高頻激發跨界聯想。 |
| **4. 靈感洋流與氣泡演化**<br>*(Idea Current & Evolution)* | **靈感洋流**：打破線性時間詛咒，被遺忘的歷史氣泡會定期如溫暖潮汐般隨機漂回視野中央，實現心理學上的「間歇性重複」。<br>**氣泡演化**：雙擊氣泡補充越多後續內容，其體積按比例膨脹且霓虹微光越亮，直觀呈現思緒成熟度。 | 給予創作者「每一句碎碎念都未被遺棄」的情感安全感，並實現知識複利。 |
| **5. 限制條件 AI 聯想孢子**<br>*(Constraint-Based AI)* | 區別於強行代寫大綱的傳統 AI，用戶可設定「風格或場景限制條件」（如賽博朋克、童話風），AI 會在天空空隙中主動釋放半透明「聯想孢子泡泡」輕輕撞擊現有思緒，引導大腦自主發散。 | 避免 AI 剝奪創作主體性，以「催化劑」角色輔助突破思維瓶頸。 |

---

## 三、 視覺概念設計與多宇宙皮膚矩陣（Concept Mockups）

> *註：以下介面為研發啟動前由 AI 輔助生成之產品概念與多主題皮膚視覺示意圖，用於建立視覺基準（Visual Baseline）與早期概念驗證。*

### 1. 已視覺化之核心場景
* **預設主畫布（「童年吸管」主題）**：低視覺壓迫的深夜星空背景，底部復古條紋吸管吹出半透明七彩肥皂泡，支援五色分類與漂浮交互。
* **核心交互狀態（「Mind Ripples 腦海漣漪」融合）**：同步探索「投石入水激起同心圓漣漪」之替代交互隱喻，左下、中上、右下大小錯落的同心圓波紋自然交疊，呈現兩個獨立念頭碰撞融合成金色核心構想的動態過程。
* **商業化皮膚矩陣（「煙囪工廠」像素雲主題）**：溫暖黃昏色調下，紅磚煙囪搭配底部動態提示語 *"Brewing a new idea cloud..."*，思緒化作像素白雲並以復古電線連接（畫布過載時頂部還會觸發烏雲與閃電彩蛋）。

### 2. 商業化多宇宙主題皮膚規劃（V2.0 變現資產）
除上述主題外，V2.0 商業版將根據創作者心理狀態提供完整皮膚與立體聲效包：
* **宇宙星空**：黑洞/火箭發射台、彩色星星與小行星粒子、星座光束連線、歷史靈感如流星劃過。
* **糖果機器**：透明扭蛋/棉花糖機發射彩虹棉花糖，具備軟糖回彈質感與五彩糖絲連線，長按時棉花糖會隨時間膨脹變大。
* **魔法棒 & 極簡水滴**：奇幻魔法粒子發射器，以及主打極簡流體融合與清脆雨滴音效的純淨水滴主題。

---

## 四、 產品演進路線圖與核心驗證指標（Roadmap & KPIs）

專案採取 **「低成本冷啟動 ➔ 物理留存強化 ➔ AI 與皮膚變現」** 的三階段遞進策略，並為各階段設定明確的量化驗證指標與決策門檻（Go / No-Go Criteria）：

| 迭代階段 | 技術架構與功能範圍界定（Scope） | 核心量化指標（KPI 基準線） | 決策門檻（Go / No-Go 標準） |
| :--- | :--- | :--- | :--- |
| **階段一：MVP**<br>*(驗證核心捕捉體驗)* | • 前端技術棧：`React / Vue.js` + `HTML5 Canvas` + 基礎物理浮力<br>• 零成本部署：純靜態資源託管於 `Vercel / GitHub Pages`，`LocalStorage` 本地存儲（零後端、零伺服器成本）<br>• 核心功能：秒開輸入、五色切換、自由拖曳、手動連線融合 | • 首發輸入平均耗時 **`< 3 秒`**<br>• 單次工作階段平均發射氣泡數 **`≥ 4 個`**<br>• 次日留存率（Day-1 Retention）**`≥ 35%`** | 若次日留存低於 `20%`，需重新檢視互動是否淪為「一次性解壓玩具」，強化召回機制。 |
| **階段二：V1.0**<br>*(驗證留存與多端同步)* | • 升級 **PWA 漸進式網頁應用**（繞過應用商店安裝至手機桌面，全螢幕原生體驗）<br>• 引入完整 `Matter.js` 剛體彈性碰撞與立體音效<br>• 接入 `Supabase`（PostgreSQL）雲端同步，上線「靈感洋流」、「Shake 搖晃」與「氣泡演化」 | • 7 日留存率（Day-7 Retention）**`≥ 22%`**<br>• 「靈感洋流」漂回氣泡點擊互動率 **`≥ 18%`**<br>• 「Shake 搖晃」功能週均使用率 **`≥ 40%`** | 驗證「無分類＋自動召回」機制能有效緩解用戶對歷史資料遺失的焦慮。 |
| **階段三：V2.0**<br>*(商業化與 AI 賦能)* | • 上線 **AI 碰撞助手**（拖拽撞擊自動跨界生成新構想）<br>• 推出多宇宙主題皮膚與專屬音效包<br>• 內置「靈感星空」高清圖片導出與唯讀動態網頁分享（自帶品牌水印與二維碼裂變） | • 免費轉付費轉化率（Conversion）**`3% – 5%`**<br>• 分享連結自然裂變係數（K-factor）**`> 0.3`**<br>• 付費用戶月均 AI 碰撞調用次數 **`< 60 次`** | 確認單元經濟模型（Unit Economics）毛利為正後，啟動 Threads / 小紅書社群規模化推廣。 |

---

## 五、 商業模式與 AI 成本風控模型（Unit Economics）

針對獨立開發與生成式 AI 產品常見的「後期 API 帳單失控」財務風險，設計了嚴格的 Freemium 分層定價、前端緩存（Cache）與 Token 熔斷機制：

| 會員層級 | 定價策略（USD / HKD 約值） | 核心權益與成本控管設計 | 單用戶月度成本與毛利預估 |
| :--- | :--- | :--- | :--- |
| **基礎免費版**<br>*(Free)* | **`$0`** | • 本地無限氣泡捕捉、五色分類、手動連線融合<br>• **零主動 AI 調用**（徹底杜絕免費用戶刷爆 API 風險）<br>• 分享星空圖譜帶角落精緻品牌水印，實現去中心化社群裂變 | • 伺服器與存儲成本：**`~$0`**<br>• 商業角色：零邊際成本的高信任度獲客漏斗 |
| **Pro 訂閱制**<br>*(月付 / 年付)* | **`$2.99 / 月`** *(約 HK\$23)*<br>**`$19.99 / 年`** *(約 HK\$156)* | • 跨裝置無限雲端實時同步與雙重備份（Supabase）<br>• 解鎖全套沉浸式多宇宙動態皮膚與音效包<br>• **AI 碰撞助手**（每月 `150 次` 高速商業大模型調用額度） | • 單次 AI 調用成本約 `$0.002`，滿額調用成本僅 **`$0.30 / 月`**<br>• 扣除資料庫與支付手續費後，**毛利率維持在 `80%` 以上** |
| **創作者買斷版**<br>*(Lifetime)* | **`$39.99 一次性買斷`** *(約 HK\$312)* | • 永久解鎖雲端同步與現有全部主題皮膚<br>• **AI 軟上限風控（Soft Limit）**：每月前 `50 次` 調用高速商業模型，超額後自動無縫降級為輕量級開源/本地語義小模型 | • 買斷用戶的長期 API 變動成本被嚴格鎖定在 **`$0.10 / 月` 以內**<br>• 從源頭規避終身買斷制常見的後期現金流破產風險 |

---

## 六、 核心風險預判與系統性防禦矩陣（Risk & Mitigation）

| 風險維度 | 潛在威脅描述 | 產品與技術防禦對策 |
| :--- | :--- | :--- |
| **1. 產品黏性風險**<br>*(新鮮感過後流失)* | 初期易被吹泡泡/放雲朵動效吸引，但長期可能淪為「一次性解壓玩具」。 | 弱化玩具屬性，透過「靈感洋流」主動召回舊筆記，並用 V2.0「AI 碰撞助手」將碎片廢話轉化為可執行的商業/創作提案，建立實用價值複利。 |
| **2. 產業競爭風險**<br>*(大廠快速抄襲)* | 基礎物理引擎（Matter.js）開源，flomo、Notion 等巨頭可能快速複製類似功能板塊。 | 將護城河建立在「極致微動效手感、無可複製的藝術皮膚審美」與小眾創作者私域社群（Threads / Discord）的文化認同感上，形成巨頭難以複製的情感壁壘。 |
| **3. 財務成本風險**<br>*(AI API 調用失控)* | V2.0 高頻語義碰撞與買斷制用戶長期調用可能導致第三方 LLM 帳單過高。 | 免費版禁用主動 AI；前端設置動態緩存與 Token 熔斷；買斷版採用「每月 50 次軟上限＋開源小模型混合架構」鎖死變動成本上限。 |
| **4. 認知過載風險**<br>*(長期累積導致混亂)* | 使用超過一年、累積數千顆氣泡後，物理堆擠可能從「療癒全景」演變為空間擁擠災難。 | 引入**「思緒沉降與星雲壓縮（Nebula Archive）」**機制：當特定主題氣泡達飽和上限時，引導用戶將舊氣泡群壓縮封存為背景星空中的一顆「微縮恆星」，清空畫布同時保留隨時點擊解壓回溯的權利。 |

---

## 七、 專案文件架構與全生命週期交付物（Deliverables）

本作品集專案包含從「商業論證」到「用戶研究」再到「工程驗收」的四份完整標準化交付物，展現端到端（End-to-End）的產品規劃與執行細膩度：

```text
Mindust-Product-Portfolio/
├── README.md                                   # 專案總覽、核心設計邏輯與雙語作品集導讀（本文件）
├── 01_Business_Feasibility_Report.docx         # 《碎碎念（Mindust）新產品商業可行性報告》
│   └── 涵蓋市場痛點、競品矩陣、用戶畫像、三階段 MVP 規劃、定價/KPI 測算與四大風險對策
├── 02_UX_Interview_Guideline_SOP.docx          # 《Mindust 使用者體驗（UX）深度訪談指南與洞察紀錄表》
│   └── 內測階段標準化驗證腳本（SOP），包含防誘導規範、出聲思考法（Think Aloud）與實機盲測任務設計
├── 03_UAT_Test_Plan.docx                       # 《Mindust 系統使用者驗收測試（UAT）計畫書》
│   └── 定義 MVP 測試範圍（In/Out-of-Scope）、準入準出標準、多瀏覽器/Mac 觸控板相容性矩陣與 P0-P2 缺陷流轉機制
└── 04_UAT_Test_Cases.csv                       # 《Mindust MVP 系統 UAT 測試案例集（TC-001 至 TC-015）》
    └── 覆蓋極速捕捉、物理邊界、手勢防衝突、LocalStorage 持久化、無痕模式容錯及字數極值邊界測試
```

### 交付物核心亮點索引
* **需求可追溯性（Requirement Traceability）**：商業報告中的產品定義（如 `1 秒內秒開`、`長按 1 秒觸發紅光連線`）均在 UX 訪談中轉化為盲測觀察點，並在 UAT 測試案例（`TC-001`、`TC-008`）中落地為可量化的工程驗收標準。
* **工程邊界思維（Edge Case Thinking）**：在 `04_UAT_Test_Cases.csv` 中預先識別並規範了前端交互高發痛點，包括：**Mac 觸控板雙指點擊右鍵與拖曳的手勢衝突（`TC-006`、`TC-007`）**、**融合取消時的原氣泡防誤刪保護（`TC-010`）**、**無痕模式下 LocalStorage 權限受限的腳本容錯（`TC-013`）**，以及 **1 字元極短與 150 字元超長文本的氣泡自適應排版（`TC-014`、`TC-015`）**。


--

# Mindust (碎碎念) — 0-to-1 Product Concept & Commercial Validation Case Study

> **Project Type**: 0-to-1 Independent Product Concept Design, Business Feasibility Analysis, and QA/UAT Baseline Specification  
> **Role**: Product Planner & User Researcher (End-to-end ownership of market insight, user personas, MVP roadmap, unit economics & AI cost guardrails, beta UX validation SOP, and UAT test baseline)  
> **Status**: Concept & Pre-Development Baseline (Complete product definition and validation loop prior to engineering execution)

---

## 1. Executive Summary & Market Pain Points

### 1. Core Product Positioning
* **Product Name**: Mindust (碎碎念)
* **Positioning**: An ultra-lightweight, soothing spatial canvas for "organic idea capture and collision," built for non-linear creative thinkers.
* **Target Audience**: Content creators and independent media operators, business planners and product managers, visual designers and artists, as well as "lazy note-takers" who suffer from organization anxiety.
* **Core Value Proposition**: Breaking free from the "sand-drift sinking effect" of linear notes and the "structural violence" of mind maps, Mindust combines a **2D rigid-body fluid physics engine**, **multi-dimensional dreamy themes**, and **constraint-based AI semantic association**. It creates a low-pressure, zero-friction *"ambient dopamine creative flow"* sandbox where fragmented thoughts float, evolve, and collide like bubbles and clouds.

### 2. Market Imbalance & Four Core User Pain Points
Current digital productivity tools skew heavily toward rigid, rational, top-down engineering management logic, neglecting the emotional, chaotic, and unconscious *mind-wandering* state required on the eve of creative breakthroughs:
1. **The "Sand-Drift" Effect (Linear Sinking)**: Linear timeline tools (e.g., flomo, native memos) bury older entries under new ones. Without spatial visibility or organic recall, fleeting ideas suffer from "out of sight, out of mind."
2. **Structural Violence (Premature Categorization)**: Tree-based mind-mapping tools (e.g., XMind, GitMind) force users to establish rigid parent-child hierarchies and tags at the exact moment of capture, extinguishing fragile intuitive sparks.
3. **High-Pressure UI & Startup Friction**: Enterprise infinite whiteboards (e.g., Heptabase, Miro) suffer from slow load times and sterile interfaces that induce perfectionism and "blank-canvas anxiety." Once hundreds of cards accumulate, manual alignment becomes a visual and cognitive nightmare.
4. **"Burn-After-Reading" Without Compounding Value**: While some emotional venting web apps (e.g., Thoughto) feature particle animations, data is destroyed upon sending—failing to accumulate creative assets or spark secondary ideation.

---

## 2. Core Product Mechanics & Differentiation

Mindust carves out a unique niche as a **"Zero-Maintenance Dynamic Fluid Sandbox,"** anchored by five core product mechanisms:

| Product Module | Interaction Logic & Technical Implementation | Core Pain Point Solved |
| :--- | :--- | :--- |
| **1. Zero-Friction Capture & Thematic Launcher** | Login-free instant web launch (`< 1s`). A persistent bottom input bar paired with a thematic launcher (default: *Childhood Striped Straw*, placeholder: *"Drop a Mind Crumb here... 在這裡丟下一顆思緒碎屑"*) shoots text upward into independent bubbles upon pressing `Enter`—no titles or folders required. | Completely eliminates startup latency and categorization friction before transient thoughts fade. |
| **2. 2D Physics-Driven Auto-Layout** | Powered by `HTML5 Canvas + Matter.js`. Bubbles possess mass, volume, surface tension, and buoyancy—automatically pushing, squishing, queuing, and drifting gently in the upper canvas. Supports right-click/single-click 5-color tagging (pink, blue, purple, yellow, green) and free dragging. | Replaces manual alignment and board maintenance with automated physics laws for a zero-maintenance spatial panorama. |
| **3. Mind Ripples & Cross-Pollination** | **Tether & Fusion**: Long-pressing Bubble A triggers a glowing red selection state (*Mind Ripples*); long-pressing Bubble B draws a dynamic light beam to fuse both manually or via AI into a larger, bouncy core thought sphere (also exploring a *pebble-toss concentric ripple* metaphor).<br>**Shake-to-Shuffle**: Shaking a mobile device or clicking the web trigger shuffles all bubbles randomly. | Breaks static spatial proximity, sparking unexpected cross-domain associations through physical collisions and shuffling. |
| **4. Idea Current & Bubble Evolution** | **Idea Current**: Breaks the curse of linear time by periodically drifting forgotten historical bubbles back into central view like warm ocean currents, applying psychological *spaced repetition*.<br>**Bubble Evolution**: Double-clicking a bubble to append follow-up thoughts proportionally expands its volume and brightens its neon glow to visualize idea maturity. | Provides emotional reassurance that "no fleeting thought is ever abandoned" while enabling knowledge compounding. |
| **5. Constraint-Based AI Association Spores** | Unlike traditional AI that forcibly writes rigid outlines, users set "style or scenario constraints" (e.g., Cyberpunk, Fairy Tale). AI then releases translucent *"association spore bubbles"* into empty canvas spaces to gently nudge existing thoughts and inspire organic divergence. | Preserves user creative agency by acting as a subtle catalyst rather than an overbearing ghostwriter. |

---

## 3. Visual Concept Design & Multi-Universe Skin Matrix

> *Note: The following interfaces were generated with AI assistance prior to engineering kickoff to establish a Visual Baseline and support early concept validation.*

### 1. Visualized Core Scenarios
* **Default Canvas (*Childhood Straw Theme*)**: A low-glare deep night-sky backdrop where a retro striped straw blows translucent, iridescent soap bubbles supporting 5-color tagging and buoyant interaction.
* **Core Interaction (*Mind Ripples Fusion*)**: Explores the alternative *"pebble-toss creating concentric water ripples"* metaphor—asymmetrical, tiered ripples (bottom-left, top-center, bottom-right) overlap naturally to illustrate two separate thoughts fusing into a golden core concept.
* **Monetization Skin (*Chimney Factory Pixel Clouds*)**: Set against a warm dusk gradient, a red-brick chimney paired with the prompt *"Brewing a new idea cloud..."* turns thoughts into pixel clouds connected by vintage wires (triggering dark storm clouds and mini lightning Easter eggs when the canvas reaches density overload).

### 2. Commercial Multi-Universe Skin Roadmap (V2.0 Monetization Assets)
Beyond the core themes above, V2.0 unlocks immersive skin and spatial audio packs tailored to creators' moods:
* **Cosmic Starry Sky**: Black hole/rocket launcher, colorful star and asteroid particles, constellation light-beam tethers, and resurfaced memories streaking across like shooting stars.
* **Candy Machine**: Transparent gachapon/cotton-candy machine launching rainbow marshmallows with gummy bounce physics, colorful sugar-thread tethers, and slow expansion when long-pressed.
* **Magic Wand & Minimalist Waterdrop**: Whimsical magic-particle launcher, alongside a pure fluid waterdrop theme featuring organic droplet merging and crisp raindrop acoustics.

---

## 4. Product Roadmap & Validation Metrics (Go / No-Go Criteria)

Mindust executes a three-phase lean strategy—**Core Capture Validation ➔ Physics Retention ➔ AI & Skin Monetization**—governed by strict quantitative KPIs and Go/No-Go gates:

| Iteration Phase | Technical Architecture & Scope | Key Performance Indicators (KPI Baseline) | Go / No-Go Decision Threshold |
| :--- | :--- | :--- | :--- |
| **Phase 1: MVP**<br>*(Validate Core Capture)* | • Frontend Stack: `React / Vue.js` + `HTML5 Canvas` + basic buoyancy<br>• Zero-Cost Hosting: Static deployment on `Vercel / GitHub Pages` with `LocalStorage` persistence (zero backend/server cost)<br>• Scope: Instant launch, 5-color tags, free drag, manual tether & fusion | • Avg. first-thought capture time **`< 3s`**<br>• Avg. bubbles launched per session **`≥ 4`**<br>• Day-1 Retention **`≥ 35%`** | If Day-1 retention falls below `20%`, re-evaluate whether mechanics feel like a one-off novelty toy and strengthen recall triggers. |
| **Phase 2: V1.0**<br>*(Validate Retention & Sync)* | • Upgrade to **PWA (Progressive Web App)** for full-screen native mobile feel bypassing app stores<br>• Full `Matter.js` rigid-body elastic collisions & spatial audio<br>• `Supabase` (PostgreSQL) cloud sync, *Idea Current*, *Shake-to-Shuffle*, & *Bubble Evolution* | • Day-7 Retention **`≥ 22%`**<br>• *Idea Current* resurfaced bubble CTR **`≥ 18%`**<br>• Weekly *Shake* feature adoption **`≥ 40%`** | Confirm that "zero-tagging + organic resurfacing" effectively relieves user retrieval anxiety. |
| **Phase 3: V2.0**<br>*(Monetization & AI)* | • Launch **AI Collision Assistant** (drag-and-collide cross-domain idea synthesis)<br>• Release multi-universe theme skins & custom sound packs<br>• One-click *Idea Constellation* HD image & read-only web export with subtle watermark/QR viral loop | • Free-to-Paid Conversion Rate **`3% – 5%`**<br>• Organic referral coefficient (K-factor) **`> 0.3`**<br>• Avg. paid AI calls **`< 60 / month`** | Verify positive unit economics before scaling organic community acquisition on Threads / Xiaohongshu. |

---

## 5. Business Model & AI Cost Risk Control (Unit Economics)

To prevent runaway LLM API bills—particularly under lifetime pricing—Mindust enforces strict Freemium tier isolation, frontend dynamic caching, and token circuit breakers:

| Tier | Pricing (USD / Approx. HKD) | Core Entitlements & Cost Guardrails | Unit Cost & Gross Margin Estimate |
| :--- | :--- | :--- | :--- |
| **Free Tier** | **`$0`** | • Unlimited local bubble capture, 5-color tags, manual tether & fusion<br>• **Zero active AI calls** (eliminates free-tier API abuse)<br>• Subtle corner brand watermark on shared constellation exports for viral growth | • Server & storage cost: **`~$0`**<br>• Commercial Role: Zero-marginal-cost, high-trust acquisition funnel |
| **Pro Subscription**<br>*(Monthly / Annual)* | **`$2.99 / mo`** *(~HK$23)*<br>**`$19.99 / yr`** *(~HK$156)* | • Cross-device real-time cloud sync & dual backup (`Supabase`)<br>• Full access to all multi-universe dynamic skins & sound packs<br>• **AI Collision Assistant** (`150` frontier commercial LLM calls/month) | • At `~$0.002/call`, max monthly AI cost is **`$0.30 / user`**<br>• Maintains **`> 80%` gross margin** after DB and payment processing fees |
| **Indie Lifetime**<br>*(One-Time)* | **`$39.99 One-Time`** *(~HK$312)* | • Permanent cloud sync & all existing theme skins<br>• **AI Soft Limit**: First `50` calls/month use frontier commercial LLMs; excess calls auto-downgrade seamlessly to lightweight open-source/local semantic models | • Caps long-term variable API cost strictly under **`$0.10 / month`**<br>• Eliminates late-stage cash-flow bankruptcy risk common in lifetime deals |


## 6. Risk Assessment & Systematic Mitigation Matrix


Risk Dimension	Potential Threat	Product & Technical Mitigation Strategy
1. Product Stickiness Risk
(Post-Novelty Churn)	Users may initially enjoy bubble/cloud animations but churn if the app feels like a one-off stress-relief toy.	De-emphasize pure toy mechanics by using Idea Current to actively resurface buried notes and V2.0's AI Collision Assistant to turn casual ramblings into actionable creative/business proposals.
2. Competitive Risk
(Fast Replication by Giants)	Because Matter.js is open-source, incumbents like flomo or Notion could quickly clone a similar sandbox module.	Build a defensive moat around "hyper-refined micro-interaction feel, irreplaceable artistic skin aesthetics," and tight-knit indie creator communities (Threads / Discord) that tech giants cannot replicate with sterile features.
3. Financial Cost Risk
(Runaway AI API Bills)	High-frequency V2.0 semantic collisions and lifetime users could generate unsustainable third-party LLM bills.	Disable active AI on the Free tier; implement frontend dynamic caching and token circuit breakers; cap Lifetime variable costs via a "50 calls/month Soft Limit + open-source small-model fallback."
4. Cognitive Overload Risk
(Long-Term Clutter)	After a year and thousands of bubbles, physical crowding could turn a soothing panorama into visual chaos.	Introduce Thought Sedimentation & Nebula Archive: when a theme reaches saturation, prompt users to compress older bubble clusters into a background "Miniature Star"—clearing the canvas while preserving one-click decompression anytime.


## 7. Repository Structure & End-to-End Deliverables

This portfolio repository houses four standardized, interconnected deliverables spanning commercial validation, user research, and QA acceptance:
text Mindust-Product-Portfolio/ ├── README.md                                   # Project overview, design rationale, and bilingual portfolio guide (this file) ├── 01_Business_Feasibility_Report.docx         # Commercial Feasibility Report (Market pain points, competitive matrix, personas, roadmap, unit economics & risk mitigation) ├── 02_UX_Interview_Guideline_SOP.docx          # Standardized Beta UX Interview Guideline & Insight Matrix SOP (Anti-bias rules, Think-Aloud protocol & blind test tasks) ├── 03_UAT_Test_Plan.docx                       # MVP System UAT Test Plan (In/Out-of-Scope, entry/exit criteria, macOS trackpad matrix & P0–P2 defect workflow) └── 04_UAT_Test_Cases.csv                       # MVP System UAT Test Cases (TC-001 to TC-015 covering instant capture, physics bounds, gesture conflicts & edge cases) 

Key Portfolio Highlights

• End-to-End Requirement Traceability: Product assumptions in the Feasibility Report (e.g., < 1s instant load, 1s long-press glowing tether) map directly to blind observation checkpoints in the UX Guideline and quantitative acceptance criteria (TC-001, TC-008) in the UAT suite.
• Engineering Edge-Case Foresight: 04_UAT_Test_Cases.csv proactively specifies high-risk frontend interaction edge cases, including macOS trackpad two-finger right-click vs. drag conflicts (TC-006, TC-007), non-destructive bubble preservation upon fusion cancellation (TC-010), Incognito/Private mode LocalStorage fault tolerance (TC-013), and 1-char vs. 150-char dynamic text wrapping (TC-014, TC-015).
