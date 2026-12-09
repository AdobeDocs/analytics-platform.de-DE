---
title: Customer Journey Analytics-Leitplanken
description: Erfahren Sie mehr über die Schutzmaßnahmen für Customer Journey Analytics
solution: Customer Journey Analytics
feature: Administration
role: Admin
exl-id: f093ac54-7d31-449b-a441-a65856a1d535
TQID: 'https://experienceleague.adobe.com/vNCqAk1-4e34AJrXqzHJgrTDtly-FZTqOGRISjkX5Q8'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: e44e560d-5e5c-4a5f-9a87-eb8adbb817af
    internal-label: Calculated metrics
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ce4c06290385493708dee973ee69de87209ddd8e
workflow-type: tm+mt
source-wordcount: '2491'
ht-degree: 11%
---
# Customer Journey Analytics-Leitplanken

In diesem Dokument werden Grenzwerte für verschiedene Komponenten von Customer Journey Analytics festgelegt. Leitplanken, Bereichsparameter und Berechtigungen finden Sie in der [Produktbeschreibung für Customer Journey Analytics](https://helpx.adobe.com/de/legal/product-descriptions/customer-journey-analytics.html), der [Produktbeschreibung für Adobe Analytics-Add-on: Customer Journey Analytics](https://helpx.adobe.com/de/legal/product-descriptions/adobe-analytics-addon-customer-journey-analytics.html) oder der [Produktbeschreibung für Customer Journey Analytics B2B edition](https://helpx.adobe.com/de/legal/product-descriptions/customer-journey-analytics-b2b.html).

## Arten von Beschränkungen

In diesem Dokument gibt es zwei Arten von Standardbeschränkungen:

| Art der Leitplanke | Beschreibung |
|----------|---------|
| **Leistungs-Schutzmechanismen (weiches Limit)** | Die Leistung betreffende Leitplanken sind Nutzungsbeschränkungen, die sich auf den Umfang Ihrer Anwendungsfälle beziehen. Beim Überschreiten der Leistungsleitplanken kann es zu Leistungseinbußen und Latenzzeiten kommen. Adobe ist für eine solche Leistungsbeeinträchtigung nicht verantwortlich. Kunden, die ständig eine Leistungsschutzmaßnahme überschreiten, können sich dafür entscheiden, zusätzliche Kapazität zu lizenzieren, um eine Leistungsbeeinträchtigung zu vermeiden. |
| **Vom System erzwungene Leitplanken (feste Grenze)** | Systemerzwungene Leitplanken werden von der Customer Journey Analytics-Benutzeroberfläche oder -API erzwungen. Dies sind Beschränkungen, die Sie nicht überschreiten können, da die Benutzeroberfläche und die API Sie daran hindern oder einen Fehler zurückgeben. |

{style="table-layout:auto"}

Einige der Funktionen und ihr zugehöriger Wert für das Limit hängen vom Customer Journey Analytics-Paket ab, zu dem Sie berechtigt sind.

>[!NOTE]
>
>Die in diesem Dokument beschriebenen Werte können sich aufgrund kontinuierlicher Verbesserungen am Produkt ändern. Suchen Sie regelmäßig nach Updates. Wenn Sie mehr über benutzerdefinierte Limits erfahren möchten, wenden Sie sich an Ihren Kundenbetreuer.

## Ad-hoc-SQL-Abfragen

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Maximale Wartezeit erneut versuchen | 90 | Vom System erzwungene Leitplanken | Die maximale Anzahl von Sekunden, bevor die Reporting-Engine antwortet, dass die Anfrage zu lange dauert, bis Ergebnisse zurückgegeben werden (möglicherweise aufgrund anderer gleichzeitiger anderer Anfragen). Es ist möglich, erneut eine Anfrage auszuführen. |
| Zeitüberschreitung nicht erneut versuchen | 600 | Vom System erzwungene Leitplanken | Maximale Anzahl von Sekunden bis zum Timeout von Ad-hoc-SQL-Abfragen. Andernfalls gibt die maximale Anzahl von Sekunden vor der Berichterstellungs-Engine an, dass es zu lange gedauert hat, bis die Anfrage Ergebnisse zurückgibt. Daher sollte dies nicht erneut versucht werden. Die Anfrage gibt höchstwahrscheinlich nie Ergebnisse aufgrund von Problemen im Hintergrundprozess zurück. |
| Metriken | 150 | Vom System erzwungene Leitplanken | Maximale Anzahl von Metriken in einer Anfrage. |
| Interaktive Abfrageausgabezeilen | 50.000 | Vom System erzwungene Leitplanken | Standardanzahl der zurückgegebenen Zeilen, sofern nicht anders angegeben. |

{style="table-layout:auto"}

## Analysis Workspace-Projekte

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Sichtbare Zeilen pro Tabelle | 400 | Vom System erzwungene Leitplanken | Maximale Anzahl sichtbarer Zeilen in einer beliebigen Freiformtabelle in einem Analysis Workspace-Projekt. |
| Exportierbare Zeilen pro Tabelle | 50.000 | Vom System erzwungene Leitplanken | Maximale Anzahl von Zeilen, die pro Dimension exportiert werden können. |
| Bedienfelder pro Projekt | 15 | Vom System erzwungene Leitplanken | Maximale Anzahl von [Bereichen](../analysis-workspace/home.md#panels) pro Projekt. |
| Visualisierungen pro Bedienfeld | 25 | Vom System erzwungene Leitplanken | Maximale Anzahl von [Visualisierungen](../analysis-workspace/home.md#visualizations) pro Bedienfeld. |
| Abgeleitete Felder pro Freiformtabelle | 5 | Vom System erzwungene Leitplanken | Maximale Anzahl verschiedener abgeleiteter Felder in einer einzelnen Freiformtabelle. |
| Kommentare pro Projekt | 1.000 | Vom System erzwungene Leitplanken | Maximale Anzahl an Kommentaren pro Projekt. |
| Antworten pro Kommentar | 100 | Vom System erzwungene Leitplanken | Maximale Anzahl von Antworten pro Kommentar. |
| Bilder pro Kommentar | 5 | Vom System erzwungene Leitplanken | Maximale Anzahl von Bildern pro Kommentar. |
| Bildgröße | 2 | Vom System erzwungene Leitplanken | Maximale Upload-Größe pro Bild in MB. |

{style="table-layout:auto"}


<!-- at flatview GA, add: - Dimension columns per freeform table - 5 - System-enforced guardrail - Maximum number of dimensions per freeform table. -->

<!--

## Attribution AI

| Name |  Value | Description | PD? |
|---|--:|---|:---:|
| Attribution AI models | 35 | Maximum number of Attribution AI Model per year to analyze the impact of up to an average of 60 independent touchpoints on a specified conversion event.  | ![check](/help/assets/icons/Checkmark.svg)  |
| Region based iterations | 10 | Maximum number of region-based iterations of each Attribution AI model. | ![check](/help/assets/icons/Checkmark.svg)  |
| Export Insights batches | 12 | Maximum number of export batches times the number of authorized Attribution AI Insights per year. | ![check](/help/assets/icons/Checkmark.svg) |

-->

## Zielgruppen

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Zielgruppensegmente | 20 | Vom System erzwungene Leitplanken | Maximale Anzahl von [Segmenten](../components/segments/seg-overview.md) pro Zielgruppe. |
| Anzahl der Zielgruppenidentitäten | 20 Million | Vom System erzwungene Leitplanken | Maximale Anzahl von Identitäten pro Zielgruppe. |
| Häufigkeit der Zielgruppenaktualisierung | 4 | Vom System erzwungene Leitplanken | Maximale Häufigkeit in Stunden, mit der eine [Zielgruppe](../components/audiences/audiences-overview.md) aktualisiert werden kann. |
| Lookback-Fenster zur Zielgruppenaktualisierung | 90 | Vom System erzwungene Leitplanken | Maximale Anzahl von Tagen für das Aktualisierungs-Lookback-Fenster |
| Ablaufdatum der Zielgruppe aktualisieren | 13 | Vom System erzwungene Leitplanken | Die maximale Anzahl von Monaten, die die Zielgruppe ab dem Erstellungsdatum nicht mehr aktualisiert wird. Kunden können dies um weitere 13 Monate verlängern. |
| Anzahl der aktualisierten Zielgruppen | 75 - 150 | Vom System erzwungene Leitplanken | Maximale Anzahl von [Zielgruppen, die so konfiguriert sind, dass sie](/help/components/audiences/publish.md#audience-builder) regelmäßig aktualisieren (einmalige Aktualisierungen werden bei diesem Limit nicht berücksichtigt). Der Wert variiert je nach Customer Journey Analytics-Paket (siehe Produktbeschreibung). |

{style="table-layout:auto"}

Siehe auch Experience Platform [Leitplanken für Real-time Customer Data Platform](https://experienceleague.adobe.com/de/docs/experience-platform/rtcdp/guardrails/overview).


## Automatisierte Datensatzgültigkeit

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|:---:|
| Arbeitsaufträge | 20 | Vom System erzwungene Leitplanken | Maximale Anzahl an automatisierten Arbeitsaufträgen zur Datensatzgültigkeit pro Monat. |

{style="table-layout:auto"}



## Verbindungen, Datenansichten, Projekte

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Projekte | 50.000 | Vom System erzwungene Leitplanken | Maximale Anzahl von Projekten für eine Organisation. |
| Datenansichten pro Organisation | 5.000 | Vom System erzwungene Leitplanken | Maximale Anzahl von [Datenansichten](../data-views/data-views.md) für eine Organisation. |
| Datenansichten pro Verbindung | 500-1000 | Vom System erzwungene Leitplanken | Maximale Anzahl von Datenansichten für eine Verbindung. Der Wert variiert je nach Customer Journey Analytics-Paket (siehe Produktbeschreibung). |
| Datensätze | 100 | Vom System erzwungene Leitplanken | Maximale Anzahl von [Datensätzen](https://experienceleague.adobe.com/docs/experience-platform/catalog/datasets/overview.html?lang=de) pro Verbindung. |
| Verbindungen | 1.000 | Vom System erzwungene Leitplanken | Maximale Anzahl von [Verbindungen](../connections/overview.md) für eine Organisation. |
| Connection Title | 500 | Vom System erzwungene Leitplanken | Maximale Zeichenanzahl für einen Verbindungstitel. |
| Metriken | 5.000 | Vom System erzwungene Leitplanken | Maximale Anzahl von Metriken in einer Datenansicht. |
| Dimensionen | 5.000 | Vom System erzwungene Leitplanken | Maximale Anzahl von Dimensionen in einer Datenansicht. |
| Titel der Anmerkung | 100 | Vom System erzwungene Leitplanken | Maximale Zeichenanzahl für einen Anmerkungstitel. |
| Beschreibung der Anmerkung | 250 | Vom System erzwungene Leitplanken | Maximale Zeichenanzahl für eine Anmerkungsbeschreibung |
| Schemafelder | 10 | Vom System erzwungene Leitplanken | Maximale Anzahl von Schemafeldern (ohne Standardfelder) beim Definieren von Regeln für ein [abgeleitetes Feld](../data-views/derived-fields/derived-fields.md). |
| Lookup-/Profilfelder | 3 | Vom System erzwungene Leitplanken | Maximale Anzahl von Lookup- oder Profilschemafeldern innerhalb der maximalen Anzahl von Schemafeldern (ohne Standardfelder) beim Definieren von Regeln für ein abgeleitetes Feld. |
| Abgeleitete Felder | 100 - 500 | Vom System erzwungene Leitplanken | Maximale Anzahl abgeleiteter Felder pro Verbindung Der Wert variiert je nach Customer Journey Analytics-Paket (siehe Produktbeschreibung). |

{style="table-layout:auto"}


## Grenzwerte für die Datenübertragung

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Felder | 10.000 | Vom System erzwungene Leitplanken | Maximale Anzahl von Eigenschaften oder Feldern pro Zeile in einem Datensatz. |
| Eindeutige Zeichenfolgen | 10 Millionen - 1 Milliarde | Vom System erzwungene Leitplanken | Maximale Anzahl eindeutiger Schlüssel pro Lookup-Datensatz. Hängt vom Customer Journey Analytics-Paket ab (siehe Produktbeschreibung).<ul><li>Stiftung: 10 Millionen.</li><li>Select: 100 Millionen.</li><li>Prime: 250 Millionen.</li><li>Ultimate: 1 Milliarde</li><ul> |
| Zeilen pro Person | 1 Million | Vom System erzwungene Leitplanken | Maximale Anzahl von Zeilen pro eindeutiger Personen-ID in einem bestimmten Monat innerhalb einer Verbindung. |
| Zeilen pro Tag | 2,5 Mrd | Leistungs-Schutzmaßnahme | Maximale durchschnittliche Anzahl von Zeilen pro Tag in einer Verbindung. |
| Zeilen pro Verbindung pro Jahr | Variiert je nach zugewiesenem Rechenzentrum (weitere Informationen in der Beschreibung) | Leistungs-Schutzmaßnahme | Zeilenbegrenzung pro Jahr in einer Verbindung. Die unten aufgeführten Beschränkungen können im Laufe der Zeit ansteigen, um mehr Zeilen pro Verbindung zuzulassen. <p>Die Zeilenbegrenzung variiert je nach zugewiesenem Rechenzentrum wie folgt:</p><ul><li>**USA Azure (Standard für US-Kunden)**: Etwa 500 Mrd. (etwa 42 Mrd. pro Monat)</li><li>**USA AWS (auf Anfrage für US-Kunden verfügbar)**: Etwa 250 Mrd. (etwa 21 Mrd. pro Monat)</li><li>**Amsterdam**: Etwa 250 Milliarden (etwa 21 Milliarden pro Monat)</li><li>**Kanada**: Etwa 250 Milliarden (etwa 21 Milliarden pro Monat)</li><li>**Alle anderen Rechenzentren**: 25 Milliarden (etwa 2 Milliarden pro Monat)</li></ul><p>Wenn Sie erwarten, diese Grenzwerte zu überschreiten, und Leistungsprobleme vermeiden möchten, wenden Sie sich an Ihr Adobe-Accountteam, um alternative Konfigurationen zu besprechen.</p><p>Unternehmen können bei der ersten Implementierung von AEP+Apps ihr Rechenzentrum auswählen. Diese Entscheidung basiert in der Regel auf den eigenen Anforderungen an die Datenresidenz jedes Kunden. Bei der Auswahl eines Rechenzentrums sollten alle Anwendungsfälle für AEP+Apps (nicht nur Zeilenvolumen in Customer Journey Analytics) berücksichtigt werden.</p><p>Informationen zum Anzeigen des Ihnen zugewiesenen Rechenzentrums finden Sie unter [Customer Journey Analytics-Hosting-Standorte](/help/technotes/data-centers.md).</p> |
| Zeilengröße | 2 | Leistungs-Schutzmaßnahme/Vom System erzwungene Schutzmaßnahme | Durchschnittliche Größe in Kilobyte pro Datenzeile, die in Customer Journey Analytics aufgenommen wird (weiche Grenze). Eine statische Begrenzung für die Zeilengröße wird durch Leitplanken für die Datenaufnahme in Experience Platform bestimmt. |

{style="table-layout:auto"}

Siehe auch Experience Platform [Schutzmaßnahmen bei der Datenaufnahme](https://experienceleague.adobe.com/docs/experience-platform/ingestion/guardrails.html?lang=de).


## Zieldatenexport

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Datenexport | Insgesamt autorisierter Data-Lake-Speicher | Leistungs-Schutzmaßnahme | Der Kunde kann den Export von Zieldatensätzen verwenden, um Kundendaten im Data Lake bis zur insgesamt autorisierten Data Lake-Datenspeicherung zu exportieren. |
| Verfügbare Datensätze | Profil und Ereignis | Vom System erzwungene Leitplanken | Ereignis-, Profil- oder Lookup-Datensätze, die in der Experience Platform-Benutzeroberfläche nach der Aufnahme oder Erfassung von Daten über Quellen, Web SDK, Mobile SDK, Analytics Data Connector und Audience Manager erstellt wurden. |

{style="table-layout:auto"}

Siehe auch Leitplanken für den Datensatzexport in Experience Platform [&#128279;](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/guardrails#dataset-exports)


## Data Landing Zone

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Data Landing Zone pro Sandbox | 1 | Vom System erzwungene Leitplanken | Maximale Anzahl von Data Landing Zones pro Sandbox. |
| Datenspeicherung | 7 | Vom System erzwungene Leitplanken | Maximale Anzahl von Tagen, an denen Daten in der Data Landing Zone gespeichert werden, bevor sie gelöscht werden. |

{style="table-layout:auto"}


## Feldbasierte Zuordnung

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Zusammengefügte Datensätze | 5 - 50 | Vom System erzwungene Leitplanken | Maximale Anzahl an zugeordneten Datensätzen pro Kunde. Der Wert variiert je nach Customer Journey Analytics-Paket (siehe Produktbeschreibung). |
| Aufstockungslänge | 6 - 25 | Vom System erzwungene Leitplanken | Maximale Anzahl von Monaten für die Aufstockung von Daten. Der Wert variiert je nach Customer Journey Analytics-Paket (siehe Produktbeschreibung). |
| Wiederholungsfenster/Wiederholungshäufigkeit | 1/1 - 30/7 | Vom System erzwungene Leitplanken | Maximales Lookback-Fenster in Tagen/Wiederholungshäufigkeit. Der Wert variiert je nach Customer Journey Analytics-Paket (siehe Produktbeschreibung). |

{style="table-layout:auto"}


## Grafikbasierte Zuordnung

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Zusammengefügte Datensätze | 15 - 50 | Vom System erzwungene Leitplanken | Maximale Anzahl an zugeordneten Datensätzen pro Kunde. Der Wert variiert je nach Customer Journey Analytics-Paket (siehe Produktbeschreibung). |
| Aufstockungslänge | 6 - 25 | Vom System erzwungene Leitplanken | Maximale Anzahl von Monaten für die Aufstockung von Daten. Der Wert variiert je nach Customer Journey Analytics-Paket (siehe Produktbeschreibung). |
| Wiederholungsfenster/Wiederholungshäufigkeit | 1/1 - 30/7 | Vom System erzwungene Leitplanken | Maximales Lookback-Fenster in Tagen/Wiederholungshäufigkeit. Der Wert variiert je nach Customer Journey Analytics-Paket (siehe Produktbeschreibung). |


## B2B-Person mit Kontenzuordnung

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Kurzfristiges Wiederholungsfenster/Wiederholungshäufigkeit | 7/7 | Vom System erzwungene Leitplanken | Lookback-Fenster in Tagen / Wiederholungshäufigkeit in Tagen. Jede Woche aktualisiert die [B2B-Person für die Kontozuordnung](../stitching/b2b/b2b-person-to-account-stitching.md#data-update-schedule) die Daten der letzten 7 Tage. |
| Langfristiges Wiederholungsfenster/Wiederholungshäufigkeit | 3 - 6 Monate/Monat | Vom System erzwungene Leitplanken | Monatlich aktualisiert die B2B-Person an die Kontozuordnung die Daten der letzten 3 Monate (Prime) oder 6 Monate (Ultimate). |

{style="table-layout:auto"}


## Segmente und berechnete Metriken

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Container pro Segment | 50 | Vom System erzwungene Leitplanken | Maximale Anzahl von Containern pro Segment. |
| Metriken pro berechneter Metrik | 25 | Vom System erzwungene Leitplanken | Maximale Anzahl von Metriken pro berechneter Metrik. |
| Metriken und Dimensionen pro Segment | 25 | Vom System erzwungene Leitplanken | Maximale Anzahl eindeutiger Metriken und Dimensionen pro Segment. |
| Verschachtelte Container pro Segment | 10 | Vom System erzwungene Leitplanken | Maximale Anzahl verschachtelter Container pro Segment. |
| Regeln pro Segment | 100 | Vom System erzwungene Leitplanken | Maximale Anzahl von Regeln pro Segment. |
| Zeichenfolgenvergleiche pro Dimension und Segment | 100 | Vom System erzwungene Leitplanken | Maximale Anzahl von Zeichenfolgenvergleichen pro Dimension und Segment. |
| Berechnete Metriken | 50.000 | Vom System erzwungene Leitplanken | Maximale Anzahl berechneter Metriken für eine Organisation. |
| Segmente | 50.000 | Vom System erzwungene Leitplanken | Maximale Anzahl von Segmenten, die Sie für eine Organisation definieren können. |
| API-Aufrufe | 120 | Vom System erzwungene Leitplanken | API-Anfragen pro Minute (12 Anfragen alle 6 Sekunden). |

{style="table-layout:auto"}


## Mobile App

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Kacheln | 16 | Vom System erzwungene Leitplanken | Maximale Anzahl an Kacheln pro Scorecard |
| Segmente | 10 | Vom System erzwungene Leitplanken | Maximale Anzahl von Segmenten pro Scorecard. |
| Dimensionen | 10 | Vom System erzwungene Leitplanken | Maximale Anzahl von Dimensionen pro Scorecard. |

{style="table-layout:auto"}

## Report Builder

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Größe der Arbeitsmappen-Datei | 5 | Vom System erzwungene Leitplanken | Maximale Dateigröße in MB einer geplanten Arbeitsmappe. |
| Datenblöcke | 1.000 | Vom System erzwungene Leitplanken | Maximale Anzahl von [Datenblöcken](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/manage-reportbuilder.html?lang=de) pro Arbeitsmappe. |
| Metriken | 20 | Vom System erzwungene Leitplanken | Maximale Anzahl von Metriken pro Datenblock. |
| Datumsbereich | 13 | Vom System erzwungene Leitplanken | Maximale Anzahl von Monaten, die ein Datumsbereich pro Datenblock umfassen kann. |
| Zeilen | 50.000 | Vom System erzwungene Leitplanken | Maximale Zeilenanzahl pro Datenblock. |

{style="table-layout:auto"}


## Vollständiger Tabellenexport

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Zeilen pro Bericht | 3 Millionen - 300 Millionen | Vom System erzwungene Leitplanken | Maximale Anzahl an Berichtszeilen pro Bericht. Der Wert variiert je nach Customer Journey Analytics-Paket (siehe Produktbeschreibung). |
| Abmessungen pro Tabelle | 10 | Vom System erzwungene Leitplanken | Maximale Anzahl von Dimensionen pro Tabelle. |
| Metriken pro Tabelle | 10 | Vom System erzwungene Leitplanken | Maximale Anzahl von Metriken pro Tabelle. |
| Zeitplanfrequenz | 1 | Vom System erzwungene Leitplanken | Exporte können einmal (1) täglich oder nach einem längeren Zeitplan geplant werden (z. B. alle 2 Tage oder wöchentlich). |

{style="table-layout:auto"}


## Freigegebene Metriken und freigegebene Dimensionen

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Freigegebene Bibliothek | 1 | Vom System erzwungene Leitplanken | Maximale Anzahl an freigegebenen Bibliotheken für eine Verbindung |
| Shared Metrics | 10.000 | Vom System erzwungene Leitplanken | Maximale Anzahl an freigegebenen Metriken pro freigegebener Bibliothek. |
| Freigegebene Dimensionen | 10.000 | Vom System erzwungene Leitplanken | Maximale Anzahl an freigegebenen Dimensionen pro freigegebener Bibliothek. |

{style="table-layout:auto"}


## Data Insights Agent

<!-- FOLLOW-UP: Data Insights Agent has been replaced by Coworker, but the data view setting is still in the UI. Confirm with the SME whether this guardrail still applies. -->

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Datenansichten | 50 | Vom System erzwungene Leitplanken | Maximale Anzahl von Datenansichten, die für Data Insights Agent aktiviert werden können. Wenn weitere Datenansichten aktiviert sind, stehen dem Data Insights Agent nur die am häufigsten verwendeten Datenansichten zur Verfügung. Diese Schutzmaßnahme wirkt sich nicht auf die [Schutzmechanismen aus, die die maximale Anzahl von Datenansichten definieren, die Sie für eine Verbindung oder in Ihrer Organisation definieren können](#connections-data-views-projects). |


## Customer Journey Analytics B2B Edition

| Name | Wert | Art von Limit | Beschreibung |
|---|--:|---|---|
| Berichterstellbare BPP-Zeilen (BusinessPerson Profile) | 1 Million | Leistungs-Schutzmaßnahme | Durchschnittliche berichtspflichtige Zeilen pro 1000 berichtspflichtige Geschäftspersonenprofile. |
| Berichterstellbare Zeilen pro Konto | 1 Million - 3 Millionen | Leistungs-Schutzmaßnahme | Maximale Anzahl an berichtspflichtigen Zeilen pro Konto in einem bestimmten Monat (weiches Limit). |


## Latenzen

>[!NOTE]
>
>Die folgenden Verarbeitungszeiten sind Leitplanken, keine vertraglichen Service Level Agreements (SLAs). Die Latenz variiert je nach Kundenkonfiguration, Datenvolumen und Kundenanwendungen. Häufig sind die tatsächlichen Verarbeitungszeiten schneller. Die spezifischen Vertragsbedingungen und SLAs finden Sie in Ihrem Customer Journey Analytics-Vertrag. Weitere Informationen finden Sie unter Experience Platform [Schutzmaßnahmen bei der Datenaufnahme](https://experienceleague.adobe.com/docs/experience-platform/ingestion/guardrails.html?lang=de).

| Datenfluss | Erwartete Latenz |
|---|---|
| Adobe Analytics zu Adobe Analytics Source Connector (A4T-fähig) | &lt; 30 Minuten |
| Adobe Analytics Source Connector für Echtzeit-Kundenprofil (A4T nicht aktiviert) | &lt; 2 Minuten |
| Adobe Analytics Source Connector für Echtzeit-Kundenprofil (A4T aktiviert) | &lt; 30 Minuten |
| Datenaufnahme in den Data Lake von Edge Network oder Streaming-Aufnahme | &lt; 60 Minuten |
| Datenaufnahme in den Data Lake vom Adobe Analytics Source-Connector | &lt; 2,25 Stunden |
| Datenaufnahme in Customer Journey Analytics aus dem Data Lake | &lt; 90 Minuten |
| Zusammenfügen (optionale Funktion; weitere Informationen finden Sie unter [Übersicht über das Zusammenfügen](../stitching/overview.md)) | &lt; 4 Stunden |
| Adobe Analytics Source Connector-Aufstockung von weniger als 10 Milliarden Ereignissen (maximal 13 Monate historischer Daten) | &lt; 4 Wochen |
| Zielgruppenveröffentlichung im Echtzeit-Kundenprofil, einschließlich der automatischen Erstellung des Streaming-Segments, sodass das Segment bereit für den Empfang der Daten ist. | ≈ 60 Minuten |
| Aktualisierungshäufigkeit für Zielgruppen | Alle 4 Stunden, täglich, wöchentlich, monatlich aktualisieren. |

| Echtzeit-Berichterstellungslatenzen | Erwartete Latenz |
|---|---|
| Edge Network SDK / APIs in Edge Network | &lt; 7 Minuten |
| Streaming-Connectoren | &lt; 17 Minuten |
| Adobe Analytics-Quell-Connector | &lt; 17 Minuten |
| Andere Quell-Connectoren (einschließlich Batch-Daten) | &lt; 25 Stunden |

{style="table-layout:auto"}
