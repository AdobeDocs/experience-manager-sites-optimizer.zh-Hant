---
title: 將Sites Optimizer與Jira整合
description: 瞭解如何準備Jira Cloud、將其連線到AEM Sites Optimizer，以及從機會問題中建立Jira票證（無論是否附有程式碼修補程式附件）。
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 02af6a1c4620fb1db77dbbb233ec9f7a1c8d5d9d
workflow-type: tm+mt
source-wordcount: '2746'
ht-degree: 2%
---

# 將Sites Optimizer與Jira整合

在不離開AEM Sites Optimizer的情況下將機會問題轉換為Jira票證。 每個票證都包含受影響的頁面、問題詳細資料和建議的修復，因此您的團隊可以在Jira中計畫和追蹤工作。 建議將程式碼修補程式用於選取的問題時，Sites Optimizer會將其附加至票證。

<!-- VIDEO TODO: end-to-end overview (connect, configure, create). Upload through Experience League, then replace this comment with the video shortcode using the hosted video ID. -->

>[!NOTE]
>
>整合僅適用於&#x200B;**Jira Cloud**&#x200B;網站。 不支援Jira資料中心和Jira伺服器。

<!-- CONFIRM: availability wording. Trial users get the integration by default. Confirm what to tell paid customers (enablement through the account team / CSE?). The Create Jira ticket dialog shows a Beta badge, so confirm whether to say Beta or Early Access. -->

>[!AVAILABILITY]
>
>如果您在&#x200B;**設定**&#x200B;中看不到&#x200B;**連線至Jira Cloud**，或是在支援的機會上&#x200B;**建立票證**，請聯絡您的帳戶團隊或客戶成功工程師。

## 運作方式 {#how-it-works}

設定整合需要三個階段：

