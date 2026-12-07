---
title: 什麼是WebMCP
description: 瞭解WebMCP如何讓個人人工智慧代理程式直接使用網站工具、它與MCP有何不同，以及如何準備代理程式驅動的互動。
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 418
last-substantial-update: 2026-12-04
jira: KT-23352
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2141'
ht-degree: 0%
---
# 什麼是WebMCP

作者：**Quentin Yacoub**，SEO/GEO專家

>[!VIDEO](https://video.tv.adobe.com/v/3509213/?captions=chi_hant&learn=on&enablevpops)

WebMCP是建議的網頁標準，可讓個人代理程式直接呼叫網頁發佈工具，而不需呼叫
以個人的方式點進頁面。 它正在W3C網路機器學習社群中孵化
群組及仍為實驗性質。 現在起，可透過原始試用版和ChatGPT在Chromium瀏覽器中運作
案頭應用程式的內建瀏覽器。 對於大多數網站而言，最佳開始位置是存取網站和一個唯讀工具
您最有用的搜尋或篩選條件的相關資訊。 在AEM Sites Optimizer中
[WebMCP整合](https://sitesoptimizer.live/opportunities/webmcp-integration)機會，在測試版中，建議
個人代理程式最有可能登陸的頁面的WebMCP工具。

## 關鍵重點

* WebMCP可讓頁面告訴個人代理程式它提供了哪些動作，以便代理程式可以呼叫工具而不是猜測其方式
透過介面。
* WebMCP會在訪客的瀏覽器中執行，並補充MCP，後者會將AI平台連線到您的伺服器。
* 唯讀工具是最安全的起點。 任何變更的工具都應要求人員確認。
* WebMCP屬於實驗性質，且首先支援的是Chromium，因此無障礙的網站仍然比較重要。

## 為什麼現在個人代理商要與網站作鬥爭？

個人代理不再只是回答問題。 他們搜尋、比較產品，並為使用他們的人預定商品，
在專為人類眼睛設計的網站上。 若要使用頁面，代理程式通常會檢視熒幕擷取畫面並讀取頁面
程式碼或讀取協助工具樹狀結構，這是熒幕助讀程式使用的頁面的結構化版本。 然後它就會正常運作
使用哪個控制項，按一下、捲動、再次檢查頁面並重複。

每一個步驟的執行都需要時間和金錢，而且每一個步驟都有犯錯的機會。 誤讀
篩選器或隱藏功能表足以讓整個任務失敗。

## 什麼是WebMCP？

WebMCP可讓個人代理程式直接呼叫網頁發佈工具。 工具是網站已知道的功能
如何執行（例如產品搜尋），以AI模型可以理解的方式加以描述。

WebMCP是建議的標準，不是完成的標準。 W3C Web Machine Learning社群群組正在將其孵化為
開放的Web標準。 實際上，這可讓您的介面像個人代理程式的API一樣運作，而不需要建置和
維護一個單獨的。

## 頁面提供工具時會有什麼改變？

舉例來說：某個人代理商購買尺寸為42英吋、價格低於$120美元的跑步鞋。

| 不含WebMCP | 使用WebMCP |
|---|---|
| 個人代理程式會載入頁面、尋找篩選器、按一下大小，然後定價、捲動結果並再次檢查頁面。 | 頁面告訴代理程式它有一個名為`search_products`的工具。 代理程式會透過查詢、大小和最高價格呼叫一次。 |
| 每個步驟都取決於個人代理商如何解讀專為人員建立的介面。 | 代理程式會傳回結構化結果：產品名稱、價格和存貨。 |

任務相同。 不同之處在於，個人代理程式會要求網站提供其所需的確切內容，而非正常運作
在頁面中一次按一下。

## WebMCP工具告訴個人代理程式什麼？

WebMCP工具提供個人代理程式三種資訊：

* **名稱和說明。** 說明是針對模型撰寫的，而非針對個人撰寫的。 其運作方式與中繼相同
AI說明：個人代理程式會讀取該說明，以決定工具是否符合任務。
* **引數。** 個人代理程式可要求的結構化定義，例如搜尋查詢、大小或上限
價格。
* **安全提示。** 工具可以宣告它只會讀取資料，因此個人代理程式不需要詢問人員即可呼叫它
第一。 預訂、購買或傳送商品的工具應標示為連帶專案，並要求人員確認。
代理程式會將這些提示視為網站所作出的宣告，而非證明，而且他們仍會套用他們自己的確認
規則。

開發人員在JavaScript中宣告工具。 Chrome也支援可轉換現有HTML表單的宣告式選項
W3C直譯器仍然將表單式方法描述成正在探索中的方法。

## WebMCP與MCP有何不同？

MCP （模型內容通訊協定）會將AI平台連線到服務的後端。 WebMCP將工具帶入網頁
本身。

| | MCP | WebMCP |
|---|---|---|
| 執行位置 | 在您的伺服器上，連線至AI平台 | 在您的網頁中、訪客的瀏覽器中 |
| 重複使用的專案 | 您建立和維護的獨立整合 | 您的網站已執行的程式碼 |
| 登入和使用者狀態 | 由整合本身處理 | 訪客已登入的工作階段 |
| 人員看到的內容 | 與AI應用程式的對話 | 當個人代理程式運作時進行更新的頁面 |

兩者並非競爭對手。 WebMCP的設計是要補充MCP，而不是取代它，而且網站可以同時支援兩者。

## 您可以使用WebMCP做什麼？

從讀取資料到採取行動，以及從簡單到複雜，這有助於您從兩個方向思考。

| 層級 | 範例 | 範例工具 | 所需功能 |
|---|---|---|---|
| 從這裡開始：內容搜尋 | 部落格、新聞網站、說明檔案 | `search_news(query)` | 唯讀。 內容的靜態索引就足夠了。 |
| 淺色動作 | 潛在客戶或聯絡人表單、報價請求 | `request_quote(name, email, need)` | 傳送資訊，但不傳送購買或預訂。 |
| 即時資料 | 包含篩選器、庫存水準、開啟日期的產品搜尋 | `search_products(query, size, maxPrice)` | 唯讀，但需要您的即時API。 |
| 高風險的流程 | 購物車，預訂，帳戶動作，結帳 | `checkout(cartId)` | 登入工作階段和明確確認。 付款通常會傳回給個人或交給專用的商業通訊協定。 |

您越是朝著動作、登入使用者和付款前進，工具就越需要小心。

## WebMCP對個人代理程式有何幫助？

Adobe Experience Manager (AEM) Forms團隊在2026年10月對樣本權益執行了受控基準
應用程式。 與按一下並輸入指令碼相比，透過WebMCP工具完成表單所花的時間：

* **減少85%的執行時間：**&#x200B;中位數是4.25秒，而非28.09秒。
* 減少&#x200B;**71%的步驟：** 5個互動而非17個。

該測試涵蓋6個案例，每個案例3個執行，使用合成資料，並排除模型花在思考上的時間。 It
是在受控測試中的一種範例表單，而不是對上線網站結果的測量。 它會顯示方向： a
結構化工具比為人類眼睛建立的頁面更易於供個人代理使用。

## WebMCP目前處於什麼地位？

WebMCP在一年左右的時間內，已從提案變成實際使用：

* **2025年8月：**&#x200B;位Microsoft和Google的工程師發佈第一個WebMCP說明器。
* **2025年9月：** W3C Web Machine Learning Community Group將WebMCP加入其章程，以便將其開發為
開啟web standard。
* **2026年8月25日：** OpenAI在ChatGPT案頭應用程式中宣佈WebMCP支援。

截至2026年11月的支援：

| 瀏覽器或個人代理 | 狀態 |
|---|---|
| Google Chrome | Chrome 149的Origin試用版。 開發人員也可以使用Chrome旗標在本機開啟WebMCP。 |
| Microsoft Edge | Edge 150的Origin試用版。 |
| ChatGPT案頭應用程式 | 在應用程式的內建瀏覽器中，ChatGPT Work和Codex可以探索和使用頁面的WebMCP工具（OpenAI會呼叫網站工具）。 |
| Firefox | Mozilla的[位置](https://github.com/mozilla/standards-positions/issues/1412)是中立的。 |
| Safari | WebKit [反對](https://github.com/WebKit/standards-positions/issues/670)提案。 |

## 採用WebMCP前，您應該牢記什麼？

* **WebMCP是實驗性的。** 草稿規格仍在修訂中，API可以再次變更。
* **支援受限。** 目前主要在Chromium瀏覽器和ChatGPT案頭應用程式的內建瀏覽器中運作
瀏覽器。
* **它是數個通訊協定中的一個通訊協定。** 個人代理程式也使用MCP、通用Commerce通訊協定(UCP)和Agentic
Commerce通訊協定(ACP)，目前還不清楚哪些代理會最依賴這些通訊協定。
* **需要注意的動作。** 觸控式購物車、預約或帳戶需要登入工作階段的工具，以及確認步驟和
適當的安全性審查。
* **工具呼叫不會顯示在您的伺服器記錄檔中。** 工具會在訪客的瀏覽器中執行。 您的伺服器可能會看到
工具對您的API提出的請求，但沒有任何內容會將其標籤為個人代理程式的工具呼叫。 若要測量使用，請記錄每個
呼叫作為analytics事件。
* **協助工具排在前。** 大部分的個人代理程式仍會以人們的方式瀏覽頁面。 WebMCP是額外的
堅固、可存取的網站，而非替代網站。

## 您應該從哪裡開始？

1. **讓您的網站便於個人代理程式閱讀。** 簡潔易存取的頁面是每個代理程式賴以生存的基礎，
使用或不使用WebMCP。 [執行免費檢查](https://sitesoptimizer.live/agent-ready)代理程式可觸及的程度
並讀取您的網站。
1. 在您最有用的搜尋或篩選上&#x200B;**Pilot一個唯讀工具**。 風險很低，您很快就會學會的
個人代理程式是否使用它。
1. **測量個人代理程式活動，**&#x200B;包括工具呼叫，以便您檢視哪些專案有效。

## AEM Sites Optimizer如何提供協助？

[AEM Sites Optimizer](https://sitesoptimizer.live/)提供兩種測試機會，供個人代理程式使用您的頁面的兩種方式：
呼叫工具並讀取協助工具樹狀結構。 提供兩種功能的頁面是唯一可供每個代理程式可靠使用的頁面，
因此Sites Optimizer會將兩者視為一個工作。

### WebMCP整合（測試版）

WebMCP整合機會建議個人代理最有可能登陸的頁面（群組）使用WebMCP工具
並顯示在哪些頁面已經註冊它們。 您可以在自己的網站上預覽建議的工具
再部署。 這些工具是為您託管的：若要發佈這些工具，您通常會為每個頁面新增一個指令碼標籤
一次將資料放入您的共用head範本。 [瞭解WebMCP整合](https://sitesoptimizer.live/opportunities/webmcp-integration)

### 以代理程式為中心的協助工具(Beta)

許多個人代理程式依賴協助工具樹來瞭解頁面。 以代理程式為中心的協助工具機會檢查
無論該樹狀結構在您的頁面上是否可讀取，以讓代理程式能夠命名、尋找及處理您的元素。 修正它有所幫助
每個代理程式，包括無法呼叫WebMCP工具的代理。
[瞭解以代理程式為中心的協助工具](https://sitesoptimizer.live/opportunities/agent-centric-accessibility)

Sites Optimizer也為共同創新客戶提供了新的測試版標籤，向您的顯示個人代理程式流量
網站，以便測量結果。

## 常見問題

### WebMCP是否可協助SEO或AI 搜尋顯示？

不直接。 W3C說明程式和Chrome的檔案都不會將WebMCP顯示為排名或引文訊號。
WebMCP可協助個人代理程式完成其已到達之頁面上的工作。 尋找仍取決於可編目，
可存取的內容與常用的SEO基本介紹。

### 您可以在不影響訪客的情況下測試WebMCP嗎？

可以。 在Chrome中，`chrome://flags/#enable-webmcp-testing`旗標只會讓您自己的瀏覽器開啟WebMCP，因此您可以
請先在本機嘗試工具。 Chrome的團隊也提供測試擴充功能，例如「模型上下文工具檢查器」、
可讓您透過個人代理程式，使用純語言提示試用頁面的工具。 Chrome訪客只會取得WebMCP
在您註冊網站以進行origin試用並將其Token新增到您的頁面後。

### WebMCP工具是否會改變人類訪客的任何內容？

否。 註冊工具不會變更使用者看到的頁面。 在沒有WebMCP支援的瀏覽器中，註冊指令碼
會檢查API的工具不會執行任何動作。 使用者介面仍然是使用網站和工具的主要方式
為個人代理程式搭配此功能。

### 內容網站是否需要WebMCP？

不一定。 內容搜尋是最簡單的起點，您只需使用文章的靜態索引即可。
最大的收益來自動作密集型網站，例如電子商務、旅行預訂、軟體儀表板和複雜網站
forms：工具可讓個人代理程式省下許多步驟，並避免代價高昂的錯誤。 對於任何網站，協助工具都是第一位。

## 相關檔案

* [WebMCP直譯器、W3C Web Machine Learning社群群組](https://github.com/webmachinelearning/webmcp)
* [WebMCP、適用於開發人員的Chrome](https://developer.chrome.com/docs/ai/webmcp)
* [網站工具， ChatGPT學習](https://learn.chatgpt.com/docs/webmcp)
* [無障礙問題商機，AEM Sites Optimizer](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)

## 關於作者

**Quentin Yacoub**，Adobe的SEO/GEO專家

Quentin於2021年開始使用SEO。 他利用AEM建立工具，將傳統搜尋的有機效能最佳化
Sites Optimizer和AI驅動的Adobe Brand Visibility探索。

[連線至LinkedIn](https://www.linkedin.com/in/quentin-yacoub-seo-geo-specialist/)
