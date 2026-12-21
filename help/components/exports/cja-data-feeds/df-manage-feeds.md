---
title: Verwalten von Daten-Feeds in Customer Journey Analytics
description: Erfahren Sie, wie Sie Daten-Feeds in Customer Journey Analytics filtern, bearbeiten, duplizieren, stoppen, pausieren, aktivieren, taggen und archivieren und ihren Auftragsverlauf anzeigen können.
hide: true
feature: Components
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
source-git-commit: 4b9c0d74867a21ec8a77e007030b15b1325b0fcd
workflow-type: tm+mt
source-wordcount: '1780'
ht-degree: 3%
---
# Verwalten von Daten-Feeds

{{release-limited-testing}}

Nachdem Sie [einen Daten-Feed erstellt haben](create-feed.md), können Sie ihn finden, bearbeiten, duplizieren, stoppen, pausieren, aktivieren, taggen, archivieren und den Vorgangsverlauf anzeigen.

Admins können die Daten-Feeds sehen, die von allen Benutzenden in der Organisation erstellt werden. <!-- SME CHECK: Do non-admins see only the data feeds they create? Unlike the Full-table exports and Logs tabs, the Data feeds tab has no "View ... for all users" option. Is the Created by filter available to non-admins? -->

<!-- FOLLOW-UP: Add a screenshot of the Data feeds tab. -->

## Filtern und Suchen nach Daten-Feeds

Um die benötigten Informationen zu finden, können Sie entweder die Liste der Daten-Feeds filtern oder nach einem Daten-Feed suchen.

### Filtern der Liste der Daten-Feeds

1. Wählen Sie in Customer Journey Analytics [!UICONTROL **Komponenten**] > [!UICONTROL **Exporte**] aus.

1. Registerkarte [!UICONTROL **Daten-Feeds**] in Select anzeigen.

