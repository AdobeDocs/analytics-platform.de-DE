---
title: Verwalten von Verbindungen in Customer Journey Analytics
description: Erfahren Sie, wie Sie Verbindungen zu Experience Platform-Datensätzen in Customer Journey Analytics (Customer Journey Analytics) verwalten.
mini-toc-levels: 3
exl-id: 0a87518c-3608-44ad-b5e3-976f97560433
solution: Customer Journey Analytics
feature: Connections
role: Admin
autotag-review: '2026-05-19T08:50:02.853Z'
TQID: 'https://experienceleague.adobe.com/iJ5jp3wtWSrJzCnJqIceIHwwLideF-U2puXvit5GFac'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b3197353-f189-4932-8378-3f3bc40e6071
    internal-label: Data management
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
subfeature_v2:
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 6c97e9e61e670ea622d01df0c0f90fd0a1b6f413
workflow-type: tm+mt
source-wordcount: '7306'
ht-degree: 83%
---
# Verwalten von Verbindungen {#manage-connections}

>[!CONTEXTUALHELP]
>id="connections_use_ajo"
>title="Verwenden der Journey Optimizer-Verbindung"
>abstract="Nutzt die erweiterten Reporting-Funktionen von Customer Journey Analytics mit Journey Optimizer."

>[!CONTEXTUALHELP]
>id="connections_cancel_ajo"
>title="Abbrechen der Journey Optimizer-Verbindung"
>abstract="Deaktiviert die erweiterten Reporting-Funktionen von Customer Journey Analytics mit Journey Optimizer."


Nachdem Sie [eine oder mehrere Verbindungen erstellt oder bearbeitet haben](/help/connections/create-connection.md), können Sie sie unter **[!UICONTROL Verbindungen]** verwalten. Die Schnittstelle [!UICONTROL Verbindungen] ermöglicht Folgendes:

* Zeigen Sie alle Ihre Verbindungen an, einschließlich des Besitzers, der Sandbox und des Zeitpunkts, zu dem die Verbindungen erstellt und geändert wurden.
* Verbindungen bearbeiten.
* Eine Verbindung löschen.
* Erstellen Sie eine Datenansicht aus einer Verbindung.
* Lassen Sie sich alle Datensätze in einer Verbindung anzeigen.
* den Status der Datensätze Ihrer Verbindung und des Aufnahmevorgangs überprüfen. Beispielsweise können Sie prüfen, wann Ihre Daten verfügbar sind, damit Sie mit dem Reporting und der Analyse in Analysis Workspace beginnen können.
* alle Datendiskrepanzen identifizieren, die aufgrund einer Fehlkonfiguration entstanden sind. Fehlen Zeilen? Wen dies der Fall ist, welche Zeilen fehlen und warum? Haben Sie Verbindungen falsch konfiguriert und dadurch das Fehlen von Daten in Customer Journey Analytics verursacht?
* Erhalten Sie Erkenntnisse zur Verwendung aufgenommener und berichtsfähiger Zeilen über alle Ihre Verbindungen hinweg.

