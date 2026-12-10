---
title: Optionen zur Datenaufnahme für Customer Journey Analytics
description: Informieren Sie sich über die verschiedenen Möglichkeiten, Daten in Customer Journey Analytics aufzunehmen.
exl-id: 4a47c587-f48e-4e29-b97f-00c7d7e6972c
solution: Customer Journey Analytics
feature: Use Cases
role: Admin
autotag-review: '2026-05-19T11:01:56.579Z'
TQID: 'https://experienceleague.adobe.com/Uqoyk9k3hEOB90hzLtXhoYtmfX18wmXPHp-AWxgNIwU'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b3197353-f189-4932-8378-3f3bc40e6071
    internal-label: Data management
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
subfeature_v2:
  - id: bfef374d-acfd-4c57-bf74-a2b36053c545
    internal-label: Data ingestion
  - id: bf2b169f-d8b2-488a-97b9-f3bc9532e35c
    internal-label: Use cases
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 15411e8ab3a6c728ee5788a7f8ded22dbc49c71e
workflow-type: tm+mt
source-wordcount: '841'
ht-degree: 80%
---
# Optionen zur Datenaufnahme für Customer Journey Analytics

Sie haben eine Reihe von Möglichkeiten, Daten in Customer Journey Analytics aufzunehmen. Bei einigen werden Daten aus Adobe Analytics verschoben, bei anderen werden Daten direkt von Adobe Experience Platform übertragen. Dieses Informationsmaterial enthält allgemeine Schritte mit Links zu detaillierteren Informationen.

## Daten aus Adobe Analytics erfassen

Dieser Workflow nutzt den Analytics-Quell-Connector und variiert je nachdem, ob Sie DTM oder Launch als Tag-Manager verwenden.

### Über Tags in Adobe Experience Platform (früher [!UICONTROL Launch] genannt)

