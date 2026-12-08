---
title: AEM Sites Optimizer 預檢
description: 瞭解Preflight及其執行的稽核，以在發佈前評估您的頁面。
TQID: https://experienceleague.adobe.com/pZrPXBAaroTlpEsfSluFiLW2Noy4y5sD4dZHTsXgSfA
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '391'
ht-degree: 48%
---
# AEM Sites Optimizer 預檢

![預檢結果儀表板](./assets/overview/hero.png){align="center"}

>[!NOTE]
>
>從[AEM 2026.7.0 （發行版本27083）](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-cloud-service/content/release-notes/maintenance/2026/2026-7-0#release-27083)開始，Preflight內建在AEM Sites頁面編輯器工具列中。 如需詳細資訊，請參閱[預檢設定](./setup.md)。

AEM Sites Optimizer中的「預檢」可協助您分析內容和結構，並透過可行的建議來呈現商機，以在頁面正式上線之前驗證和最佳化頁面。 此功能專為作者、行銷人員和開發人員設計，協助確保頁面具備高品質、良好效能且可隨時發佈，同時減少重複工作。

您從編寫環境開始Preflight，並選取&#x200B;**分析頁面**&#x200B;以執行其稽核。 稽核會評估頁面的一個方面，例如其中繼資料、標題結構或色彩對比，以及預檢群組相關稽核分為多個類別，例如&#x200B;**SEO**&#x200B;和&#x200B;**協助工具**。 接著，預檢會報告針對頁面通過的稽核百分比，以及它找到的機會，也就是您可以改善的特定專案，每個專案都會提供可操作的建議。

## 開始使用預檢

預檢快速入門非常簡單。 設定Preflight，在您的編寫環境中開啟它，在您的頁面上執行稽核，然後Preflight完成其餘工作。

1. [設定預檢](./setup.md)：了解如何為您的 AEM 實例設定預檢
1. [存取預檢](./access-preflight.md)：了解預檢在您製作環境中的位置
1. [執行稽核](./audits.md)：了解如何執行預檢稽核
1. [稽核結果與機會](./audit-results.md)：了解如何解讀稽核結果

## 預檢稽核類別

<!--
CARDS

* ./opportunities/accessibility.md
* ./opportunities/seo.md
-->
<!-- START CARDS HTML - DO NOT MODIFY BY HAND -->
<div class="columns">
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Preflight Accessibility Audits">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./opportunities/accessibility.md" title="印前檢查協助工具稽核" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="opportunities/assets/accessibility/hero.png" alt="印前檢查協助工具稽核"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./opportunities/accessibility.md" target="_blank" rel="referrer" title="印前檢查協助工具稽核">預檢協助工具稽核</a>
                    </p>
                    <p class="is-size-6">瞭解Sites Optimizer中的Preflight協助工具稽核。</p>
                </div>
                <a href="./opportunities/accessibility.md" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">了解更多</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Preflight SEO Audits">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./opportunities/seo.md" title="預檢SEO稽核" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="opportunities/assets/seo/hero.png" alt="預檢SEO稽核"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./opportunities/seo.md" target="_blank" rel="referrer" title="預檢SEO稽核">預檢SEO稽核</a>
                    </p>
                    <p class="is-size-6">瞭解Sites Optimizer中的Preflight SEO稽核。</p>
                </div>
                <a href="./opportunities/seo.md" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">了解更多</span>
                </a>
            </div>
        </div>
    </div>
</div>
<!-- END CARDS HTML - DO NOT MODIFY BY HAND -->
