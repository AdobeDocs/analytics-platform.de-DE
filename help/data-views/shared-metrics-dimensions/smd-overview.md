---
title: Übersicht über freigegebene Metriken und Dimensionen
description: Verwenden Sie dieselbe Dimension oder Metrikreferenz für mehrere Datenansichten.
exl-id: 998a9f9b-cfa7-4b97-b32b-d50e35d01b39
TQID: https://experienceleague.adobe.com/5sjpTMocv3547Xqg4VD6C5Gp-cRzNmyHTI5iE6P-JGA
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bcaa1b08-8269-4ff3-a0c2-f599783b6107
    internal-label: Filters
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
source-git-commit: a80a12b061bee5165667b361a9e4bc1888d86c95
workflow-type: tm+mt
source-wordcount: '1337'
ht-degree: 3%
---
# Übersicht über freigegebene Metriken und Dimensionen

Freigegebene Metriken und Dimensionen bieten einen zentralen Speicherort zum Verwalten von Dimensionen und Metriken, die in einer beliebigen Anzahl von Datenansichten verwendet werden können. Diese Komponenten sind besonders für Organisationen nützlich, die mehrere Datenansichten nutzen, insbesondere wenn diese Datenansichten gemeinsame Komponenteneinstellungen aufweisen. Änderungen an freigegebenen Metriken und Dimensionen werden sofort auf alle Datenansichten angewendet, für die sie freigegeben sind. Beim Bearbeiten einer einzelnen Datenansicht können Sie freigegebene Dimensionen und Metriken anhand eines ![Symbols für freigegebene Komponenten](/help/assets/icons/CCLibrary.svg) neben dem Komponentennamen identifizieren.

Freigegebene Dimensionen und Metriken ermöglichen zwar die Verwendung gemeinsamer Komponenten in vielen Datenansichten, sie können jedoch nicht verbindungsübergreifend freigegeben werden.

## Berechtigungen