| 測試 | 誰執行 | 位置 |
|---|---|---|
| [準備您的帳戶](#prerequisites) | Jira網站管理員和Adobe組織管理員 | Atlassian管理和Adobe Admin Console |
| [連線Jira並設定預設值](#configure-jira) | 授權連線的Sites Optimizer使用者 | Sites Optimizer中的&#x200B;**設定** |
| [建立票證](#create-tickets) | 任何從事商機工作的人 | 機會頁面 |

您可為組織完成前兩個階段一次。 之後，任何有權存取的人都可以從支援的機會中建立票證。

## 準備您的帳戶 {#prerequisites}

Sites Optimizer會代表授權連線的帳戶建立Jira票證。 連線之前，請先在Jira和Adobe中準備該帳戶。 這些步驟適用於每個Jira Cloud網站。

>[!TIP]
>
>使用專用服務帳戶進行連線，例如`aso-jira@yourcompany.com`，而不是個人帳戶。 個人帳戶有效果，但不建議使用：票證是代表該人建立，而連線取決於其存取權。

### 邀請帳戶至您的Jira網站 {#invite-to-jira}

1. 移至[admin.atlassian.com](https://admin.atlassian.com)，選取您的組織，然後選取&#x200B;**邀請使用者**。

   ![Atlassian管理概觀頁面，包含邀請使用者快速動作](./assets/jira-integration/atlassian-invite-users.png){align="center"}

1. 輸入帳戶的電子郵件地址。
1. 在&#x200B;**應用程式**&#x200B;清單中，尋找&#x200B;**Jira**&#x200B;並將&#x200B;**角色**&#x200B;設定為&#x200B;**使用者**。 請勿使用&#x200B;**Guest**，它只會提供一位指派空間的存取權。

   ![使用Jira角色設定為User](./assets/jira-integration/atlassian-invite-role-user.png){align="center"}的邀請使用者對話方塊

1. 將&#x200B;**群組成員資格**&#x200B;設定為預設Jira群組`jira-users-<site>`。 這會授與產品存取權及內建&#x200B;**成員**&#x200B;專案角色。

   ![已反白預設jira-users群組的群組成員資格清單](./assets/jira-integration/atlassian-invite-group-membership.png){align="center"}

1. 確認角色是&#x200B;**使用者**，群組是`jira-users-<site>`，然後選取&#x200B;**傳送邀請**。

受邀帳戶接受邀請並以Atlassian帳戶登入或建立。

>[!IMPORTANT]
>
>您希望Sites Optimizer建立票證的每個Jira專案中，都必須允許該帳戶建立問題。 如果您的專案使用自訂許可權配置，請要求您的Jira管理員授予該帳戶&#x200B;**建立問題**&#x200B;許可權。

### 授予帳戶存取Sites Optimizer的許可權 {#grant-aso-access}

授權Jira連線的帳戶必須能夠登入貴組織的Sites Optimizer。 您如何提供該存取權取決於您的Sites Optimizer計畫。

>[!BEGINTABS]

>[!TAB 付費客戶]

在Adobe Admin Console中將帳戶新增至AEM Sites Optimizer產品設定檔：

1. 移至[adminconsole.adobe.com](https://adminconsole.adobe.com)並選取&#x200B;**產品** > **Adobe Experience Manager Sites Optimizer**。
1. Select帳戶需要的產品設定檔。 所有Sites Optimizer產品設定檔中都提供Jira整合。

   ![Adobe Admin Console顯示Sites Optimizer產品設定檔](./assets/jira-integration/admin-console-product-profiles.png){align="center"}

1. 在&#x200B;**使用者**&#x200B;索引標籤Select，選取&#x200B;**新增使用者**，輸入帳戶的電子郵件地址，然後選取&#x200B;**儲存**。

如需有關產品設定檔和角色的詳細資訊，請參閱[管理使用者許可權](/help/documentation/manage-permissions.md)。

>[!TAB 試用客戶]

Sites Optimizer試用版的Admin Console中不包含Sites Optimizer產品設定檔。 相反地，該帳戶需要存取您Adobe組織中的Adobe Experience Manager：

1. 確認帳戶是Adobe組織中的使用者。
1. 請確定已為該帳戶指派至少一項產品的產品設定檔：

   * **Adobe Experience Manager as a Cloud Service**
   * **Adobe Experience Manager Managed Services**
   * **Adobe Experience Manager Edge Delivery Services**

   如果該帳戶沒有其中一個產品設定檔，請要求您的Adobe組織的系統管理員在[Adobe Admin Console](https://adminconsole.adobe.com)中指派一個。

1. 使用帳戶登入Sites Optimizer，並選取您的組織。 請參閱[Sites Optimizer試用版](/help/documentation/trial.md)。

>[!ENDTABS]

>[!IMPORTANT]
>
>在&#x200B;**它授權Jira連線之前，將帳戶新增到您的Adobe組織**。 否則，連線會失敗並顯示「您不是此組織的成員」。

## 連線Jira並設定票證預設值 {#configure-jira}

<!-- VIDEO TODO: connect and configure Jira (about 60 seconds). -->

### 連線至 Jira {#connect-to-jira}

<!-- CONFIRM: only an administrator can connect Jira and set ticket creation defaults? Carried over from PR #162; not confirmed. -->

1. 以您準備的帳戶登入Sites Optimizer。
1. Select **設定**&#x200B;並移至&#x200B;**連線至Jira Cloud**&#x200B;區段。 新連線顯示狀態&#x200B;**未連線**。

   ![顯示「連線至Jira Cloud」區段且狀態為「未連線」的設定頁面](./assets/jira-integration/settings-jira-not-connected.png){align="center"}

1. Select **連線至Jira Cloud**。
1. 在Atlassian頁面上，授權連線，並在提示時選取您的Jira網站。

   <!-- SCREENSHOT TODO: ![Atlassian authorization page listing the Jira site to connect](./assets/jira-integration/atlassian-authorize-site.png){align="center"} -->

當您返回Sites Optimizer時，狀態會變更為&#x200B;**已連線**，而區段會顯示&#x200B;**已連線的網站**&#x200B;以及您的Jira網站URL。

>[!NOTE]
>
>連線會套用至您的整個組織。 所有網站和使用者都會共用，而且在&#x200B;**設定**&#x200B;中所做的任何變更都會套用到每個人。 您可以一次連線一個Jira網站。 若要使用其他Jira網站，請先中斷目前網站的連線。

### 設定票證建立預設值 {#ticket-defaults}

連線後，請設定Sites Optimizer套用至每個票證的預設值。

![連線至Jira Cloud區段顯示[連線]狀態、連線的Jira網站以及票證建立預設表單](./assets/jira-integration/settings-ticket-defaults.png){align="center"}

| 欄位 | 必要 | 說明 |
|---|---|---|
| **專案** | 是 | 建立票證的Jira專案。 |
| **問題型別** | 是 | 新票證的Jira問題型別，例如&#x200B;**任務**。 可在選取專案後使用。 |
| **標籤** | 否 | 標籤已新增至每個票證，例如`aso`或`sites-optimizer`。 |
| **優先順序** | 否 | 預設票證優先順序，例如&#x200B;**高**、**Medium**&#x200B;或&#x200B;**低**。 |
| **上層問題（史詩）** | 否 | 連結票證的史詩索引鍵，例如`ASO-42`。 |

Select **儲存預設值**。 「票證預設已儲存」訊息會確認變更。

>[!IMPORTANT]
>
>您必須設定&#x200B;**專案**&#x200B;和&#x200B;**問題型別**，才能建立票證。 **優先順序**&#x200B;和&#x200B;**上層問題（史詩）**&#x200B;必須完全符合您的Jira值，包括大小寫。

您對預設值所做的變更只會套用至新票證。 您已經建立的票證不會變更。 當您建立票證時，可以變更該票證的任何這些值，而不會影響已儲存的預設值。

### 驗證連線 {#verify-connection}

確認設定可正常運作：

* **票證建立預設值**&#x200B;中的&#x200B;**專案**&#x200B;清單會顯示您的Jira專案。
* 從機會建立票證會傳回Jira票證索引鍵和連結。
* 如果針對問題建議了程式碼修補程式，票證會將其納入為附件。

### 管理連線 {#manage-connection}

使用&#x200B;**連線至Jira Cloud**&#x200B;區段中的按鈕來管理連線：

* **移至Jira**：開啟您連線的Jira網站。
* **重新連線到Jira**：當狀態為&#x200B;**需要重新授權**&#x200B;時出現。 Select它，並使用相同的Jira網站再次授權連線。
* **中斷連線**：在您確認&#x200B;**中斷連線Jira？**&#x200B;後，移除整合。 在再次連線之前，您無法再從商機建立票證。
* **清除預設值**：移除所有已儲存的預設值。 票證建立仍無法使用，直到您再次設定&#x200B;**專案**&#x200B;和&#x200B;**問題型別**。

### 疑難排解連線錯誤 {#connection-errors}

| 訊息 | 該做什麼 |
|---|---|
| 您不是此組織的成員。 在連線Jira之前，請要求您的管理員新增您。 | 將帳戶新增至您的Adobe組織和產品設定檔。 請參閱[將帳戶存取權授予Sites Optimizer](#grant-aso-access)。 |
| 您選取了不同的Jira網站。 請先中斷目前的連線，然後連線新站台。 | Select **中斷連線**，然後連線到您想要的Jira網站。 |
| 您的組織已建立與這個 Jira 網站的連線。 | 網站已連線。 開啟&#x200B;**設定**&#x200B;以檢閱連線。 |
| Jira授權被拒絕。 請再試一次，並在出現提示時授予存取權。 | Select **再次連線至Jira Cloud**&#x200B;並允許存取Atlassian頁面。 |
| 授權工作階段已過期。 請再次嘗試連線。 | Select **再次連線至Jira Cloud**，並在10分鐘內完成Atlassian授權。 |

## 從機會建立Jira票證 {#create-tickets}

您可以從下列七個機會建立票證：

* [缺少替代文字](/help/documentation/opportunities/missing-alt-text.md)
* [損壞的反向連結](/help/documentation/opportunities/broken-backlinks.md)
* [損壞的內部連結](/help/documentation/opportunities/broken-internal-links.md)
* [核心網站指標](/help/documentation/opportunities/core-web-vitals.md)
* [協助工具問題](/help/documentation/opportunities/accessibility-issues.md) （修正ARIA標籤）
* 顏色對比
* [Forms 無障礙問題](/help/documentation/opportunities/forms-accessibility-issues.md)

<!-- CONFIRM: the docs repo has no page for the Color contrast opportunity (accessibility-issues.md does not mention it). Link it once a page exists. -->

本文範例使用遺失替代文字、中斷的背景連結和核心網頁重要內容。 其他商機的步驟相同。

<!-- VIDEO TODO: create a ticket from an opportunity (about 60-90 seconds). -->

### 建立票證 {#create-a-ticket}

每個支援商機的步驟都相同。

1. 開啟商機並選取一或多個問題。
1. Select **建立票證**。

   如果Jira未連線，頁面會改為顯示&#x200B;**設定Jira**。 Select可在&#x200B;**設定**&#x200B;中開啟Jira區段，然後完成[連線Jira並設定票證預設值](#configure-jira)。

1. 在&#x200B;**建立Jira票證**&#x200B;對話方塊中，檢閱票證詳細資料。 此對話方塊會預先填寫您的預設值和選取的問題。
1. 選取「**建立**」。

此對話方塊包含以下欄位：

| 欄位 | 說明 |
|---|---|
| **票證名稱** | 票證摘要。 必要。 |
| **標籤** | 標籤已新增到Jira票證。 |
| **專案** | Jira專案。 必要。 |
| **優先順序** | 票證優先順序。 |
| **問題型別** | Jira問題型別。 必要。 Select專案優先。 |
| **Epic （父系）** | 父級史詩的金鑰，例如`ASO-42`。 |
| **問題名稱**&#x200B;和&#x200B;**問題說明** | 每個選定問題各一組。 編輯票證以調整票證對每個問題的說明。 |

Sites Optimizer會建立票證並顯示「已建立Jira票證」。 票證的Jira金鑰將作為連結出現在問題清單的&#x200B;**票證連結**&#x200B;欄中。 Select此連結可在Jira中開啟票證。 無票證的問題會顯示破折號(-)。

![遺失Alt文字問題清單，其中票證連結欄顯示針對問題建立的Jira票證的金鑰](./assets/jira-integration/ticket-link-column.png){align="center"}

>[!NOTE]
>
>當您選取多個問題時，Sites Optimizer會建立&#x200B;**一個群組票證**，其中列出每個選取的問題。 它不會為每個問題建立單獨的票證。 每個問題只能屬於一個票證。 未選取問題，或任何選取的問題已有票證時，**建立票證**&#x200B;已停用。 清除已顯示票證連結的問題，然後選取&#x200B;**建立票證**。

<!-- CONFIRM: the Accessibility dialog uses a single Title and Description editor (with Preview) instead of per-issue Issue Name/Issue Description cards. Decide whether to call this out. Also confirm the accessibility code-fix attachment wording: it is attached only when the code-patch auto-fix is enabled. -->

在&#x200B;**問題說明**&#x200B;與&#x200B;**說明**&#x200B;欄位中，您可以使用Markdown，例如`**bold**`、`*italic*`、`- bullets`以及編號清單。 切換至&#x200B;**預覽**&#x200B;以檢查格式。

下列範例會使用每個Sites Optimizer客戶都可使用的機會，因此您在任何計畫中都會看到相同的體驗。 第一個範例會針對一個問題建立票證，第二個範例會針對多個問題同時建立票證，第三個範例會顯示具有程式碼修補附件的票證。

### 範例：建立一個問題的票證 {#example-single-issue}

當某個修正需要其擁有者或到期日時，使用單一問題票證。 此範例使用&#x200B;**遺漏替代文字**。

1. 開啟&#x200B;**遺失替代文字**&#x200B;並選取一個影像。

   ![已選取一個影像，且可使用「建立票證」動作時，遺失替代文字機會](./assets/jira-integration/alt-text-select-issue.png){align="center"}

1. Select **建立票證**。
1. 在&#x200B;**建立Jira票證**&#x200B;對話方塊中，保留預先填入的&#x200B;**票證名稱** （例如`[ASO] Missing alt text – found on https://www.adobe.com/tw/products/photoshop/generative-fill.html`），或加以編輯。
1. 檢閱&#x200B;**問題名稱**&#x200B;和&#x200B;**問題說明**。 說明列出&#x200B;**頁面URL**、**影像URL**&#x200B;和&#x200B;**建議的替代文字**。

   ![建立Jira票證對話方塊，用於缺少顯示票證名稱、專案、問題型別和一個問題區塊的替代文字](./assets/jira-integration/alt-text-dialog.png){align="center"}

1. 選取「**建立**」。

Jira票證會列出受影響的頁面，然後是問題：

```markdown
**Affected pages:**
- https://www.adobe.com/tw/products/photoshop/generative-fill.html

---

**[ASO] Missing alt text – found on https://www.adobe.com/tw/products/photoshop/generative-fill.html**

**Page URL:** https://www.adobe.com/tw/products/photoshop/generative-fill.html

**Image URL:** https://www.adobe.com/tw/cc-shared/fragments/products/photoshop/generative-fill/personalization/media_1986ceaab1420f3df0c4ff92b962e01bd402c0d53.jpg?width=750&format=jpg&optimize=medium

**Suggested alt text:** Photoshop Generate Similar displays three variations of a red-and-green tomato on a plate.
```

![Jira票證是由一個遺失的替代文字問題所建立，顯示受影響的頁面、影像URL以及建議的替代文字](./assets/jira-integration/alt-text-jira-ticket.png){align="center"}

### 範例：為多個問題建立一個票證 {#example-multiple-issues}

當一個團隊一起修復多個問題時，使用分組票證。 此範例使用&#x200B;**中斷的背景連結**。

1. 開啟&#x200B;**已中斷的反向連結**&#x200B;並選取數個反向連結。
1. Select **建立票證**。
1. 在&#x200B;**建立Jira票證**&#x200B;對話方塊中，檢閱&#x200B;**票證名稱**。 選取數個問題後，會顯示受影響頁面的數量，例如`[ASO] Broken backlink found – 2 pages`。 此對話方塊會針對每個選取的回溯連結顯示一個&#x200B;**問題名稱**&#x200B;和&#x200B;**問題說明**&#x200B;配對。

   ![針對中斷的背景連結建立Jira票證對話方塊，針對每個選取的背景連結顯示一個票證名稱和一個問題區塊](./assets/jira-integration/broken-backlinks-dialog.png){align="center"}

1. 針對每個反向連結，檢閱&#x200B;**中斷的目標URL**&#x200B;和&#x200B;**建議的重新導向**。 當可用時，說明也包含&#x200B;**AI基本原則**。 如果您編輯了商機中建議的重新導向，票證就會使用您編輯過的URL。
1. 選取「**建立**」。

Sites Optimizer會建立一個票證。 其中會列出反向連結頁面，然後是每個反向連結的區段。 橫線分隔區段：

```markdown
**Referring pages:**

- https://archive.nytimes.com/www.nytimes.com/library/cyber/qa/101797qa.html
- https://www.theguardian.com/education/gcses2003/0,13395,976930,00.html

---

**[ASO] Broken backlink found – https://www.adobe.com/support/flash/how/subjects/jpdemo/**

**Broken target URL:** https://www.adobe.com/support/flash/how/subjects/jpdemo/

**Suggested redirect:** https://www.adobe.com/tw/support/flash/

---

**[ASO] Broken backlink found – https://www.adobe.com/shockwave/download/download.cgi?P1_Prod_Version=ShockwaveFlash&P5_Language=English**

**Broken target URL:** https://www.adobe.com/shockwave/download/download.cgi?P1_Prod_Version=ShockwaveFlash&P5_Language=English

**Suggested redirect:** https://www.adobe.com/tw/shockwave/download/
```

![Jira票證是從兩個中斷的背景連結建立的，其中顯示反向連結頁面和每個背景連結的區段](./assets/jira-integration/broken-backlinks-jira-ticket.png){align="center"}

兩個反向連結現在在&#x200B;**票證連結**&#x200B;欄中顯示相同的Jira金鑰，因為它們屬於一個已分組的票證。

![中斷的反向連結問題清單，其票證中兩個反向連結的Jira票證索引鍵與[票證]連結欄中所顯示的相同](./assets/jira-integration/broken-backlinks-ticket-links.png){align="center"}

### 範例：含有程式碼修補附件的票證 {#example-core-web-vitals}

當Sites Optimizer為所選問題建議程式碼修補程式時，該修補程式會附加至Jira票證。 如果套用多個修補程式，則會將它們合併到一個檔案中，以便開發人員檢閱和套用變更。 核心網頁動態是常見範例。

1. 開啟&#x200B;**核心Web重要專案**，並選取您要修正的頁面。
1. Select **建立票證**。
1. 在對話方塊中，檢閱&#x200B;**票證名稱** （例如`[ASO] Core Web Vitals issue – 2 affected pages`），以及每個頁面的詳細資料：

   * **頁面**
   * **案頭問題**：案頭上的失敗量度及其值。
   * **行動裝置問題**：行動裝置上的失敗量度及其值。
   * **建議**：頁面的建議修正。

   ![為顯示票證欄位的核心Web重要內容建立Jira票證對話方塊，並針對一個受影響的頁面，建立案頭問題、行動問題和建議](./assets/jira-integration/cwv-dialog.png){align="center"}

1. 選取「**建立**」。

如果建議為所選頁面使用程式碼修補程式，則會以單一`.diff`檔案的形式附加至票證。 票證最多包含一個附件，最大為3 MB。 如果沒有建議使用修補程式，Sites Optimizer仍會建立包含詳細資訊和建議的票證，但不含附件。

>[!NOTE]
>
>如果您選取範圍的合併程式碼修補程式大於3 MB，則無法建立票證。 Select會減少頁面數量，並重新建立票證。

![從核心Web虛擬物件建立的Jira票證，與[附件]區段中的合併程式碼修補程式檔案](./assets/jira-integration/cwv-jira-ticket-attachment.png){align="center"}

從Jira票證下載`.diff`檔案，並將其套用至您的程式碼存放庫，例如`git apply`。 此檔案包含每個所選頁面的修正程式：

![合併的程式碼修補程式檔案，顯示選取的兩個頁面每一個有一個變更](./assets/jira-integration/cwv-diff-file.png){align="center"}

合併變更前，請先檢閱變更。 如需詳細指引，請參閱[準備程式碼修補程式](/help/documentation/opportunities/preparing-code-patches.md)。

## 每個票證包含的內容 {#ticket-contents}

| 機會 | 票證詳細資料 |
|---|---|
| 缺少替代文字 | 受影響的頁面，以及每個影像的頁面URL、影像URL和建議的替代文字。 |
| 損壞的反向連結 | 反向連結頁面，以及每個反向連結中斷的目標URL和建議的重新導向。 AI基本原理在可用時。 |
| 損壞的內部連結 | 反向連結頁面，以及每個連結中斷的目標URL和建議的重新導向。 AI基本原理在可用時。 |
| 核心網站指標 | 受影響的頁面，以及每個頁面的案頭問題、行動問題和建議。 建議的程式碼修補程式已附加至票證。 |
| 協助工具問題（修正ARIA標籤）、色彩對比和Forms協助工具問題 | 受影響的URL、問題說明、錯誤HTML的位置以及建議的修正。 程式碼修正可用時，會附加至票證。 |

## 疑難排解票證建立 {#ticket-errors}

如果Sites Optimizer顯示「無法建立Jira票證」，請檢查以下專案：

* **專案和問題型別**：選取的專案和問題型別仍然存在於Jira中，而且連線的帳戶可以在該專案中建立問題。
* **必填欄位**： Jira專案不需要Sites Optimizer未填入的額外欄位，例如自訂必填欄位。 選擇不含額外必填欄位的專案或問題型別，或要求Jira管理員將這些欄位設為選用欄位。
* **優先順序和父系**： **優先順序**&#x200B;和&#x200B;**Epic （父系）**&#x200B;完全符合Jira網站中存在的值，包括大寫。
* **附件大小**：對於具有程式碼修補程式的票證，合併修補程式為3 MB或更小。 Select可減少問題，然後再試一次。
* **連線狀態**：在&#x200B;**設定**&#x200B;中，**連線至Jira Cloud**&#x200B;狀態為&#x200B;**已連線**。 如果它顯示&#x200B;**需要重新授權**，請選取&#x200B;**重新連線到Jira**。

## 常見問題 {#faq}

+++我可以為每個問題建立一個票證，而不是一個分組票證？

否。 選取多個問題一律會建立一個群組票證。

+++

+++我可以變更一個票證的專案或問題型別嗎？

可以。 在&#x200B;**建立Jira票證**&#x200B;對話方塊中變更&#x200B;**專案**&#x200B;或&#x200B;**問題型別**。 此變更僅套用至該票證。 若要變更所有新票證的預設值，請在&#x200B;**設定**&#x200B;中更新&#x200B;**票證建立預設值**。

+++

+++Sites Optimizer是否會顯示Jira票證的狀態？

Sites Optimizer在問題清單的&#x200B;**票證連結**&#x200B;欄中顯示指向Jira票證的連結。 在Jira中管理票證本身，包括其狀態、受指派人和評論。

+++

+++我可以使用Jira資料中心或Jira伺服器嗎？

否。 整合僅支援Jira Cloud。

+++

## 另請參閱 {#also-see}

* [Sites Optimizer 設定](/help/documentation/settings.md)
* [機會概觀](/help/documentation/opportunities/overview.md)
* [準備程式碼修補程式](/help/documentation/opportunities/preparing-code-patches.md)
