---
title: Transformieren und Filtern von Daten für Customer Journey Analytics
description: Vergleichen Sie die Optionen zum Transformieren und Filtern von Daten in Experience Platform und Customer Journey Analytics und erfahren Sie, welche Änderungen für historische Daten gelten.
feature: Basics
role: Admin
source-git-commit: acf1605d9a65fb7b9dde7cd890e3ebfb3acd6274
workflow-type: tm+mt
source-wordcount: '1185'
ht-degree: 9%
---
# Daten transformieren und filtern

Sie können Daten an verschiedenen Stellen zwischen dem Zeitpunkt der Datenerfassung in Adobe Experience Platform und dem Zeitpunkt der Berichterstellung in Customer Journey Analytics umwandeln und filtern.

**Umwandeln** Optionen ändern oder Werte hinzufügen. **Filter**-Optionen routen, entfernen oder blenden Zeilen aus.

Der Ort, an dem Sie eine Änderung vornehmen, bestimmt Folgendes:

* **Betroffene Daten**: Ob die Änderung für Daten gilt, die Sie bereits erfasst haben (historische Daten), oder nur für neue Daten (Weiterleitungsdaten)
* **Betroffene Anwendungen**: Ob die Änderung für andere Experience Platform-Anwendungen oder nur für Customer Journey Analytics verfügbar ist

## Transformations- und Filteroptionen verstehen {#compare}

Das folgende Diagramm zeigt die Optionen zum Transformieren und Filtern von Daten in Experience Platform und Customer Journey Analytics und wo jede Option gilt. Jede Zahl entspricht einer Zeile in der Tabelle, die dem Diagramm folgt.

![Diagramm mit 12 nummerierten Optionen zum Transformieren oder Filtern von Daten, die jeweils in Experience Platform und Customer Journey Analytics angewendet werden.](assets/data-transform-filter-options.png){zoomable="yes"}

In der folgenden Tabelle sind die einzelnen Optionen in der Datenflussreihenfolge von der Sammlung bis zum Reporting aufgeführt.

