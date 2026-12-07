---
title: 什麼是個人AI代理？
description: 瞭解個人AI代理程式如何在網頁上尋找、閱讀和行動，以及如何為他們準備您的網站。
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 383
last-substantial-update: 2026-12-04
jira: KT-23353
hide: true
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '1833'
ht-degree: 1%
---
# 什麼是個人AI代理？ {#personal-ai-agent-overview}

作者：**Quentin Yacoub**，SEO/GEO專家

>[!VIDEO](https://video.tv.adobe.com/v/3509222/?captions=chi_hant&learn=on&enablevpops)

個人AI代理程式是一種AI助理，會從個人取得目標並在網路上為其完成目標。 它會使用自己的瀏覽器來搜尋、按一下並填寫表單，並在使用者關閉應用程式後繼續運作。 不像聊天機器人，它會讀取您的頁面來回答問題，代理程式會操作您的網站，因此它需要一個可以使用的介面。 讓您的頁面易於存取是最實用的準備方式，這些相同的修正也能協助人員。

**在此頁面上**

* [什麼是個人AI代理？](#what-is-a-personal-ai-agent)
* [使用者採用個人代理程式的速度有多快？](#adoption)
* [個人代理與AI聊天機器人有何不同？](#agent-vs-chatbot)
* [個人代理程式如何使用您的網站？](#how-agents-use-your-site)
* [為什麼協助工具對AI代理程式很重要？](#why-accessibility-matters)
* [如何判斷代理何時造訪您的網站？](#detecting-agents)
* [AEM Sites Optimizer如何提供協助？](#how-sites-optimizer-helps)
* [常見問題](#faq)
* [相關檔案](#related-documentation)

## 關鍵重點

* 個人代理代表個人行事。 他們不僅會回答問題；他們還會搜尋、按一下並填寫您網站上的表格。
* 操作瀏覽器的代理程式依賴頁面結構，與熒幕朗讀程式使用的協助工具樹狀結構相同。 清楚的名稱、標示的表單和穩定的版面配置讓代理人和人員更容易執行工作。
* 沒有單一訊號會顯示每個代理程式造訪。 結合CDN記錄、已簽署的請求、使用者代理、頁面信標和僅限代理的檔案，可得出較好的預估。

## 什麼是個人AI代理？ {#what-is-a-personal-ai-agent}

個人AI代理程式指代個人的助理。 您為其設定目標，例如「尋找價格低於$300且有好評的濃縮咖啡機並購買」，它會在網頁上執行各個步驟，直到完成工作為止。

設定個人代理與其他人工智慧工具不同的四個特徵：

* **需要目標，而不只是問題。** 此人描述的是結果，而不是搜尋。
* **它使用真正的瀏覽器。** 代理程式會在雲端中自己的電腦上執行，在那裡搜尋、點選和填寫表單。
* **永遠開啟。** 在使用者關閉應用程式後，此功能會持續運作，並可依排程執行工作。
* **它在動作之前先詢問。** 預訂、付款和訊息會等待個人的核准。

著名的範例包括Meta的Muse、OpenAI的點和Grok Bot。

## 使用者採用個人代理程式的速度有多快？ {#adoption}

直到最近，像這樣的代理大多是技術使用者的工具。 在2026年秋季，消費者版本很快就觸及大量受眾：

* **Muse：**&#x200B;在2026年9月8日推出的Muse後，美國和加拿大有超過1000萬人建立了Meta CEO Mark Zuckerberg在公司[10月21日盈利電話會議](https://finance.yahoo.com/technology/ai/articles/mark-zuckerberg-says-over-10-183219964.html)上表示。 大約六個星期。
* **點：** OpenAI [於2026年9月29日推出點](https://openai.com/index/introducing-dots/)。 10月11日，OpenAI的Thibault Sottiaux公佈有100萬個點正在為其使用者執行。 該數字會計入代理商，而非不重複人員。
* **Grok Bot：** Grok Bot在10月20日的SpaceX 2026年第三季度收益電話會議中顯示，在10月達到每週付費使用者800,000人，一個月增加一倍多。

## 個人代理與AI聊天機器人有何不同？ {#agent-vs-chatbot}

聊天機器人會在您與其交談時回答問題。 個人代理程式會在背景完成工作。 這種差異會改變每一個使用者對您網站的需求。

| | AI聊天機器人 | 個人代理 |
|---|---|---|
| 您給它的內容 | 問題 | 目標或長期工作 |
| 運作時 | 當您聊天時 | 即使應用程式在背景關閉 |
| 對您的網站有何作用 | 閱讀頁面並在答案中加以引用 | 搜尋、點選和填入表單 |
| 從您的網站中所需的專案 | 可讀取的內容 | 它可以操作的介面 |

某些聊天機器人可能已經瀏覽網頁，例如ChatGPT代理程式模式或Perplexity Comet。 新增功能是，個人代理人在背景自行採取行動，而不需要人員監視每個步驟。

## 個人代理程式如何使用您的網站？ {#how-agents-use-your-site}

典型的代理程式造訪有四個步驟，每個步驟都會中斷。

1. **尋找。** 代理程式通常透過AI 搜尋引擎找到您的網站，然後才會進入您的頁面。
1. **已讀取。** 這通常會像人一樣在瀏覽器中載入頁面。 有些代理程式也只能擷取原始HTML。
1. **實際** 它使用頁面的結構來尋找正確的按鈕或欄位，然後按一下並鍵入。
1. **確認。** 對於任何敏感專案（例如付款），都會將控制權交還給人員。

常見失敗點：

* **已封鎖的存取。** 防火牆或機器人挑戰可以在頁面載入之前停止代理程式。
* **隱藏的內容。** 僅擷取原始HTML的代理程式無法看到僅在JavaScript執行後出現的內容。
* **結構不清楚。** 沒有可存取名稱的圖示按鈕（例如遺失`aria-label`屬性）無法讓代理程式判斷按鈕的作用。 它可能會按錯一個專案。

![個人代理程式四步驟造訪的圖表。 尋找：通常會透過AI 搜尋引擎尋找您的網站。 閱讀：它會在其瀏覽器中載入頁面，或擷取原始HTML。 實際：它會使用頁面結構來尋找正確的按鈕或欄位。 確認：它會向人員傳回付款等敏感步驟。 當防火牆或機器人質詢封鎖代理程式，或內容僅在JavaScript執行後出現時，讀取步驟可能會失敗。 當圖示按鈕沒有可存取的名稱時，實際步驟可能會失敗。](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png){width="66%" align="center"}

*代理程式造訪有四個步驟。 多數失敗發生於讀取頁面或嘗試對其執行動作時。*

[檢視全尺寸圖表](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png)

## 為什麼協助工具對AI代理程式很重要？ {#why-accessibility-matters}

當使用者看到頁面時，操作瀏覽器的代理程式會讀取協助工具樹狀結構。 這是熒幕助讀程式使用的頁面結構化版本：每個元素的角色（例如標題、文字方塊或按鈕）及其名稱（例如「電子郵件」或「預約通話」）。 如果這些名稱遺漏或模稜兩可，代理程式必須猜測。

![一個表單的插圖顯示兩種方式。 個人看到的內容：標題為「預約示範」、「電子郵件」欄位和紅色「預約通話」按鈕的表單。 代理程式顯示的內容：相同表單的協助工具樹狀結構，其中列出主要區域、名為「預約示範」的標題、名為「電子郵件」的文字方塊以及名為「預約通話」的按鈕。](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png){align="center"}

*與某人看到它時的表單相同，且代理程式會讀取它。*

[檢視全尺寸圖表](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png)

四個領域最重要：

| 優先順序 | 其含義 |
|---|---|
| 清除名稱 | 使用實際連結和按鈕，標示它們實際執行的動作。 |
| 沒有任何阻礙 | 避免快顯視窗和隱藏內容的Cookie牆。 |
| 穩定的配置 | 內容在載入時若有所變更，可能會讓代理程式按錯內容。 |
| 已標籤的表單 | 為每個欄位提供可見的標籤，讓代理程式知道要輸入什麼。 |

這項工作不僅適用於代理程式。 相同的修正可讓您的網站更易於使用，包括使用熒幕閱讀程式和其他輔助技術的使用者。

## 如何判斷代理何時造訪您的網站？ {#detecting-agents}

偵測個人代理商比聽起來困難。 大多數不會識別自己，他們從看起來像一般訪客的雲端電腦瀏覽，分析標籤可能會錯過他們或將他們計為人。

沒有單一訊號可看到每個代理程式，因此請合併數個代理程式：

| 訊號 | 可顯示的內容 |
|---|---|
| CDN記錄 | 每個請求，包括從未執行JavaScript的AI爬蟲 |
| 已簽署的請求 | 使用網頁機器人驗證簽署其請求的代理。 OpenAI [檔案](https://developers.openai.com/commerce/agent-access)這適用於ChatGPT雲端瀏覽器的某些請求。 |
| 使用者代理 | 在使用者代理字串中自我命名的代理 |
| 頁面信標 | 在瀏覽器中載入頁面並執行標籤（例如Adobe Analytics）的代理 |
| 僅限代理程式的檔案 | 針對代理程式提出的檔案要求，例如`llms.txt`或Markdown版本的頁面。 人們很少要求這些，所以這是一個強烈的訊號。 |

每個訊號都有盲點。 它們一起為您提供每個代理程式的活動預估。

![將五種偵測代理程式造訪的方式組成圖表，其中每一種方式都會觀察造訪。 在請求本身中：當代理程式自我命名時的使用者代理字串，以及某些代理程式新增的網頁機器人驗證簽章。 在您的伺服器和CDN： CDN記錄檔，會記錄每個要求，包括從未執行JavaScript的AI爬蟲，以及要求僅限代理程式的檔案，例如llms.txt或Markdown版本的頁面。 在瀏覽器中：頁面信標（例如Adobe Analytics）只會顯示載入頁面並執行其標籤的訪客。 備註指出每個訊號都有盲點，並共同估計每個代理程式的造訪次數。](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png){width="66%" align="center"}

*每個訊號都會看到來自不同地點的代理程式造訪。 他們看不到每個代理程式。*

[檢視全尺寸圖表](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png)

## AEM Sites Optimizer如何提供協助？ {#how-sites-optimizer-helps}

AEM Sites Optimizer可偵測您網站上的協助工具問題，並根據網頁內容協助工具准則(WCAG)提供修正建議。 ASO University課程也指出，Sites Optimizer提供控制面板，可追蹤造訪您網站的私人代理人和他們所執行的任務。

### 協助工具問題機會

[協助工具問題機會](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)列出每個問題及其WCAG指引、其對使用者的影響、失敗元素及其出現在頁面上的位置。 AI產生的建議會顯示在&#x200B;**如何修正問題**&#x200B;下。 自動部署修正需要Sites Optimizer Ultimate；否則，**要求核准**&#x200B;會通知您的AEM網站管理員。 在套用變更之前，請檢視您網站的最新需求檔案。

## 常見問題 {#faq}

### 您應該封鎖個人代理程式嗎？

這屬於業務決策，但會刻意檢閱。 為不需要的機器人設定的防火牆或機器人挑戰也會在頁面載入之前阻止代理程式為真實客戶完成任務。

### 可存取的網站是否可保證代理程式完成其工作？

否。 協助工具可移除常見障礙，例如未命名的按鈕和未標籤的欄位，但代理程式仍可在網路層級封鎖，或遺漏僅透過JavaScript載入的內容。 代理商也會將付款等敏感步驟交還給個人。

## 相關檔案 {#related-documentation}

* [開始使用 AEM Sites Optimizer](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [協助工具問題機會](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [網頁內容可及性指引 (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [OpenAI開發人員檔案：代理程式存取](https://developers.openai.com/commerce/agent-access)
* [什麼是Poppy：個人代理程式通訊協定？](what-is-poppy-the-personal-agent-protocol.md)
* [什麼是WebMCP](what-is-webmcp.md)

## 關於作者

**Quentin Yacoub**，SEO/GEO專家

Quentin Yacoub是SEO和GEO專家，與AEM Sites Optimizer的工程團隊一起工作。
