---
title: 'Alternative zum Upgrade: Senden der Datenschicht an Customer Journey Analytics'
description: Erfahren Sie, wie Sie Ihre gesamte Datenschicht an Customer Journey Analytics senden, anstatt Daten mit dem XDM-Objekt zu erfassen.
role: Admin
solution: Customer Journey Analytics
feature: Basics
exl-id: 3a0d03d1-def0-45e6-8eb2-115b88497e6d
autotag-review: '2026-05-19T08:09:26.880Z'
TQID: 'https://experienceleague.adobe.com/IsYrCVRcY1cd2xSYV7A-iJ2jx8Ku-oZ-BtHu8If-55Y'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: eed59de6-f140-4dd2-beca-afcbb0f6a2c5
    internal-label: Upgrade
  - id: c0173fff-a288-46f9-94aa-2b9ca0aa9ac1
    internal-label: Basics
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 15411e8ab3a6c728ee5788a7f8ded22dbc49c71e
workflow-type: tm+mt
source-wordcount: '744'
ht-degree: 52%
---
# Alternative zum Upgrade: Senden der Datenschicht an Customer Journey Analytics {#data-collection-data-layer}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-upgrade-data-layer"
>title="Senden der Datenschicht an Adobe"
>abstract="Statt Daten über ein XDM-Objekt zu senden, können Sie die gesamte Datenschicht über das Datenobjekt an Adobe senden.<br><br>Mit dieser Option sparen Sie Implementierungszeit, da Sie die Datenschicht XDM zuordnen können, anstatt ein XDM-Objekt von Grund auf neu zu befüllen. Diese Zuordnung ist jedoch sehr aufwändig, da eine erhebliche Datenmenge vorhanden ist, die Adobe nicht ohne weiteres interpretieren kann. Außerdem führt diese Option im Laufe der Zeit zu zusätzlicher Komplexität, da jedes Feld, das Sie den Daten später hinzufügen, dem XDM-Schema im Datenstrom zugeordnet werden muss."

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-upgrade-send-data-layer"
>title="Senden der Datenschicht an Adobe"
>abstract="Konfigurieren Sie die Implementierung so, dass Daten zum gewünschten Zeitpunkt an Adobe gesendet werden, und konfigurieren Sie die JSON-Payload so, dass sie Ihre Datenschicht in ihrer Gesamtheit enthält."

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-upgrade-data-layer-map"
>title="Jedem Datenschichtelement XDM zuweisen"
>abstract="Ordnen Sie jedes Datenschichtelement dem gewünschten XDM-Feld zu. Alle Datenschichtelemente, die keinem XDM-Feld zugeordnet sind, werden dauerhaft verworfen, da Adobe nicht weiß, wo und wie diese Daten gespeichert werden sollen."

<!-- markdownlint-enable MD034 -->

{{upgrade-note}}

Beim Upgrade auf Customer Journey Analytics [empfiehlt Adobe eine neue Implementierung des Experience Platform Web SDK](/help/getting-started/cja-upgrade/cja-upgrade-recommendations.md). Abhängig von verschiedenen Faktoren, wie z. B. Timeline- und Ressourcenbeschränkungen, sind die empfohlenen Upgrade-Schritte für Ihre Organisation jedoch möglicherweise nicht praktikabel.

Sie können Ihre gesamte Datenschicht an Customer Journey Analytics senden, anstatt Daten mit dem XDM-Objekt zu erfassen. Diese Alternative führt jedoch im Laufe der Zeit zu zusätzlicher Komplexität.

## Vor- und Nachteile

Diese Methode schließt sich gegenseitig aus bei [Verwendung Ihrer AppMeasurement-Datenerfassungslogik mit Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-alternative-appmeasurement.md), da beide Methoden dieselbe Aufgabe ausführen.

Die Verwendung dieser Upgrade-Alternative hat folgende Vor- und Nachteile:

| Vorteile | Nachteile |
|----------|---------|
| <ul><li>**Bietet alle Vorteile des Hostings von Daten in Experience Edge Network**: <p>Dazu gehören:</p><ul><li>Reporting und Datenverfügbarkeit sind hochperformant, da Adobe Experience Platform zur Unterstützung von [Anwendungsfällen für die Echtzeit-Personalisierung](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/configure-personalization-destinations.html?lang=de) entwickelt wurde</li><li>Konsolidieren Sie die Implementierung für die Adobe CX Enterprise-Datenerfassung zwischen anderen CX Enterprise-Produkten (AJO, RTCDP usw.)</li><li>Es besteht keine Abhängigkeit von der Adobe Analytics-Nomenklatur (Prop, eVar, Ereignis usw.)</li></ul><li>**Verwendet Ihre aktuelle Datenschichtlogik**: Diese Methode verwendet Ihre aktuelle Datenschichtlogik anstelle einer herkömmlichen Web SDK-Implementierung. Dieser Ansatz erfordert zwar einige Konfigurationen, erfordert jedoch keine komplett neue Implementierung von Grund auf und erfordert kein Ausfüllen von Datenelementen oder Tag-Regeln. Damit können Sie Daten aus Ihrer Datenschicht XDM zuordnen, anstatt ein XDM-Objekt von Grund auf neu zu befüllen.</li></ul> | <ul><li>**Erfordert eine Zuordnung zum Senden von Daten an Platform**: Wenn Ihre Organisation für die Verwendung von Customer Journey Analytics bereit ist, müssen Sie Daten an einen Datensatz in Adobe Experience Platform senden. <p>Da Sie mit dieser Option Ihre gesamte Client-seitige Datenschicht in das Datenobjekt einfügen und an Adobe senden können, führt dies zu einer erheblichen Datenmenge, die Adobe nicht ohne weiteres interpretieren kann. Damit Adobe die Daten interpretieren kann, müssen Sie mithilfe der Datenstromzuordnung jedes einzelne Feld dem gewünschten XDM-Feld zuordnen.</p></li><li>**Starre Implementierung**: Die Implementierung ist auf das beschränkt, was die Datenschicht zum Zeitpunkt des Treffers bereitstellt. Dies mag für Organisationen mit grundlegenden Datenanforderungen akzeptabel sein, aber die meisten Organisationen sollten diese Art der starren Implementierung vermeiden und stattdessen eine flexiblere Implementierung wählen, die das Ausfüllen von Datenelementen ermöglicht.</li><li>**Künftige Änderungen sind schwieriger zu implementieren**: Jedes Feld, das Sie Ihren Daten später in der Zukunft hinzufügen, muss XDM im Datenstrom zugeordnet werden.</li></ul> |

{style="table-layout:auto"}

## Grundlegende Schritte

Die wichtigsten Schritte zum Senden Ihrer gesamten Datenschicht an Customer Journey Analytics sind:

1. Konfigurieren Sie die Implementierung so, dass Daten zum gewünschten Zeitpunkt an Adobe gesendet werden, und konfigurieren Sie die JSON-Payload so, dass sie Ihre vollständige Datenschicht ist.

   Wenn Ihre Website die Adobe-Client-Datenschicht verwendet, senden Sie den berechneten Status in das Objekt `data`. Siehe [Datenschicht für Zuordnung im Datenstrom senden](https://experienceleague.adobe.com/en/docs/experience-platform/collection/acdl/web-sdk#data).

1. Ordnen Sie jedes Datenschichtelement dem gewünschten XDM-Feld zu.

   Alle Datenschichtelemente, die keinem XDM-Feld zugeordnet sind, werden dauerhaft verworfen, da Adobe nicht weiß, wo und wie diese Daten gespeichert werden sollen.
