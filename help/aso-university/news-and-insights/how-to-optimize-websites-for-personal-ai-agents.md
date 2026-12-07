---
title: 如何為個人AI代理程式最佳化網站？
description: 瞭解如何協助個人AI代理存取、讀取和使用您的網站，以及如何測試其進度。
role: Developer, User
level: Beginner, Intermediate, Experienced
last-substantial-update: 2026-12-04
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2331'
ht-degree: 1%
---
# 如何為個人AI代理程式最佳化網站？

作者：**Quentin Yacoub**，SEO/GEO專家

為了最佳化個人AI代理程式的網站，請確定代理程式可以存取您的頁面、讀取您的關鍵內容（即使他們沒有執行JavaScript），並操作您的按鈕和表單。 ASO University課程將此工作稱為Personal Agent Optimization (PAO)，這是一個新術語，而非業界標準。 PAO以搜尋引擎最佳化(SEO)和產生式引擎最佳化(GEO)為基礎，因為代理商仍必須先找到您的網站。 您測量成功的方式會有改變：由代理程式完成的工作（例如預訂或購買）決定，而非由點按或引文決定。

**在此頁面上**

* [什麼是Personal Agent Optimization (PAO)？](#what-is-pao)
* [PAO與SEO和GEO有何不同？](#pao-vs-seo-geo)
* [如何確定代理程式可到達您的網站？](#access)
* [如何確定代理可以讀取您的內容？](#read)
* [您如何協助代理使用您的按鈕和表格？](#interact)
* [您應該從哪裡開始？](#where-to-start)
* [AEM Sites Optimizer如何提供協助？](#how-sites-optimizer-helps)
* [常見問題](#faq)
* [相關檔案](#related-documentation)

## 關鍵重點

* 個人代理不只是讀取您的網站。 他們使用它來為某人完成任務，因此成功是完成任務，例如預訂或購買。
* 大部分的問題都歸於三個方面：代理程式無法存取頁面、無法看到內容或無法操作按鈕和表單。
* 協助工具可協助代理人和人員，但良好的協助工具分數無法證明代理成功。 使用真正的代理程式測試您的關鍵歷程。

## 什麼是Personal Agent Optimization (PAO)？ {#what-is-pao}

個人代理最佳化(PAO)是讓個人代理輕鬆尋找、存取、讀取及使用您的網站，以便他們完成所到之工作的工作。 個人代理是AI助理，負責從個人那裡獲得目標（例如預約表格或購買產品），並在網路上為他們完成該目標。 術語來自ASO University課程的主講人。 這是新功能，尚未成為業界標準。

PAO最容易遵循代理商的作業順序：

1. **尋找。** 代理程式在搜尋網頁時尋找您的網站。 這是SEO和GEO的工作。
1. **存取。** 代理程式到達您的頁面時沒有封鎖、挑戰或死結。
1. **已讀取。** 代理程式會看到您的內容，包括價格和日期。
1. **互動。** 您的搜尋、按鈕和表單適用於代理程式。
1. **曲目。** 您可以檢視哪些代理程式造訪且失敗的位置。

存取、讀取和互動是核心。 重要的是他們導致的結果：預訂、註冊、回答或購買。

![依序的個人代理程式最佳化圖表。 之前：尋找，代表在搜尋網頁時可在此找到您的網站，這就是SEO和GEO的工作。 然後是核心，三個步驟：存取，其中代理程式可順利進入網站，沒有封鎖、挑戰或死結；讀取，其中代理程式可檢視內容、價格和日期；互動，其中搜尋、按鈕和表單適用於代理程式。 核心會以已完成的任務結束：預訂、註冊、回應或購買。 之後：追蹤您看到哪些代理程式造訪及失敗的位置。](assets/how-to-optimize-websites-for-personal-ai-agents/fig-1-pao-in-order.png){width="66%" align="center"}

*首先要尋找您的網站，但三個核心步驟決定代理程式是否完成工作。*

## PAO與SEO和GEO有何不同？ {#pao-vs-seo-geo}

PAO不會取代SEO或GEO。 它以這些事件為基礎，因為代理程式必須先找到您的網站並加以閱讀，它才能採取行動。 差異在於使用者使用您的網站，以及網站運作時您獲得的內容。

| | SEO | 地理 | PAO |
|---|---|---|---|
| 誰使用您的網站 | 搜尋引擎 | 產生式引擎 | 個人代理 |
| 他們的工作 | 抓取、編制網頁索引及排名 | 閱讀您的頁面，並在答案中引用這些頁面 | 使用您的網站完成任務 |
| 所依賴的專案 | 可以抓取和編制索引的頁面 | 可讀取、結構化、可引述的內容 | 存取、介面代理程式可以操作，以及代理程式通訊協定 |
| 您贏了什麼 | 按一下 | 引文 | 預訂、購買或註冊 |

您已進行的搜尋和內容工作會移轉過來。 新增功能是讓代理程式通過，並為他們提供可以操作的介面。

## 如何確定代理程式可到達您的網站？ {#access}

存取權從決定開始：您要歡迎哪些代理程式？ 只要您的設定實際套用您所做的選擇，封鎖某些代理程式就是有效的選擇。

根據簡報者的經驗，目前最常見的封鎖程式不是robots.txt。 這是內容傳遞網路(CDN)或防火牆。 OpenAI自己的指引也指出，防火牆可以[封鎖或中斷其雲端瀏覽器](https://developers.openai.com/commerce/agent-access)。 要檢查的三種情況：

| 哪些因素阻礙了 | 該做什麼 |
|---|---|
| **機器人挑戰。** 驗證碼或JavaScript挑戰會在頁面載入之前停止代理程式的瀏覽器。 | 讓您歡迎代理程式通過您的CDN和防火牆。 |
| **您未選擇的預設值。** 自2026年9月15日起，[個新的Cloudflare網域會在顯示廣告的頁面上封鎖分類為「代理程式」或「訓練」的機器人](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/)，而繼續允許搜尋機器人。 客戶可以變更設定。 | 檢查您的CDN的AI機器人設定。 |
| **無人傳送之名稱的規則。** 有些個人代理程式會使用一般的Chrome使用者代理程式來瀏覽，因此為代理程式名稱編寫的robots.txt規則會遺漏這些規則。 | 不要只依賴robots.txt。 |

### 快速檢查：在您的記錄檔中尋找代理程式

以下是OpenAI的Dots代理程式真實提出的請求，取自簡報者2026年11月的測試網站記錄：

```text
GET /barista-one -> 200
User-Agent: Mozilla/5.0 (X11; Linux x86_64) ... Chrome/156.0.0.0 Safari/537.36
Signature-Agent: "https://chatgpt.com"
```

使用者代理程式看起來像Linux上的普通Chrome瀏覽器，所以尋找OpenAI機器人名稱的規則無法比對它。 `Signature-Agent`標頭是可提供的內容： OpenAI [檔案](https://developers.openai.com/commerce/agent-access)，若來自ChatGPT雲端瀏覽器的請求可包含此標頭的簽名。 然後檢查網站傳回的狀態碼。 200表示代理程式已通過。 403表示它已被封鎖。

## 如何確定代理可以讀取您的內容？ {#read}

代理程式一旦登入，就必須看到您的內容。 有些代理程式會先讀取原始HTML，而不執行JavaScript。 如果您的頁面透過JavaScript載入關鍵內容（例如價格），則HTML可以是空殼層：

```html
<body>
  <div id="root"></div>
  <script src="/app.js"></script>
</body>
```

對於僅讀取此HTML的代理程式，頁面沒有產品、沒有價格且沒有按鈕。 在主持人測試中，Meta Muse花了兩倍的時間尋找JavaScript載入的價格。

若要讓您的內容可讀取：

* **在伺服器上轉譯金鑰頁面，或使用靜態頁面，**，讓內容從一開始就在HTML中。
* **保持金鑰內容可見，而不需登入、Cookie牆壁或插入式連結**。
* **使用清晰的標題，並將價格和日期寫入文字，**&#x200B;以便輕鬆找到詳細資料。

## 您如何協助代理使用您的按鈕和表格？ {#interact}

若要採取行動，操作瀏覽器的代理程式會讀取頁面的協助工具樹狀結構。 這是熒幕助讀程式使用的結構：每個元素的角色（例如按鈕或文字方塊）及其名稱（例如「加入購物車」）。 這讓協助工具成為最安全的選擇，而且它首先幫助人們。

名稱必須符合每個按鈕的作用。 在2026年11月主持人對四名個人代理人的測試中，每個代理人都必須將產品新增到購物車：

* **名稱已交換。** 當購物車按鈕命名為「加入願望清單」而願望清單按鈕命名為「加入購物車」時，代理程式在10次回合中的5次中先按一下願望清單。 這五人都已將產品放入購物車，但在「付款」或「刪除」按鈕上，無法復原錯誤的點按。
* **沒有名稱。** 當圖示按鈕完全沒有名稱時，代理程式會在12次執行中的0次中先按一下願望清單。

這是個小測試，但教訓是明確的：錯誤的名稱可能比沒有名稱更糟糕。 不過，遺漏的名稱不是問題所在。 代理程式可能透過圖示進行推測，但熒幕助讀程式無法。

![程式碼代理程式讀取時以三種不同方式命名的兩個圖示按鈕（購物車和心臟）的插圖。 交換的名稱：購物車按鈕的名稱為新增到願望清單，而心形按鈕新增到購物車。 在簡報者的測試中，代理程式在10次執行中的5次中，先按一下願望清單。 沒有名稱：這兩個按鈕都沒有名稱，代理程式在12次執行中的0次中先按一下願望清單，但熒幕閱讀器無法從其圖片猜出按鈕的名稱。 符合的名稱：購物車按鈕命名為Add to cart，心形按鈕Add to wishlist適用於代理程式和熒幕朗讀程式。](assets/how-to-optimize-websites-for-personal-ai-agents/fig-3-wrong-label.png){width="66%" align="center"}

*錯誤的名稱會誤導代理程式，而不是沒有名稱，而且只有符合的名稱才適合熒幕朗讀程式。*

另有三個因素可能對此造成阻礙：

* **僅限圖示按鈕。** 為每個按鈕和連結指定與其功能相符的明確名稱。
* **快顯視窗。** 在2026年10月的簡報者WebMCP效能指標中，Cookie橫幅封鎖了Gemini。 讓快顯視窗遠離代理程式需要的按鈕。
* **沒有標籤的Forms。** 沒有可見標籤的欄位讓代理程式猜測要輸入什麼。 為每個欄位指定可見標籤。

請牢記一個限制：協助工具分數會檢查先決條件，而非結果。 良好的分數表示基本功能已準備就緒，而非代理程式可完成工作。 使用真正的代理程式測試您的關鍵歷程。

## 您應該從哪裡開始？ {#where-to-start}

1. **檢查存取權。** 請確定代理程式可以存取您的網站，沒有CDN區塊、機器人挑戰或僅限JavaScript的內容。
1. **測試金鑰歷程。** 使用真正的代理程式執行您最重要的工作，並瞭解這些工作受困於何處。 協助工具修正會移除許多封鎖程式。
1. **個實驗，然後測量。** 嘗試尚未驗證的內容，例如網頁的Markdown版本、llms.txt或WebMCP，並測量每個版本帶來的成果。
1. **追蹤代理程式。** 結合Analytics、僅限代理程式的檔案和CDN記錄。 他們不會單獨看見所有專案。

代理程式正在快速變更，因此請繼續測試哪些專案可在您的網站上運作。

## AEM Sites Optimizer如何提供協助？ {#how-sites-optimizer-helps}

從修正協助工具問題，到測試您的網站為個人代理程式準備就緒的程度，AEM Sites Optimizer都可以透過上述幾個步驟提供協助。

### 協助工具問題機會

[協助工具問題機會](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)會找出您網站上的協助工具問題，並將每個問題對應至網頁內容協助工具准則(WCAG)。 對於每個問題，它都會在&#x200B;**如何修正問題**&#x200B;下顯示准則、對使用者的影響、失敗的元素以及它們在頁面上的顯示位置，以及AI產生的建議。 自動部署修正需要Sites Optimizer Ultimate。 否則，**要求核准**&#x200B;會傳送電子郵件給您的AEM網站管理員，其中包含修正的詳細資料。

### Personal Agent Optimization (beta)

「個人代理最佳化」適用於Co-Innovation客戶，提供測試版版本。 它會顯示哪些個人代理程式造訪您的網站，以及他們失敗的位置；讓真正的代理程式測試您的關鍵工作，以評估網站的準備程度，並建議其修正發現的每個問題。 **整備**&#x200B;索引標籤將分數分成本文涵蓋的相同區域：存取、讀取和互動，加上&#x200B;**代理程式測試**&#x200B;分數。

![示範網站frescopa.coffee的AEM Sites Optimizer中「個人代理程式最佳化」頁面（在「整備」標籤上）標示範例資料。 整合分數為51 （滿分100分）來自2026年11月12日由Muse進行的包含5項任務的測試。 此分數分為Access 14.4 （共25分）、Read 15.5 （共25分）、Interact 6.2 （共25分）和Agent test 15 （共25分）。 注意事項顯示Muse在上次測試中完成5個工作中的2個，並附有19個高優先順序修正的連結。](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png){align="center"}

*個人代理程式最佳化(Beta)中的[整備]索引標籤。 frescopa.coffee是Adobe的示範網站，數字為範例資料。 [檢視完整大小的熒幕擷圖](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png)。*

若要檢視您自己的網站對個人代理程式的準備程度，請在sitesoptimizer.live[&#128279;](https://sitesoptimizer.live/)上執行免費檢查。 輸入您的網域；不需要登入。

## 常見問題 {#faq}

### 您可以讓個人代理進入，而不讓每個機器人進入嗎？

可以，只要您的CDN或防火牆能檢查誰在詢問。 由於某些代理程式使用普通的瀏覽器使用者代理程式，因此僅以使用者代理程式為基礎的規則無法將其從清單中移除。 有些代理程式會使用網頁機器人驗證簽署其請求，您的CDN可驗證此簽名。 OpenAI，例如[檔案](https://developers.openai.com/commerce/agent-access)，可以簽署ChatGPT雲端瀏覽器的要求，而且Akamai、Cloudflare、HUMAN和Vercel會自動驗證這些簽名。 Cloudflare也可讓您[依類別](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/)管理AI流量：搜尋、代理程式和訓練。

### 您需要llms.txt或WebMCP嗎？

不一定。 兩者都值得測試，但尚未得到證實。 [llms.txt](https://llmstxt.org/)是Markdown檔案的提案，可協助代理使用網站，也建議提供您網頁的Markdown版本。 [WebMCP](https://webmachinelearning.github.io/webmcp/)是來自W3C社群群組的草稿JavaScript API，可讓網站將其功能提供給代理程式作為他們可以呼叫的工具。 將兩者視為實驗：新增一個實驗，然後測量哪些變更。

## 相關檔案 {#related-documentation}

* [開始使用 AEM Sites Optimizer](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [協助工具問題機會](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [網頁內容可及性指引 (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [OpenAI開發人員檔案：代理程式存取](https://developers.openai.com/commerce/agent-access)
* [Cloudflare變更記錄檔：管理AI流量的新選項](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/)
* [llms.txt提案](https://llmstxt.org/)
* [WebMCP草稿規格](https://webmachinelearning.github.io/webmcp/)

## 關於作者

**Quentin Yacoub**，SEO/GEO專家

Quentin Yacoub是SEO和GEO專家，與AEM Sites Optimizer的工程團隊一起工作。
