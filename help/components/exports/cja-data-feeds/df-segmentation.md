---
title: Segmentierung in Daten-Feeds
description: Erfahren Sie, wie Sie Segmente auf Customer Journey Analytics-Daten-Feeds anwenden und wie sich Datumsbereiche und das 30-tägige Verarbeitungsfenster auf die Segmentqualifikation auswirken.
keywords: Clickstream;Daten-Feed;Daten-Feed;Segmentierung;Segmente;Datumsbereich
feature: Components
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 3ac48685b2139425c9954b4edc4b911296ee7cb9
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---

# Segmentierung in Daten-Feeds

{{release-limited-testing}}

Daten-Feeds in Customer Journey Analytics unterstützen die Segmentierung, sodass Sie filtern können, welche Zeilen in jedem Feed-Versand enthalten sind. Sie können Segmente auf Datenansichtsebene, Feed-Ebene oder auf beides anwenden.

## Wo Segmente angewendet werden

Segmente können an zwei Stellen auf einen Daten-Feed angewendet werden:

- **Datenansicht**: Ein Segment, das in der Datenansicht konfiguriert wurde und für alle Feeds gilt, die diese Datenansicht verwenden.
- **Daten-Feed**: Ein Segment, das zusätzlich zu einem Datenansichtssegment direkt auf einen einzelnen Feed angewendet wird.

Wenn beide konfiguriert sind, kombiniert Customer Journey Analytics sie - nur Zeilen, die beide Segmente erfüllen, werden in die Feed-Ausgabe aufgenommen.

## Segmente, die einen Datumsbereich enthalten

Sie können Segmente verwenden, die Datumsbereiche in einem Daten-Feed enthalten. Jeder Versand enthält jedoch immer die Ereignisse im Häufigkeitsfenster des Feeds (eine einzelne Stunde oder ein einzelner Tag). Wenn ein Segment einen Datumsbereich enthält, filtert es Zeilen innerhalb des Häufigkeitsfensters, ohne das Fenster selbst zu verschieben oder zu erweitern.

Dies unterscheidet sich von Analysis Workspace, wo die Anwendung eines Segments, das einen Datumsbereich enthält, das aktive Reporting-Fenster so ändert, dass es mit dem Datumsbereich des Segments übereinstimmt.

## Segmentqualifikation und das Verarbeitungsfenster

Für Segmente, die einen Personen- oder Sitzungs-Container verwenden, wird die Qualifizierung durch die Ereignisse im Verarbeitungsfenster bestimmt, nicht nur durch das Häufigkeitsfenster. Das Verarbeitungsfenster ist ein rollierender Zeitraum von 30 Tagen bis einschließlich zum Häufigkeitsfenster. Es kann nicht geändert werden. Ereignisse vor dem Verarbeitungsfenster werden nicht berücksichtigt.

Die Container-Einstellung bestimmt den Umfang:

- **Ereignis-Container**: Nur Ereignisse, die den Segmentkriterien im Häufigkeitsfenster entsprechen, werden eingeschlossen.
- **Sitzungs-Container**: Alle Ereignisse in qualifizierten Sitzungen innerhalb des Häufigkeitsfensters sind enthalten, wobei die Sitzungsqualifizierung über das Verarbeitungsfenster ausgewertet wird.
- **Personen-Container**: Alle Ereignisse innerhalb des Häufigkeitsfensters sind für jede Person enthalten, die sich für das Verarbeitungsfenster qualifiziert.

Weitere Informationen zum Verarbeitungsfenster und dessen Auswirkungen auf die Segmentqualifikation finden Sie unter [Verarbeitungsfenster verstehen](/help/components/exports/cja-data-feeds/create-feed.md#data-feed-processing-window).

