---
title: 在預檢中執行稽核
description: 了解如何針對您的頁面執行預檢稽核。
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: baa8fd421a1e8c13fe6a3ee1f3c825cc330d8aae
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 17%
---

# 預檢中的稽核

預檢會稽核您的頁面，以便在發佈之前提供增強內容品質的機會。 與自動掃描不同，您可以選擇要執行稽核的時間，以便在準備就緒時分析頁面。

![具有「分析」頁面按鈕的「預檢」登陸畫面](./assets/audits/hero.png){align="center"}

若要在預檢中執行網頁稽核，請執行下列動作：

1. 在您的[製作環境](./access-preflight.md) 中 (通用編輯器、文件型製作或 AEM Sites 頁面編輯器) 開啟您要稽核的頁面。
1. 開啟[預檢面板](./access-preflight.md)。 預檢會開啟至&#x200B;**執行效能整備稽核**&#x200B;登陸畫面。
1. 如有需要，請開啟&#x200B;**選項** （滑桿圖示）以將網站導覽連結包含在內部連結稽核中。 此設定預設為關閉。 視您的環境而定，**選項**&#x200B;會出現在標頭或&#x200B;**更多動作** (**...**)中。 請參閱[包含網站導覽連結](./opportunities/seo/internal-links.md#include-site-navigation-links)。
1. Select **分析頁面**。 「預檢」會在目前頁面上執行其所有稽核，並開啟結果控制面板，其中顯示已通過的稽核百分比，以及找到的機會（依類別分組）。

若要瞭解預覽結果並識別最佳化機會，請參閱預檢中的[稽核結果](./audit-results.md)。

## 使用整合式預檢按鈕

如果您的作者環境正在執行[AEM 2026.7.0 （發行版本27083）](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-cloud-service/content/release-notes/maintenance/2026/2026-7-0#release-27083)或更新版本，Preflight內建在AEM Sites頁面編輯器工具列中。 Select **預檢**&#x200B;圖示（「播放」按鈕）以開啟目前頁面的面板，然後選取「**分析頁面**」以執行稽核。

>[!VIDEO](https://video.tv.adobe.com/v/3496629?learn=on&enablevpops)

## 繼續上一個工作階段

預檢會記住您最近的執行，因此如果您離開並返回，就不必重新執行稽核。

* 如果您在&#x200B;**相同瀏覽器標籤** （包括重新整理後）中重新開啟「預檢」面板，「預檢」會自動載入您上次執行的結果。
* 如果您在新標籤中或在關閉瀏覽器&#x200B;**後傳回**，登入畫面會在&#x200B;**分析頁面**&#x200B;旁顯示&#x200B;**繼續上一個工作階段**&#x200B;按鈕。 Select **繼續上一個工作階段**&#x200B;以重新載入您最近的結果，或選取&#x200B;**分析頁面**&#x200B;以開始新的執行。

預檢會個別追蹤每個頁面的最新執行，因此&#x200B;**繼續上一個工作階段**&#x200B;一律會為您所在的頁面重新載入上一個執行。

當您重新載入前一個回合時，標題會顯示該回合執行的時間長度，例如&#x200B;*2分鐘前*&#x200B;或&#x200B;*昨天*，因此您可以一眼就知道結果目前的狀況。 標籤會隨著時間推移而更新，並在您於結果控制面板和稽核詳細資料頁面之間移動時保持可見。

稽核完成並顯示結果後，在工具列中選取&#x200B;**重新分析**&#x200B;以捨棄結果，並再次執行每次稽核。 檢視預檢[&#128279;](./audit-results.md#toolbar)中的稽核結果。