1. Select das Symbol **Filter** ![Filtersymbol](/help/assets/icons/Filter.svg).

   Sie können nach den folgenden Kriterien filtern:

   | Filter | Beschreibung |
   | --- | --- |
   | [!UICONTROL **Status**] | Der Status des Daten-Feeds. Die folgenden Status sind verfügbar: <ul><li>[!UICONTROL **Aktiv**]: Der Daten-Feed wird ausgeführt und Aufträge werden geplant.</li><li>[!UICONTROL **Angehalten**]: Ein gestoppter Live-Feed. Wenn Sie [einen gestoppten Daten-Feed aktivieren](#activate-a-data-feed), werden im gestoppten Zeitraum keine Daten gesendet. Um diese Daten zu erhalten, erstellen Sie einen Aufstockungs-Feed für die fehlenden Daten.</li><li>[!UICONTROL **Angehalten**]: Ein Aufstockungs-Feed, der angehalten wurde. Wenn Sie [einen pausierten Daten-Feed aktivieren](#activate-a-data-feed), wird er dort fortgesetzt, wo er aufgehört hat.</li><li>[!UICONTROL **Fehler**]: Die letzten 5 Aufträge für den Daten-Feed sind nacheinander fehlgeschlagen. Es sind keine weiteren Aufträge geplant, bis Sie den Daten-Feed [aktivieren](#activate-a-data-feed). Eine E-Mail wird gesendet, um Sie darüber zu informieren, dass der Daten-Feed deaktiviert wurde.</li><li>[!UICONTROL **Abgeschlossen**]: Der Zeitplan für den Daten-Feed wurde beendet. Ein Aufstockungs-Feed hat Daten für alle Daten gesendet oder ein Live-Feed hat das Ablaufdatum erreicht.</li><li>[!UICONTROL **Archiviert**]: Der Daten-Feed wurde [archiviert](#archive-a-data-feed). Archivierte Daten-Feeds können nicht geändert oder wiederhergestellt werden.</li></ul> <!-- SME CHECK (Error): Who receives the "feed deactivated" email: the users in the Notify field, the creator, or both? FOLLOW-UP: Planned statuses not yet in the UI: Error complete (shows as an error but behaves like Completed), Draft (save as draft), and Pending. Add them when they ship. --> |
   | [!UICONTROL **Kontotyp**] | Der Typ des Cloud-Kontos, an das der Daten-Feed Daten sendet. Die folgenden Kontotypen sind verfügbar: <ul><li>[!UICONTROL **AEP Data Landing Zone**]</li><li>[!UICONTROL **Amazon S3 Role ARN**]</li><li>[!UICONTROL **Google Cloud Storage**]</li><li>[!UICONTROL **Azure RBAC**]</li><li>[!UICONTROL **Azure SAS**]</li><li>[!UICONTROL **Snowflake**]</li></ul><p>Informationen zum Konfigurieren von Konten und deren Speicherorten finden Sie unter [Konfigurieren von Cloud-Exportkonten](/help/components/exports/cloud-export-accounts.md) und [Konfigurieren von Cloud-Exportspeicherorten](/help/components/exports/cloud-export-locations.md).</p> |
   | [!UICONTROL **Typ**] | Der Typ des Daten-Feeds. Die folgenden Typen sind verfügbar: <ul><li>[!UICONTROL **Aufstockung**]: Ein Aufstockungs-Feed, der historische Daten sendet.</li><li>[!UICONTROL **Täglich**]: Ein Live-Feed, der täglich Daten sendet.</li><li>[!UICONTROL **Stündlich**]: Ein Live-Feed, der stündlich Daten sendet.</li></ul><p>Weitere Informationen finden Sie in den Feldern [!UICONTROL **Feed-Typ**] und [!UICONTROL **Häufigkeit**] in [Erstellen und Konfigurieren eines Daten-Feeds](create-feed.md#create-and-configure-data-feed).</p> |
   | [!UICONTROL **Erstellt von**] | Der Benutzer, der den Daten-Feed erstellt hat. |

   {style="table-layout:auto"}

### Nach Daten-Feeds suchen

1. Wählen Sie in Customer Journey Analytics [!UICONTROL **Komponenten**] > [!UICONTROL **Exporte**] aus.

1. Registerkarte [!UICONTROL **Daten-Feeds**] in Select anzeigen.

1. Geben Sie im Suchfeld oben rechts den Namen des gesuchten Daten-Feeds ein. Die Suche stimmt nur mit Daten-Feed-Namen überein.

## Anzeigen von Daten-Feed-Details

Sie können Details zu einem Daten-Feed anzeigen, ohne ihn zu öffnen.

1. Wählen Sie in Customer Journey Analytics [!UICONTROL **Komponenten**] > [!UICONTROL **Exporte**] aus.

1. Registerkarte [!UICONTROL **Daten-Feeds**] in Select anzeigen.

1. Select das Symbol **Informationen** ![Informationen](/help/assets/icons/InfoOutline.svg) neben dem Namen des Daten-Feeds.

   Die folgenden Details werden angezeigt:

   * [!UICONTROL **Beschreibung**]: Die Beschreibung des Daten-Feeds.
   * [!UICONTROL **ID**]: Die ID, die dem Daten-Feed bei seiner Erstellung zugewiesen wird.
   * [!UICONTROL **Erstellt von**]: Der Benutzer, der den Daten-Feed erstellt hat.
   * [!UICONTROL **Konto**]: Das Cloud-Konto, an das der Daten-Feed Daten sendet.
   * [!UICONTROL **Zuletzt gesendet**]: Datum und Uhrzeit des letzten Datenfeeds.

## Bearbeiten eines Daten-Feeds

Sie können die Details, die Datenstruktur und die Bereitstellungseinstellungen eines Daten-Feeds bearbeiten. Sie können die Datenansicht, den Feed-Typ oder das Startdatum nach der Erstellung eines Daten-Feeds nicht ändern. Um eine andere Datenansicht, einen anderen Feed-Typ oder ein anderes Startdatum zu verwenden, [erstellen Sie einen neuen Daten-Feed](create-feed.md).

Diese Option ist für alle [Status](#filter-the-list-of-data-feeds) außer [!UICONTROL **Archiviert**] verfügbar.

1. Wählen Sie in Customer Journey Analytics [!UICONTROL **Komponenten**] > [!UICONTROL **Exporte**] aus.

1. Aktivieren Sie auf der Registerkarte [!UICONTROL **Daten-Feeds**] das Kontrollkästchen neben dem Daten-Feed, den Sie bearbeiten möchten.

   Diese Option ist nicht verfügbar, wenn mehrere Daten-Feeds ausgewählt werden.

1. Wählen Sie [!UICONTROL **Bearbeiten**] aus.

   Die Bearbeitungsseite wird mit den folgenden Registerkarten angezeigt: [!UICONTROL **Details**], [!UICONTROL **Datenstruktur**] und [!UICONTROL **Versand**].

1. Aktualisieren Sie eine der verfügbaren Optionen. Informationen zu den einzelnen Optionen finden Sie unter [Erstellen und Konfigurieren eines Daten-Feeds](create-feed.md#create-and-configure-data-feed) in [Erstellen eines Daten-Feeds](create-feed.md).

1. Select [!UICONTROL **Weiter**], um zur nächsten Registerkarte zu wechseln, und wählen Sie dann [!UICONTROL **Speichern**] auf der Registerkarte [!UICONTROL **Versand**].

<!--
SME CHECK:
- Is the final button on the Delivery tab Save, as when you create a data feed?
- Do changes apply starting with the next job? What happens to jobs that are in progress?
- For a Completed backfill feed, does changing the End date restart the data feed?
- Can you change the start date of a live feed that hasn't started yet?
- Does selecting the data feed name in the Feed name column also open the edit page?
-->

## Duplizieren eines Daten-Feeds

Sie können einen vorhandenen Daten-Feed duplizieren. Diese Option ist für alle Status verfügbar.

1. Wählen Sie in Customer Journey Analytics [!UICONTROL **Komponenten**] > [!UICONTROL **Exporte**] aus.

1. Aktivieren Sie auf der Registerkarte [!UICONTROL **Daten-Feeds**] das Kontrollkästchen neben dem Daten-Feed, den Sie duplizieren möchten.

   Diese Option ist nicht verfügbar, wenn mehrere Daten-Feeds ausgewählt werden.

1. Wählen Sie [!UICONTROL **Duplizieren**] aus.

   Es wird ein Duplikat des Daten-Feeds erstellt. Der Name des neuen Daten-Feeds entspricht dem Namen des ursprünglichen Daten-Feeds, wobei _[!UICONTROL Kopie von]_ am Anfang hinzugefügt wird.

1. (Optional) [Bearbeiten Sie den neuen Daten-Feed](#edit-a-data-feed), einschließlich des Namens und aller anderen Einstellungen, die Sie ändern möchten.

<!--
SME CHECK:
- What is the status of a new duplicate? The test data feed "Copy of test" shows Completed with a Last send date, so duplicates might start sending data right away.
- create-feed.md says that data feeds that use the same data view must have different column definitions. A duplicate has the same columns as the original. Does that rule still apply? If so, add a note here.
- The "Copy of" prefix appears translated in some test data feeds (for example, "Copie de" or "のコピー"). Is the prefix based on the language of the user who duplicates the data feed?
-->

## Beenden oder Anhalten eines Daten-Feeds

Sie können einen Live-Feed stoppen oder einen Aufstockungs-Feed pausieren:

* **Live-Feed anhalten:** Der Daten-Feed sendet keine Daten mehr. Wenn Sie [den Daten-Feed erneut aktivieren](#activate-a-data-feed), werden die Daten für den Zeitpunkt, zu dem er gestoppt wurde, nicht gesendet. Um diese Daten zu erhalten, erstellen Sie einen Aufstockungs-Feed für die fehlenden Daten.

* **Aufstockungs-Feed anhalten:** Der Daten-Feed sendet keine Daten mehr. Wenn Sie [den Daten-Feed erneut aktivieren](#activate-a-data-feed), wird er an der Stelle fortgesetzt, an der er aufgehört hat.

Diese Option ist nur für Daten-Feeds mit einem [Status](#filter-the-list-of-data-feeds) von [!UICONTROL **Aktiv**] oder [!UICONTROL **Fehler**] verfügbar.

1. Wählen Sie in Customer Journey Analytics [!UICONTROL **Komponenten**] > [!UICONTROL **Exporte**] aus.

1. Aktivieren Sie auf der Registerkarte [!UICONTROL **Daten-Feeds**] das Kontrollkästchen neben dem Daten-Feed, den Sie stoppen oder anhalten möchten.

   Diese Option ist nicht verfügbar, wenn mehrere Daten-Feeds ausgewählt werden.

1. Select [!UICONTROL **Stopp**] (für Live-Feeds) oder [!UICONTROL **Pause**] (für Aufstockungs-Feeds).

   Der Status des Daten-Feeds ändert sich in [!UICONTROL **Angehalten**] oder [!UICONTROL **Ausgesetzt**].

<!--
SME CHECK:
- Is there a confirmation dialog?
- What happens to a job that's in progress when you stop or pause the data feed? (The PRD mentions jobs stuck in Pending after a feed was stopped.)
-->

## Aktivieren eines Daten-Feeds

Sie können einen Daten-Feed aktivieren, der aufgrund von Fehlern angehalten, angehalten oder deaktiviert wurde. Durch die Aktivierung eines Daten-Feeds ändert sich sein Status in [!UICONTROL **Aktiv**] und Aufträge werden erneut geplant:

* **Live-Feeds gestoppt:** Der Daten-Feed setzt den Versand von Daten fort, sendet jedoch in dem Moment, in dem er gestoppt wurde, keine Daten. Um diese Daten zu erhalten, erstellen Sie einen Aufstockungs-Feed für die fehlenden Daten.

* **Ausgesetzte Aufstockungs-Feeds:** Der Daten-Feed wird dort fortgesetzt, wo er aufgehört hat.

* **Daten-Feeds mit Fehlern:** Suchen und beheben Sie die Ursache der fehlgeschlagenen Aufträge, bevor Sie den Daten-Feed aktivieren. Um zu sehen, welche Aufträge fehlgeschlagen sind, [sehen Sie sich den Auftragsverlauf an](#view-job-history-for-a-data-feed).

  <!-- SME CHECK: When you activate a live feed that has a status of Error, does it send the data for the time that it was in Error, or does it skip that time, like a stopped feed? -->

Diese Option ist nur für Daten-Feeds verfügbar, die den [Status](#filter-the-list-of-data-feeds) von [!UICONTROL **Angehalten**], [!UICONTROL **Ausgesetzt**] oder [!UICONTROL **Fehler**] haben.

1. Wählen Sie in Customer Journey Analytics [!UICONTROL **Komponenten**] > [!UICONTROL **Exporte**] aus.

1. Aktivieren Sie auf der Registerkarte [!UICONTROL **Daten-Feeds**] das Kontrollkästchen neben dem Daten-Feed, den Sie aktivieren möchten.

   Diese Option ist nicht verfügbar, wenn mehrere Daten-Feeds ausgewählt werden.

1. Wählen Sie [!UICONTROL **Aktivieren**] aus.

## Anzeigen des Vorgangsverlaufs für einen Daten-Feed

Jeder Daten-Feed erstellt Aufträge, die Daten an Ihr Cloud-Ziel senden. Sie können die Aufträge für einen Daten-Feed anzeigen, einschließlich ihres Status.

Diese Option ist für alle Status verfügbar.

1. Wählen Sie in Customer Journey Analytics [!UICONTROL **Komponenten**] > [!UICONTROL **Exporte**] aus.

1. Aktivieren Sie auf der Registerkarte [!UICONTROL **Daten-Feeds**] das Kontrollkästchen neben dem Daten-Feed, dessen Vorgangsverlauf Sie anzeigen möchten.

   Diese Option ist nicht verfügbar, wenn mehrere Daten-Feeds ausgewählt werden.

1. Select [!UICONTROL **Vorgangsverlauf**].

   Auf der Registerkarte [!UICONTROL **Protokolle**] werden die Aufträge für den Daten-Feed angezeigt. Weitere Informationen zur Registerkarte [!UICONTROL **Protokolle**] finden Sie unter [Exportprotokolle verwalten](/help/components/exports/manage-export-logs.md).

<!-- SME CHECK: Does the Logs tab open filtered to the selected data feed (for example, with the Export ID filter filled in)? Is each log one job (one delivery)? -->

## Taggen eines Daten-Feeds

Wenn Sie Tags auf einen Daten-Feed anwenden, können Sie diese Tags in der Spalte [!UICONTROL **Tags**] anzeigen. Sie können Tags auch hinzufügen, wenn Sie [einen Daten-Feed erstellen](create-feed.md).

Diese Option ist für alle [Status](#filter-the-list-of-data-feeds) außer [!UICONTROL **Archiviert**] verfügbar.

1. Wählen Sie in Customer Journey Analytics [!UICONTROL **Komponenten**] > [!UICONTROL **Exporte**] aus.

1. Aktivieren Sie auf der Registerkarte [!UICONTROL **Daten-Feeds**] das Kontrollkästchen neben einem oder mehreren Daten-Feeds, die Sie taggen möchten.

1. Select [!UICONTROL **Tags bearbeiten**].

1. Geben Sie im Dialogfeld [!UICONTROL **Tag-Feed**] den Namen eines Tags ein, um ein neues Tag zu erstellen, oder wählen Sie ein vorhandenes Tag aus dem Dropdown-Menü aus.

1. Select [!UICONTROL **Tags anwenden**].

<!-- SME CHECK: When you select multiple data feeds, does the dialog show the tags that the data feeds have in common (as it does for full table exports)? Do the new tags replace or add to existing tags? -->

## Archivieren eines Daten-Feeds

Wenn Sie einen Daten-Feed archivieren, sendet er keine Daten mehr und kann nicht geändert werden. Diese Aktion kann nicht rückgängig gemacht werden. Archivierte Daten-Feeds verbleiben auf der Registerkarte [!UICONTROL **Daten-Feeds**] mit dem Status [!UICONTROL **Archiviert**]. Sie können [weiterhin einen archivierten Daten-Feed duplizieren](#duplicate-a-data-feed) oder dessen Vorgangsverlauf [anzeigen](#view-job-history-for-a-data-feed).

Diese Option ist nur für Daten-Feeds verfügbar, die den [Status](#filter-the-list-of-data-feeds) von [!UICONTROL **Angehalten**], [!UICONTROL **Ausgesetzt**], [!UICONTROL **Fehler**] oder [!UICONTROL **Abgeschlossen**] haben. Um einen aktiven Daten-Feed zu archivieren, zuerst [anhalten oder anhalten](#stop-or-pause-a-data-feed).

1. Wählen Sie in Customer Journey Analytics [!UICONTROL **Komponenten**] > [!UICONTROL **Exporte**] aus.

1. Aktivieren Sie auf der Registerkarte [!UICONTROL **Daten-Feeds**] das Kontrollkästchen neben dem Daten-Feed, den Sie archivieren möchten.

   Diese Option ist nicht verfügbar, wenn mehrere Daten-Feeds ausgewählt werden.

1. Select [!UICONTROL **Archiv**] und anschließend [!UICONTROL **Archiv**] auswählen, wenn die Bestätigungsmeldung angezeigt wird.

<!--
SME CHECK:
- The PRD says that archived data feeds are hidden by default and shown through the filter, but the Data feeds tab currently shows archived data feeds by default. Which is correct?
- Does archiving affect files that were already delivered?
-->

## Spalten auf der Registerkarte [!UICONTROL Daten-Feeds] konfigurieren

Sie können Spalten hinzufügen oder entfernen, um zu konfigurieren, welche Informationen angezeigt werden.

Select verwendet eine Spaltenüberschrift, um die Daten-Feeds nach dieser Spalte zu sortieren. Standardmäßig werden die Daten-Feeds nach Datum und Uhrzeit der letzten Änderung sortiert.

1. Wählen Sie in Customer Journey Analytics [!UICONTROL **Komponenten**] > [!UICONTROL **Exporte**] aus.

1. Wählen Sie auf der Registerkarte [!UICONTROL **Daten-Feeds**] das Symbol **Tabelle anpassen** ![Symbol „Tabelle anpassen“](/help/assets/icons/ColumnSetting.svg) über der Tabelle aus.

1. Wählen Sie im Dialogfeld [!UICONTROL **Tabelle anpassen**] die Spalten aus, die Sie anzeigen möchten. Die Spalte [!UICONTROL **Feed-Name**] wird immer angezeigt.

   Die folgenden Spalten sind verfügbar:

   | Spalte | Beschreibung |
   | --- | --- |
   | [!UICONTROL **ID**] | Die ID, die dem Daten-Feed bei seiner Erstellung zugewiesen wird. |
   | [!UICONTROL **Status**] | Der Status des Daten-Feeds. Eine Beschreibung der einzelnen Status finden Sie im [!UICONTROL **Status**]-Filter unter [Filtern der Liste der Daten-Feeds](#filter-the-list-of-data-feeds). |
   | [!UICONTROL **Tags**] | Alle Tags, die auf den Daten-Feed angewendet werden. Informationen zum Anwenden von Tags auf einen Daten-Feed finden Sie unter [Taggen eines Daten-Feeds](#tag-a-data-feed). |
   | [!UICONTROL **Typ**] | Der Typ des Daten-Feeds: [!UICONTROL **Aufstockung**], [!UICONTROL **täglich**] oder [!UICONTROL **stündlich**]. |
   | [!UICONTROL **Kontotyp**] | Der Typ des Cloud-Kontos, an das der Daten-Feed Daten sendet. |
   | [!UICONTROL **Konto**] | Das Cloud-Konto, an das der Daten-Feed Daten sendet. |
   | [!UICONTROL **Ort**] | Der Speicherort auf dem Konto, an das der Daten-Feed Daten sendet. |
   | [!UICONTROL **Erstellt von**] | Der Benutzer, der den Daten-Feed erstellt hat. |
   | [!UICONTROL **Erstellungsdatum**] | Datum und Uhrzeit der Erstellung des Daten-Feeds. |
   | [!UICONTROL **Zuletzt geändert**] | Datum und Uhrzeit der letzten Änderung des Daten-Feeds. Daten-Feeds sind standardmäßig nach dieser Spalte sortiert. |
   | [!UICONTROL **Datum des letzten Versands**] | Datum und Uhrzeit des letzten Datenversands durch den Daten-Feed. |
   | [!UICONTROL **Startdatum**] | Das Datum, an dem der Daten-Feed beginnt. |
   | [!UICONTROL **End-/Ablaufdatum**] | Das Enddatum eines Aufstockungs-Feeds oder das Ablaufdatum eines Live-Feeds. |

   {style="table-layout:auto"}

   Standardmäßig werden die folgenden Spalten angezeigt: [!UICONTROL **Status**], [!UICONTROL **Tags**], [!UICONTROL **Typ**], [!UICONTROL **Kontotyp**], [!UICONTROL **Zuletzt geändert**] und [!UICONTROL **Letztes Sendedatum**].

1. Wählen Sie [!UICONTROL **Anwenden**] aus.

## Erstellen eines Daten-Feeds auf der Seite Exporte

1. Wählen Sie in Customer Journey Analytics [!UICONTROL **Komponenten**] > [!UICONTROL **Exporte**] aus.

1. Wählen Sie auf der Registerkarte [!UICONTROL **Daten-Feeds**] die Option [!UICONTROL **Erstellen**].

1. Füllen Sie die verfügbaren Felder aus, um Ihren Daten-Feed zu erstellen. Informationen zu den einzelnen Feldern finden Sie unter [Erstellen eines Daten-Feeds](create-feed.md).