| # | Option | Funktion | Dabei wird | Typ | Gilt für |
| --- | --- | --- | --- | --- | --- |
| 1 | [Erkennung von Datenstrom-Bots](https://experienceleague.adobe.com/de/docs/experience-platform/datastreams/bot-detection) | Fügt jedem über die Edge Network erfassten Ereignis einen Bot-Wert hinzu. | Edge Network | Transform | Nur Weiterleitungsdaten |
| 2 | [Dynamische Datenstromkonfigurationen](https://experienceleague.adobe.com/en/docs/experience-platform/datastreams/configure-dynamic-datastream) | Löscht Ereignisse oder leitet sie basierend auf Regeln an andere Datensätze oder Dienste weiter. | Edge Network | Filter | Nur Weiterleitungsdaten |
| 3 | [Datenvorbereitung](https://experienceleague.adobe.com/de/docs/experience-platform/data-prep/home) | Ordnet Feldwerte zu und wandelt sie um, bevor sie in einen Datensatz geschrieben werden. | Edge Network- oder Quell-Connectoren | Transform | Nur Weiterleitungsdaten |
| 4 | [Daten-Distiller](https://experienceleague.adobe.com/de/docs/experience-platform/query/data-distiller/overview) | Verwendet SQL, um umgewandelte Daten in neue Datensätze zu schreiben. Erfordert das Data Distiller-Add-on. | Data Lake | Transform | Historische Daten und weiterführende Daten, die in einen neuen Datensatz geschrieben wurden |
| 5 | [Filtern nach Verbindungen](/help/connections/create-connection.md#enable-row-filtering) (Beta) | Schließt Ereigniszeilen aus, die nicht Ihren Bedingungen entsprechen, bevor sie aufgenommen werden. | Verbindung | Filter | Nur Weiterleitungsdaten, sofern Adobe keine Aufstockung ausführt |
| 6 | [Einverständnisfilter](/help/connections/consent-reporting-filtering/consent-overview.md#consent-filtering) | Schließt Personen aus, die nicht den geltenden Einverständnisrichtlinien entsprechen, bevor ihre Daten aufgenommen werden. Erfordert Adobe Healthcare Shield oder Privacy &amp; Security Shield. | Verbindung | Filter | Nur Weiterleitungsdaten |
| 7 | [Suchdaten](/help/getting-started/cja-upgrade/cja-upgrade-dataset-lookup.md) | Fügt Felder zu Ereignissen hinzu, indem ein Schlüsselfeld mit einem Lookup-Datensatz abgeglichen wird. | Verbindung | Transform | Verlaufsdaten und Daten für die Zukunft |
| 8 | [Abgeleitete Felder](/help/data-views/derived-fields/derived-fields.md) | Schreibt Feldwerte neu, kombiniert oder klassifiziert sie mit Regeln. | Datenansicht | Transform | Verlaufsdaten und Daten für die Zukunft |
| 9 | [Einstellungen der Komponente](/help/data-views/component-settings/overview.md) | Formatiert oder fasst Werte zusammen und legt Persistenz und Attribution fest. | Datenansicht | Transform | Verlaufsdaten und Daten für die Zukunft |
| 10 | [Werte einschließen/ausschließen](/help/data-views/component-settings/include-exclude-values.md) | Beschränkt eine Dimension oder Metrik auf Werte, die Ihren Kriterien entsprechen. | Datenansicht | Filter | Verlaufsdaten und Daten für die Zukunft |
| 11 | [Datenansichtssegmente](/help/data-views/create-dataview.md#segment-settings) | Schließt Daten in jeden Bericht ein, der die Datenansicht verwendet, oder schließt diese aus. | Datenansicht | Filter | Verlaufsdaten und Daten für die Zukunft |
| 12 | [Segmente](/help/components/segments/seg-overview.md) | Filtert einen Bereich, eine Visualisierung oder eine API-Anfrage. | Workspace und APIs | Filter | Verlaufsdaten und Daten für die Zukunft |

{style="table-layout:auto"}

<!-- SME CHECK: Confirm "Applies to" for Data Distiller, Lookup data, and Component settings. -->

## Festlegen, wann die einzelnen Transformations- und Filteroptionen verwendet werden sollen {#choose}

Beachten Sie die folgenden Vorteile und Einschränkungen bei der Entscheidung, welche Optionen für die Datenumwandlung und -filterung verwendet werden sollen.

>[!TIP]
>
>Optionen auf Datenansichtsebene sind am flexibelsten beim Transformieren und Filtern von Daten, da alle Einstellungen, die Sie in einer Datenansicht auswählen oder ändern, rückwirkend und nicht zerstörerisch sind. Mit anderen Worten: Änderungen an Ihrer Datenansicht ändern Ihre zugrunde liegenden Daten nicht dauerhaft.
>
>Jede Option hat jedoch ihre eigenen Vorteile und Einschränkungen.

| Dabei wird | Verwenden Sie wenn | Vorteile | Einschränkungen |
| --- | --- | --- | --- |
| Datenansicht<ul><li>Abgeleitete Felder</li><li>Komponenteneinstellungen</li><li>Werte ein-/ausschließen</li><li>Datenansichtssegmente</li></ul> | Sie möchten, dass die Änderung für jeden Bericht gilt, der die Datenansicht verwendet, einschließlich historischer Daten. | <ul><li>Gilt für Verlaufs- und Go-Forward-Daten, ohne die vorhandenen Datensätze zu ändern.</li><li>Sie können Optionen jederzeit ändern oder entfernen, ohne Daten erneut zu verarbeiten.</li></ul> | <ul><li>Nur Berichte, die die Datenansicht verwenden, sehen die Änderung.</li><li>Komplexe abgeleitete Felder können Berichte verlangsamen. Verschieben Sie in diesem Fall die Logik in die Datenvorbereitung oder einen Lookup-Datensatz. Eine Anleitung finden Sie unter [Richtlinien für abgeleitete Felder](/help/use-cases/data-views/derived-fields/guidelines.md).</li></ul> |
| Verbindung (Filtern)<ul><li>In Verbindungen filtern</li><li>Einverständnisfilterung</li></ul> | Daten sollten nicht in Customer Journey Analytics gespeichert werden. | <ul><li>Verringert die Datenmenge, die in Customer Journey Analytics aufgenommen wird.</li><li>Hilft Ihnen bei der Erfüllung der Einverständnisanforderungen.</li></ul> | <ul><li>Gilt nur für weiterführende Daten (ein neuer Zeilenfilter gilt nur für historische Daten, wenn Adobe eine Aufstockung durchführt).</li><li>Ausgeschlossene Daten können nicht durch Entfernen des Filters wiederhergestellt werden.</li></ul> |
| Verbindung (Suchdaten)<ul><li>Lookup-Daten</li></ul> | Sie möchten Ihren Ereignissen Attribute aus einem separaten Datensatz hinzufügen, z. B. Produkt- oder Kampagnendetails. | <ul><li>Gilt für Verlaufs- und Go-Forward-Daten, ohne die Ereignis-Datensätze zu ändern.</li><li>Kann komplexe abgeleitete Felder ersetzen, die Berichte verlangsamen.</li></ul> | <ul><li>Erfordert ein Schlüsselfeld, das mit einem Feld im Ereignis-Datensatz übereinstimmt.</li><li>Lookup-Werte sind nicht zeitbasiert. Eine Änderung an einem Lookup-Datensatz gilt für alle historischen Daten.</li></ul> |
| Edge Network- oder Quell-Connectoren<ul><li>Erkennung von Datenstrom-Bots</li><li>Dynamische Datenstromkonfigurationen</li><li>Datenvorbereitung</li></ul> | Sie möchten, dass andere Experience Platform-Programme die Änderung sehen. | Ändert Daten, bevor sie in einen Datensatz geschrieben werden, sodass jede Anwendung, die den Datensatz verwendet, die Änderung sieht. | <ul><li>Gilt nur für weiterführende Daten.</li><li>Die Konfiguration der Datenstrom-Bot-Erkennung und des dynamischen Datenstroms gelten nur für Daten, die über die Edge Network erfasst werden.</li></ul> |
| Data Lake<ul><li>Data Distiller</li></ul> | Sie möchten historische Daten umwandeln, bevor sie Customer Journey Analytics erreichen. | Gilt für Verlaufs- und Go-Forward-Daten, ohne die vorhandenen Datensätze zu ändern. | <ul><li>schreibt die Ergebnisse in einen neuen Datensatz, den Sie Ihrer Verbindung hinzufügen müssen.</li><li>Wenn Ihre Verbindung auch den ursprünglichen Datensatz enthält, entfernen Sie ihn, damit Ereignisse nicht zweimal gezählt werden.</li><li>Erfordert das Data Distiller-Add-on.</li></ul> |
| Workspace und APIs<ul><li>Segmente</li></ul> | Sie möchten, dass die Änderung nur für ein bestimmtes Bedienfeld, eine bestimmte Visualisierung oder eine bestimmte API-Anfrage gilt. | <ul><li>Gilt für historische und künftige Daten, ohne die vorhandenen Datensätze oder die Datenansicht zu ändern.</li><li>Wirkt sich nur auf die Berichte aus, auf die Sie sie anwenden.</li></ul> | <ul><li>Sie müssen das Segment auf jedes Bedienfeld, jede Visualisierung oder jede Anfrage an der gewünschten Stelle anwenden.</li><li>In anderen Berichten, die die Datenansicht verwenden, wird die Änderung nicht angezeigt.</li></ul> |

{style="table-layout:auto"}

<!-- SME CHECK: Confirm that keeping both the original dataset and the Data Distiller output dataset in a connection counts events twice. Confirm that lookup values aren't time-based, so a change to a lookup record applies to all historical data. -->

## Beispiel: Bot-Traffic ausschließen {#bot-example}

Die folgenden Optionen zeigen, wie dasselbe Ziel an verschiedenen Punkten im Fluss funktioniert:

| Option | How | Ergebnis |
| --- | --- | --- |
| Dynamische Datenstromkonfigurationen | Erstellen Sie eine Regel, die Ereignisse mit einer hohen Bot-Bewertung aus der [Datenstrom-Bot-Erkennung](https://experienceleague.adobe.com/de/docs/experience-platform/datastreams/bot-detection) entfernt. | Bot-Ereignisse erreichen Ihren Datensatz nie. Keine Experience Platform-Anwendung kann sie verwenden. |
| Datenansichtssegmente | Erstellen Sie ein Segment, das Ereignisse mit einem hohen Bot-Wert ausschließt, und fügen Sie es dann [Ihrer Datenansicht hinzu](/help/data-views/create-dataview.md#segment-settings). | Beide Ereignisse bleiben in Ihrem Datensatz, werden jedoch aus jedem Bericht ausgeschlossen, der die Datenansicht verwendet, einschließlich historischer Daten. |
| Abgeleitete Felder | Verwenden Sie die Funktionsvorlage [Einfache Bot-Erkennung](/help/data-views/derived-fields/derived-fields.md#botdetection), um Bot-Traffic zu kennzeichnen. | Beide Ereignisse bleiben in Ihren Berichten, und Sie können Segmente segmentieren oder nach der Markierung aufschlüsseln. |

{style="table-layout:auto"}

Unterschiede zwischen der Customer Journey Analytics-Datenverarbeitung und Adobe Analytics finden Sie unter [Datenverarbeitung vergleichen](/help/getting-started/aa-vs-cja/data-processing-comparisons.md).