1. [Erstellen Sie eine Datenschicht](https://experienceleague.adobe.com/de/docs/analytics/implementation/prepare/data-layer), falls noch nicht geschehen. Eine Datenschicht ist eine JavaScript-Struktur auf Ihrer Site, die die in Ihrer Implementierung verwendeten Daten verfügbar macht. Sie ermöglicht eine bessere Kontrolle und einfachere Wartung Ihrer Implementierung. Adobe empfiehlt die [Adobe-Client-Datenschicht](https://experienceleague.adobe.com/de/docs/experience-platform/collection/acdl/overview).
1. Verwenden Sie [Adobe Experience Platform-Tags](https://experienceleague.adobe.com/docs/analytics/implementation/launch/overview.html?lang=de), um Code für die Datenerfassung auf Ihrer Website zu implementieren, falls Sie das noch nicht getan haben. Mit dieser Tag-Management-Lösung können Sie Analytics-Code zusammen mit anderen Tagging-Anforderungen bereitstellen. Tags bieten Integrationen mit anderen Lösungen und Produkten und ermöglichen die Bereitstellung von benutzerdefiniertem Code. Alle diese Aufgaben können ausgeführt werden, ohne dass Entwicklerteams in Ihrer Organisation Code auf Ihrer Website aktualisieren müssen.
1. Erstellen Sie einen [Adobe Analytics-Quellen-Connector](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics.html?lang=de) in Adobe Experience Platform. Dieser Quellen-Connector nimmt Ihre Analytics-Daten in Experience Platform in einem standardisierten Framework mit dem Namen [Experience-Datenmodell (XDM)-System](https://experienceleague.adobe.com/docs/experience-platform/xdm/home.html?lang=de) auf. Siehe auch [Verwenden von Report-Suite-Daten von Adobe Analytics in Customer Journey Analytics](/help/getting-started/aa-vs-cja/aa-data-in-cja.md).
1. Verwenden Sie [Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-getting-started.html?lang=de), um eine oder mehrere Verbindungen und Datenansichten zu erstellen, die in Ihr kanalübergreifendes Reporting einfließen werden.

## Aufnehmen von Daten über das Adobe Experience Platform Web SDK und Edge Network

[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=de) ist eine Client-seitige JavaScript-Bibliothek, die es Kunden von Adobe CX Enterprise ermöglicht, über Adobe Experience Platform Edge Network mit den verschiedenen Services in CX Enterprise zu interagieren.

1. [Konfigurieren Sie die Adobe Experience Platform Web SDK-Erweiterung in Tags](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/sdk/overview.html?lang=de), um Daten von Web-Eigenschaften über Adobe Experience Platform Edge Network an CX Enterprise zu senden.
1. Verwenden Sie [Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-getting-started.html?lang=de), um eine oder mehrere [Verbindungen](/help/connections/create-connection.md) und [Datenansichten](/help/data-views/data-views.md) zu erstellen, die in Ihr kanalübergreifendes Reporting einfließen werden.

## Daten mit Batch-Aufnahme und Streaming-Aufnahme erfassen

Adobe Experience Platform bringt Daten aus mehreren Quellen zusammen, um Marketern ein besseres Verständnis des Verhaltens ihrer Kunden zu ermöglichen. Die Adobe Experience Platform-Datenaufnahme umfasst die verschiedenen Methoden, mit denen die Plattform Daten aus diesen Quellen aufnimmt, sowie die Art und Weise, wie diese Daten im Data Lake für die Nutzung durch nachgelagerte Plattform-Dienste gespeichert werden.

### Batch-Aufnahme

1. Richten Sie die [Batch-Aufnahme](https://experienceleague.adobe.com/docs/experience-platform/ingestion/batch/overview.html?lang=de#batch) ein, damit Sie Daten als Batch-Dateien in Adobe Experience Platform einlesen können. Daten, die aufgenommen werden, können Profildaten aus einer reduzierten Datei in einem CRM-System (z. B. eine Parquet-Datei) oder Daten sein, die einem bekannten Schema in der Experience-Datenmodell (XDM)-Registry entsprechen.
1. Verwenden Sie [Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-getting-started.html?lang=de), um eine oder mehrere [Verbindungen](/help/connections/create-connection.md) und [Datenansichten](/help/data-views/data-views.md) zu erstellen, die in Ihr kanalübergreifendes Reporting einfließen werden.

### Streaming-Aufnahme

1. Richten Sie die [Streaming-Aufnahme](https://experienceleague.adobe.com/docs/experience-platform/ingestion/streaming/overview.html?lang=de#streaming) ein, um Daten von Client- und Server-seitigen Geräten in Echtzeit an Experience Platform zu senden.
1. Verwenden Sie [Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-getting-started.html?lang=de), um eine oder mehrere [Verbindungen](/help/connections/create-connection.md) und [Datenansichten](/help/data-views/data-views.md) zu erstellen, die in Ihr kanalübergreifendes Reporting einfließen werden.

## Einbringen von Google Analytics-Daten zur Analyse in Customer Journey Analytics

In diesem Tutorial finden Sie detaillierte Schritte, wie Sie [Daten von Google Analytics mit Customer Journey Analytics analysieren](https://experienceleague.adobe.com/docs/platform-learn/comprehensive-technical-tutorial-v22/module12/ex5.html?lang=de).

## Verwenden Sie die Bulk Data Insertion-API, um Daten in Analytics zu übertragen und dann über den Analytics-Quell-Connector in Experience Platform aufzunehmen

1. [Verwenden Sie die Bulk Data Insertion API](https://www.adobe.io/apis/experiencecloud/analytics/docs.html#!AdobeDocs/analytics-2.0-apis/master/bdia.md), um Server-seitig gesammelte Daten an Adobe Analytics zu senden. Damit können Sie Dateien im CSV-Format senden, die Ereignisdaten enthalten.
1. [Erstellen Sie einen Adobe Analytics-Quell-Connector](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics.html?lang=de), um diese Verbraucherdaten in Adobe Experience Platform zu importieren.
1. Verwenden Sie [Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-getting-started.html?lang=de), um eine oder mehrere [Verbindungen](/help/connections/create-connection.md) und [Datenansichten](/help/data-views/data-views.md) zu erstellen, die in Ihr kanalübergreifendes Reporting einfließen werden.