Für [!UICONTROL Verbindungen] gibt es zwei Benutzeroberflächen: [[!UICONTROL Liste]](#list) und [[!UICONTROL Nutzung]](#usage).


## Liste

Die Benutzeroberfläche **[!UICONTROL Liste]** ist die Standardbenutzeroberfläche für Verbindungen. Wenn sie nicht ausgewählt ist, wählen Sie die Registerkarte **[!UICONTROL Liste]** aus, um auf die Benutzeroberfläche zuzugreifen.

In der Benutzeroberfläche **[!UICONTROL Liste]** wird eine Tabelle aller verfügbaren Verbindungen angezeigt.
△
![Listenansicht](assets/list-view.png)

Die folgenden Spalten oder Symbole sind in der Tabelle verfügbar.

| Spalte oder Symbol | Beschreibung |
| --- | --- |
| **[!UICONTROL _Name_]** | Der Anzeigename der Verbindung. Wählen Sie den mit Hyperlink versehenen Namen aus, um die [Details der Verbindung](#connection-details) anzuzeigen. |
| ![Information](/help/assets/icons/InfoOutline.svg) | Um Informationen zu [!UICONTROL enthaltenen Datensätzen], [!UICONTROL Sandbox], der oder dem [!UICONTROL Verantwortlichen] usw. anzuzeigen, wählen Sie ![Information](/help/assets/icons/InfoOutline.svg) neben dem Verbindungsnamen aus.<p>Ein Popup-Fenster zeigt Details zum Datensatz an. <p>![Popup mit Verbindungsinformationen](assets/connection-info-popup.png) |
| ![Datenansicht](/help/assets/icons/DataAdd.svg) | Um für die Verbindung [eine Datenansicht zu erstellen](#create-a-data-view), wählen Sie ![Data view](/help/assets/icons/DataAdd.svg) aus. Dieses Symbol wird nur angezeigt, wenn der Verbindung noch keine Datenansicht zugeordnet ist. |
| ![Mehr](/help/assets/icons/More.svg) | Wählen Sie ![Mehr](/help/assets/icons/More.svg) aus, um ein Kontextmenü zu öffnen. Folgende Optionen stehen zur Auswahl: <p>![Bearbeiten](/help/assets/icons/Edit.svg) **[!UICONTROL Bearbeiten]**, um eine Verbindung zu [bearbeiten](#edit-a-connection).<p>![Löschen](/help/assets/icons/Delete.svg) **[!UICONTROL Löschen]**, um eine Verbindung zu [löschen](#delete-a-connection).<p>![Datenansicht](/help/assets/icons/DataAdd.svg) **[!UICONTROL Neue Datenansicht erstellen]**, um für die Verbindung [eine neue Datenansicht zu erstellen](#create-a-data-view).<p>![Pfadsymbol](/help/assets/icons/GraphPathing.svg) **[!UICONTROL Verbindungszuordnung]**, um eine [Verbindungszuordnung](#map-a-connection) für die Verbindung anzuzeigen. |
| [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}<br/>**[!UICONTROL Verbindungstyp &#x200B;]** | Der Typ der Verbindung: **[!UICONTROL Personen]**- oder **[!UICONTROL Konto]**-basierte Verbindung. |
| **[!UICONTROL Datensätze]** | Ein oder mehrere Links zu den Datensätzen, die Teil der Verbindung sind. Sie können den Datensatz-Hyperlink auswählen, um den Datensatz in der Verbindung anzuzeigen. Wenn weitere Datensätze Teil der ausgewählten Verbindung sind, wählen Sie **[!UICONTROL +*x* mehr]** aus, um das Panel **[!UICONTROL Enthaltene Datensätze]** anzuzeigen. In diesem Panel werden Links zu allen Datensätzen und eine Option zum ![Suchen](/help/assets/icons/Search.svg) Suchen nach bestimmten Datensätzen angezeigt, die Teil der Verbindung sind.<p>![Enthaltene Datensätze](assets/datasets-included.png)<p>Wählen Sie einen Datensatznamen aus, um den Datensatz in der Adobe Experience Platform-Benutzeroberfläche in einer neuen Registerkarte zu öffnen. |
| **[!UICONTROL Sandbox]** | Die [Experience Platform-Sandbox](https://experienceleague.adobe.com/de/docs/experience-platform/sandbox/home), aus der diese Verbindung ihre Datensätze abruft. Sie wählen diese Sandbox beim Erstellen der Verbindung aus. Sobald eine Verbindung gespeichert wurde, können Sie die Sandbox nicht mehr ändern. |
| **[!UICONTROL Inhaber]** | Die Person, die die Verbindung hergestellt hat. |
| **[!UICONTROL Importieren neuer Daten]** | Der Status des Imports neuer Daten für Datensätze: <p>![Status grün](assets/status-green.svg)   **[!UICONTROL _x _Ein]**&#x200B;für Datensätze, die zum Importieren neuer Daten konfiguriert sind, und<p>![Status gray](assets/status-gray.svg)   **[!UICONTROL _x Aus_]** für Datensätze, die nicht für den Import neuer Daten konfiguriert sind. |
| **[!UICONTROL Erstellt am]** | Der Zeitpunkt, zu dem die Verbindung erstellt wurde. |
| **[!UICONTROL Zuletzt geändert]** | Der Zeitpunkt, zu dem die Verbindung zuletzt aktualisiert wurde. |
| **[!UICONTROL Aufstockungsdaten]** | Der Status der Aufstockung von Daten über alle Datensätze hinweg.<p>![Status red](assets/status-red.svg)   **[!UICONTROL _x _Aufstockungen fehlgeschlagen]**&#x200B;für die Anzahl der datensatzübergreifend fehlgeschlagenen Aufstockungen über Datensätze,<p>![Status orange](assets/status-orange.svg)   **[!UICONTROL _x _Aufstockungen werden verarbeitet]**&#x200B;für die Anzahl der datensatzübergreifend verarbeiteten Aufstockungen,<p>![Status grün](assets/status-green.svg)   **[!UICONTROL _x _Aufstockungen abgeschlossen]**&#x200B;für die Anzahl der abgeschlossenen Aufstockungen für Datensätze,<p>![Status gray](assets/status-gray.svg)   **[!UICONTROL _Aus_]**, falls für die Datensätze in der Verbindung keine Aufstockungen definiert sind. |
| **[!UICONTROL Integrationen]** | Zeigt alle Experience Platform-Anwendungen an, die für die Verbindung aktiviert sind. |
| **[!UICONTROL In CJA verwenden]** | Zeigt an, ob die Verbindung für die Verwendung mit Customer Journey Analytics aktiviert wurde. |

Um zu definieren, welche Spalten in der Tabelle angezeigt werden sollen, wählen Sie ![Spalteneinstellungen](/help/assets/icons/ColumnSetting.svg) aus. Wählen Sie im Dialogfeld **[!UICONTROL Tabelle anpassen]** die anzuzeigenden Spalten aus. Wählen Sie dann **[!UICONTROL Anwenden]**.

### Verbindungen suchen

Über das Feld ![Suchen](/help/assets/icons/Search.svg) können Sie schnell nach Verbindungen suchen.

### Verbindungen filtern

Um einen Filter auf die Liste der Verbindungen anzuwenden, wählen Sie ![Filter](/help/assets/icons/Filter.svg) aus. Wählen Sie dann aus den folgenden Filteroptionen:

| Filteroption | Beschreibung |
|---------|----------|
| **[!UICONTROL Datensätze]** | Es werden nur Verbindungen angezeigt, die mit den von Ihnen ausgewählten Datensätzen verknüpft sind. |
| **[!UICONTROL Inhabende]** | Es werden nur Verbindungen angezeigt, die den von Ihnen ausgewählten Personen gehören. |
| **[!UICONTROL Sandbox]** | Es werden nur Verbindungen angezeigt, die in den von Ihnen ausgewählten Sandboxes verfügbar sind. |
| **[!UICONTROL Verbindungstyp]** | Filtern nach **[!UICONTROL Personen]**-basierten oder **[!UICONTROL Konto]**-basierten [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}-Verbindungen. |
| **[!UICONTROL In CJA verwenden]** | Wählen Sie **[!UICONTROL Ein]** aus, um nur Verbindungen anzuzeigen, die für die Verwendung mit Customer Journey Analytics aktiviert sind. Wählen Sie **[!UICONTROL Aus]** aus, um nur Verbindungen anzuzeigen, die noch nicht für die Verwendung mit Customer Journey Analytics aktiviert sind. |
| **[!UICONTROL Integrationen]** | Es werden nur Verbindungen mit ausgewählten Integrationen angezeigt. |

Select ![Filter](/help/assets/icons/Filter.svg) **[!UICONTROL Filter ausblenden]**, um den Filterbereich auszublenden.

### Bearbeiten einer Verbindung

So bearbeiten Sie eine Verbindung:

1. Wählen Sie ![More](/help/assets/icons/More.svg) neben dem Verbindungsnamen aus
1. Wählen Sie im Kontextmenü die Option ![Edit](/help/assets/icons/Edit.svg) **[!UICONTROL Bearbeiten]** aus.

Sie können auch wie folgt vorgehen:

1. Wählen Sie die Verbindungszeile aus.

1. Wählen Sie in der blauen Aktionsleiste die Option ![Bearbeiten](/help/assets/icons/Edit.svg) **[!UICONTROL Bearbeiten]** aus.

Weitere Informationen finden Sie unter [Erstellen oder Bearbeiten einer Verbindung](create-connection.md).


### Eine Verbindung löschen {#connections-delete}

So löschen Sie eine Verbindung:

1. Wählen Sie ![More](/help/assets/icons/More.svg) neben dem Verbindungsnamen aus.
1. Wählen Sie ![Delete](/help/assets/icons/Delete.svg) **[!UICONTROL Löschen]** aus.

Sie können auch wie folgt vorgehen:

1. Wählen Sie die Verbindungszeile aus.

1. Wählen Sie in der blauen Aktionsleiste die Option ![Löschen](/help/assets/icons/Delete.svg) **[!UICONTROL Löschen]** aus.

Wenn Sie eine Verbindung löschen, wird im Panel **[!UICONTROL Verbindung löschen]** angezeigt, welche Datenansichten gelöscht werden und welche Workspace-Projekte betroffen sind.

* Unter ➊ **[!UICONTROL Info]** werden die Auswirkungen des Löschens der Verbindung angezeigt.

  ![Löschen einer Verbindung](assets/delete-connection.png)

  Wählen Sie **[!UICONTROL Weiter]** aus, um das Löschen zu bestätigen.

* Geben Sie unter ➋ **[!UICONTROL Bestätigung]** den Namen der Verbindung in **[!UICONTROL Verbindungsnamen eingeben]** ein und wählen Sie **[!UICONTROL Löschen]**, um die Verbindung zu löschen. Wählen Sie zum Abbrechen **[!UICONTROL Abbrechen]** aus.

Weitere Informationen zum Löschen einer Verbindung finden Sie unter [Auswirkungen des Löschens](/help/technotes/deletion.md).


### Erstellen einer Datenansicht für eine Verbindung

So erstellen Sie eine Datenansicht für eine Verbindung:

1. Wählen Sie ![More](/help/assets/icons/More.svg) neben dem Verbindungsnamen aus.
1. Wählen Sie ![Add data view](/help/assets/icons/DataAdd.svg) **[!UICONTROL Neue Datenansicht erstellen]** aus.

Sie können auch wie folgt vorgehen:

1. Wählen Sie die Verbindungszeile aus.

1. Wählen Sie in der blauen Aktionsleiste die Option ![Datenansicht hinzufügen](/help/assets/icons/DataAdd.svg) **[!UICONTROL Datenansicht erstellen]** aus.

Weitere Informationen finden Sie unter [Erstellen oder Bearbeiten einer Datenansicht](/help/data-views/create-dataview.md).

### Journey Optimizer-Verbindungen

Sie können eine Journey Optimizer-Verbindung in Customer Journey Analytics verwenden, um den folgenden zusätzlichen Wert für Ihre Verbindung bereitzustellen:

* Detaillierte Analyse der Journey Optimizer-Daten in Customer Journey Analytics durchführen (mithilfe der Schaltfläche **[!UICONTROL In CJA analysieren]** in Journey Optimizer).

  Weitere Informationen finden Sie unter [Analysieren in Customer Journey Analytics](https://experienceleague.adobe.com/de/docs/journey-optimizer/using/reporting/channel-report/report-cja-manage#cja-template).

* Die Journey Optimizer-Verbindung und zugehörige Datenansichten bearbeiten.

  Weitere Informationen zu Bearbeitungsoptionen finden Sie unter [Bearbeiten einer Verbindung](#edit-a-connection).


>[!IMPORTANT]
>
>Wenn Sie eine Journey Optimizer-Verbindung für Customer Journey Analytics aktivieren, wird jede Zeile für Ihre monatlich lizenzierten Zeilen gezählt und in der Benutzeroberfläche zur Verbindungsnutzung angezeigt. Wählen Sie die Option **[!UICONTROL In CJA verwenden]** nur dann für die Verbindung aus, wenn Sie mit der zusätzlichen Verwendung von Datenzeilen in Customer Journey Analytics vertraut sind.
>
>**Wenn Sie zwischen Oktober 2024 und Oktober 2025 die Berechtigung sowohl für Customer Journey Analytics als auch für Journey Optimizer hatten, lesen Sie im folgenden Dokument die weiteren Informationen zu [AJO-fähigen Verbindungen](https://view.adobe.com/viewer/1ed94fc35c7860b260766c620889e7a0#1)**.

Um diese Funktion zu aktivieren, muss Ihr Unternehmen Zugriff auf Customer Journey Analytics haben. Wenn Sie keinen Zugriff haben, wenden Sie sich an Ihren Adobe-Vertriebskontakt.

#### Verwenden einer Journey Optimizer-Verbindung {#use-connection-in-cja}

So verwenden Sie eine Journey Optimizer-Verbindung in Customer Journey Analytics:

1. Suchen Sie die Journey Optimizer-Verbindung, die Sie mit Customer Journey Analytics verwenden möchten.

   1. Wählen Sie auf der Registerkarte **[!UICONTROL Verbindungen]** die Option ![&#x200B; Filter](/help/assets/icons/Filter.svg) **[!UICONTROL Filter]** aus.

   1. Wählen im Abschnitt **[!UICONTROL In CJA verwenden]** die Option **[!UICONTROL Aus]** aus.

      Nun werden alle Journey Optimizer-Verbindungen angezeigt, die derzeit nicht für die Verwendung in Customer Journey Analytics konfiguriert sind.

      ![Filter, um nicht für AJO aktivierte Verbindungen anzuzeigen](assets/remove-ajo-connection.png)

1. Wählen Sie den Namen der Journey Optimizer-Verbindung.

1. Wählen Sie ![UsersShare](/help/assets/icons/UseInCJA.svg) **[!UICONTROL In CJA verwenden]** aus.

   Schaltfläche ![In CJA verwenden](assets/connection-use-in-cja.png)

   Das Dialogfeld **[!UICONTROL Diese Verbindung in Customer Journey Analytics verwenden]** wird angezeigt.

1. Aktivieren Sie den Umschalter **[!UICONTROL Verbindung in CJA verwenden]**.

1. Wählen Sie **[!UICONTROL Verbindung verwenden]** aus.<!-- double-check these dialog button names -->

#### Entfernen einer Journey Optimizer-Verbindung {#remove-connection-in-cja}

Sie können eine Journey Optimizer-Verbindung jederzeit aus Customer Journey Analytics entfernen. Wenn Sie die Verbindung jedoch aus Customer Journey Analytics entfernen, nachdem sie bereits verwendet wurde, führt dies zu Folgendem:

* Die Journey Optimizer-Verbindung und alle zugehörigen Datenansichten werden auf ihren Standardzustand zurückgesetzt und können nicht mehr bearbeitet werden.

* Alle benutzerdefinierten abgeleiteten Felder, die mit der Verbindung verknüpft sind, werden gelöscht.

* Sie können keine detaillierte Analyse der Journey Optimizer-Daten in Customer Journey Analytics mehr durchführen

  Dies bedeutet, dass die Schaltfläche **[!UICONTROL In CJA analysieren]** in Journey Optimizer deaktiviert ist.

>[!IMPORTANT]
>
>Die Abrechnung für die Verbindung in Customer Journey Analytics umfasst den gesamten Monat, in dem die Verbindung entfernt wird.


So entfernen Sie die Verbindung aus Customer Journey Analytics:

1. Suchen Sie die Journey Optimizer-Verbindung, die Sie aus Customer Journey Analytics entfernen möchten.

   1. Wählen Sie auf der Registerkarte **[!UICONTROL Verbindungen]** die Option ![&#x200B; Filter](/help/assets/icons/Filter.svg) **[!UICONTROL Filter]** aus.

   1. Wählen  im Abschnitt **[!UICONTROL In CJA verwenden]** die Option **[!UICONTROL Ein]** aus.

      Nun werden alle Journey Optimizer-Verbindungen angezeigt, die derzeit für die Verwendung in Customer Journey Analytics konfiguriert sind.

      ![Filter, um für AJO aktivierte Verbindungen anzuzeigen](assets/enabled-ajo-connection.png)

1. Um die Verbindung anzuzeigen, wählen Sie den Namen der Journey Optimizer-Verbindung aus, die Sie aus Customer Journey Analytics entfernen möchten.

1. Wählen Sie beim Anzeigen der Journey Optimizer-Verbindung **[!UICONTROL Aus CJA entfernen]** aus.

   Das Dialogfeld **[!UICONTROL Diese Verbindung aus Customer Journey Analytics entfernen]** wird angezeigt:

   Schaltfläche ![Aus CJA entfernen](assets/connection-remove-from-cja.png)

1. Deaktivieren Sie die Option **[!UICONTROL Verbindung aus CJA entfernen]**.

1. Wählen Sie **[!UICONTROL Verbindung entfernen]** aus.

### Zuordnen einer Verbindung

So zeigen Sie eine [Verbindungszuordnung](/help/connections/create-connection.md#connection-map) an, die die Beziehungen zwischen den Datensätzen, die Teil einer Verbindung sind, genau angibt:

1. Wählen Sie ![Mehr](/help/assets/icons/More.svg) neben dem Verbindungsnamen aus.
1. Wählen Sie ![Diagrammpfade](/help/assets/icons/GraphPathing.svg) **[!UICONTROL Verbindungszuordnung]** aus.

### Verbindungsdetails {#connection-detail}

Um zu den Details für eine Verbindung zu wechseln, wählen Sie einen mit Hyperlink versehenen Verbindungsnamen in der Tabelle aus.

![Fenster Alle Datensätze mit den Widgets und Einstellungen](assets/conn-details.png)

In der Benutzeroberfläche mit den Verbindungsdetails erhalten Sie einen sehr detaillierten Überblick über den Status einer Verbindung. Sie haben folgende Möglichkeiten:

* Überprüfen Sie den Status der Datensätze Ihrer Verbindung und des Aufnahmevorgangs.
* Identifizieren Sie Konfigurationsprobleme, die zu übersprungenen oder gelöschten Einträgen führen können.
* Finden Sie heraus, wann die Daten für das Reporting verfügbar sind.

| Benutzeroberfläche | Beschreibung |
| --- | --- |
| ![Bearbeiten](/help/assets/icons/Edit.svg) **[!UICONTROL Verbindung bearbeiten]** | Um die Details einer Verbindung zu bearbeiten, wählen Sie ![Edit](/help/assets/icons/Edit.svg) **[!UICONTROL Verbindung bearbeiten]** aus. Weitere Informationen finden Sie unter [Erstellen oder Bearbeiten einer Verbindung](create-connection.md). |
| **[!UICONTROL *Datensatzauswahl *]** | Wählen Sie einen oder alle Datensätze aus, für die Sie Details in der Verbindung anzeigen möchten. Datensätze können nicht mehrmals ausgewählt werden. Die Standardeinstellung ist **[!UICONTROL Alle Datensätze]**. |
| **[!UICONTROL *Datumsbereichsauswahl *]** | Wählen Sie einen Datumsbereich aus, für den Sie Details in der Verbindung anzeigen möchten. Bearbeiten Sie das Start- und Enddatum oder wählen Sie ![Calendar](/help/assets/icons/Calendar.svg) aus, um die Datumsbereichsauswahl zu öffnen. Wählen Sie in der Datumsbereichsauswahl einen Datumsbereich aus, indem Sie einen der vordefinierten Zeiträume verwenden (z. B. **[!UICONTROL Letzte 6 Monate]**), oder legen Sie das Start- und Enddatum über den Kalender fest. Wählen Sie **[!UICONTROL Anwenden]** aus, um den neuen Datumsbereich auf die Verbindungsdetails anzuwenden. |
| **[!UICONTROL Verfügbare Einträge von Ereignisdaten]** | Die Gesamtzahl der für das Reporting verfügbaren Ereignisdatensätze **für die gesamte Verbindung**. Diese Anzahl ist unabhängig vom ausgewählten Datumsbereich oder einem Datensatz. |
| [!UICONTROL **[!UICONTROL Metriken]**] | Fasst die hinzugefügten, übersprungenen und gelöschten Ereignis-, Lookup-, Profil- und Zusammenfassungs-Datensatzeinträge sowie die Anzahl der hinzugefügten Batches zusammen. Diese Metriken basieren auf **dem ausgewählten Datensatz und Datumsbereich**.<p>Wählen Sie **[!UICONTROL Detail überprüfen]** aus, um das Popup **[!UICONTROL Übersprungenes Detail überprüfen]** anzuzeigen. Im Popup werden die Anzahl der übersprungenen Einträge und der Grund für alle Ereignis-Datensätze oder den ausgewählten Datensatz aufgeführt.<p>![Übersprungene Einträge](assets/skipped-records.png)<p>Wählen Sie das Popup ![Info](/help/assets/icons/InfoOutline.svg) mit weiteren Informationen aus. Bei einigen Gründen für übersprungene Einträge, z. B. [!UICONTROL Leere Besucher-ID], zeigt das Popup **[!UICONTROL Beispiel-PSQL für EQS]** (Abfrage-Service von Experience Platform) an, das Sie im [Abfrage-Service](https://experienceleague.adobe.com/de/docs/experience-platform/query/home) verwenden können, um die übersprungenen Einträge im Datensatz abzufragen. Wählen Sie ![Copy](/help/assets/icons/Copy.svg) **[!UICONTROL Muster-PSQL für EQS kopieren]** aus, um die SQL zu kopieren. |
| **[!UICONTROL Hinzugefügte Einträge]** | Eine Visualisierung, die angibt, wie viele Zeilen im ausgewählten Zeitraum **für den ausgewählten Datensatz und Datumsbereich** hinzugefügt wurden. Wird alle zehn Minuten aktualisiert. |
| **[!UICONTROL Übersprungene Einträge]** | Eine Visualisierung, die angibt, wie viele Zeilen im ausgewählten Zeitraum **für den ausgewählten Datensatz und Datumsbereich** übersprungen wurden. Zu den Gründen für das Überspringen von Einträgen zählen: fehlende Zeitstempel, fehlende oder ungültige Personen-IDs oder Konto-IDs [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} usw. Wird alle zehn Minuten aktualisiert. <p>Ungültige IDs (z. B. `undefined` oder `00000000` oder jede Kombination aus Zahlen und Buchstaben in einer [!UICONTROL Personen-ID], die in einem Ereignis mehr als eine Million Mal in einem bestimmten Monat auftritt) sind IDs, die keiner bestimmten Benutzerin bzw. keinem bestimmten Benutzer oder keiner bestimmten Person zugeordnet werden können. Diese Zeilen können nicht in das System aufgenommen werden und führen zu fehleranfälliger Datenaufnahme und Berichterstellung. Um ungültige Personen- oder Konto-IDs [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} zu korrigieren, haben Sie drei Möglichkeiten:<ul><li>Verwenden Sie die [Zuordnungsfunktion](/help/stitching/overview.md), um die Benutzer-IDs, die nicht definiert sind oder nur Nullen enthalten, mit gültigen Benutzer-IDs aufzufüllen.</li><li>Blenden Sie Benutzer-IDs aus, die dann bei der Datenaufnahme übersprungen werden (was Benutzer-IDs vorzuziehen ist, die ungültig sind oder nur Nullen enthalten).</li><li>Korrigieren Sie alle ungültigen Benutzer-IDs in Ihrem System, bevor Sie die Daten aufnehmen.</li></ul> |
| **[!UICONTROL Gelöschte Einträge]** | Eine Visualisierung, die angibt, wie viele Zeilen im ausgewählten Zeitraum **für den ausgewählten Datensatz und Datumsbereich** gelöscht wurden. Beispielsweise könnte jemand einen Datensatz in [!DNL Experience Platform] gelöscht haben. Wird alle zehn Minuten aktualisiert.<p>In einigen Szenarien kann dieser Wert auch ersetzte Einträge enthalten, wie etwa bei der Zuordnung oder bei einigen Aktualisierungen von Lookup-Datensätzen. Sehen Sie sich dieses Beispiel an:</p><ul><li>Sie laden einen Eintrag in einen Datensatz vom Typ „XDM Individual Profile“ hoch, der von Customer Journey Analytics als Profil-Lookup-Daten aufgenommen wird. In den Verbindungsdetails wird für diesen Datensatz angezeigt, dass ein Eintrag hinzugefügt wurde.</li><li>Sie laden ein Duplikat des ursprünglichen Eintrags in denselben AEP-Datensatz hoch, der jetzt zwei Einträge enthält. Customer Journey Analytics nimmt den zusätzlichen Eintrag aus dem Profil-Lookup-Datensatz oder Konto-Lookup-Datensatz [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} auf. Da für diese Personen oder Konto-ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} bereits ein Profil- oder Kontoeintrag in die Verbindung aufgenommen wurde, löscht Customer Journey Analytics dessen frühere Version und fügt die neuen Profildaten hinzu. In den Verbindungsdetails führt diese Aktion dazu, dass ein Eintrag hinzugefügt und ein Eintrag gelöscht wird, weil Customer Journey Analytics nur die neuesten Profil-Lookup-Daten für eine aufgenommene Personen-ID oder Konto-ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} beibehält.</li><li>Insgesamt enthält der AEP-Datensatz zwei Einträge, die zufällig identisch sind. Separat zeigen die Customer Journey Analytics-Verbindungsdetails den Status der aufgenommenen Daten an: Für diesen Profildatensatz wurden zwei Einträge hinzugefügt und ein Eintrag gelöscht. </li></ul> |
| ![Durchsuchen](/help/assets/icons/Search.svg) | Das Datensatz-Suchfeld. Sie können die Datensatztabelle nach dem Datensatznamen oder der Datensatz-ID durchsuchen. |
| [!UICONTROL Datensatztabelle] | Die Datensätze, die Teil der Verbindung sind. Weitere Informationen finden Sie in der Tabelle unten. Wählen Sie ![Auswahl](/help/assets/icons/SelectBox.svg) einen einzelnen Datensatz aus, um nur Verbindungsdetails für den ausgewählten Datensatz anzuzeigen. Dies entspricht der Auswahl eines Datensatzes aus der **[!UICONTROL _Datensatzauswahl_]**. |

Die Tabelle mit Datensätzen beinhaltet die folgenden Spalten für jeden Datensatz:

| Spalte | Beschreibung |
| --- | --- |
| **[!UICONTROL Datensätze]** | Der Name des Datensatzes. Sie können den Hyperlink auswählen, um den Datensatz in der Benutzeroberfläche von Adobe Experience Platform in einer neuen Registerkarte zu öffnen. Sie können die Zeile auswählen oder das Kontrollkästchen aktivieren, um nur Details für den ausgewählten Datensatz anzuzeigen. |
| **[!UICONTROL Datensatz-ID]** | Die Datensatz-ID, die von Adobe Experience Platform generiert wird. |
| **[!UICONTROL Hinzugefügte Einträge]** | Die Anzahl der Datensatzeinträge (Zeilen), die im ausgewählten Datumsbereich zu einer Verbindung hinzugefügt wurden. |
| **[!UICONTROL Übersprungene Einträge]** | Die Anzahl der Datensatzeinträge (Zeilen), die bei der Datenübertragung für eine Verbindung im ausgewählten Datumsbereich übersprungen wurden. |
| **[!UICONTROL Gelöschte Einträge]** | Die Anzahl der Datensatzeinträge (Zeilen), die im ausgewählten Datumsbereich aus einer Verbindung entfernt wurden. |
| **[!UICONTROL Hinzugefügte Batches]** | Die Anzahl der Batches, die einer Verbindung im ausgewählten Datumsbereich hinzugefügt wurden. |
| **[!UICONTROL Zuletzt hinzugefügt]** | Der Zeitstempel des letzten Batches, der einer Verbindung hinzugefügt wurde. |
| **[!UICONTROL Datenquellentyp]** | Der Quelltyp. Sie definieren den Quelltyp, wenn Sie einen Datensatz zu einer Verbindung hinzufügen. |
| **[!UICONTROL Typ des Datensatzes]** | Der [Datensatztyp](create-connection.md#dataset-types). Mögliche Typen sind **[!UICONTROL Ereignis]**, **[!UICONTROL Profil]**, **[!UICONTROL Lookup]** oder **[!UICONTROL Zusammenfassung]**. Ein Ad-hoc- oder relationaler Datensatz wird durch **[!UICONTROL (Adhoc)]** oder **[!UICONTROL (relational)]** identifiziert. Zum Beispiel **[!UICONTROL Ereignis (Ad-hoc)]** oder **[!UICONTROL Lookup (Relational)]**. |
| **[!UICONTROL Zusammengefügt]** | Wenn ein Datensatz für das Zusammenfügen in der Verbindungs-Benutzeroberfläche [&#128279;](/help/stitching/use-stitching-ui.md)  aktiviert ist, lautet der Wert **[!UICONTROL true]**. Andernfalls ist der Wert **[!UICONTROL false]**. Zusammengefügte Datensätze, die das Ergebnis der [-Anfrage zum Zusammenfügen](/help/stitching//use-stitching.md) sind, werden in dieser Tabelle nicht als zusammengefügt gekennzeichnet und haben standardmäßig den Wert **[!UICONTROL false]**. |
| **[!UICONTROL Schema]** | Das Adobe Experience Platform-Schema, auf dem der Datensatz basiert. |
| **[!UICONTROL Importieren neuer Daten]** | Der Status des Imports neuer Daten für den Datensatz: <p>![Status green](assets/status-green.svg)   **[!UICONTROL _x _Ein]**, wenn der Datensatz für den Import neuer Daten konfiguriert ist,<p>![Status gray](assets/status-gray.svg)   **[!UICONTROL _x Aus_]**, wenn der Datensatz so konfiguriert ist, dass keine neuen Daten importiert werden. |
| **[!UICONTROL Umwandeln von Daten]** | Der Umwandlungsstatus von entsprechenden B2B-Lookup-Datensätzen. Weitere Informationen finden Sie unter [Umwandeln von Datensätzen für B2B-Suchen](transform-datasets-b2b-lookups.md).<p>![Status green](assets/status-green.svg)   **[!UICONTROL _x _Ein]**&#x200B;für entsprechende Datensätze, die für die Umwandlung aktiviert sind, <p>![Status gray](assets/status-gray.svg)   **[!UICONTROL _x Aus_]** für entsprechende Datensätze, die nicht für die Umwandlung aktiviert sind,<p>**[!UICONTROL Nicht zutreffend]** für alle anderen Datensätze, nicht für eine Umwandlung in Frage kommen. |
| **[!UICONTROL Aufstockungsdaten]** | Der Status der Aufstockungsdaten für den Datensatz.<p>![Status red](assets/status-red.svg)   **[!UICONTROL _x _Aufstockungen fehlgeschlagen]**&#x200B;für die Anzahl der fehlgeschlagenen Aufstockungen,<p>![Status orange](assets/status-orange.svg)   **[!UICONTROL _x _Aufstockungen werden verarbeitet]**&#x200B;für die Anzahl der verarbeiteten Aufstockungen,<p>![Status green](assets/status-green.svg)   **[!UICONTROL _x _Aufstockungen abgeschlossen]**&#x200B;für die Anzahl der abgeschlossenen Aufstockungen,<p>![Status gray](assets/status-gray.svg)   **[!UICONTROL _Aus_]**, falls keine Aufstockungen konfiguriert sind. |

>[!IMPORTANT]
>
>Daten, die vor dem 13. August 2021 aufgenommen wurden, werden in der Benutzeroberfläche [!UICONTROL Verbindungen] nicht angezeigt.
>

#### Panel „Verbindung“

Wenn kein einzelner Datensatz in der Datensatztabelle ausgewählt ist, zeigt das rechte Panel Verbindungsoptionen und -details an.

| Optionen | Beschreibung |
| --- | --- |
| ![Refresh](/help/assets/icons/Refresh.svg) **[!UICONTROL Aktualisieren]** | Um die Verbindung zu aktualisieren und die Anzeige kürzlich hinzugefügter Datensätze zuzulassen, wählen Sie ![Refresh](/help/assets/icons/Refresh.svg) **[!UICONTROL Aktualisieren]** aus. |
| ![Löschen](/help/assets/icons/Delete.svg) **[!UICONTROL Löschen]** | [Löschen](#delete-a-connection) Sie diese Verbindung. |
| ![Add data view](/help/assets/icons/DataAdd.svg) **[!UICONTROL Datenansicht erstellen]** | [Erstellen Sie eine Datenansicht](#create-a-data-view) auf Grundlage dieser Verbindung. Weitere Informationen finden Sie unter [Datenansichten](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-dataviews/data-views). |
| **[!UICONTROL In CJA verwenden]** | Verwenden Sie eine Journey Optimizer-Verbindung in Customer Journey Analytics, um zusätzlichen Nutzen aus Ihrer Journey Optimizer-Verbindung zu ziehen. Weitere Informationen finden Sie unter [Verwenden einer Journey Optimizer-Verbindung in Customer Journey Analytics](#use-a-journey-optimizer-connection-in-customer-journey-analytics). |
| **[!UICONTROL Name der Verbindung]** | Der Anzeigename der Verbindung. |
| **[!UICONTROL Beschreibung der Verbindung]** | Eine detailliertere Beschreibung, die den Zweck dieser Verbindung angibt. |
| **[!UICONTROL Sandbox]** | Die [Experience Platform-Sandbox](https://experienceleague.adobe.com/de/docs/experience-platform/sandbox/home), aus der diese Verbindung ihre Datensätze abruft. Sie wählen diese Sandbox beim Erstellen der Verbindung aus. Sobald eine Verbindung gespeichert wurde, können Sie die Sandbox nicht mehr ändern. |
| **[!UICONTROL Verbindungs-ID]** | Eine eindeutige Kennung für die Verbindung. Sie können ![Kopieren](/help/assets/icons/Copy.svg) verwenden, um den Wert zu kopieren. |
| [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}<br/>**[!UICONTROL Primärer ID-Typ &#x200B;]** | Der primäre ID-Typ für die Verbindung: **[!UICONTROL Person]** für eine personenbasierte Verbindung, **[!UICONTROL Konto]** für eine kontobasierte Verbindung. |
| [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}<br/>**[!UICONTROL Container &#x200B;]** | Die konfigurierten Container für die Verbindung. |
| **[!UICONTROL Datenaufrufe, die Verbindungen verwenden]** | Die Datenansichten, die diese Verbindung verwenden. |
| **[!UICONTROL Importieren neuer Daten]** | Der Status des Imports neuer Daten für Datensätze: <p>![Status green](assets/status-green.svg)   **[!UICONTROL _x _Ein]**&#x200B;für die Anzahl der Datensätze, die für den Import neuer Daten konfiguriert sind,<p>![Status gray](assets/status-gray.svg)   **[!UICONTROL _x Aus_]** für die Anzahl der Datensätze, für die der Import neuer Daten deaktiviert ist. |
| **[!UICONTROL Aufstockungsdaten]** | Der Status der Aufstockung von Daten für Datensätze:<p>![Status red](assets/status-red.svg)   **[!UICONTROL _x _Aufstockungen fehlgeschlagen]**&#x200B;für die Anzahl der datensatzübergreifend fehlgeschlagenen Aufstockungen,<p>![Status orange](assets/status-orange.svg)   **[!UICONTROL _x _Aufstockungen werden verarbeitet]**&#x200B;für die Anzahl der datensatzübergreifend verarbeiteten Aufstockungen,<p>![Status green](assets/status-green.svg)   **[!UICONTROL _x _Aufstockungen abgeschlossen]**&#x200B;für die Anzahl der abgeschlossenen Aufstockungen für Datensätze,<p>![Status gray](assets/status-gray.svg)   **[!UICONTROL _Aus_]**, falls für die Datensätze in der Verbindung keine Aufstockungen definiert sind. |
| **[!UICONTROL Umwandeln von Daten]** | Der Umwandlungsstatus von entsprechenden B2B-Lookup-Datensätzen. Weitere Informationen finden Sie unter [Umwandeln von Datensätzen für B2B-Suchen](transform-datasets-b2b-lookups.md).<p>![Status green](assets/status-green.svg)   **[!UICONTROL _x _Ein]**&#x200B;für die Anzahl der für die Umwandlung aktivierten Datensätze. |
| **[!UICONTROL Erstellt von]** | Der Name der Person, die die Verbindung erstellt hat. |
| **[!UICONTROL Zuletzt geändert]** | Der Zeitstempel der letzten Änderung der Verbindung. |
| **[!UICONTROL Zuletzt geändert von]** | Der Name der Person, die die Verbindung zuletzt aktualisiert hat. |

#### Panel „Datensatz“

Wenn eine Datensatzzeile in der Datensatztabelle ausgewählt ist, werden in einem Panel auf der rechten Seite der Benutzeroberfläche „Connections“ Details zum ausgewählten Datensatz angezeigt.

| Details | Beschreibung |
| --- | --- |
| [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}<br/>**[!UICONTROL ID des globalen Kontos &#x200B;]** | Die Identität, die Sie als Global Account ID für die Verbindung angegeben haben. Gilt nur für eine kontobasierte Verbindung, für die ein Container für ein globales Konto konfiguriert ist. |
| [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}<br/>**[!UICONTROL Konto-ID &#x200B;]** | Die Identität, die Sie als Account ID für die Verbindung angegeben haben. Gilt nur für eine kontobasierte Verbindung, für die kein globaler Konto-Container konfiguriert ist. |
| **[!UICONTROL Personen-ID]** | Die Identität, die Sie als Personen-ID für die Verbindung angegeben haben. |
| **[!UICONTROL Schlüssel]** | Der Schlüssel, den Sie für einen Lookup-Datensatz angegeben haben. |
| **[!UICONTROL Übereinstimmender Schlüssel]** | Der übereinstimmende Schlüssel, den Sie für einen Lookup-Datensatz angegeben haben. |
| **[!UICONTROL Zeitstempel]** | Der für einen Ereignisdatensatz definierte Zeitstempel. |
| **[!UICONTROL Verfügbare Einträge]** | Die Gesamtzahl der Zeilen, die für diesen Datensatz in dem im Kalender ausgewählten Zeitraum aufgenommen wurden. Es gibt keine Latenz im Hinblick darauf, ab wann die Daten nach dem Hinzufügen in Berichten angezeigt werden. Wenn Sie jedoch eine völlig neue Verbindung erstellen, gibt es eine [Latenz](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2c-overview/cja-faq). |
| **[!UICONTROL Hinzugefügte Einträge]** | Die Anzahl der Datensatzeinträge (Zeilen), die im ausgewählten Datumsbereich zu einer Verbindung hinzugefügt wurden. |
| **[!UICONTROL Übersprungene Einträge]** | Die Anzahl der Datensatzeinträge (Zeilen), die bei der Datenübertragung für eine Verbindung im ausgewählten Datumsbereich übersprungen wurden. |
| **[!UICONTROL Hinzugefügte Batches]** | Die Anzahl der Batches, die einer Verbindung hinzugefügt wurden. |
| **[!UICONTROL Gelöschte Einträge]** | Die Anzahl der Datensatzeinträge (Zeilen), die im ausgewählten Datumsbereich aus einer Verbindung entfernt wurden. |
| **[!UICONTROL Zuletzt hinzugefügt]** | Der Zeitstempel des letzten Batches, der einer Verbindung hinzugefügt wurde. |
| **[!UICONTROL Importieren neuer Daten]** | Der Status des Imports neuer Daten für den Datensatz: <p>![Status green](assets/status-green.svg)   **[!UICONTROL _x _Ein]**, wenn der Datensatz für den Import neuer Daten konfiguriert ist,<p>![Status gray](assets/status-gray.svg)   **[!UICONTROL _x Aus_]**, wenn der Datensatz so konfiguriert ist, dass keine neuen Daten importiert werden. |
| **[!UICONTROL Aufstockungsdaten]** | Der Status der Aufstockungsdaten für den Datensatz.<p>![Status red](assets/status-red.svg)   **[!UICONTROL _x _Aufstockungen fehlgeschlagen]**&#x200B;für die Anzahl der fehlgeschlagenen Aufstockungen,<p>![Status orange](assets/status-orange.svg)   **[!UICONTROL _x _Aufstockungen werden verarbeitet]**&#x200B;für die Anzahl der verarbeiteten Aufstockungen,<p>![Status green](assets/status-green.svg)   **[!UICONTROL _x _Aufstockungen abgeschlossen]**&#x200B;für die Anzahl der abgeschlossenen Aufstockungen,<p>![Status gray](assets/status-gray.svg)   **[!UICONTROL _Aus_]**, falls keine Aufstockungen konfiguriert sind.<p>Um ein Dialogfeld mit einer Übersicht über die früheren Aufstockungen für den Datensatz anzuzeigen, wählen Sie <img src="./assets/pastbackfill.svg" alt="Frühere Aufstockungen" width="15"/> **[!UICONTROL Frühere Aufstockungen]** aus. |
| **[!UICONTROL Datenquellentyp]** | Der Datenquellentyp, wie beim Hinzufügen des Datensatzes zur Verbindung definiert. |
| **[!UICONTROL Typ des Datensatzes]** | Der [Datensatztyp](create-connection.md#dataset-types). Mögliche Typen sind **[!UICONTROL Ereignis]**, **[!UICONTROL Profil]**, **[!UICONTROL Lookup]** oder **[!UICONTROL Zusammenfassung]**. Ein Ad-hoc- oder relationaler Datensatz wird durch **[!UICONTROL (Adhoc)]** oder **[!UICONTROL (relational)]** identifiziert. Zum Beispiel **[!UICONTROL Ereignis (Ad-hoc)]** oder **[!UICONTROL Lookup (Relational)]**. |
| **[!UICONTROL Schema]** | Das Experience Platform-Schema, auf dem dieser Datensatz basiert. |
| **[!UICONTROL Datensatz-ID]** | Die Datensatz-ID, wie in Experience Platform generiert. |


## Nutzung {#connections-usage}

>[!CONTEXTUALHELP]
>id="connections_usage_keyusagemetrics"
>title="Wichtige Nutzungsmetriken"
>abstract="Stellen Sie monatliche und Gesamtwerte für Kern- und historische berichtsfähige Zeilen bereit."

>[!CONTEXTUALHELP]
>id="connections_usage_monthlyingestedrows"
>title="Monatlich aufgenommene Zeilen"
>abstract="Misst die Gesamtzahl der monatlich zum System hinzugefügten Einträge, um Einblicke in das Datenwachstum und die Aufnahmeraten zu erhalten."

>[!CONTEXTUALHELP]
>id="connections_usage_monthlyreportablerows"
>title="Monatliche berichtsfähige Zeilen"
>abstract="Verfolgt die Anzahl der für das Reporting verfügbaren Zeilen. Berichtsfähige Zeilen sind die aufgenommenen Zeilen abzüglich der Zeilen, die bei der Aufnahme übersprungen und gelöscht wurden. Berichtsfähige Zeilen dienen als Schlüsselmetrik für die Rechnungsstellung und Datennutzung."

>[!CONTEXTUALHELP]
>id="connections_usage_detailbreakdown"
>title="Detailaufschlüsselung."
>abstract="Sie können detaillierte Metriken nach Verbindung, Datensatz, Sandbox und Tags mit der Option zum Herunterladen einer CSV-Datei der Daten anzeigen."

>[!CONTEXTUALHELP]
>id="connections_usage_otherdatasets"
>title="Andere Datensätze"
>abstract="Für die Monate vor September 2024 wurden Daten auf Datensatzebene erfasst. Sie werden der Klarheit halber als *andere Datensätze* angezeigt. Seit September 2024 werden Daten auf einer granularen Datensatzebene erfasst und *andere Datensätze* werden nicht mehr angezeigt."

>[!CONTEXTUALHELP]
>id="connections_usage_unknowndatasetsorconnections"
>title="Unbekannte Datensätze oder Verbindungen"
>abstract="Unbekannte Datensätze oder Verbindungen werden mit ihren IDs angezeigt."

>[!CONTEXTUALHELP]
>id="connections_usage_datanotavailable"
>title="Daten nicht verfügbar"
>abstract="Historische Daten, die älter sind als September 2024, sind aufgrund von Systembeschränkungen nicht verfügbar. Metriken werden seit September 2024 erfasst und angezeigt. Das Diagramm zeigt die letzten 18 Monate in der Timeline und zukünftige Daten werden angezeigt, sobald die Daten verfügbar werden."

>[!CONTEXTUALHELP]
>id="connections_corereportablerows"
>title="Berichtsfähige Zeilen zu Kerndaten"
>abstract="Die Gesamtzahl der in den letzten 13 Monaten verfügbaren Zeilen für den aktuellen Monat, mit einer prozentualen Änderung im Vergleich zum Vormonat.  Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Zeilen mit einem Ereignis-Zeitstempel von Januar 2023 bis Januar 2024 an."

>[!CONTEXTUALHELP]
>id="connections_historicalreportablerows"
>title="Berichtsfähige Zeilen zu historischen Daten"
>abstract="Die Gesamtzahl der verfügbaren Zeilen über einen Zeitraum, der älter als 13 Monate ist, für den aktuellen Monat, mit einer prozentualen Änderung im Vergleich zum Vormonat. Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Zeilen mit einem Ereignis-Zeitstempel an, der älter als Januar 2023 ist."


>[!CONTEXTUALHELP]
>id="connections_averagerowsize"
>title="Durchschnittliche Zeilengröße"
>abstract="Der durchschnittliche Speicherplatz, den jede für den aktuellen Monat aufgenommene und gespeicherte Datenzeile verbraucht (in KB), mit einer prozentualen Änderung im Vergleich zum Vormonat."


>[!CONTEXTUALHELP]
>id="connections_coredatavolume"
>title="Kerndatenvolumen"
>abstract="Die Gesamtmenge der Daten (in TB), die auf der Festplatte gespeichert und mit einem Zeitstempel für den aktuellen Monat versehen sind, mit einer prozentualen Änderung im Vergleich zum Vormonat."


>[!CONTEXTUALHELP]
>id="connections_breakdown_corereportablerows"
>title="Berichtsfähige Zeilen zu Kerndaten"
>abstract="Berichtsfähige Zeilen zu Kerndaten sind Momentaufnahmenwerte, keine aggregierten Gesamtwerte. Diese Werte werden basierend auf dem letzten Monat im ausgewählten Datumsbereich dynamisch aktualisiert. Die Werte spiegeln die Momentaufnahme für den ausgewählten Monat wider."

>[!CONTEXTUALHELP]
>id="connections_breakdown_historicalreportablerows"
>title="Berichtsfähige Zeilen zu historischen Daten"
>abstract="Berichtsfähige Zeilen zu historischen Daten sind Momentaufnahmenwerte, keine aggregierten Gesamtwerte. Diese Werte werden basierend auf dem letzten Monat im ausgewählten Datumsbereich dynamisch aktualisiert. Die Werte spiegeln die Momentaufnahme für den ausgewählten Monat wider."

>[!CONTEXTUALHELP]
>id="connections_breakdown_cumulativereportablerows"
>title="Kumulative berichtsfähige Zeilen"
>abstract="Kumulative berichtsfähige Zeilen sind Momentaufnahmenwerte, keine aggregierten Gesamtwerte. Diese Werte werden basierend auf dem letzten Monat im ausgewählten Datumsbereich dynamisch aktualisiert. Die Werte spiegeln die Momentaufnahme für den ausgewählten Monat wider."


>[!CONTEXTUALHELP]
>id="connections_extendeddatacapacityrows"
>title="Zeilen für erweiterte Datenkapazität"
>abstract="Die Gesamtzahl der verfügbaren Zeilen über einen Zeitraum, der älter als 13 Monate ist, für den aktuellen Monat, mit einer prozentualen Änderung im Vergleich zum Vormonat. Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Zeilen mit einem Ereignis-Zeitstempel an, der älter als Januar 2023 ist."

>[!CONTEXTUALHELP]
>id="connections_breakdown_extendeddatacapacityrows"
>title="Zeilen für erweiterte Datenkapazität"
>abstract="Zeilen für erweiterte Datenkapazität sind Momentaufnahmenwerte, keine aggregierten Gesamtwerte. Diese Werte werden basierend auf dem letzten Monat im ausgewählten Datumsbereich dynamisch aktualisiert. Die Werte spiegeln die Momentaufnahme für den ausgewählten Monat wider."

>[!CONTEXTUALHELP]
>id="connections_aca_corereportablerows"
>title="Berichtsfähige Zeilen zu Content Analytics-Kerndaten"
>abstract="Die Gesamtzahl der in den letzten 13 Monaten verfügbaren Content Analytics-spezifischen Zeilen für den aktuellen Monat, mit einer prozentualen Änderung im Vergleich zum Vormonat.  Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Zeilen mit einem Ereignis-Zeitstempel von Januar 2023 bis Januar 2024 an."

>[!CONTEXTUALHELP]
>id="connections_usage_aca_monthlyreportablerows"
>title="Monatliche Content Analytics-Zeilen"
>abstract="Verfolgt die Anzahl der für das Reporting verfügbaren Content Analytics-Zeilen. Berichtsfähige Zeilen sind die aufgenommenen Zeilen abzüglich der Zeilen, die bei der Aufnahme übersprungen und gelöscht wurden. Berichtsfähige Zeilen dienen als Schlüsselmetrik für die Rechnungsstellung und Datennutzung."

>[!CONTEXTUALHELP]
>id="connections_breakdown_aca_corereportablerows"
>title="Berichtsfähige Zeilen zu Content Analytics-Kerndaten"
>abstract="Berichtsfähige Zeilen zu Content Analytics-Kerndaten sind Momentaufnahmenwerte, keine aggregierten Gesamtwerte. Diese Werte werden basierend auf dem letzten Monat im ausgewählten Datumsbereich dynamisch aktualisiert. Die Werte spiegeln die Momentaufnahme für den ausgewählten Monat wider."


>[!CONTEXTUALHELP]
>id="connections_b2b_coreportablebusinessperson profiles"
>title="Berichtsfähige Zeilen für das Kernprofil von Geschäftspersonen"
>abstract="Die Gesamtzahl der in den letzten 13 Monaten verfügbaren berichtsfähigen Zeilen für Unternehmensprofile für den aktuellen Monat, mit einer prozentualen Änderung im Vergleich zum Vormonat.  Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Zeilen mit einem Ereignis-Zeitstempel von Januar 2023 bis Januar 2024 an."

>[!CONTEXTUALHELP]
>id="connections_b2b_historicalreportablebusinessperson profiles"
>title="Berichtsfähige Zeilen zu historischen Unternehmensprofilen"
>abstract="Die Gesamtzahl der berichtsfähigen Zeilen für Unternehmensprofile über einen Zeitraum, der älter als 13 Monate ist, für den aktuellen Monat, mit einer prozentualen Änderung im Vergleich zum Vormonat. Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Zeilen mit einem Ereignis-Zeitstempel an, der älter als Januar 2023 ist."

>[!CONTEXTUALHELP]
>id="connections_breakdown_b2b_corereportablebusinessperson profiles"
>title="Berichtsfähige Zeilen zu wichtigen Unternehmensprofilen"
>abstract="Berichtsfähige Zeilen zu wichtigen Unternehmensprofilen sind Momentaufnahmenwerte, keine aggregierten Gesamtwerte. Diese Werte werden basierend auf dem letzten Monat im ausgewählten Datumsbereich dynamisch aktualisiert. Die Werte spiegeln die Momentaufnahme für den ausgewählten Monat wider."

>[!CONTEXTUALHELP]
>id="connections_breakdown_b2b_historicalreportablebusinessperson profiles"
>title="Berichtsfähige Zeilen zu historischen Unternehmensprofilen"
>abstract="Berichtsfähige Zeilen zu historischen Unternehmensprofilen sind Momentaufnahmenwerte, keine aggregierten Gesamtwerte. Diese Werte werden basierend auf dem letzten Monat im ausgewählten Datumsbereich dynamisch aktualisiert. Die Werte spiegeln die Momentaufnahme für den ausgewählten Monat wider."

>[!CONTEXTUALHELP]
>id="connections_monthlymediastarts"
>title="Monatliche Medienstarts"
>abstract="Die Gesamtzahl der in den letzten 13 Monaten verfügbaren monatlichen Medienstarts für den aktuellen Monat, mit einer prozentualen Änderung im Vergleich zum Vormonat.  Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Medienstarts mit einem Ereignis-Zeitstempel von Januar 2023 bis Januar 2024 an."

>[!CONTEXTUALHELP]
>id="connections_breakdown_monthlymediastarts"
>title="Monatliche Medienstarts"
>abstract="Monatliche Medienstarts sind Momentaufnahmenwerte, keine aggregierten Gesamtwerte. Diese Werte werden basierend auf dem letzten Monat im ausgewählten Datumsbereich dynamisch aktualisiert. Die Werte spiegeln die Momentaufnahme für den ausgewählten Monat wider."


>[!CONTEXTUALHELP]
>id="connections_breakdown_aca_monthlyreportablerows"
>title="Monatliche Content Analytics-Zeilen"
>abstract="Monatliche Content Analytics-Zeilen sind Momentaufnahmenwerte, keine aggregierten Gesamtwerte. Diese Werte werden basierend auf dem letzten Monat im ausgewählten Datumsbereich dynamisch aktualisiert. Die Werte spiegeln die Momentaufnahme für den ausgewählten Monat wider."



In der Benutzeroberfläche [!UICONTROL Nutzung] wird die Verwendung von aufgenommenen und berichtsfähigen Zeilen über alle Verbindungen hinweg angezeigt. Wenn sie nicht ausgewählt ist, wählen Sie die Registerkarte **[!UICONTROL Nutzung]** aus, um auf die Benutzeroberfläche zuzugreifen.

Diese Benutzeroberfläche unterstützt Sie bei der Feststellung, ob Ihre Nutzung von Customer Journey Analytics den vertraglich vereinbarten Bedingungen entspricht. Zusätzlich zur Überwachung können Sie die Benutzeroberfläche „Nutzung“ verwenden, um die Verlängerung Ihrer Customer Journey Analytics-Lizenz zu planen.

Für jedes Modul, für das Sie eine Berechtigung haben, ist ein ausblendbarer Abschnitt mit Nutzungsdetails verfügbar.

### Nutzung von Customer Journey Analytics


Die Benutzeroberfläche **[!UICONTROL Customer Journey Analytics-Nutzung]** verwendet die folgenden Metriken:

| Metrikname | Beschreibung |
|---|---|
| **Berichtszeilen zu Kerndaten** | Die Anzahl der Zeilen in den letzten 13 Monaten. |
| **Zeilen mit erweiterter Datenkapazität** | Anzahl der über einen Zeitraum von mehr als 13 Monaten verfügbaren Zeilen. |
| **Aufgenommene Zeilen** | Wie viele Zeilen in einem bestimmten Zeitraum aufgenommen werden. |
| **Kerndatenvolumen** | Gesamtzahl der auf der Festplatte gespeicherten Daten. |
| **Durchschnittliche Zeilengröße** | Durchschnittliche Menge des belegten Speichers für jede aufgenommene und gespeicherte Datenzeile. |

>[!NOTE]
>
>Die Daten werden ab Juli 2024 für die Kern-, historischen und Gesamteinträge erfasst. Wenden Sie sich an Ihren Account Manager, wenn Sie frühere historische Daten benötigen.
>

Die Benutzeroberfläche von **[!UICONTROL Customer Journey Analytics-Nutzung]** besteht aus zwei Bereichen:

* Das Panel **[!UICONTROL Schlüsselnutzungsmetriken]** mit folgenden Informationen:

  * Vier zusammenfassende Visualisierungen, die Gesamt- und prozentuale Änderungen gegenüber dem Vormonat anzeigen für:

    * **[!UICONTROL Berichtsfähige Zeilen zu Kerndaten]**. Die Gesamtzahl der in den letzten 13 Monaten verfügbaren Zeilen für den aktuellen Monat, mit einer prozentualen Änderung im Vergleich zum Vormonat. Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Zeilen mit einem Ereignis-Zeitstempel von Januar 2023 bis Januar 2024 an.
    * **[!UICONTROL Zeilen mit erweiterter Datenkapazität]**. Die Gesamtzahl der verfügbaren Zeilen über einen Zeitraum, der älter als 13 Monate ist, für den aktuellen Monat, mit einer prozentualen Änderung im Vergleich zum Vormonat. Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Zeilen mit einem Ereignis-Zeitstempel an, der älter als Januar 2023 ist.
    * **[!UICONTROL Monatlich aufgenommene Zeilen]**. Die Zeilen, die während des Abrechnungsmonats aufgenommen wurden, mit einer prozentualen Änderung im Vergleich zum Vormonat
    * **[!UICONTROL Kerndatenvolumen]**. Die Gesamtmenge der Daten (in TB), die auf der Festplatte gespeichert und mit einem Zeitstempel für den aktuellen Monat versehen sind, mit einer prozentualen Änderung im Vergleich zum Vormonat.
    * **[!UICONTROL Durchschnittliche Zeilengröße]**. Der durchschnittliche Speicherplatz, der von jeder aufgenommenen Zeile für den aktuellen Monat verbraucht wird (in kB), mit der prozentualen Änderung gegenüber dem Vormonat.

  * Zwei vertikale Balkenvisualisierungen, die die **[!UICONTROL Core-Daten-Berichtszeilen]** und **[!UICONTROL Zeilen mit erweiterter Datenkapazität]** für die letzten 13 Monate anzeigen.

    Wenn Sie den Mauszeiger über einen gestapelten Balken in der Visualisierung bewegen, wird in einem Popup die Anzahl der Zeilen für diesen bestimmten Teil des Balkens angezeigt.

* Ein kombiniertes Panel mit den drei folgenden Unter-Panels:

  +++ Aufgenommene Zeilen

  Das Unter-Panel **[!UICONTROL Aufgenommene Zeilen]** misst die Gesamtzahl der Einträge, die dem System jeden Monat hinzugefügt werden, und liefert Erkenntnisse zu Datenwachstum und Aufnahmeraten. Dieses Unter-Panel bietet eine Zusammenfassung der insgesamt aufgenommenen Zeilen dieses Monats und der Änderung gegenüber dem Vormonat.

  Sie können den Mauszeiger über Datenpunkte in den Visualisierungen bewegen, um ein Popup mit weiteren Details anzuzeigen. Sie können einen **[!UICONTROL Zeitbereich]** auswählen, der sowohl für **[!UICONTROL aufgenommene Zeilen]** als auch für **[!UICONTROL meldepflichtige Zeilen]** gilt. Verwenden Sie ![Calendar](/help/assets/icons/Calendar.svg), um den Zeitraum auszuwählen.

  +++

  +++ Berichtsfähige Zeilen

  Die Visualisierung **[!UICONTROL Berichtsfähige Zeilen]** verfolgt die Anzahl der für die das Reporting verfügbaren Zeilen, indem übersprungene und gelöschte Zeilen von den aufgenommenen Zeilen subtrahiert werden. Dies dient als Schlüsselmetrik für die Abrechnung und die Datennutzung. Dieses Unter-Panel bietet zwei Zusammenfassungen:

  * **[!UICONTROL Berichtspflichtige Zeilen insgesamt]**: Eine Zusammenfassung der insgesamt berichtspflichtigen Zeilen bis zu diesem Monat.
  * **[!UICONTROL Monatlich meldepflichtiger Monat]**: Eine Zusammenfassung der gesamten meldepflichtigen Zeilen dieses Monats und der Änderung gegenüber dem Vormonat.

  Sie können den Mauszeiger über Datenpunkte in den Visualisierungen bewegen, um ein Popup mit weiteren Details anzuzeigen. Sie können einen **[!UICONTROL Zeitbereich]** auswählen, der sowohl für **[!UICONTROL aufgenommene Zeilen]** als auch für **[!UICONTROL meldepflichtige Zeilen]** gilt. Verwenden Sie ![Calendar](/help/assets/icons/Calendar.svg), um den Zeitraum auszuwählen.

  +++

  +++ Detailaufschlüsselung

  Sie können die Tabelle **[!UICONTROL Detailaufschlüsselung]** verwenden, um detaillierte Metriken nach Verbindung, Datensatz, Sandbox und Tags anzuzeigen. Über Datensätze wird mit IDs anstelle von Namen berichtet, da Datensatznamen während eines Berichtszeitraums geändert werden können. Über unbekannte Datensätze oder Verbindungen wird mithilfe von IDs berichtet.

  Seit Monaten vor September 2024 wurden Daten auf Datensatzebene erfasst. Sie werden der Klarheit halber als [!UICONTROL andere Datensätze] angezeigt. Ab September 2024 werden Daten auf einer granularen Datensatzebene erfasst und [!UICONTROL Andere Datensätze] werden nicht mehr angezeigt.

  * Um die Aufschlüsselung zu ändern, wählen Sie eine Kombination für **[!UICONTROL Anzeigen nach]** und **[!UICONTROL Aufschlüsselung nach]** aus.

    | Optionen **[!UICONTROL Anzeigen nach]** | Optionen **[!UICONTROL Aufschlüsselung nach]** |
    |---|---|
    | **[!UICONTROL Verbindung]** | **[!UICONTROL -]** und **[!UICONTROL Datensatz]** |
    | **[!UICONTROL Datensatz]** | **[!UICONTROL -]** |
    | **[!UICONTROL Sandbox]** | **[!UICONTROL Verbindung]** |
    | **[!UICONTROL Tag]** | **[!UICONTROL Verbindung]** |

  Sie können einen Monat auswählen, für den Sie die Aufschlüsselung vornehmen möchten. Select einen Monat ab **[!UICONTROL Aufschlüsselungsmonat]**.


  +++

### Content Analytics-Nutzung

Die Schnittstelle **[!UICONTROL Nutzung von Content Analytics]** verwendet die folgenden Metriken:

| Metrikname | Beschreibung |
|---|---|
| **Content Analytics Core Reporting-Zeilen** | Die Gesamtzahl der in den letzten 13 Monaten verfügbaren Content Analytics-spezifischen Zeilen für den aktuellen Monat, mit einer prozentualen Änderung im Vergleich zum Vormonat.  Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Zeilen mit einem Ereignis-Zeitstempel von Januar 2023 bis Januar 2024 an. |
| **Monatliche Content Analytics-Zeilen** | Verfolgt die Anzahl der für das Reporting verfügbaren Content Analytics-Zeilen. Berichtsfähige Zeilen sind die aufgenommenen Zeilen abzüglich der Zeilen, die bei der Aufnahme übersprungen und gelöscht wurden. Berichtsfähige Zeilen dienen als Schlüsselmetrik für die Rechnungsstellung und Datennutzung. |

>[!NOTE]
>
>Die Daten werden ab Juli 2024 für die Kern-, historischen und Gesamteinträge erfasst. Wenden Sie sich an Ihren Account Manager, wenn Sie frühere historische Daten benötigen.
>

Die Benutzeroberfläche von **[!UICONTROL Content Analytics-Nutzung]** besteht aus zwei Bereichen:

* Das Panel **[!UICONTROL Schlüsselnutzungsmetriken]** mit folgenden Informationen:

  * Zwei zusammenfassende Visualisierungen, die die gesamten und prozentualen Änderungen vom Vormonat für Folgendes anzeigen:

    * **[!UICONTROL Core Analytics Core Reporting-Zeilen]**. Die Gesamtzahl der in den letzten 13 Monaten verfügbaren Content Analytics-spezifischen Zeilen für den aktuellen Monat, mit einer prozentualen Änderung im Vergleich zum Vormonat.  Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Zeilen mit einem Ereignis-Zeitstempel von Januar 2023 bis Januar 2024 an.
    * **[!UICONTROL Monatliche Content Analytics-Zeilen]**. Verfolgt die Anzahl der für das Reporting verfügbaren Content Analytics-Zeilen. Berichtsfähige Zeilen sind die aufgenommenen Zeilen abzüglich der Zeilen, die bei der Aufnahme übersprungen und gelöscht wurden. Berichtsfähige Zeilen dienen als Schlüsselmetrik für die Rechnungsstellung und Datennutzung.

  * Eine gestapelte vertikale Balkenvisualisierung, die die **[!UICONTROL Content Analytics Core Reporting-Zeilen]** für die letzten 13 Monate anzeigt.

    Wenn Sie den Mauszeiger über einen gestapelten Balken in der Visualisierung bewegen, wird in einem Popup die Anzahl der Zeilen für diesen bestimmten Teil des Balkens angezeigt.

* Ein kombiniertes Bedienfeld, das zwei Unterbedienfelder anzeigt für:

  +++ Monatliche Content Analytics-Zeilen

  Der Unterbereich **[!UICONTROL Monatliche Content Analytics-Zeilen]** misst die Gesamtzahl der monatlichen Content Analytics-Datensätze, die dem System jeden Monat hinzugefügt werden, und liefert insight Informationen zum Datenwachstum und zu den Aufnahmeraten. Dieses Unter-Panel bietet eine Zusammenfassung der insgesamt aufgenommenen Zeilen dieses Monats und der Änderung gegenüber dem Vormonat.

  Sie können den Mauszeiger über Datenpunkte in der Visualisierung bewegen, um ein Popup mit weiteren Details anzuzeigen. Sie können einen **[!UICONTROL Zeitbereich]** auswählen oder ![Kalender](/help/assets/icons/Calendar.svg) verwenden, um den Zeitbereich auszuwählen.

  +++

  +++ Detailaufschlüsselung

  Sie können die Tabelle **[!UICONTROL Detailaufschlüsselung]** verwenden, um detaillierte Metriken nach Verbindung, Datensatz, Sandbox und Tags anzuzeigen. Über Datensätze wird mit IDs anstelle von Namen berichtet, da Datensatznamen während eines Berichtszeitraums geändert werden können. Über unbekannte Datensätze oder Verbindungen wird mithilfe von IDs berichtet.

  Seit Monaten vor September 2024 wurden Daten auf Datensatzebene erfasst. Sie werden der Klarheit halber als [!UICONTROL andere Datensätze] angezeigt. Ab September 2024 werden Daten auf einer granularen Datensatzebene erfasst und [!UICONTROL Andere Datensätze] werden nicht mehr angezeigt.

  * Um die Aufschlüsselung zu ändern, wählen Sie eine Kombination für **[!UICONTROL Anzeigen nach]** und **[!UICONTROL Aufschlüsselung nach]** aus.

    | Optionen **[!UICONTROL Anzeigen nach]** | Optionen **[!UICONTROL Aufschlüsselung nach]** |
    |---|---|
    | **[!UICONTROL Verbindung]** | **[!UICONTROL -]** und **[!UICONTROL Datensatz]** |
    | **[!UICONTROL Datensatz]** | **[!UICONTROL -]** |
    | **[!UICONTROL Sandbox]** | **[!UICONTROL Verbindung]** |
    | **[!UICONTROL Tag]** | **[!UICONTROL Verbindung]** |

  Sie können einen Monat auswählen, für den Sie die Aufschlüsselung vornehmen möchten. Select einen Monat ab **[!UICONTROL Aufschlüsselungsmonat]**.

  +++


### Nutzung von Customer Journey Analytics B2B Edition

Die Benutzeroberfläche **[!UICONTROL Nutzung von Customer Journey Analytics B2B edition]** verwendet die folgenden Metriken:

| Metrikname | Beschreibung |
|---|---|
| **Kernprofile für meldepflichtige Geschäftspersonen** | Die Gesamtzahl der berichtspflichtigen Geschäftspersonenprofil-Zeilen, die in den letzten 13 Monaten für den aktuellen Monat verfügbar waren, mit einer prozentualen Änderung im Vergleich zum Vormonat.  Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Zeilen mit einem Ereignis-Zeitstempel von Januar 2023 bis Januar 2024 an. |
| **Historisch meldepflichtige Profile von Geschäftsleuten** | Die Gesamtzahl der im Geschäftspersonenprofil berichteten Zeilen, die über einen Zeitraum verfügbar sind, der älter als 13 Monate für den aktuellen Monat ist, mit einer prozentualen Änderung im Vergleich zum Vormonat. Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Zeilen mit einem Ereignis-Zeitstempel an, der älter als Januar 2023 ist. |

>[!IMPORTANT]
>
>Die Zahlen der gemeldeten Geschäftspersonenprofile sind die Summe der Geschäftspersonenprofile für jede Verbindung. Geschäftspersonenprofile werden nicht verbindungsübergreifend dedupliziert, sondern sind additiv.

>[!NOTE]
>
>Die Daten werden ab Juli 2024 für die Kern-, historischen und Gesamteinträge erfasst. Wenden Sie sich an Ihren Account Manager, wenn Sie frühere historische Daten benötigen.
>

Die Benutzeroberfläche von **[!UICONTROL Customer Journey Analytics B2B edition Usage]** besteht aus einem Bedienfeld, das Unterbedienfelder für Folgendes anzeigt:

+++ Kernprofile für berichtspflichtige Geschäftspersonen.

Das Unterbedienfeld **[!UICONTROL Core-Reporting-Profile für Geschäftsleute]** misst die Gesamtzahl der monatlichen Core-Reporting-Profile für Geschäftsleute, die dem System jeden Monat hinzugefügt werden, und liefert insight in das Datenwachstum und die Aufnahmeraten. Dieses Unter-Panel bietet eine Zusammenfassung der insgesamt aufgenommenen Zeilen dieses Monats und der Änderung gegenüber dem Vormonat.

Sie können den Mauszeiger über Datenpunkte in der Visualisierung bewegen, um ein Popup mit weiteren Details anzuzeigen, die sowohl für **[!UICONTROL Core-Profile für berichtspflichtige Geschäftsleute]** als auch für **[!UICONTROL historische Profile für berichtspflichtige Geschäftsleute]** gelten. Verwenden Sie ![Calendar](/help/assets/icons/Calendar.svg), um den Zeitraum auszuwählen.

+++

+++ Historische berichtspflichtige Geschäftspersonenprofile.

Das Unterbedienfeld **[!UICONTROL Historisch zu meldende Geschäftspersonenprofile]** misst die Gesamtzahl der monatlichen historischen zu meldenden Geschäftspersonenprofildatensätze, die dem System jeden Monat hinzugefügt werden, und liefert insight in das Datenwachstum und die Aufnahmeraten. Dieses Unter-Panel bietet eine Zusammenfassung der insgesamt aufgenommenen Zeilen dieses Monats und der Änderung gegenüber dem Vormonat.

Sie können den Mauszeiger über Datenpunkte in der Visualisierung bewegen, um ein Popup mit weiteren Details anzuzeigen, die sowohl für **[!UICONTROL Core-Profile für berichtspflichtige Geschäftsleute]** als auch für **[!UICONTROL historische Profile für berichtspflichtige Geschäftsleute]** gelten. Verwenden Sie ![Calendar](/help/assets/icons/Calendar.svg), um den Zeitraum auszuwählen.

+++

+++ Detailaufschlüsselung

Sie können die Tabelle **[!UICONTROL Detailaufschlüsselung]** verwenden, um detaillierte Metriken nach Verbindung, Datensatz, Sandbox und Tags anzuzeigen. Über Datensätze wird mit IDs anstelle von Namen berichtet, da Datensatznamen während eines Berichtszeitraums geändert werden können. Über unbekannte Datensätze oder Verbindungen wird mithilfe von IDs berichtet.

Seit Monaten vor September 2024 wurden Daten auf Datensatzebene erfasst. Sie werden der Klarheit halber als [!UICONTROL andere Datensätze] angezeigt. Seit September 2024 werden Daten auf einer granularen Datensatzebene erfasst und [!UICONTROL andere Datensätze] werden nicht mehr angezeigt.

* Um die Aufschlüsselung zu ändern, wählen Sie eine Kombination für **[!UICONTROL Anzeigen nach]** und **[!UICONTROL Aufschlüsselung nach]** aus.

  | Optionen **[!UICONTROL Anzeigen nach]** | Optionen **[!UICONTROL Aufschlüsselung nach]** |
  |---|---|
  | **[!UICONTROL Verbindung]** | **[!UICONTROL -]** und **[!UICONTROL Datensatz]** |
  | **[!UICONTROL Sandbox]** | **[!UICONTROL Verbindung]** |
  | **[!UICONTROL Tag]** | **[!UICONTROL Verbindung]** |

Sie können einen Monat auswählen, für den Sie die Aufschlüsselung vornehmen möchten. Select einen Monat ab **[!UICONTROL Aufschlüsselungsmonat]**.

+++


#### Geschäftspersonenprofile für eine Verbindung melden

Sie können über einen einfachen Bericht ungefähre Geschäftspersonenprofile für eine einzelne Verbindung in Analysis Workspace abrufen.

1. Verwenden Sie eine Datenansicht, die alle Ereignisse für eine einzelne Verbindung enthält, ohne dass Ereignisfilter angewendet werden.
1. Erstellen Sie eine Freiformtabelle.
   1. Verwenden Sie die Dimension **[!UICONTROL Monat]**.
   1. Verwenden Sie die Metrik **[!UICONTROL Personen]**.
   1. (Optional) Wenden Sie eine Segmentierung nach Datensatz-ID an, um die Geschäftspersonenprofile für einen Datensatz innerhalb einer Verbindung anzuzeigen.


   ![Workspace-Projekt, um über Geschäftspersonenprofile bei einer einzelnen Verbindung zu berichten](assets/report-bpp-connection.png)

Die monatliche Metrik **[!UICONTROL Personen]** stimmt mit den Profilen von Geschäftspersonen überein, da:

* Bei einer kontobasierten Verbindung wird bei der Datenaufnahme eine eindeutige ID für jedes Konto- + Personenpaar erstellt, das im Ereignisdatensatz gefunden wird. Dieses Konto-Personen-Paar wird als Personenkennung für die Personen -Metrik verwendet. Wenn eine Personen-ID mit zwei verschiedenen Konten verknüpft ist, werden sie als zwei Personen behandelt.
* Analysis Workspace berichtet nur über die Anzahl von Ereignissen, und die Abrechnung von Adobe berücksichtigt nur Ereignisdatensätze.

### Nutzung von Streaming-Medien

Die Schnittstelle **[!UICONTROL Nutzung von Streaming-Medien]** verwendet die folgenden Metriken:

| Metrikname | Beschreibung |
|---|---|
| **Monatliche Medienstarts** | Die Gesamtzahl der in den letzten 13 Monaten verfügbaren monatlichen Medienstarts für den aktuellen Monat, mit einer prozentualen Änderung im Vergleich zum Vormonat.  Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Medienstarts mit einem Ereignis-Zeitstempel von Januar 2023 bis Januar 2024 an. |

>[!NOTE]
>
>Die Daten werden ab Juli 2024 für die Kern-, historischen und Gesamteinträge erfasst. Wenden Sie sich an Ihren Account Manager, wenn Sie frühere historische Daten benötigen.
>


Die Schnittstelle **[!UICONTROL Nutzung von Streaming-Medien]** besteht aus zwei Bereichen:

* Das Panel **[!UICONTROL Schlüsselnutzungsmetriken]** mit folgenden Informationen:

  * Eine zusammenfassende Visualisierung, die die gesamten und prozentualen Änderungen gegenüber dem Vormonat für **[!UICONTROL monatliche Medienstarts]** anzeigt.

    Die Gesamtzahl der in den letzten 13 Monaten verfügbaren monatlichen Medienstarts für den aktuellen Monat, mit einer prozentualen Änderung im Vergleich zum Vormonat.  Beispielsweise zeigt die Zahl am 1. Februar 2024 die Gesamtzahl der verfügbaren Medienstarts mit einem Ereignis-Zeitstempel von Januar 2023 bis Januar 2024 an.

  * Eine gestapelte vertikale Balkenvisualisierung, die die **[!UICONTROL monatlichen Medienstarts]** für die letzten 13 Monate anzeigt.

    Wenn Sie den Mauszeiger über einen gestapelten Balken in der Visualisierung bewegen, wird in einem Popup die Anzahl der Zeilen für diesen bestimmten Teil des Balkens angezeigt.

* Ein kombiniertes Bedienfeld, das zwei Unterbedienfelder anzeigt für:

  +++ Monatliche Medienstarts

  Das Unterbedienfeld **[!UICONTROL Monatliche Medienstarts]** misst die Gesamtzahl der monatlichen Medienstarts, die dem System jeden Monat hinzugefügt werden, und liefert insight Informationen zum Datenwachstum und zu den Aufnahmeraten. Dieses Unter-Panel bietet eine Zusammenfassung der insgesamt aufgenommenen Zeilen dieses Monats und der Änderung gegenüber dem Vormonat.

  Sie können den Mauszeiger über Datenpunkte in der Visualisierung bewegen, um ein Popup mit weiteren Details anzuzeigen. Sie können einen **[!UICONTROL Zeitbereich]** auswählen oder ![Kalender](/help/assets/icons/Calendar.svg) verwenden, um den Zeitbereich auszuwählen.

  +++

  +++ Detailaufschlüsselung

  Sie können die Tabelle **[!UICONTROL Detailaufschlüsselung]** verwenden, um detaillierte Metriken nach Verbindung, Datensatz, Sandbox und Tags anzuzeigen. Über Datensätze wird mit IDs anstelle von Namen berichtet, da Datensatznamen während eines Berichtszeitraums geändert werden können. Über unbekannte Datensätze oder Verbindungen wird mithilfe von IDs berichtet.

  Seit Monaten vor September 2024 wurden Daten auf Datensatzebene erfasst. Sie werden der Klarheit halber als [!UICONTROL andere Datensätze] angezeigt. Seit September 2024 werden Daten auf einer granularen Datensatzebene erfasst und [!UICONTROL andere Datensätze] werden nicht mehr angezeigt.

  * Um die Aufschlüsselung zu ändern, wählen Sie eine Kombination für **[!UICONTROL Anzeigen nach]** und **[!UICONTROL Aufschlüsselung nach]** aus.

    | Optionen **[!UICONTROL Anzeigen nach]** | Optionen **[!UICONTROL Aufschlüsselung nach]** |
    |---|---|
    | **[!UICONTROL Verbindung]** | **[!UICONTROL -]** und **[!UICONTROL Datensatz]** |
    | **[!UICONTROL Datensatz]** | **[!UICONTROL -]** |
    | **[!UICONTROL Sandbox]** | **[!UICONTROL Verbindung]** |
    | **[!UICONTROL Tag]** | **[!UICONTROL Verbindung]** |

  Sie können einen Monat auswählen, für den Sie die Aufschlüsselung vornehmen möchten. Select einen Monat ab **[!UICONTROL Aufschlüsselungsmonat]**.

  +++


>[!MORELIKETHIS]
>
>Tutorial [Anzeigen, Beheben von Problemen und Ändern von Verbindungseinstellungen](https://experienceleague.adobe.com/de/docs/customer-journey-analytics-learn/tutorials/connections/connections-details-experience-in-cja).
>[Verwalten der Nutzung von Customer Journey Analytics](/help/technotes/estimate-usage.md)
>