* [Produktadministratoren](https://experienceleague.adobe.com/en/docs/analytics-platform/using/technotes/access-control#product-administrator-role) benötigen außerdem die Berechtigungen **Datennutzungsrichtlinien verwalten** und **Datennutzungsrichtlinien anzeigen** für alle Sandboxes in [Experience Platform-Berechtigungen](https://experienceleague.adobe.com/en/docs/experience-platform/access-control/home#permissions).

## Workflow

Die meisten Unternehmen verwenden den folgenden übergeordneten Workflow, um Dimensionen und Metriken im Zeitverlauf zu deduplizieren und zu verwalten:

1. Importieren Sie Komponenten aus jeder Datenansicht, die über mehrere Datenansichten hinweg freigegeben sind. Wenn dieselbe Dimension oder Metrik in mehreren Datenansichten vorhanden ist, empfiehlt Adobe, alle Instanzen dieser Komponente zu importieren. Diese Best Practice importiert zwar Duplikate, diese werden jedoch so importiert, dass sie dedupliziert werden können und ihre jeweiligen Verweise auf Workspace-Projekte beibehalten werden.
1. Überprüfen Sie alle Komponenten, die dieselbe Komponenten-ID, aber unterschiedliche Komponenteneinstellungen verwenden. Wählen Sie für jede Gruppe doppelter Komponenten die gewünschten Komponenteneinstellungen aus, die auf alle anderen Komponenten mit dieser Komponenten-ID angewendet werden sollen.
1. Überprüfen Sie alle Komponenten, die dieselbe Komponenten-ID verwenden und dieselben Komponenteneinstellungen haben. Diese Dimensionen oder Metriken können einfach und sicher zusammengeführt werden.

## [!UICONTROL Freigegebene Metriken und Dimensionen] Manager {#smd-manager}

**[!UICONTROL Customer Journey Analytics]** > **[!UICONTROL Datenansichten]** > **[!UICONTROL Freigegebene Metriken und Dimensionen]**

Wenn Sie zu dieser Benutzeroberfläche navigieren, werden alle aktuellen Dimensionen und Metriken angezeigt, die für die Freigabe über mehrere Datenansichten hinweg verfügbar sind. Oben rechts befinden sich zwei Schaltflächen zum Hinzufügen von Komponenten zu dieser Benutzeroberfläche:

* **[!UICONTROL Importieren]**: Öffnet ein modales Fenster, in dem Sie eine Datenansicht auswählen und anschließend Komponenten auswählen können, die für die Freigabe zur Verfügung gestellt werden sollen.
* **[!UICONTROL Neu erstellen]**: Öffnet den [freigegebenen Komponenten-Editor](shared-component-editor.md).

Direkt unter diesen beiden Schaltflächen sind vier Übersichtskarten zu sehen:

![Vorschau der Übersichtskarten](assets/overview-cards.png)

* **Metriken**: Die Gesamtzahl der Metriken, die für die Freigabe in Datenansichten für diese Verbindung verfügbar sind. Jede Verbindung kann bis zu 10.000 freigegebene Metriken enthalten.
* **Dimensionen**: Die Gesamtzahl der Dimensionen, die für die Freigabe in Datenansichten für diese Verbindung verfügbar sind. Jede Verbindung kann bis zu 10.000 gemeinsame Dimensionen enthalten.
* **Komponenten duplizieren, die überprüft werden sollen**: Beim Importieren von Komponenten über mehrere Datenansichten hinweg können einige Dimensionen oder Metriken dieselbe Komponenten-ID aufweisen. Die Zahl in dieser Übersichtskarte zeigt die Gesamtzahl der Komponenten an, die dieselbe Komponenten-ID, aber unterschiedliche Komponenteneinstellungen haben. Durch die Auswahl von **[!UICONTROL Überprüfen]** wird ein Filter aktiviert, mit dem Sie die gewünschte Komponente auswählen können, die als Datenquelle für alle anderen Komponenten mit derselben ID fungieren soll.
* **Komponenten, die zusammengeführt werden können**: Wenn eine Dimension oder Metrik dieselbe Komponenten-ID und dieselben Komponenteneinstellungen hat, sind sie effektiv identisch und können dedupliziert werden. Durch die Auswahl von **[!UICONTROL Überprüfen]** können Sie alle Komponenten mit derselben Komponenten-ID zu einer einzigen freigegebenen Dimension oder Metrik zusammenführen.

Alle freigegebenen Dimensionen und Metriken werden unter den vier Übersichtskarten angezeigt.

![Vorschau der verfügbaren Dimensionen und Metriken](assets/shared-metrics-dimensions.png)

* **Filter**: Klicken Sie auf das Symbol ![Filter](../../assets/icons/Filter.svg), um die verfügbaren Filter ein- oder auszublenden. Select Folgende Filter sind verfügbar:
  * **[!UICONTROL Komponententyp]**: Nur Dimensionen oder nur Metriken anzeigen.
  * **[!UICONTROL Datensatz]**: Nur Komponenten anzeigen, bei denen der Datensatz in den Datenansichten enthalten ist, für die eine Komponente freigegeben ist.
  * **[!UICONTROL Datenansicht]**: Nur Komponenten anzeigen, die für diese Datenansicht freigegeben sind.
  * **[!UICONTROL Erstellt von]**: Nur Komponenten anzeigen, die von einem bestimmten Benutzer erstellt wurden.
  * **[!UICONTROL Duplikate]**: Nur Komponenten anzeigen, die dieselbe Komponenten-ID wie eine andere Komponente haben. Diese Filter sind identisch mit dem Überprüfen von Komponenten über die Übersichtskarten.
* **Suchen**: Verwenden Sie das Symbol ![Suchen](../../assets/icons/Search.svg), um nach einer Komponente anhand des Namens zu suchen.
* **[!UICONTROL Verbindung]**: Ein Dropdown-Menü, das die [Verbindung](/help/connections/overview.md) ändert. Freigegebene Dimensionen und Metriken sind immer spezifisch für eine einzelne Verbindung.
* **[!UICONTROL Tabelle anpassen]**: Select verwendet das Symbol ![Tabelle anpassen](/help/assets/icons/ColumnSetting.svg), um Spalten in der Tabelle ein- oder auszublenden. Verfügbare Optionen sind:
  * **[!UICONTROL Feldname]**: Der Name der freigegebenen Dimension oder Metrik. Dieses Feld ist immer sichtbar.
  * **[!UICONTROL Typ]**: Gibt an, ob die Komponente eine Dimension oder eine Metrik ist. Dieses Feld ist immer sichtbar.
  * **[!UICONTROL Datensatztyp]**: Der Datensatztyp. Die meisten Datensätze sind Ereignis-Datensätze.
  * **[!UICONTROL In Datenansicht freigegeben]**: Alle Datenansichten, für die diese Komponente freigegeben ist. Dieses Feld ist immer sichtbar. Select enthält den Link zum Öffnen eines modalen Fensters, in dem alle Datenansichten aufgelistet sind, in denen diese Komponente verfügbar ist.
  * **[!UICONTROL Datensätze]**: Alle Datensätze, die in jeder Datenansicht enthalten sind, für die diese Komponente freigegeben ist. Select enthält den Link zum Öffnen eines modalen Fensters, in dem alle Datensätze für die Komponente aufgelistet sind.
  * **[!UICONTROL Erstellt von]**: Der Name der Person, die die Komponente erstellt oder in die Oberfläche für freigegebene Metriken und Dimensionen importiert hat.
  * **[!UICONTROL Schematyp]**: Das Format, in dem Daten gespeichert werden. Beispiele sind `string`, `double` oder `boolean`.
  * **[!UICONTROL Komponenten-ID]**: Die Komponenten-ID der Dimension oder Metrik. Alle Komponenten, die in dieser Benutzeroberfläche dieselbe Komponenten-ID aufweisen, müssen überprüft und dedupliziert werden.
  * **[!UICONTROL Schema]**: Der Schemapfad für die Dimension oder Metrik. Zum Beispiel `web.webPageDetails.URL`.
  * **[!UICONTROL Beschreibung]**: Die [Beschreibung](/help/data-views/component-settings/overview.md) der Komponente.
  * **[!UICONTROL Kontextkennzeichnungen]**: Die [Kontextkennzeichnungen](/help/data-views/component-settings/overview.md) für die Komponente.
  * **[!UICONTROL Werte einschließen/ausschließen]**: Listet die Anzahl der Regeln auf, wie unter [Werte einschließen/ausschließen](/help/data-views/component-settings/include-exclude-values.md) angegeben.
  * **[!UICONTROL Datennutzungskennzeichnungen]**: Die [Datennutzungskennzeichnungen](https://experienceleague.adobe.com/de/docs/experience-platform/data-governance/labels/overview) für das Schemafeld.
  * **[!UICONTROL Veraltet]**: Gibt an, ob die Markierung „Veraltet“ gesetzt ist.
  * **[!UICONTROL Format]**: Das Format, in dem Werte angezeigt werden. Boolesche Werte werden normalerweise als `True | False`, Metriken als `Decimal` usw. angezeigt.
  * **[!UICONTROL Metrik-Deduplizierung]**: Die [Metrik-Deduplizierung](/help/data-views/component-settings/metric-deduplication.md) der Komponente.
  * **[!UICONTROL Verhalten]**: Die [Verhaltenseinstellungen](/help/data-views/component-settings/behavior.md) der Komponente.
  * **[!UICONTROL Attribution]**: Die [Attribution](/help/data-views/component-settings/attribution.md)-Einstellungen der Komponente.
  * **[!UICONTROL Option für keinen Wert]**: Die [Optionen für keinen Wert](/help/data-views/component-settings/no-value-options.md) der Komponente.
  * **[!UICONTROL Wert-Bucketing]**: Die [Wert-Bucketing](/help/data-views/component-settings/value-bucketing.md)-Einstellungen der Komponente.
  * **[!UICONTROL Persistenz]**: Die [Persistenz](/help/data-views/component-settings/persistence.md)-Einstellungen der Komponente.
  * **[!UICONTROL Kleinbuchstaben]**: Gibt an, ob die Komponente basierend auf den [Verhaltenseinstellungen](/help/data-views/component-settings/behavior.md) der Komponente in Kleinbuchstaben aktiviert ist.
  * **[!UICONTROL Teilzeichenfolge]**: Die Einstellungen der [Teilzeichenfolge](/help/data-views/component-settings/substring.md) der Komponente.
  * **[!UICONTROL Zusammenfassungsdatengruppe]**: Die [Zusammenfassungsdatengruppe](/help/data-views/component-settings/summary-data-group.md)-Einstellungen der Komponente.
  * **[!UICONTROL Erstellungsdatum]**: Das Datum, an dem die Komponente erstellt oder importiert wurde.
  * **[!UICONTROL Zuletzt geändert]**: Wenn die Komponente nach ihrer Erstellung geändert wurde, das Datum der letzten Änderung.
* **[!UICONTROL Vorgangsverlauf]**: Wenn Sie eine große Anzahl von Komponenten importieren oder freigeben, wird automatisch ein Vorgang erstellt. Select das Symbol ![Verlauf](/help/assets/icons/History.svg) zum Öffnen eines modalen Fensters, das alle Instanzen des Imports von Dimensionen und Metriken aus einzelnen Datenansichten anzeigt. Wenn keine der Import- oder Freigabeaktionen groß genug ist, um einen Auftrag Trigger, wird diese Schaltfläche nicht angezeigt.

## Bearbeiten von Komponenten oder Freigeben von Komponenten für Datenansichten

Aktivieren Sie das Kontrollkästchen neben einer Komponente, um alle verfügbaren Aktionen anzuzeigen, die Sie ausführen können. Es werden mehrere Auswahlmöglichkeiten unterstützt.

![Vorschau der verfügbaren Aktionen](assets/smd-actions.png)

* ![Bleistiftsymbol](/help/assets/icons/Edit.svg) **[!UICONTROL Bearbeiten]**: Öffnen Sie die ausgewählten Dimensionen und Metriken im [freigegebenen Komponenten-Editor](shared-component-editor.md), mit dem Sie die [Komponenteneinstellungen](/help/data-views/component-settings/overview.md) anpassen können. Wenn Sie mehrere Komponenten zur Bearbeitung auswählen, werden sie alle im Komponenten-Editor geöffnet. Sie können im Komponenten-Editor Komponenten umschalten und auf sie klicken, um dasselbe Feld für mehrere Komponenten zu bearbeiten.
* ![Freigabesymbol](/help/assets/icons/ShareAlt.svg) **[!UICONTROL Für Datenansicht(en) freigeben]**: Öffnet ein Fenster, das alle in der ausgewählten Verbindung verfügbaren Datenansichten anzeigt. Aktivieren Sie in Select das Kontrollkästchen für jede Datenansicht, in der Sie diese Komponente verfügbar machen möchten, und wählen Sie dann **[!UICONTROL Freigeben]**.
* ![Symbol zum Aufheben der Freigabe](/help/assets/icons/SaveTo.svg) **[!UICONTROL Freigabe für Datenansicht(en) aufheben]**: Öffnet ein Fenster, das alle Datenansichten anzeigt, für die diese Komponente derzeit freigegeben ist. Aktivieren Sie in Select das Kontrollkästchen für jede Datenansicht, deren Verfügbarkeit diese Komponente entfernt werden soll, und wählen Sie dann **[!UICONTROL Freigabe aufheben]** aus.
* ![Symbol „Duplizieren“](/help/assets/icons/Copy.svg) **[!UICONTROL Duplizieren]**: Erstellt eine Kopie der ausgewählten Komponente(n). Für duplizierte Komponenten wird eine neue Komponenten-ID generiert.
* ![Symbol „Löschen“](/help/assets/icons/Delete.svg) **[!UICONTROL Löschen]**: Entfernt die ausgewählten Komponenten aus der Benutzeroberfläche. Wenn die ausgewählten Komponenten für Datenansichten freigegeben sind, werden sie aufgehoben.
