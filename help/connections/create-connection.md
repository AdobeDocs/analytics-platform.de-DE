---
title: Erstellen oder Bearbeiten einer Verbindung
description: Erfahren Sie, wie Sie in Customer Journey Analytics eine Verbindung zu einem Experience Platform-Datensatz erstellen oder bearbeiten.
exl-id: b4ac37ca-213b-4118-85e1-8e8f98553c6c
solution: Customer Journey Analytics
feature: Connections
role: Admin
TQID: 'https://experienceleague.adobe.com/90JULA8fFxPQSbVLHr3hJ8o5algJAfNz9SjjLFecyJc'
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
  - id: cb6c7d24-631f-46e5-9e39-3a2705f73962
    internal-label: Calendar
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 95fa3554038b5e0e9336b8685a19c8fb783a8058
workflow-type: tm+mt
source-wordcount: '11058'
ht-degree: 85%
---
# Erstellen oder Bearbeiten einer Verbindung {#create-or-edit-a-connection}

>[!CONTEXTUALHELP]
>id="cja_connections_recordsadded"
>title="Hinzugefügte Einträge"
>abstract="Die Anzahl der Einträge (Zeilen), die einer Verbindung im für die entsprechenden Datensätze ausgewählten Zeitintervall hinzugefügt wurden."

>[!CONTEXTUALHELP]
>id="cja_connections_recordsskipped"
>title="Übersprungene Einträge"
>abstract="Die Anzahl der Einträge (Zeilen), die bei der Datenübertragung für eine Verbindung im für die entsprechenden Datensätze ausgewählten Zeitintervall übersprungen werden."

>[!CONTEXTUALHELP]
>id="cja_connections_recordsdeleted"
>title="Gelöschte Einträge"
>abstract="Die Anzahl der Einträge (Zeilen), die im ausgewählten Zeitintervall für die ausgewählten Datensätze aus einer Verbindung entfernt wurden."

>[!CONTEXTUALHELP]
>id="cja_connection_lastadded"
>title="Zuletzt hinzugefügt"
>abstract="Zeitstempel des letzten Batches aus einem beliebigen Datensatz, der an eine Verbindung übertragen wurde."

>[!CONTEXTUALHELP]
>id="cja_connection_enablerollingdatawindow"
>title="Rollierenden Zeitraum für Daten aktivieren"
>abstract="Definieren Sie die Datenspeicherung als rollierendes Fenster in Monaten auf Verbindungsebene."

>[!CONTEXTUALHELP]
>id="cja_connection_averagenumberofdailyuses"
>title="Durchschnittliche Anzahl der täglichen Nutzung"
>abstract="Wählen Sie einen Bereich für die Anzahl der erwarteten täglichen Ereignisse für die gesamte Verbindung."

>[!CONTEXTUALHELP]
>id="connections_recordsadded"
>title="Hinzugefügte Einträge"
>abstract="Die Anzahl der Einträge (Zeilen), die einer Verbindung im für die entsprechenden Datensätze ausgewählten Zeitintervall hinzugefügt wurden."

>[!CONTEXTUALHELP]
>id="connections_recordsskipped"
>title="Übersprungene Einträge"
>abstract="Die Anzahl der Einträge (Zeilen), die bei der Datenübertragung für eine Verbindung im für die entsprechenden Datensätze ausgewählten Zeitintervall übersprungen werden."

>[!CONTEXTUALHELP]
>id="connections_recordsdeleted"
>title="Gelöschte Einträge"
>abstract="Die Anzahl der Einträge (Zeilen), die im ausgewählten Zeitintervall für die ausgewählten Datensätze aus einer Verbindung entfernt wurden."

>[!CONTEXTUALHELP]
>id="connection_lastadded"
>title="Zuletzt hinzugefügt"
>abstract="Zeitstempel des letzten Batches aus einem beliebigen Datensatz, der an eine Verbindung übertragen wurde."

>[!CONTEXTUALHELP]
>id="connection_enablerollingdatawindow"
>title="Rollierenden Zeitraum für Daten aktivieren"
>abstract="Definieren Sie die Datenspeicherung als rollierendes Fenster in Monaten auf Verbindungsebene."

>[!CONTEXTUALHELP]
>id="connection_averagenumberofdailyuses"
>title="Durchschnittliche Anzahl der täglichen Nutzung"
>abstract="Wählen Sie einen Bereich für die Anzahl der erwarteten täglichen Ereignisse für die gesamte Verbindung."

>[!CONTEXTUALHELP]
>id="connection_change_personid"
>title="Ändern der Identitätseinstellungen "
>abstract="Durch eine Änderung der Identitätseinstellung werden die Verbindungsdaten für diesen Datensatz gelöscht, sobald Sie die Änderungen in der Verbindungsschnittstelle speichern. Sie müssen eine Aufstockung der Daten für den Datensatz basierend auf den neuen Einstellungen manuell starten.<br/><br/>Es kann zu einer Verzögerung beim Reporting kommen, bis der Löschvorgang abgeschlossen ist."

>[!CONTEXTUALHELP]
>id="connection_change_accountid"
>title="Änderung der Konto-ID"
>abstract="Durch eine Änderung der Account ID werden alle vorhandenen Daten in der Verbindung gelöscht und alle Daten aus dem Datensatz basierend auf der neuen Account ID erneut aufgenommen. Diese Aktion kann sich auf die Kosten auswirken. <br/><br/>Wenn Sie **[!UICONTROL Weiter]** wählen, kann es zu einer Verzögerung beim Reporting kommen, bis der Prozess abgeschlossen ist."

>[!CONTEXTUALHELP]
>id="connection_change_globalaccountid"
>title="Global Account ID ändern"
>abstract="Durch eine Änderung der Global Account ID werden alle vorhandenen Daten in der Verbindung gelöscht und alle Daten aus dem Datensatz basierend auf der neuen Global Account ID erneut aufgenommen. Diese Aktion kann sich auf die Kosten auswirken. <br/><br/>Wenn Sie **[!UICONTROL Weiter]** wählen, kann es zu einer Verzögerung beim Reporting kommen, bis der Prozess abgeschlossen ist."

>[!CONTEXTUALHELP]
>id="connection_change_opportunityid"
>title="Änderung der Opportunity-ID"
>abstract="Durch eine Änderung der Opportunity-ID werden alle vorhandenen Daten in der Verbindung gelöscht und alle Daten aus dem Datensatz basierend auf der neuen Opportunity-ID erneut aufgenommen. Diese Aktion kann sich auf die Kosten auswirken. <br/><br/>Wenn Sie **[!UICONTROL Weiter]** wählen, kann es zu einer Verzögerung beim Reporting kommen, bis der Prozess abgeschlossen ist."

>[!CONTEXTUALHELP]
>id="connection_change_buyinggroupid"
>title="Änderung der Käufergruppen-ID"
>abstract="Durch eine Änderung der Käufergruppen-ID werden alle vorhandenen Daten in der Verbindung gelöscht und alle Daten aus dem Datensatz basierend auf der neuen Käufergruppen-ID erneut aufgenommen. Diese Aktion kann sich auf die Kosten auswirken. <br/><br/>Wenn Sie **[!UICONTROL Weiter]** wählen, kann es zu einer Verzögerung beim Reporting kommen, bis der Prozess abgeschlossen ist."

>[!CONTEXTUALHELP]
>id="connection_change_persistentid"
>title="Änderung der dauerhaften ID"
>abstract="Durch eine Änderung der Persistent ID werden alle vorhandenen Daten in der Verbindung gelöscht und alle Daten aus dem Datensatz basierend auf der neuen Persistent ID erneut aufgenommen. Diese Aktion kann sich auf die Kosten auswirken. <br/><br/>Wenn Sie **[!UICONTROL Weiter]** wählen, kann es zu einer Verzögerung beim Reporting kommen, bis der Prozess abgeschlossen ist."


>[!CONTEXTUALHELP]
>id="connection_use_primary_identity_namespace"
>title="Primären Identity-Namespace verwenden"
>abstract="Erkennen und verwenden Sie auf jeder Ereignisebene automatisch einen identityMap-Namespace, der als **[!UICONTROL primär]** definiert ist."
>additional-url="https://experienceleague.adobe.com/de/docs/experience-platform/identity/features/namespaces" text="Übersicht über Identity-Namespaces"


<!-- Start of contextual help entries for CJA connection dialogs -->

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_ajo"
>title="Verwenden dieser Verbindung in Customer Journey Analytics"
>abstract="Mit dieser Option können Sie die erweiterten Reporting-Funktionen von Customer Journey Analytics mit Ihrer Journey Optimizer-Verbindung nutzen. Diese Funktionen ermöglichen Ihnen Folgendes:<ul><li>Detaillierte Analysen der Journey Optimizer-Daten in Customer Journey Analytics durchführen.</li><li>Die Journey Optimizer-Verbindung und zugehörige Datenansichten bearbeiten.</li><li>Journey-Ereignisse, Konversationspfade und Kampagnen-Leistung analysieren.</li></ul>**Wenn diese Option aktiviert ist, wird jede Datenzeile innerhalb der Verbindung monatlich auf Ihre Lizenz für Datenzeilen für Customer Journey Analytics angerechnet. Außerdem wird sie auf der Benutzeroberfläche für die Verbindungsnutzung angezeigt.**<br><br/> Nutzen Sie diese Option nur dann, wenn Sie mit der zusätzlichen Verwendung von Datenzeilen in Customer Journey Analytics einverstanden sind. [Weitere Informationen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/integrations/ajo){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_ajo"
>title="Diese Verbindung aus Customer Journey Analytics entfernen"
>abstract="Diese Journey Optimizer-Verbindung wird derzeit in Customer Journey Analytics verwendet. Die Verbindung ermöglicht Ihnen Folgendes:<ul><li>Detaillierte Analysen der Journey Optimizer-Daten in Customer Journey Analytics durchführen.</li><li>Die Journey Optimizer-Verbindung und zugehörige Datenansichten bearbeiten.</li><li>Journey-Ereignisse, Konversationspfade und Kampagnen-Leistung analysieren.</li></ul>**Wenn Sie die Verbindung entfernen, ist eine detaillierte Analyse in Customer Journey Analytics nicht mehr möglich. Die Verbindung und alle zugehörigen Datenansichten werden auf ihren Standardstatus zurückgesetzt und können nicht mehr bearbeitet werden.**<br/><br/>**Die Abrechnung für diese Verbindung in Customer Journey Analytics umfasst den gesamten Monat, in dem die Verbindung entfernt wird.**<br/><br/> Die Verbindung bleibt in Journey Optimizer aktiviert. [Weitere Informationen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/integrations/ajo){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_brand_concierge"
>title="Diese Verbindung in Customer Journey Analytics verwenden"
>abstract="Mit dieser Option können Sie die erweiterten Reporting-Funktionen von Customer Journey Analytics für Ihre Brand Concierge-Verbindung nutzen. Diese Funktionen ermöglichen Ihnen Folgendes:<ul><li>Detaillierte Analyse der Brand Concierge-Daten in Customer Journey Analytics durchführen.</li><li>Brand Concierge-Verbindung und zugehörige Datenansichten bearbeiten.</li><li>Analysieren Sie Konversations-Engagement, Sentiment und Konversionsmetriken.</li></ul>**Wenn diese Option aktiviert ist, wird jede Datenzeile innerhalb der Verbindung monatlich auf Ihre Lizenz für Datenzeilen für Customer Journey Analytics angerechnet. Außerdem wird sie auf der Benutzeroberfläche für die Verbindungsnutzung angezeigt.**<br><br/> Nutzen Sie diese Option nur dann, wenn Sie mit der zusätzlichen Verwendung von Datenzeilen in Customer Journey Analytics einverstanden sind. [Weitere Informationen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_brand_concierge"
>title="Diese Verbindung aus Customer Journey Analytics entfernen"
>abstract="Diese Brand Concierge-Verbindung wird derzeit in Customer Journey Analytics verwendet. Die Verbindung ermöglicht Ihnen Folgendes:<ul><li>Detaillierte Analyse der Brand Concierge-Daten in Customer Journey Analytics durchführen.</li><li>Brand Concierge-Verbindung und zugehörige Datenansichten bearbeiten.</li><li>Analysieren Sie Konversations-Engagement, Sentiment und Konversionsmetriken.</li></ul>**Wenn Sie die Verbindung entfernen, ist eine detaillierte Analyse in Customer Journey Analytics nicht mehr möglich. Die Verbindung und alle zugehörigen Datenansichten werden auf ihren Standardstatus zurückgesetzt und können nicht mehr bearbeitet werden.**<br/><br/>**Die Abrechnung für diese Verbindung in Customer Journey Analytics umfasst den gesamten Monat, in dem die Verbindung entfernt wird.**<br/><br/> Die Verbindung bleibt in Brand Concierge aktiviert. [Weitere Informationen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_product_usage"
>title="Diese Verbindung in Customer Journey Analytics verwenden"
>abstract="Mit dieser Option können Sie die erweiterten Reporting-Funktionen von Customer Journey Analytics für Ihre Journey Optimizer-Verbindung nutzen. Diese Funktionen ermöglichen Ihnen Folgendes:<ul><li>Führen Sie eine detaillierte Analyse der Produktnutzungsdaten in Customer Journey Analytics durch.</li><li>Produktnutzungsverbindung und zugehörige Datenansichten bearbeiten</li></ul>**Wenn diese Option aktiviert ist, wird jede Datenzeile innerhalb der Verbindung monatlich auf Ihre Lizenz für Datenzeilen für Customer Journey Analytics angerechnet. Außerdem wird sie auf der Benutzeroberfläche für die Verbindungsnutzung angezeigt.**<br><br/> Nutzen Sie diese Option nur dann, wenn Sie mit der zusätzlichen Verwendung von Datenzeilen in Customer Journey Analytics einverstanden sind. [Weitere Informationen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/tools/product-usage/usage-overview){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_product_usage"
>title="Diese Verbindung aus Customer Journey Analytics entfernen"
>abstract="Diese Produktnutzungsverbindung wird derzeit in Customer Journey Analytics verwendet. Die Verbindung ermöglicht Ihnen Folgendes:<ul><li>Führen Sie eine detaillierte Analyse der Produktnutzungsdaten in Customer Journey Analytics durch.</li><li>Produktnutzungsverbindung und zugehörige Datenansichten bearbeiten</li></ul>**Wenn Sie die Verbindung entfernen, ist eine detaillierte Analyse in Customer Journey Analytics nicht mehr möglich. Die Verbindung und alle zugehörigen Datenansichten werden auf ihren Standardstatus zurückgesetzt und können nicht mehr bearbeitet werden.**<br/><br/>**Die Abrechnung für diese Verbindung in Customer Journey Analytics umfasst den gesamten Monat, in dem die Verbindung entfernt wird.**<br/><br/> Die Verbindung bleibt für die Produktnutzung aktiviert. [Weitere Informationen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/tools/product-usage/usage-overview){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_useincja_legal_section_section"
>title="Rechtliche Auswirkungen"
>abstract="Die Nutzung von Customer Journey Analytics kann zusätzliche Kosten basierend auf dem Integrationsdatenvolumen verursachen. Siehe [Details zur Abrechnung und Nutzung von Customer Journey Analytics](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-connections/manage-connections#connections-usage)"


>[!CONTEXTUALHELP]
>id="connections_useincja_exl_ajo_learn_more"
>title="Weitere Informationen"
>abstract="[Weitere Informationen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-connections/manage-connections#connections-usage)."

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_brand_concierge_learn_more"
>title="Weitere Informationen"
>abstract="[Weitere Informationen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates)."

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_product_usage_learn_more"
>title="Weitere Informationen"
>abstract="[Weitere Informationen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/tools/product-usage/usage-overview)."

<!-- End of contextual help entries for CJA connection dialogs -->


Beim Workflow für die Erstellung und Bearbeitung von Verbindungen können alle Einstellungen zur Datensatz- und Verbindungskonfiguration mit einem unterstützenden Workflow zentral auf dem Bildschirm durchgeführt werden. Der Workflow bietet eine detaillierte Datensatzauswahl, Konfiguration und Prüferfahrung. Mit dem Workflow können Sie wichtige Informationen wie [Datensatztyp](#dataset-types), Größe, Schema, ID, Status und Identitäten angeben, um Konfigurationsfehler zu reduzieren. Im Folgenden finden Sie einen Überblick über die Funktionen:

* Sie können bei der Erstellung der Verbindung ein rollierendes Fenster zur Datenaufbewahrung aktivieren.
* Sie können Datensätze zu einer Verbindung hinzufügen und daraus entfernen. (Wenn Sie einen Datensatz entfernen, wird er aus der Verbindung entfernt und wirkt sich auf alle zugehörigen Datenansichten und zugrunde liegenden Analysis Workspace-Projekte aus.)
* Sie können pro Datensatz Backfill-Daten aktivieren und anfordern.
* Um eine weitere Aufstockung anzufordern, können Sie Datensätze bearbeiten.
* Sie können für einzelne Datensätze vorhandene Daten importieren.


>[!BEGINSHADEBOX]

Ein Demovideo finden Sie unter ![VideoCheckedOut](/help/assets/icons/VideoCheckedOut.svg) [Verbinden mit Datenquellen](https://experienceleague.adobe.com/de/docs/customer-journey-analytics-learn/tutorials/connections/connecting-customer-journey-analytics-to-data-sources-in-platform){target="_blank"}.

>[!ENDSHADEBOX]


## Voraussetzungen

Die maximale Anzahl der Datensätze, die einer Verbindung hinzugefügt werden können, ist auf 100 begrenzt. Die Mischung hängt davon ab, welches Customer Journey Analytics-Paket Ihr Unternehmen erworben hat.

Wenden Sie sich an Ihre Administrierenden, wenn Sie sich nicht sicher sind, welches Customer Journey Analytics-Paket Sie besitzen.

| **&#x200B;**-Paket auswählen | **Stiftungs-**-Paket |
| --- | --- |
| Jede Kombination aus bis zu 100 Ereignis-, Profil-, Lookup- oder Zusammenfassungsdatensätzen | Ein Ereignisdatensatz pro Verbindung |
|  | Bis zu 99 Profil-, Lookup- oder Zusammenfassungsdatensätze pro Verbindung |

{style="table-layout:auto"}

## Erstellen einer Verbindung {#create-connection}

So erstellen Sie eine Verbindung:

1. Wählen Sie in Customer Journey Analytics im oberen Menü **[!UICONTROL Verbindungen]** aus, optional unter **[!UICONTROL Datenverwaltung]**.
1. Wählen Sie **[!UICONTROL Neue Verbindung erstellen]** aus.

Sie können jetzt [die Details für Ihre Verbindung bearbeiten](#edit-a-connection).

## Bearbeiten einer Verbindung {#edit-connection}

Wie Sie die Verbindung bearbeiten, hängt vom lizenzierten Customer Journey Analytics-Paket ab:

* [Customer Journey Analytics](#customer-journey-analytics)
* [Customer Journey Analytics B2B Edition](#customer-journey-analytics-b2b-edition)

### Customer Journey Analytics

Im Bildschirm **[!UICONTROL Verbindungen]** > **[!UICONTROL *Name der Verbindung *]**:

![Unbenannte Verbindungseinstellungen](assets/create-conn1.png)

1. Konfigurieren Sie die Verbindungseinstellungen.

   | Einstellung | Beschreibung |
   | --- | --- |
   | **[!UICONTROL Name der Verbindung]** | Geben Sie einen eindeutigen Namen für die Verbindung ein. |
   | **[!UICONTROL Beschreibung der Verbindung]** | Beschreiben Sie den Zweck dieser Verbindung. |
   | **[!UICONTROL Tags]** | Geben Sie Tags an, um Ihrer Verbindung Tags hinzuzufügen, damit Sie später anhand dieser Tags nach der Verbindung suchen können. |
   | **[!UICONTROL Rollierendes Datenfenster aktivieren]** | Wenn diese Option aktiviert ist, können Sie auf Verbindungsebene die Customer Journey Analytics-Datenspeicherung als rollierendes Fenster in Monaten (z. B. 1 Monat, 3 Monate und 6 Monate) definieren.<p>Die Datenaufbewahrung basiert auf Zeitstempeln für Ereignis-Datensätze und gilt nur für Ereignis-Datensätze. Für Profil- oder Lookup-Datensätze gibt es keine rollierenden Datenfenstereinstellungen, da keine entsprechenden Zeitstempel vorhanden sind. Wenn Ihre Verbindung jedoch Profil- oder Suchdatensätze enthält (neben einem oder mehreren Ereignisdatensätzen), werden diese Daten über denselben Zeitraum gespeichert.<p> Der Hauptvorteil besteht darin, dass Sie nur Daten speichern oder Berichte dazu erstellen, die anwendbar und nützlich sind, und ältere Daten löschen, die nicht mehr nützlich sind. Dies hilft Ihnen, Ihre vertraglichen Beschränkungen einzuhalten und das Risiko bezüglich Kostendeckung zu reduzieren.<p><ul><li>Wenn Sie die Standardeinstellung unverändert (d. h. deaktiviert) lassen, hat die Adobe Experience Platform-Einstellung zur Datenspeicherung Vorrang vor der Aufbewahrungsfrist. Wenn also in Experience Platform Daten von einem Zeitraum von 25 Monaten enthalten sind, erhält Customer Journey Analytics durch Aufstockung Daten aus einem Zeitraum von 25 Monaten. Wenn Sie in Experience Platform 10 dieser Monate löschen, werden in Customer Journey Analytics die verbleibenden 15 Monate beibehalten.</li><li>Wenn Sie ein rollierendes Datenfenster aktivieren, geben Sie in **[!UICONTROL Anzahl der Monate auswählen]** die Anzahl der Monate an, für die Sie das rollierende Datenfenster aktivieren. |
   | **[!UICONTROL Sandbox]** | Wählen Sie eine Sandbox in Experience Platform aus, die die Datensätze enthält, zu denen Sie eine Verbindung herstellen möchten.<p>Adobe Experience Platform bietet [Sandboxes](https://experienceleague.adobe.com/de/docs/experience-platform/sandbox/home) bereit, die eine einzelne Platform-Instanz in separate virtuelle Umgebungen aufteilen, um die Entwicklung und Weiterentwicklung von Programmen für digitale Erlebnisse zu erleichtern. Sie können sich Sandboxes als „Datensilos“ vorstellen, die Datensätze enthalten. Sandboxes dienen der Steuerung des Zugriffs auf Datensätze.<p>Nachdem Sie die Sandbox ausgewählt haben, werden in der linken Leiste alle Datensätze in der Sandbox angezeigt, aus denen Sie Daten abrufen können. |
   | **[!UICONTROL Hinzufügen von Datensätzen]** | Wählen Sie ![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL Datensätze hinzufügen]** aus, um Datensätze hinzuzufügen. Wenn die Verbindung noch keine Datensätze hat, können Sie auch **[!UICONTROL Datensätze hinzufügen]** in der Datensatztabelle auswählen. |


   Für die von Ihnen konfigurierten Datensätze zeigt die Datensatztabelle die folgenden Spalten:

   | Spalte | Beschreibung |
   |---|---|
   | **[!UICONTROL Datensatzname]** | Wählen Sie einen oder mehrere Datensätze für die Customer Journey Analytics-Übertragung und dann die Option **[!UICONTROL Hinzufügen]** aus.<p>(Wenn Sie viele Datensätze zur Auswahl haben, können Sie mithilfe der Suchleiste „Datensätze suchen“ über der Liste der Datensätze nach den richtigen suchen.) |
   | ![Mehr](/help/assets/icons/More.svg) | Wählen Sie ![Mehr](/help/assets/icons/More.svg) aus, um ein Kontextmenü für den ausgewählten Datensatz zu öffnen. Je nach Datensatz(typ) können Sie Folgendes auswählen:<ul><li>![Kreuz](/help/assets/icons/CrossSize400.svg)  **[!UICONTROL Datensatz löschen]** zum [Löschen eines Datensatzes](#delete-a-dataset).</li><li>![Bearbeiten](/help/assets/icons/Edit.svg) **[!UICONTROL Datensatz bearbeiten]** zum [Bearbeiten eines Datensatzes](#edit-a-dataset).</li><li>![Verlauf](/help/assets/icons/History.svg) **[!UICONTROL Frühere Aufstockungen]** zum Anzeigen [früherer Aufstockungen für den Datensatz](#past-backfills). |
   | **[!UICONTROL Zuletzt aktualisiert]** | Nur für Ereignis-Datensätze wird diese Einstellung automatisch auf das Standard-Zeitstempelfeld von Ereignis-basierten Schemas in Experience Platform gesetzt. „k. A.“ bedeutet, dass dieser Datensatz keine Daten enthält. |
   | **[!UICONTROL Anzahl der Einträge]** | Die Gesamtzahl der Einträge im Vormonat für den Datensatz in Experience Platform. |
   | **[!UICONTROL Schema]** | Das [Schema](https://experienceleague.adobe.com/de/docs/experience-platform/xdm/schema/composition), auf dessen Grundlage der Datensatz in Adobe Experience Platform erstellt wurde. |
   | **[!UICONTROL Typ des Datensatzes]** | Customer Journey Analytics legt für jeden Datensatz, den Sie dieser Verbindung hinzugefügt haben, automatisch den [Datensatztyp](#dataset-types) anhand der eingehenden Daten fest. Es gibt 3 verschiedene Datensatztypen: Ereignis-, Profil- und Such-Daten. Eine Erläuterung der Datensatztypen finden Sie in der unten stehenden Tabelle. |
   | **[!UICONTROL Zusammengefügt]** | Wenn ein Datensatz für das Zusammenfügen in der Verbindungs-Benutzeroberfläche [&#128279;](/help/stitching/use-stitching-ui.md)  aktiviert ist, lautet der Wert **[!UICONTROL true]**. Andernfalls ist der Wert **[!UICONTROL false]**. Zusammengefügte Datensätze, die das Ergebnis der [-Anfrage zum Zusammenfügen](/help/stitching//use-stitching.md) sind, werden in dieser Tabelle nicht als zusammengefügt gekennzeichnet und haben standardmäßig den Wert **[!UICONTROL false]**. |
   | **[!UICONTROL Granularität]** | Die Granularität der Daten im Datensatz; gilt nur für Zusammenfassungsdatensätze. |
   | **[!UICONTROL Datenquellentyp]** | Der Datenquellentyp des Datensatzes. Gilt nicht für Zusammenfassungsdatensätze. |
   | **[!UICONTROL Personen-ID]** | Die Personen-ID, die zur Unterstützung des personenbasierten Reportings für den Datensatz verwendet wird. |
   | **[!UICONTROL Schlüssel]** | Der Schlüssel, der für einen Lookup-Datensatz verwendet wird. |
   | **[!UICONTROL Übereinstimmender Schlüssel]** | Der übereinstimmende Schlüssel, der für einen Lookup-Datensatz verwendet wird. |
   | **[!UICONTROL Importieren neuer Daten]** | Der Status des Imports neuer Daten für den Datensatz: <p>![Status green](assets/status-green.svg)   **[!UICONTROL _x _Ein]**, wenn der Datensatz für den Import neuer Daten konfiguriert ist,<p>![Status gray](assets/status-gray.svg)   **[!UICONTROL _x Aus_]**, wenn der Datensatz so konfiguriert ist, dass keine neuen Daten importiert werden. |
   | **[!UICONTROL Aufstockungsdaten]** | Der Status der Aufstockungsdaten für den Datensatz.<p>![Status red](assets/status-red.svg)   **[!UICONTROL _x _Aufstockungen fehlgeschlagen]**&#x200B;für die Anzahl der fehlgeschlagenen Aufstockungen,<p>![Status orange](assets/status-orange.svg)   **[!UICONTROL _x _Aufstockungen werden verarbeitet]**&#x200B;für die Anzahl der verarbeiteten Aufstockungen,<p>![Status green](assets/status-green.svg)   **[!UICONTROL _x _Aufstockungen abgeschlossen]**&#x200B;für die Anzahl der abgeschlossenen Aufstockungen,<p>![Status gray](assets/status-gray.svg)   **[!UICONTROL _Aus_]**, falls keine Aufstockungen konfiguriert sind. |

   Sie können über das Suchfeld ![Suche](/help/assets/icons/Search.svg) nach einem bestimmten Datensatz suchen.

### Customer Journey Analytics B2B Edition

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

Im Bildschirm **[!UICONTROL Verbindungen]** > **[!UICONTROL *Name der Verbindung *]**:

![Unbenannte Verbindungseinstellungen](assets/create-conn1-b2b.png)

1. Konfigurieren Sie die Verbindungseinstellungen.

   | Einstellung | Beschreibung |
   | --- | --- |
   | **[!UICONTROL Name der Verbindung]** | Geben Sie einen eindeutigen Namen für die Verbindung ein. |
   | **[!UICONTROL Beschreibung der Verbindung]** | Beschreiben Sie den Zweck dieser Verbindung. |
   | **[!UICONTROL Tags]** | Geben Sie Tags an, um Ihrer Verbindung Tags hinzuzufügen, damit Sie später anhand dieser Tags nach der Verbindung suchen können. |
   | **[!UICONTROL Primäre ID]** | Wählen Sie die richtige primäre ID für Ihre Verbindung aus: <ul><li>![Benutzer](/help/assets/icons/User.svg) **[!UICONTROL Person]** für eine personenbasierte Verbindung, die Sie normalerweise in einem B2C-Szenario verwenden.</li><li> ![Gebäude](/help/assets/icons/Building.svg) **[!UICONTROL Konto]** für eine kontobasierte Verbindung, die Sie normalerweise in einem B2B-Szenario verwenden.</li></ul>Sobald Sie Ihrer Verbindung einen oder mehrere Datensätze hinzufügen, können Sie den Primärschlüssel nicht mehr ändern. <br/>Die Auswahl der primären ID legt fest, ob die Verbindung personenbasiert oder kontobasiert ist. Die Verbindungsbasis bestimmt die verfügbaren [Einstellungen](#dataset-settings) für bestimmte Typen von Datensätzen. |
   | **[!UICONTROL Optionale Container]** | Wenn Sie ![Gebäude](/help/assets/icons/Building.svg) **[!UICONTROL Konto]** als **[!UICONTROL Primäre ID]** ausgewählt haben, wählen Sie zusätzliche Container aus.<ul><li>**[!UICONTROL Globales Konto]**: ermöglicht die Konfiguration globaler Konten in einer Verbindung.</li><li>**[!UICONTROL Opportunity]**: ermöglicht die Konfiguration von Opportunities in einer Verbindung.</li><li>**[!UICONTROL Käufergruppe]**: ermöglicht die Konfiguration von Käufergruppen in einer Verbindung.</li><ul> |
   | **[!UICONTROL Sandbox]** | Wählen Sie eine Sandbox in Experience Platform aus, die die Datensätze enthält, zu denen Sie eine Verbindung herstellen möchten.<p>Adobe Experience Platform stellt [Sandboxes](https://experienceleague.adobe.com/de/docs/experience-platform/sandbox/home) bereit, die eine einzelne Platform-Instanz in separate virtuelle Umgebungen aufteilen, um die Entwicklung und Weiterentwicklung von Programmen für digitale Erlebnisse zu erleichtern. Sie können sich Sandboxes als „Datensilos“ vorstellen, die Datensätze enthalten. Sandboxes dienen der Steuerung des Zugriffs auf Datensätze.<p>Nachdem Sie die Sandbox ausgewählt haben, werden in der linken Leiste alle Datensätze in der Sandbox angezeigt, aus denen Sie Daten abrufen können. |
   | **[!UICONTROL Rollierendes Datenfenster aktivieren]** | Wenn diese Option aktiviert ist, können Sie auf Verbindungsebene die Customer Journey Analytics-Datenspeicherung als rollierendes Fenster in Monaten (z. B. 1 Monat, 3 Monate und 6 Monate) definieren.<p>Die Datenaufbewahrung basiert auf Zeitstempeln für Ereignis-Datensätze und gilt nur für Ereignis-Datensätze. Für Profil- oder Lookup-Datensätze gibt es keine rollierenden Datenfenstereinstellungen, da keine entsprechenden Zeitstempel vorhanden sind. Wenn Ihre Verbindung jedoch Profil- oder Suchdatensätze enthält (neben einem oder mehreren Ereignisdatensätzen), werden diese Daten über denselben Zeitraum gespeichert.<p> Der Hauptvorteil besteht darin, dass Sie nur Daten speichern oder Berichte dazu erstellen, die anwendbar und nützlich sind, und ältere Daten löschen, die nicht mehr nützlich sind. Dies hilft Ihnen, Ihre vertraglichen Beschränkungen einzuhalten und das Risiko bezüglich Kostendeckung zu reduzieren.<p><ul><li>Wenn Sie die Standardeinstellung unverändert (d. h. deaktiviert) lassen, hat die Adobe Experience Platform-Einstellung zur Datenspeicherung Vorrang vor der Aufbewahrungsfrist. Wenn also in Experience Platform Daten von einem Zeitraum von 25 Monaten enthalten sind, erhält Customer Journey Analytics durch Aufstockung Daten aus einem Zeitraum von 25 Monaten. Wenn Sie in Platform 10 dieser Monate löschen, werden in Customer Journey Analytics die verbleibenden 15 Monate beibehalten.</li><li>Wenn Sie ein rollierendes Datenfenster aktivieren, geben Sie in **[!UICONTROL Anzahl der Monate auswählen]** die Anzahl der Monate an, für die Sie das rollierende Datenfenster aktivieren. |
   | **[!UICONTROL Hinzufügen von Datensätzen]** | Wählen Sie ![Daten hinzufügen](/help/assets/icons/DataAdd.svg) **[!UICONTROL Datensätze hinzufügen]** aus, um [Datensätze hinzuzufügen](#add-datasets). Wenn die Verbindung noch keine Datensätze hat, können Sie auch **[!UICONTROL Datensätze hinzufügen]** in der Datensatztabelle auswählen. |


   Für die von Ihnen konfigurierten Datensätze zeigt die Datensatztabelle die folgenden Spalten:

   | Spalte | Beschreibung |
   |---|---|
   | **[!UICONTROL Datensatzname]** | Wählen Sie einen oder mehrere Datensätze für die Customer Journey Analytics-Übertragung und dann die Option **[!UICONTROL Hinzufügen]** aus.<p>(Wenn Sie viele Datensätze zur Auswahl haben, können Sie mithilfe der Suchleiste „Datensätze suchen“ über der Liste der Datensätze nach den richtigen suchen.) |
   | ![Mehr](/help/assets/icons/More.svg) | Wählen Sie ![Mehr](/help/assets/icons/More.svg) aus, um ein Kontextmenü für den ausgewählten Datensatz zu öffnen. Je nach Datensatz(typ) können Sie Folgendes auswählen:<ul><li>![Kreuz](/help/assets/icons/CrossSize400.svg)  **[!UICONTROL Datensatz löschen]** zum [Löschen eines Datensatzes](#delete-a-dataset).</li><li>![Bearbeiten](/help/assets/icons/Edit.svg) **[!UICONTROL Datensatz bearbeiten]** zum [Bearbeiten eines Datensatzes](#edit-a-dataset).</li><li>![Verlauf](/help/assets/icons/History.svg) **[!UICONTROL Frühere Aufstockungen]** zum Anzeigen [früherer Aufstockungen für den Datensatz](#past-backfills). |
   | **[!UICONTROL Zuletzt aktualisiert]** | Nur für Ereignis-Datensätze wird diese Einstellung automatisch auf das Standard-Zeitstempelfeld von Ereignis-basierten Schemas in Experience Platform gesetzt. „k. A.“ bedeutet, dass dieser Datensatz keine Daten enthält. |
   | **[!UICONTROL Anzahl der Einträge]** | Die Gesamtzahl der Einträge im Vormonat für den Datensatz in Experience Platform. |
   | **[!UICONTROL Schema]** | Das [Schema](https://experienceleague.adobe.com/de/docs/experience-platform/xdm/schema/composition), auf dessen Grundlage der Datensatz in Adobe Experience Platform erstellt wurde. |
   | **[!UICONTROL Typ des Datensatzes]** | Customer Journey Analytics legt für jeden Datensatz, den Sie dieser Verbindung hinzugefügt haben, automatisch den [Datensatztyp](#dataset-types) anhand der eingehenden Daten fest. |
   | **[!UICONTROL Granularität]** | Die Granularität der Daten im Datensatz; gilt nur für Zusammenfassungsdatensätze. |
   | **[!UICONTROL Datenquellentyp]** | Der Datenquellentyp des Datensatzes. Gilt nicht für Zusammenfassungsdatensätze. |
   | **[!UICONTROL Konto-ID]** | (nur bei kontobasierten Verbindungen angezeigt) Die Konto-ID, die zur Unterstützung des kontobasierten Reportings für den Datensatz verwendet wird. |
   | **[!UICONTROL ID des globalen Kontos]** | (nur bei kontobasierten Verbindungen angezeigt) Die ID des globalen Kontos, die zur Unterstützung des kontobasierten Reportings für den Datensatz verwendet wird. |
   | **[!UICONTROL Käufergruppen-ID]** | (nur bei kontobasierten Verbindungen angezeigt) Die Käufergruppen-ID, mit der nach Käufergruppendaten gesucht wird. |
   | **[!UICONTROL Opportunity-ID]** | (nur bei kontobasiertem Verbindungen angezeigt) Die Opportunity-ID, die zum Suchen von Opportunity-Daten verwendet wird. |
   | **[!UICONTROL Personen-ID]** | Die Personen-ID, die zur Unterstützung des personenbasierten Reportings für den Datensatz verwendet wird. |
   | **[!UICONTROL Schlüssel]** | Der Schlüssel, der für einen Lookup-Datensatz verwendet wird. |
   | **[!UICONTROL Übereinstimmender Schlüssel]** | Der übereinstimmende Schlüssel, der für einen Lookup-Datensatz verwendet wird. |
   | **[!UICONTROL Importieren neuer Daten]** | Der Status des Imports neuer Daten für den Datensatz: <p>![Status green](assets/status-green.svg)   **[!UICONTROL _x _Ein]**, wenn der Datensatz für den Import neuer Daten konfiguriert ist,<p>![Status gray](assets/status-gray.svg)   **[!UICONTROL _x Aus_]**, wenn der Datensatz so konfiguriert ist, dass keine neuen Daten importiert werden. |
   | **[!UICONTROL Aufstockungsdaten]** | Der Status der Aufstockungsdaten für den Datensatz.<p>![Status red](assets/status-red.svg)   **[!UICONTROL _x _Aufstockungen fehlgeschlagen]**&#x200B;für die Anzahl der fehlgeschlagenen Aufstockungen,<p>![Status orange](assets/status-orange.svg)   **[!UICONTROL _x _Aufstockungen werden verarbeitet]**&#x200B;für die Anzahl der verarbeiteten Aufstockungen,<p>![Status green](assets/status-green.svg)   **[!UICONTROL _x _Aufstockungen abgeschlossen]**&#x200B;für die Anzahl der abgeschlossenen Aufstockungen,<p>![Status gray](assets/status-gray.svg)   **[!UICONTROL _Aus_]**, falls keine Aufstockungen konfiguriert sind. |

   Sie können über das Suchfeld ![Suche](/help/assets/icons/Search.svg) nach einem bestimmten Datensatz suchen.

## Datensätze {#datasets}

Im Rahmen des Verbindungs-Workflows [fügen Sie einen oder mehrere Datensätze hinzu](#add-datasets) oder [bearbeiten vorhandene Datensätze](#edit-a-dataset).

>[!NOTE]
>
>Werte vor 1900 für Datums- und Datums-/Uhrzeitfelder werden vor der Aufnahme durch `null` ersetzt.<br/>Zeilen in einem Ereignis- oder Zusammenfassungsdatensatz mit einem Zeitstempel vor 1900 werden gelöscht.


{{relational-model-based}}


>[!CONTEXTUALHELP]
>id="cja_connection_primaryid"
>title="Primäre ID"
>abstract="Wählen Sie die richtige primäre ID für Ihre Verbindung aus: „Person“ für ein B2C-Szenario. „Konto“ für ein B2B-Szenario."

>[!CONTEXTUALHELP]
>id="cja_connection_optionalcontainers"
>title="Optionale Container"
>abstract="Wählen Sie weitere Container aus.<br/><br/>**[!UICONTROL Globales Konto &#x200B;]**: Ermöglicht die Konfiguration globaler Konten in einer Verbindung.<br/>**[!UICONTROL Opportunity]**: Ermöglicht die Konfiguration von Opportunities in einer Verbindung.<br/>**[!UICONTROL Käufergruppe &#x200B;]**: ermöglicht die Konfiguration von Käufergruppen in einer Verbindung."

>[!CONTEXTUALHELP]
>id="cja_connection_accountid"
>title="Konto-ID"
>abstract="Wählen Sie eine Konto-ID aus den verfügbaren Nicht-Identitäts- und Nicht-Personen-Identitätsfeldern aus, die im Datensatzschema in Experience Platform definiert sind. Die enthaltenen Werte werden als eindeutige Kontokennungen auf Zeilenebene verwendet, wenn die zugehörigen Konto-ID-Informationen im Datensatz „Person zu Konto“ nicht verfügbar sind."

>[!CONTEXTUALHELP]
>id="cja_connection_accountfield"
>title="Kontofeld"
>abstract="Wählen Sie ein Feld aus, das die Konto-ID (die eindeutige Kennung für ein Konto) darstellt."

>[!CONTEXTUALHELP]
>id="cja_connection_globalaccountid"
>title="ID des globalen Kontos"
>abstract="Wählen Sie eine Global Account ID (die eindeutige Kennung für ein globales Konto) aus den verfügbaren Identitäten aus, die Sie im Schema des Datensatzes in Adobe Experience Platform definiert haben."

>[!CONTEXTUALHELP]
>id="cja_connection_opportunityid"
>title="Opportunity-ID"
>abstract="Wählen Sie eine Opportunity-ID (die eindeutige Kennung für eine Opportunity) aus den verfügbaren Identitäten aus, die Sie im Datensatzschema in Experience Platform definiert haben."

>[!CONTEXTUALHELP]
>id="cja_connection_buyinggroupid"
>title="Käufergruppen-ID"
>abstract="Wählen Sie eine Käufergruppen-ID (die eindeutige Kennung für eine Käufergruppe) aus den verfügbaren Identitäten aus, die Sie im Datensatzschema in Experience Platform definiert haben."

>[!CONTEXTUALHELP]
>id="cja_connection_personid"
>title="Personen-ID"
>abstract="Wählen Sie eine Personen-ID (die eindeutige Kennung für eine Person) aus den verfügbaren Identitäten aus, die Sie im Datensatzschema in Experience Platform definiert haben."

>[!CONTEXTUALHELP]
>id="cja_connection_matchingkey"
>title="Passender Schlüssel"
>abstract="Wählen Sie ein Feld aus, das mit einem der Ereignisdatensätze verbunden werden soll. Wenn diese Liste leer ist, haben Sie wahrscheinlich keinen Ereignisdatensatz hinzugefügt oder konfiguriert."

>[!CONTEXTUALHELP]
>id="cja_connection_importnewdata"
>title="Neue Daten importieren"
>abstract="Alle neuen Batches, die im Experience Platform-Datensatz hinzugefügt werden, werden automatisch zu dieser Verbindung hinzugefügt und zur Analyse bereitgestellt."

>[!CONTEXTUALHELP]
>id="cja_connection_datasetbackfill"
>title="Aufstockung des Datensatzes"
>abstract="Mit dieser Option werden die vorhandenen (historischen) Daten von Experience Platform für diesen Datensatz in der Verbindung aufgestockt."

>[!CONTEXTUALHELP]
>id="cja_connection_transformdataset"
>title="Datensatz transformieren"
>abstract="Mit dieser Option wird der Datensatz transformiert, sodass er für personenbasierte Suchen in B2B-Szenarien verwendet werden kann. Nach der Aktivierung ist die Transformation des Datensatzes unumkehrbar."

>[!CONTEXTUALHELP]
>id="cja_connection_connectionmap"
>title="Verbindungszuordnung"
>abstract="Die Verbindungsübersicht visualisiert die Beziehungen zwischen Ereignis-, Personen-, Konto- und relevanten Lookup-Datensätzen (wie Opportunities, Kampagnenmitgliedern und mehr)."

>[!CONTEXTUALHELP]
>id="connection_primaryid"
>title="Primäre ID"
>abstract="Wählen Sie die richtige primäre ID für Ihre Verbindung aus: „Person“ für ein B2C-Szenario. „Konto“ für ein B2B-Szenario."

>[!CONTEXTUALHELP]
>id="connection_optionalcontainers"
>title="Optionale Container"
>abstract="Wählen Sie weitere Container aus.<br/><br/>**[!UICONTROL Globales Konto &#x200B;]**: Ermöglicht die Konfiguration globaler Konten in einer Verbindung.<br/>**[!UICONTROL Opportunity]**: Ermöglicht die Konfiguration von Opportunities in einer Verbindung.<br/>**[!UICONTROL Käufergruppe &#x200B;]**: ermöglicht die Konfiguration von Käufergruppen in einer Verbindung."

>[!CONTEXTUALHELP]
>id="connection_personid"
>title="Personen-ID"
>abstract="Wählen Sie eine Personen-ID aus den verfügbaren Identitäten aus, die im Schema des Datensatzes in Adobe Experience Platform definiert sind."

>[!CONTEXTUALHELP]
>id="connection_accountid"
>title="Konto-ID"
>abstract="Wählen Sie eine Konto-ID (die eindeutige Kennung für ein Konto) aus den verfügbaren Identitäten aus, die im Datensatzschema in Experience Platform definiert sind."

>[!CONTEXTUALHELP]
>id="connection_b2bstitching_personid"
>title="Dauerhafte Personen-ID"
>abstract="Wählen Sie ein Feld vom Typ „Identität“ oder „identityMap“ aus, das für viele Ereignisse verfügbar ist, wie das Feld mit ECIDs. Die Kennungen werden auf die Werte aus dem zuvor konfigurierten Namespace der Personenkennung erhöht."

>[!CONTEXTUALHELP]
>id="connection_b2bstitching_accountid"
>title="Konto-ID"
>abstract="Wählen Sie optional eine Konto-ID aus den verfügbaren Nicht-Identitäts- und Nicht-Personen-Identitätsfeldern aus, die im XDM-Schema definiert sind. Die enthaltenen Werte werden als eindeutige Kontokennung auf Zeilenebene verwendet, wenn die zugehörigen Konto-ID-Informationen im Personen-zu-Konto-Datensatz nicht verfügbar sind."

>[!CONTEXTUALHELP]
>id="connection_accountfield"
>title="Kontofeld"
>abstract="Wählen Sie ein Feld aus, das die Konto-ID (die eindeutige Kennung für ein Konto) darstellt."

>[!CONTEXTUALHELP]
>id="connection_globalaccountid"
>title="ID des globalen Kontos"
>abstract="Wählen Sie eine Global Account ID (die eindeutige Kennung für ein globales Konto) aus den verfügbaren Identitäten aus, die Sie im Schema des Datensatzes in Adobe Experience Platform definiert haben."

>[!CONTEXTUALHELP]
>id="connection_opportunityid"
>title="Opportunity-ID"
>abstract="Wählen Sie eine Opportunity-ID (die eindeutige Kennung für eine Opportunity) aus den verfügbaren Identitäten aus, die Sie im Datensatzschema in Experience Platform definiert haben."

>[!CONTEXTUALHELP]
>id="connection_buyinggroupid"
>title="Käufergruppen-ID"
>abstract="Wählen Sie eine Buying Group ID (die eindeutige Kennung für eine Käufergruppe) aus den verfügbaren Identitäten aus, die Sie im Schema des Datensatzes in Adobe Experience Platform definiert haben."

>[!CONTEXTUALHELP]
>id="connection_matchingkey"
>title="Passender Schlüssel"
>abstract="Wählen Sie ein Feld aus, das mit einem der Ereignisdatensätze verbunden werden soll. Wenn diese Liste leer ist, haben Sie wahrscheinlich keinen Ereignisdatensatz hinzugefügt oder konfiguriert."

>[!CONTEXTUALHELP]
>id="connection_matchingkeytype"
>title="Passender Schlüsseltyp"
>abstract="Legen Sie fest, wie der Join erfolgen soll: basierend auf einer Übereinstimmung nach Feld oder einer Übereinstimmung nach Container.<br/><br/>**[!UICONTROL Übereinstimmung nach Feld &#x200B;]**: Wählen Sie ein Feld aus, nach dem in einem der Ereignisdatensätze verknüpft werden soll. Wenn diese Liste leer ist, haben Sie wahrscheinlich keinen Ereignisdatensatz hinzugefügt oder konfiguriert.<br/>**[!UICONTROL Übereinstimmung nach Container]**: Wählen Sie einen Container aus, der für die Verknüpfung mit einem der Ereignis-Datensätze verwendet werden soll."

>[!CONTEXTUALHELP]
>id="connection_importnewdata"
>title="Neue Daten importieren"
>abstract="Alle neuen Batches, die im Experience Platform-Datensatz hinzugefügt werden, werden automatisch zu dieser Verbindung hinzugefügt und zur Analyse bereitgestellt."

>[!CONTEXTUALHELP]
>id="connection_datasetbackfill"
>title="Aufstockung des Datensatzes"
>abstract="Mit dieser Option werden die vorhandenen (historischen) Daten von Experience Platform für diesen Datensatz in der Verbindung aufgestockt."

>[!CONTEXTUALHELP]
>id="connection_transformdataset"
>title="Datensatz transformieren"
>abstract="Mit dieser Option wird der Datensatz transformiert, sodass er für personenbasierte Suchen in B2B-Szenarien verwendet werden kann. Nach der Aktivierung ist die Transformation des Datensatzes unumkehrbar."

>[!CONTEXTUALHELP]
>id="connection_connectionmap"
>title="Verbindungszuordnung"
>abstract="Die Verbindungsübersicht visualisiert die Beziehungen zwischen Ereignis-, Personen-, Konto- und relevanten Lookup-Datensätzen (wie Opportunities, Kampagnenmitgliedern und mehr)."

>[!CONTEXTUALHELP]
>id="connection_stitching_enable"
>title="Aktivieren der Identitätszuordnung"
>abstract="Aktivieren Sie die Identitätszuordnung, um diesen Ereignisdatensatz für die Cross-Channel-Analyse aufzuwerten."
>additional-url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/stitching/overview" text="Zuordnung – Überblick"

>[!CONTEXTUALHELP]
>id="connection_stitching_dialog"
>title="Identitätszuordnung"
>abstract="Bei der Identitätszuordnung werden Benutzeridentitätsinformationen aus einem Datensatz oder aus dem Identitätsdiagramm abgeleitet. Dieser Vorgang kann die Zusammenführung von Benutzerdaten aus authentifizierten und nicht authentifizierten Sitzungen umfassen.<br/><br/>Sie sind dafür verantwortlich, geltende Gesetze und Vorschriften einzuhalten. Zu dieser Einhaltung gehört, dass Sie die erforderlichen Endbenutzerberechtigungen einholen, bevor Sie das Zuordnen für einen Datensatz aktivieren."
>additional-url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/stitching/overview" text="Zuordnung – Überblick"

>[!CONTEXTUALHELP]
>id="connection_persistentid"
>title="Dauerhafte ID"
>abstract="Wählen Sie eine dauerhafte ID aus den verfügbaren Identitäten aus. Eine dauerhafte ID ist eine Kennung, die für alle Ereignisse im Ereignisdatensatz verfügbar ist."
>additional-url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/stitching/overview" text="Zuordnung – Überblick"

>[!CONTEXTUALHELP]
>id="connection_lookbackwindow"
>title="Wiederholungsfenster"
>abstract="Wählen Sie den entsprechenden Zeitraum für das Wiederholungsfenster aus, das für die Zuordnung verwendet werden soll."
>additional-url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/stitching/overview" text="Zuordnung – Überblick"

>[!CONTEXTUALHELP]
>id="connection_namespace_map"
>title="Namespace-Identitätszuordnung"
>abstract="Wählen Sie den Namespace aus, der zur Auswahl der Kennung aus der Identitätszuordnung verwendet werden soll."
>additional-url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/stitching/overview" text="Zuordnung – Überblick"

>[!CONTEXTUALHELP]
>id="connection_namespace_graph"
>title="Namespace-Identitätsdiagramm"
>abstract="Wählen Sie den Namespace aus, der zur Auswahl der Kennung aus dem Identitätsdiagramm verwendet werden soll."
>additional-url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/stitching/overview" text="Zuordnung – Überblick"


### Datensatztypen {#dataset-types}

[!UICONTROL Customer Journey Analytics] legt für jeden Datensatz, den Sie dieser Verbindung hinzufügen, automatisch den Datensatztyp anhand der eingehenden Daten fest.

>[!IMPORTANT]
>
>Fügen Sie Ihrer Verbindung mindestens einen Ereignis- oder Zusammenfassungsdatensatz (Standard oder ad hoc bzw. relational) hinzu.

Es gibt verschiedene Datensatztypen: [!UICONTROL Ereignis]daten, [!UICONTROL Profil]daten, [!UICONTROL Lookup]-Daten und [!UICONTROL Zusammenfassungs]daten, die jeweils auf dem entsprechenden XDM-basierten Schema basieren.

| Typ des Datensatzes | Beschreibung | Zeitstempel | Schema | Personen-ID <br/> Konto-ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} |
|---|---|---|---|---|
| **[!UICONTROL Ereignis]** | Daten, die Ereignisse im Laufe der Zeit darstellen. Beispiele hierfür sind Web-Besuche, Interaktionen, Transaktionen, PoS-Daten, Umfragedaten, Ad-Impression-Daten usw. Diese Daten können etwa typische Clickstream-Daten mit einer Kunden- oder Cookie-ID und einem Zeitstempel sein. Bei Ereignisdaten haben Sie Flexibilität, welche ID als Personen-ID verwendet wird. | Wird automatisch auf das standardmäßige Zeitstempelfeld von ereignisbasierten Schemata in [!UICONTROL Experience Platform] gesetzt. | Jedes integrierte oder benutzerdefinierte Schema, das auf einer XDM-Klasse mit dem Verhalten *Zeitreihe* basiert. Beispiele sind *XDM-Erlebnisereignis* oder *XDM-Entscheidungsereignis*. | Sie können auswählen, welche Personen-ID oder Konto-ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} eingeschlossen werden soll. Für jedes Datensatzschema, das in der Experience Platform definiert ist, kann ein eigener Satz aus einer oder mehreren Identitäten definiert und mit einem Identity-Namespace verknüpft sein. Jede dieser Identitäten kann als Personen-ID oder Konto-ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} verwendet werden. Beispiele sind Cookie-ID, zugeordnete ID, Benutzer-ID, Tracking-Code und Konto-ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}. |
| **[!UICONTROL Suche]** | Sie können Datensätze als Nachschlagetabellen für Felder in allen Datensatztypen hinzufügen: Profil-, Lookup- und Ereignisdatensätze (letztere wurden immer unterstützt). Diese zusätzliche Funktion erweitert die Fähigkeit von Customer Journey Analytics, komplexe Datenmodelle, einschließlich B2B, zu unterstützen. Diese Daten werden verwendet, um nach Werten oder Schlüsseln in Ihren Ereignis-, Profil- oder Lookup-Daten zu suchen. Sie können bis zu drei Ebenen von Suchvorgängen hinzufügen. Beispielsweise können Sie Suchdaten hochladen, die numerische IDs in Ihren Ereignisdaten den Produktnamen zuordnen. Sehen Sie sich hierfür das [B2B-Beispiel](/help/use-cases/b2b/example.md) an. <br/><br/>**Hinweis**: <ul><li>[Abgeleitete Felder](/help/data-views/derived-fields/derived-fields.md) können nicht als übereinstimmende Schlüssel für die Suche in Verbindungen verwendet werden.</li><li>Große Suchen werden für [kundenverwaltete Schlüssel](/help/privacy/cmk.md) und [Ad-hoc-Datensätze](#ad-hoc-dataset) nicht unterstützt.</li></ul> | -/- | Jedes integrierte oder benutzerdefinierte Schema, das auf einer XDM-Klasse mit dem Verhalten *Eintrag* basiert, mit Ausnahme der Klasse *XDM-Profil für Kontakt*. | -/- |
| **[!UICONTROL Profil]** | Daten, die auf Ihr Konto, Personen, Benutzende oder Kundinnen bzw. Kunden in den [!UICONTROL Ereignisdaten] angewendet werden. Sie können beispielsweise CRM-Daten zu Ihren Kunden hochladen. | -/- | Jedes integrierte oder benutzerdefinierte Schema, das auf der Klasse *XDM-Profil für Kontakt* basiert. | Sie können auswählen, welche Personen-ID/Konto-ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} eingeschlossen werden soll. Jeder Datensatz (ausgenommen Zusammenfassungsdatensätze), der in [!DNL Experience Platform] definiert ist, verfügt über einen eigenen Satz von einer oder mehreren definierten Personen-IDs oder Konto-IDs [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}. Beispiele sind Cookie-ID, zugeordnete ID, Benutzer-ID, Trackingcode, Konto-ID und so weiter.<br>![Personen-ID &#x200B;](assets/person-id.png)**Hinweis**: Wenn Sie eine Verbindung erstellen, die Datensätze mit unterschiedlichen IDs enthält, spiegelt sich dies im Reporting wider. Zum Zusammenführen von Datensätzen müssen Sie dieselbe Personen-ID oder Konto-ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} verwenden. |
| **Zusammenfassung** | Zeitreihendaten, die nicht der ID einer einzelnen Person zugeordnet sind. Zusammenfassungsdaten stellen aggregierte Daten auf einer anderen Aggregationsebene dar, z. B. Kampagnen. Sie können diese Daten im Customer Journey Analytics verwenden, um verschiedene Anwendungsfälle zu unterstützen. Weitere Informationen finden Sie [Zusammenfassungsdaten](/help/data-views/summary-data.md). | Wird automatisch auf das standardmäßige Zeitstempelfeld von ereignisbasierten Schemata des Typs „Zusammenfassungsmetriken“ in Experience Platform gesetzt. Es wird nur die Granularität „Stündlich“ oder „Täglich“ unterstützt. | Jedes integrierte oder benutzerdefinierte Schema, das auf der Klasse *XDM-Zusammenfassungsmetriken* basiert. | -/- |

Alternativ können die oben aufgeführten Datensatztypen auf einem Ad-hoc- oder relationalen Schema anstelle eines generischen XDM-basierten Schemas basieren.

| Typ des Datensatzes | Beschreibung | Zeitstempel | Schema | Personen-ID |
|---|---|---|---|---|
| **[!UICONTROL Ad hoc]** | Ad-hoc-Daten basierend auf einem [Ad-hoc-Schema](https://experienceleague.adobe.com/de/docs/experience-platform/xdm/api/ad-hoc) mit Feldern, die sich in einem Namespace befinden und nur von einem einzigen Datensatz verwendet werden. | Hängt vom Datensatztyp ab, den Sie für den Ad-hoc-Datensatz auswählen. | Jedes Ad-hoc-Schema, das auf einer Klasse basiert, die auf dem *Ad-hoc-Verhalten* basiert | Hängt vom Datensatztyp ab, den Sie für den Ad-hoc-Datensatz auswählen. |
| **[!UICONTROL relationale]** | Relationale Daten basierend auf einem relationalen Schema. | Hängt vom Datensatztyp ab, den Sie für den relationalen Datensatz auswählen. | Ein beliebiges relationales Schema. | Hängt vom Datensatztyp ab, den Sie für den relationalen Datensatz auswählen. |

{{relational-dataset-important}}

### Hinzufügen von Datensätzen

Sie können beim Erstellen oder Bearbeiten einer Verbindung einen oder mehrere Adobe Experience Platform-Datensätze hinzufügen.

#### Für personenbasierte Verbindungen

1. Wählen Sie unter **[!UICONTROL Verbindung]** > **[!UICONTROL _Name der Verbindung_]** die Option ![Daten hinzufügen](/help/assets/icons/DataAdd.svg)**[!UICONTROL Datensätze hinzufügen]** aus.

1. Im Schritt ➊ **[!UICONTROL Datensätze auswählen]** wird eine Liste der Experience Platform-Datensätze angezeigt.

   ![Auswählen von Datensätzen](assets/select-datasets.png)

   Für jeden Datensatz zeigt die Liste Folgendes an:

   | Spalte | Beschreibung |
   |---|---|
   | **[!UICONTROL Datensatz]** | Der Name des Datensatzes. Wählen Sie den Namen aus, um zum Datensatz in Experience Platform weitergeleitet zu werden. Select ![InfoOutline](/help/assets/icons/InfoOutline.svg), um ein Popup mit weiteren Details für den Datensatz anzuzeigen. Sie können **[!UICONTROL In Platform bearbeiten]** auswählen, um den Datensatz direkt in Experience Platform zu bearbeiten. |
   | **[!UICONTROL Typ des Datensatzes]** | Der Typ des Datensatzes: [Ereignis](#event-dataset), [Profil](#profile-dataset), [Suche](#lookup-dataset), [Zusammenfassung](#summary-dataset), [Ad hoc](#ad-hoc-dataset) oder [Relational](#relational-dataset). |
   | **[!UICONTROL Anzahl der Einträge]** | Die Gesamtzahl der Einträge im Vormonat für den Datensatz in Experience Platform. |
   | **[!UICONTROL Schema]** | Das Schema für den Datensatz. Wählen Sie den Namen aus, um zum Schema in Experience Platform weitergeleitet zu werden. |
   | **[!UICONTROL Letzter Batch]** | Der Status des letzten Batches, der in Experience Platform aufgenommen wurde. Weitere Informationen finden Sie unter [Batch-Status](https://experienceleague.adobe.com/de/docs/experience-platform/ingestion/batch/troubleshooting#batch-states). |
   | **[!UICONTROL Datensatz-ID]** | Die ID des Datensatzes. |
   | **[!UICONTROL Zuletzt aktualisiert]** | Der Zeitstempel für die letzte Aktualisierung des Datensatzes. |

   * Um die für die Liste der Datensätze angezeigten Spalten zu ändern, wählen Sie ![Spalteneinstellung](/help/assets/icons/ColumnSetting.svg) aus und wählen Sie die Spalten aus, die im Dialogfeld [!UICONTROL Tabelle anpassen] angezeigt werden sollen.
   * Um nach einem bestimmten Datensatz zu suchen, verwenden Sie das ![Suchfeld](/help/assets/icons/Search.svg).
   * Um zwischen dem Anzeigen oder Ausblenden der ausgewählten Datensätze umzuschalten, wählen Sie ![SelectBoxAll](/help/assets/icons/SelectBoxAll.svg) **[!UICONTROL Ausgewählte ausblenden]** oder **[!UICONTROL Ausgewählte anzeigen]** aus.
   * Um einen Datensatz aus der Liste der ausgewählten Datensätze zu entfernen, verwenden Sie ![Schließen](/help/assets/icons2/Close.svg). Um alle ausgewählten Datensätze zu entfernen, wählen Sie **[!UICONTROL Alle löschen]**.
   * Um Details zu einem Datensatz anzuzeigen, wählen Sie ![Info-Symbol](/help/assets/icons/InfoOutline.svg) aus.


1. Wählen Sie einen oder mehrere Datensätze und anschließend **[!UICONTROL Weiter]** aus. Mindestens ein Ereignis- oder Zusammenfassungsdatensatz muss Teil der Verbindung sein.

1. Konfigurieren Sie die [Einstelllungen jedes der ausgewählten Datensätze](#dataset-settings) einzeln im Schritt  ➋ **[!UICONTROL Einstellungen für Datensätze]** des Dialogfelds **[!UICONTROL Datensätze hinzufügen]** konfigurieren.

   ![Hinzufügen von Datensätzen](assets/add-dataset.png)

   * Um einen Datensatz aus der Verbindung zu entfernen, wählen Sie ![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**.
   * Um einen Schritt zurückzutreten, wählen Sie **[!UICONTROL Zurück]** aus.
   * Um das Hinzufügen von Datensätzen zu einer Verbindung abzubrechen, wählen Sie **[!UICONTROL Abbrechen]**.

1. Sie müssen alle erforderlichen Einstellungen für die ausgewählten Datensätze angeben, bevor Sie fortfahren können. Wenn eine erforderliche Eingabe fehlt, wird eine rote Zahl angezeigt, die angibt, wie viele Datensätze eines bestimmten Typs in dieser erforderlichen Eingabe fehlen. Mit ![AlertRed](/help/assets/icons/AlertRed.svg) und einer Erklärung in Rot werden erforderliche Felder identifiziert, die keine Eingabe oder einen ausgewählten Wert haben. Nachdem Sie alle erforderlichen Einstellungen für alle Datensätze konfiguriert haben, wählen Sie **[!UICONTROL Weiter]** aus.
1. In der Vorschau für ❸ **[!UICONTROL Datensätze]** wird eine Vorschau für jeden Datensatz angezeigt, die auf einem einfachen Satz von Daten aus kürzlich aufgenommenen Daten basiert.

   ![Vorschau eines Datensatzes beim Hinzufügen von Datensätzen als Teil einer Verbindung](/help/connections/assets/add-dataset-preview.png)

   * Um Namespaces für jede der Spalten in der Tabelle anzuzeigen, aktivieren Sie **[!UICONTROL Spaltennamespace anzeigen]**.
   * Verwenden Sie die ![Suche](/help/assets/icons/Search.svg), um nach den Beispieldaten zu suchen.
   * Um zu konfigurieren, welche Spalten angezeigt werden sollen, wählen Sie ![ColumnSetting](/help/assets/icons/ColumnSetting.svg) aus. <br/>Im Dialogfeld **[!UICONTROL Tabelle anpassen]**:
     1. Select : Die Spalten, die in der Tabelle angezeigt werden sollen.
     1. Select **[!UICONTROL Apply]**, um die Auswahl anzuwenden, oder **[!UICONTROL Cancel]**, um die Auswahl abzubrechen.
   * Um die Daten für Spalten anzuzeigen, die Array- oder Objektdaten enthalten, wählen Sie **[!UICONTROL Werte]** aus.

   Der Fensterbereich **[!UICONTROL Datensatzinformationen]** zeigt Details zum Datensatz an. Select erstellt den Wert für **[!UICONTROL Schema]** oder **[!UICONTROL Datensatz]**, um die entsprechende Oberfläche in Experience Platform in einer neuen Browser-Registerkarte zu öffnen.

   * Um einen Datensatz aus der Verbindung zu entfernen, wählen Sie ![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**.
   * Um einen Schritt zurückzutreten, wählen Sie **[!UICONTROL Zurück]** aus.
   * Um das Hinzufügen von Datensätzen zu einer Verbindung abzubrechen, wählen Sie **[!UICONTROL Abbrechen]**.


1. Wählen Sie **[!UICONTROL Datensätze hinzufügen]** aus, um die konfigurierten Datensätze zur Verbindung hinzuzufügen.



#### Für kontobasierte Verbindungen

Sie können beim Erstellen oder Bearbeiten einer Verbindung einen oder mehrere Adobe Experience Platform-Datensätze hinzufügen.


1. Wählen Sie unter **[!UICONTROL Verbindung]** > **[!UICONTROL _Name der Verbindung_]** die Option ![Daten hinzufügen](/help/assets/icons/DataAdd.svg)**[!UICONTROL Datensätze hinzufügen]** aus.

1. Im Schritt ➊ **[!UICONTROL Datensätze auswählen]** wird eine Liste der Experience Platform-Datensätze angezeigt.

   ![Auswählen von Datensätzen](assets/select-datasets.png)

   Für jeden Datensatz zeigt die Liste Folgendes an:

   | Spalte | Beschreibung |
   |---|---|
   | **[!UICONTROL Datensatz]** | Der Name des Datensatzes. Wählen Sie den Namen aus, um zum Datensatz in Experience Platform weitergeleitet zu werden. Wählen Sie ![Informationen](/help/assets/icons/InfoOutline.svg) aus, um ein Popup-Fenster mit weiteren Details zum Datensatz anzuzeigen. Sie können **[!UICONTROL In Platform bearbeiten]** auswählen, um den Datensatz direkt in Experience Platform zu bearbeiten. |
   | **[!UICONTROL Typ des Datensatzes]** | Der Typ des Datensatzes: [Ereignis](#event-dataset), [Profil](#profile-dataset), [Suche](#lookup-dataset), [Zusammenfassung](#summary-dataset), [Ad hoc](#ad-hoc-dataset) oder [Relational](#relational-dataset). |
   | **[!UICONTROL Anzahl der Einträge]** | Die Gesamtzahl der Einträge im Vormonat für den Datensatz in Experience Platform. |
   | **[!UICONTROL Schema]** | Das Schema für den Datensatz. Wählen Sie den Namen aus, um zum Schema in Experience Platform weitergeleitet zu werden. |
   | **[!UICONTROL Letzter Batch]** | Der Status des letzten Batches, der in Experience Platform aufgenommen wurde. Weitere Informationen finden Sie unter [Batch-Status](https://experienceleague.adobe.com/de/docs/experience-platform/ingestion/batch/troubleshooting#batch-states). |
   | **[!UICONTROL Datensatz-ID]** | Die ID des Datensatzes. |
   | **[!UICONTROL Zuletzt aktualisiert]** | Der Zeitstempel für die letzte Aktualisierung des Datensatzes. |

   * Um die für die Liste der Datensätze angezeigten Spalten zu ändern, wählen Sie ![Spalteneinstellungen](/help/assets/icons/ColumnSetting.svg) aus und wählen Sie die Spalten aus, die im Dialogfeld [!UICONTROL Tabelle anpassen] angezeigt werden sollen.
   * Um nach einem bestimmten Datensatz zu suchen, verwenden Sie das ![Suchfeld](/help/assets/icons/Search.svg).
   * Um die ausgewählten Datensätze ein- oder auszublenden, wählen Sie ![Auswählen](/help/assets/icons/SelectBoxAll.svg), **[!UICONTROL Ausgewählte ausblenden]** oder **[!UICONTROL Ausgewählte anzeigen]** aus.
   * Um einen Datensatz aus der Liste der ausgewählten Datensätze zu entfernen, verwenden Sie ![Schließen](/help/assets/icons/Close.svg). Um alle ausgewählten Datensätze zu entfernen, wählen Sie **[!UICONTROL Alle löschen]**.
   * Um Details zu einem Datensatz anzuzeigen, wählen Sie ![Info-Symbol](/help/assets/icons/InfoOutline.svg) aus.


1. Wählen Sie einen oder mehrere Datensätze und anschließend **[!UICONTROL Weiter]** aus. Mindestens ein Ereignis- oder Zusammenfassungsdatensatz muss Teil der Verbindung sein.

1. Konfigurieren Sie die [Einstelllungen jedes der ausgewählten Datensätze](#dataset-settings) einzeln im Schritt  ➋ **[!UICONTROL Einstellungen für Datensätze]** des Dialogfelds **[!UICONTROL Datensätze hinzufügen]** konfigurieren.

   ![Hinzufügen von Datensätzen](assets/add-dataset-b2b.png)

1. Wählen Sie **[!UICONTROL Datensätze hinzufügen]** aus, um die konfigurierten Datensätze zur Verbindung hinzuzufügen. Sie werden benachrichtigt, wenn Sie nicht alle erforderlichen Einstellungen für jeden Datensatz angegeben haben, den Sie hinzufügen möchten.

   Alternativ können Sie auf **[!UICONTROL Abbrechen]** klicken, um das Hinzufügen von Datensätzen zur Verbindung abzubrechen. Oder wählen Sie **[!UICONTROL Zurück]** aus, um zum Schritt ➊ **[!UICONTROL Datensätze auswählen]** zurückzukehren.


### Bearbeiten eines Datensatzes

Um einen Datensatz zu bearbeiten, der bereits für eine Verbindung konfiguriert ist, gehen Sie unter **[!UICONTROL Verbindungen]** > **[!UICONTROL _Name der Verbindung_]** folgendermaßen vor:


#### Für personenbasierte Verbindungen

1. Select ![Bearbeiten](/help/assets/icons/Edit.svg) **[!UICONTROL Verbindung bearbeiten]**.
1. Select ![Mehr](/help/assets/icons/More.svg) für den Datensatz, der in der Datensatztabelle aufgeführt ist, die Sie bearbeiten möchten.
1. Wählen Sie ![Bearbeiten](/help/assets/icons/Edit.svg) **[!UICONTROL Datensatz bearbeiten]** aus.

1. Konfigurieren Sie in ❶ **[!UICONTROL Datensatzeinstellungen]** die [Datensatzeinstellungen](#dataset-settings) im Dialogfeld **[!UICONTROL Datensatz bearbeiten: _Datensatzname_]**.

   ![Datensatz bearbeiten](assets/edit-dataset-b2c.png)

   Wenn Sie Änderungen vornehmen, stellen Sie sicher, dass Sie alle erforderlichen Einstellungen für den Datensatz angeben, bevor Sie fortfahren. Wenn die erforderliche Eingabe fehlt, können Sie nicht fortfahren. Mit ![AlertRed](/help/assets/icons/AlertRed.svg) und einer Erklärung in Rot werden erforderliche Felder identifiziert, die keine Eingabe oder einen ausgewählten Wert haben.

   >[!NOTE]
   >
   >Sie können den **[!UICONTROL Datensatztyp]**, die **[!UICONTROL Personen-ID]**, den **[!UICONTROL Identity-Namespace]** und den **[!UICONTROL Zeitstempel]** nicht [Ad-hoc](#ad-hoc-dataset) oder [relationale](#relational-dataset) Datensätze bearbeiten, die Teil einer gespeicherten Verbindung sind. So ändern Sie eine dieser Einstellungen:
   >
   >1. Löschen Sie den vorhandenen ad-hoc- oder relationalen Datensatz aus der Verbindung.
   >1. Fügen Sie der Verbindung denselben Datensatz mit aktualisierten Einstellungen hinzu.
   >

   Um den Datensatz aus der Verbindung zu entfernen, wählen Sie ![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**.

   Nachdem Sie alle erforderlichen Einstellungen für den Datensatz konfiguriert haben, wählen Sie **[!UICONTROL Weiter]**.

1. In der Vorschau für ❷ **[!UICONTROL Datensätze]** wird eine Vorschau für jeden Datensatz angezeigt, die auf einem einfachen Satz von Daten aus kürzlich aufgenommenen Daten basiert.

   ![Vorschau eines Datensatzes beim Hinzufügen von Datensätzen als Teil einer Verbindung](/help/connections/assets/add-dataset-preview.png)

   * Um Namespaces für jede der Spalten in der Tabelle anzuzeigen, aktivieren Sie **[!UICONTROL Spaltennamespace anzeigen]**.
   * Verwenden Sie die ![Suche](/help/assets/icons/Search.svg), um nach den Beispieldaten zu suchen.
   * Um zu konfigurieren, welche Spalten angezeigt werden sollen, wählen Sie ![ColumnSetting](/help/assets/icons/ColumnSetting.svg) aus. <br/>Im Dialogfeld **[!UICONTROL Tabelle anpassen]**:
     1. Select : Die Spalten, die in der Tabelle angezeigt werden sollen.
     1. Select **[!UICONTROL Apply]**, um die Auswahl anzuwenden, oder **[!UICONTROL Cancel]**, um die Auswahl abzubrechen.
   * Um die Daten für Spalten anzuzeigen, die Array- oder Objektdaten enthalten, wählen Sie **[!UICONTROL Werte]** aus.

   Der Fensterbereich **[!UICONTROL Datensatzinformationen]** zeigt Details zum Datensatz an. Select : Der Wert für **[!UICONTROL Schema]** oder **[!UICONTROL Datensatz]**, um die Benutzeroberfläche in Experience Platform auf einer neuen Registerkarte zu öffnen.

   * Um einen Datensatz aus der Verbindung zu entfernen, wählen Sie ![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**.
   * Um einen Schritt zurückzutreten, wählen Sie **[!UICONTROL Zurück]** aus.
   * Um das Hinzufügen von Datensätzen zu einer Verbindung abzubrechen, wählen Sie **[!UICONTROL Abbrechen]**.

1. Wählen Sie **[!UICONTROL Übernehmen]** aus, um die Datensatzeinstellungen anzuwenden. Wählen Sie zum Abbrechen **[!UICONTROL Abbrechen]** aus.


#### Für kontobasierte Verbindungen

1. Select ![Bearbeiten](/help/assets/icons/Edit.svg) **[!UICONTROL Verbindung bearbeiten]**.
1. Select ![Mehr](/help/assets/icons/More.svg) für den Datensatz, der in der Datensatztabelle aufgeführt ist, die Sie bearbeiten möchten.
1. Wählen Sie ![Bearbeiten](/help/assets/icons/Edit.svg) **[!UICONTROL Datensatz bearbeiten]** aus.

1. Konfigurieren Sie die [Datensatzeinstellungen](#dataset-settings) im Dialogfeld **[!UICONTROL Datensatz bearbeiten: _Name des Datensatzes_]**.

   ![Datensatz bearbeiten](assets/edit-dataset-b2b.png)

   >[!NOTE]
   >
   >Sie können den **[!UICONTROL Datensatztyp]**, die **[!UICONTROL Personen-ID]**, den **[!UICONTROL Identity-Namespace]** und den **[!UICONTROL Zeitstempel]** nicht [Ad-hoc](#ad-hoc-dataset) oder [relationale](#relational-dataset) Datensätze bearbeiten, die Teil einer gespeicherten Verbindung sind. So ändern Sie eine dieser Einstellungen:
   >
   >1. Löschen Sie den vorhandenen ad-hoc- oder relationalen Datensatz aus der Verbindung.
   >1. Fügen Sie der Verbindung denselben Datensatz mit aktualisierten Einstellungen hinzu.
   >

1. Wählen Sie **[!UICONTROL Übernehmen]** aus, um die Datensatzeinstellungen anzuwenden. Wählen Sie zum Abbrechen **[!UICONTROL Abbrechen]** aus.

### Datensatzeinstellungen

Wenn Sie Datensätze hinzufügen oder einen vorhandenen Datensatz bearbeiten, konfigurieren Sie die Datensatzeinstellungen für jeden Datensatz. Die verfügbaren Einstellungen hängen vom [Typ des Datensatzes](#dataset-types) und vom Verbindungstyp ab (personenbasiert oder [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} kontobasiert).

Alle Datensätze und Datensatztypen verfügen über [allgemeine Einstellungen und Details](#general-dataset-settings-and-details) z. B. ob neue Daten importiert und Aufstockungen angefordert werden sollen oder nicht.



#### Ereignisdatensatz {#event-dataset-settings}


Die spezifischen Einstellungen für einen Ereignisdatensatz hängen vom Verbindungstyp ab.

##### Personenbasierte Verbindung

![Einstellungen für Ereignisdatensätze B2C](assets/event-dataset-settings-b2c.png)

Für einen Ereignisdatensatz in einer personenbasierten Verbindung können Sie Folgendes angeben:

| Einstellung | Beschreibung |
| --- | --- |
| **[!UICONTROL Personen-ID]** | Wählen Sie eine Personen-ID aus dem Dropdown-Menü der verfügbaren Identitäten aus. Diese Identitäten wurden im Schema des Datensatzes in Experience Platform definiert. Unter [Verwenden von Identitätszuordnung als Personen-ID](#use-identity-map-as-a-person-id) finden Sie Informationen zur Verwendung von Identitätszuordnung als Personen-ID.<p>Wenn keine Personen-IDs zur Auswahl stehen, bedeutet das, dass im Schema keine Personen-IDs definiert wurden. Weitere Informationen finden Sie unter [Definieren von Identitätsfeldern in der Benutzeroberfläche](https://experienceleague.adobe.com/de/docs/experience-platform/xdm/ui/fields/identity). <p>Beim Wert für die ausgewählte Personen-ID wird zwischen Groß- und Kleinschreibung unterschieden. Beispielsweise sind `abc123` und `ABC123` zwei verschiedene Werte.<p>Wenn ein Eintrag keinen Wert für die Identität enthält, die Sie als Personen-ID für den Ereignisdatensatz ausgewählt haben, wird der Eintrag übersprungen. |
| **[!UICONTROL Identitätszuordnung aktivieren]** | Select zum [Aktivieren der Identitätszuordnung](/help/stitching/overview.md) für diesen Ereignisdatensatz. |
| **[!UICONTROL Zeitstempel]** | Diese Einstellung wird automatisch auf das standardmäßige Zeitstempelfeld von ereignisbasierten Schemata in Experience Platform gesetzt. |
| **[!UICONTROL Zeilenfilter aktivieren]** | Select zum [Aktivieren der Zeilenfilterung](#enable-row-filtering). |
| **[!UICONTROL Datenquellentyp]** | Wählen Sie einen Datenquellentyp aus. Zu den Arten von Datenquellen gehören: <ul><li>[!UICONTROL Web-Daten]</li><li>[!UICONTROL App-Daten]</li><li>[!UICONTROL PoS-Daten]</li><li>[!UICONTROL CRM-Daten]</li><li>[!UICONTROL Umfragedaten]</li><li>[!UICONTROL Callcenter-Daten]</li><li>[!UICONTROL Produktdaten]</li><li> [!UICONTROL Kontodaten]</li><li> [!UICONTROL Transaktionsdaten]</li><li>[!UICONTROL Kunden-Feedback-Daten]</li><li> [!UICONTROL Sonstige]</li></ul>Dieses Feld wird verwendet, um sich einen Überblick über die verwendeten Datenquellen zu verschaffen. |
| **[!UICONTROL Beschreibung der Datenquelle]** | Eine Beschreibung der Datenquelle, wenn Sie „Sonstige“ als Datenquellentyp ausgewählt haben. |


##### Kontobasierte Verbindung

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

Für einen Ereignisdatensatz in einer kontobasierten Verbindung können Sie Folgendes angeben:

![Einstellungen für Ereignisdatensätze B2C](assets/event-dataset-settings-b2b.png)

| Einstellung | Beschreibung |
| --- | --- |
| **[!UICONTROL ID des globalen Kontos]** | Relevant, wenn Sie Ihrer Verbindung ein globales Konto als Container hinzugefügt haben.<br/>Select : Eine globale Konto-ID (die eindeutige Kennung für ein Konto) aus den verfügbaren Identitätsfeldern (keine Identität oder Nicht-Person), die im Datensatzschema in Experience Platform definiert sind. Die enthaltenen Werte werden als eindeutige Kontokennungen auf Zeilenebene verwendet, wenn die zugehörigen Konto-ID-Informationen im Datensatz „Person zu Konto“ nicht verfügbar sind.  <p>Wenn ein Eintrag keinen Wert für die Identität enthält, die Sie als Konto-ID für den Ereignisdatensatz ausgewählt haben, wird der Eintrag übersprungen. |
| **[!UICONTROL Konto-ID]** | Wählen Sie eine Konto-ID (die eindeutige Kennung für ein Konto) aus den verfügbaren Identitäten aus, die im Datensatzschema in Experience Platform definiert sind. Relevant, wenn Sie Ihrer Verbindung kein globales Konto als Container hinzugefügt haben. |
| **[!UICONTROL Opportunity-ID]** | Wählen Sie eine Opportunity-ID (die eindeutige Kennung für eine Opportunity) aus den verfügbaren Identitäten aus, die im Datensatzschema in Experience Platform definiert sind. |
| **[!UICONTROL Käufergruppen-ID]** | Wählen Sie eine Käufergruppen-ID (die eindeutige Kennung für eine Käufergruppe) aus den verfügbaren Identitäten aus, die im Datensatz-Schema in Experience Platform definiert sind. |
| **[!UICONTROL Personen-ID]** | Wählen Sie eine Personen-ID aus dem Dropdown-Menü der verfügbaren Identitäten aus. Diese Identitäten wurden im Datensatzschema in Experience Platform definiert. Unter [Verwenden von Identitätszuordnung als Personen-ID](#id-map) finden Sie Informationen zur Verwendung von Identitätszuordnung als Personen-ID.<p>Wenn keine Personen-IDs zur Auswahl stehen, bedeutet das, dass eine oder mehrere Personen-IDs im Schema nicht definiert wurden. Weitere Informationen finden Sie unter [Definieren von Identitätsfeldern in der Benutzeroberfläche](https://experienceleague.adobe.com/de/docs/experience-platform/xdm/ui/fields/identity). <p>Beim Wert für die ausgewählte Personen-ID wird zwischen Groß- und Kleinschreibung unterschieden. Beispielsweise sind `abc123` und `ABC123` zwei verschiedene Werte. |
| **[!UICONTROL Zeitstempel]** | Diese Einstellung wird automatisch auf das standardmäßige Zeitstempelfeld von ereignisbasierten Schemata in Experience Platform gesetzt. |
| **[!UICONTROL Datenquellentyp]** | Wählen Sie einen Datenquellentyp aus. Zu den Arten von Datenquellen gehören: <ul><li>[!UICONTROL Web-Daten]</li><li>[!UICONTROL App-Daten]</li><li>[!UICONTROL PoS-Daten]</li><li>[!UICONTROL CRM-Daten]</li><li>[!UICONTROL Umfragedaten]</li><li>[!UICONTROL Callcenter-Daten]</li><li>[!UICONTROL Produktdaten]</li><li> [!UICONTROL Kontodaten]</li><li> [!UICONTROL Transaktionsdaten]</li><li>[!UICONTROL Kunden-Feedback-Daten]</li><li> [!UICONTROL Sonstige]</li></ul>Dieses Feld wird verwendet, um sich einen Überblick über die verwendeten Datenquellen zu verschaffen. |
| **[!UICONTROL Beschreibung der Datenquelle]** | Eine Beschreibung der Datenquelle, wenn Sie „Sonstige“ als Datenquellentyp ausgewählt haben. |
| **[!UICONTROL Zeilenfilter aktivieren]** | Select zum [Aktivieren der Zeilenfilterung](#enable-row-filtering). |


##### Aktivieren von Zeilenfilterung

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter"
>title="Aktivieren von Zeilenfilterung"
>abstract="Zeilenfilter bestimmen, welche Ereignisse in Customer Journey Analytics aufgenommen werden. Es werden nur übereinstimmende Ereignisse aufgenommen. Alle anderen sind dauerhaft ausgeschlossen und stehen nicht für Berichte, Segmentierungen oder Analysen zur Verfügung.<ul><li>Sie können bis zu 10 Filter erstellen.</li><li> Änderungen an Bedingungen gelten nur für neue Daten und wirken sich nicht rückwirkend auf zuvor aufgenommene Daten oder den Trigger einer historischen Aufstockung aus.</li></ul>"

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_field"
>title="Feld"
>abstract="Select : Ein Feld aus dem Datensatz, das für die Bedingung verwendet werden soll. Sie können ein Feld eines beliebigen Typs verwenden."

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_operator"
>title="Bedingung"
>abstract="Wählen Sie einen Operator aus. Der Operator wird verwendet, um das ausgewählte Feld anhand der Werte zu überprüfen."

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_values"
>title="Werte"
>abstract="Geben Sie einen oder mehr Werte ein. Der genaue Zeichenfolgenwert wird verwendet. Trennen Sie die Werte durch Kommas. Jeder kommagetrennte Wert wird als eigenständig betrachtet und in die Bedingung eingeschlossen."

Durch die Zeilenfilterung wird die Datenmenge begrenzt, die aus einem Ereignisdatensatz aufgenommen wird. Dadurch werden die Daten eingeschränkt, die im Customer Journey Analytics-Ereigniscontainer für Berichte und Analysen verfügbar sind. Erwägen Sie die Zeilenfilterung, wenn Sie nicht möchten, dass bestimmte Daten aus einem Ereignis-Datensatz in Customer Journey Analytics verfügbar sind.

{{release-limited-testing-section}}

Um zu bestimmen, welche Ereignisse in Customer Journey Analytics aufgenommen werden, aktivieren Sie die Zeilenfilterung. Es werden nur Ereignisse aufgenommen, die Ihren Bedingungen entsprechen. Alle anderen Ereignisse werden dauerhaft ausgeschlossen und stehen nicht für Berichte, Segmentierungen oder Analysen in Customer Journey Analytics zur Verfügung.

* Sie können bis zu 10 Bedingungen erstellen.
* Änderungen an den Bedingungen in der Zeilenfilterung gelten nur für neue Daten, die nach der Änderung aufgenommen werden, und wirken sich nicht auf frühere Daten oder den Trigger einer historischen Aufstockung aus.

>[!CAUTION]
>
>Verwenden Sie Zeilenfilter sorgfältig. Zeilen, die während der Aufnahme ausgeschlossen wurden, können nicht durch Entfernen des Filters wiederhergestellt werden. Das Wiederherstellen ausgeschlossener historischer Daten erfordert eine vollständige Aufstockung.
>

Um die Zeilenfilterung zu aktivieren, wählen Sie **[!UICONTROL Zeilenfilterung aktivieren]**. Anschließend können Sie Bedingungen hinzufügen, ändern, kombinieren und löschen.

![Zeilenfilter aktivieren](./assets/enable-row-filtering.png)

* Hinzufügen einer Bedingung:

  1. Select ![Kreis hinzufügen](/help/assets/icons/AddCircle.svg) **[!UICONTROL Bedingung hinzufügen]**.
  1. Geben Sie Details für die Bedingung an.
     1. Um ein Feld aus den Ereignisdaten auszuwählen, verwenden Sie das Dropdown-Menü **[!UICONTROL Feld]**. Alle Felder, die im mit dem Ereignis-Datensatz verknüpften Schema definiert sind, stehen zur Auswahl.
     1. Um einen Benutzer auszuwählen, verwenden Sie das Dropdown-Menü **[!UICONTROL Benutzer]**. Folgende Optionen stehen zur Auswahl:
        * **[!UICONTROL Gleich]**. Zeilen einschließen, bei denen das ausgewählte Feld dem angegebenen Wert entspricht.
        * **[!UICONTROL Entspricht einem von]**. Zeilen einschließen, bei denen das ausgewählte Feld einem der angegebenen Werte entspricht.
        * **[!UICONTROL Ist nicht gleich]**. Zeilen einschließen, bei denen das ausgewählte Feld nicht dem angegebenen Wert entspricht.
        * **[!UICONTROL Entspricht keinem von]**. Zeilen einschließen, in denen das ausgewählte Feld keinem der angegebenen Werte entspricht.
     1. Geben Sie einen oder mehr Werte ein. Die genauen Zeichenfolgenwerte werden verwendet. Werte mit einem Komma (`,`) trennen. Jeder kommagetrennte Wert wird als eigenständig betrachtet und in die Bedingung eingeschlossen. Ein grünes ![Häkchen](/help/assets/icons/Checkmark.svg) zeigt eine gültige Eingabe an.

* Löschen einer Bedingung:

  * Select ![CrossSize300](/help/assets/icons/CrossSize300.svg) innerhalb der Bedingung.

* So kombinieren Sie Bedingungen:

  * Jede zusätzliche Bedingung wird mit der vorherigen Bedingung durch einen Operator verbunden: **[!UICONTROL AND]** oder **[!UICONTROL OR]**. Select : Der Operator, der zwischen den Werten umschalten soll.

Nachdem Sie Ihre Verbindung gespeichert haben, wird die Zeilenfilterung, die für jeden Ereignis-Datensatz aktiviert ist, auf neue Zeilen angewendet, die ab diesem Zeitpunkt aufgenommen werden. Aktuelle, aufgenommene Zeilen, die sich bereits in Customer Journey Analytics befinden, werden nicht aktualisiert.

Vorhandene aufgenommene historische Daten werden nicht automatisch erneut verarbeitet. Wenn die Zeilenfilterbedingungen auf historische Daten angewendet werden müssen, ist eine Aufstockung des Datensatzes erforderlich. Vorerst benötigen historische Aufstockungen die Unterstützung des Engineering-Teams, und Kunden können keine historischen Aufstockungen direkt starten.

#### Profildatensatz

Die spezifischen Einstellungen für einen Profildatensatz hängen vom Verbindungstyp ab.


##### Personenbasierte Verbindung

![Profildatensatzeinstellungen B2C](assets/profile-dataset-settings-b2c.png)

Für einen Profildatensatz in einer personenbasierten Verbindung geben Sie Folgendes an:

| Einstellung | Beschreibung |
| --- | --- |
| **[!UICONTROL Personen-ID]** | Wählen Sie eine Personen-ID aus dem Dropdown-Menü der verfügbaren Identitäten aus. Diese Identitäten wurden im Schema des Datensatzes in Experience Platform definiert. Unter [Verwenden von Identitätszuordnung als Personen-ID](#id-map) finden Sie Informationen zur Verwendung von Identitätszuordnung als Personen-ID.<p>Wenn keine Personen-IDs zur Auswahl stehen, sind im Schema keine Personen-IDs definiert. Weitere Informationen finden Sie unter [Definieren von Identitätsfeldern in der Benutzeroberfläche](https://experienceleague.adobe.com/de/docs/experience-platform/xdm/ui/fields/identity). <p>Beim Wert für die ausgewählte Personen-ID wird zwischen Groß- und Kleinschreibung unterschieden. Beispielsweise sind `abc123` und `ABC123` zwei verschiedene Werte. <p>Wenn ein Eintrag keinen Wert für die Identität enthält, die Sie als Personen-ID für den Profildatensatz ausgewählt haben, wird der Eintrag übersprungen. |
| **[!UICONTROL Datenquellentyp]** | Wählen Sie einen Datenquellentyp aus. Zu den Arten von Datenquellen gehören: <ul><li>[!UICONTROL Web-Daten]</li><li>[!UICONTROL App-Daten]</li><li>[!UICONTROL PoS-Daten]</li><li>[!UICONTROL CRM-Daten]</li><li>[!UICONTROL Umfragedaten]</li><li>[!UICONTROL Callcenter-Daten]</li><li>[!UICONTROL Produktdaten]</li><li> [!UICONTROL Kontodaten]</li><li> [!UICONTROL Transaktionsdaten]</li><li>[!UICONTROL Kunden-Feedback-Daten]</li><li> [!UICONTROL Sonstige]</li></ul>Dieses Feld wird verwendet, um sich einen Überblick über die verwendeten Datenquellen zu verschaffen. |
| **[!UICONTROL Beschreibung der Datenquelle]** | Eine Beschreibung der Datenquelle, wenn Sie „Sonstige“ als Datenquellentyp ausgewählt haben. |

#### Kontobasierte Verbindung

![Profildatensatzeinstellungen B2B](assets/profile-dataset-settings-b2b.png)

Für einen Profildatensatz in einer kontobasierten Verbindung geben Sie Folgendes an:

| Einstellung | Beschreibung |
| --- | --- |
| **[!UICONTROL Personen-ID]** | Wählen Sie eine Personen-ID aus dem Dropdown-Menü der verfügbaren Identitäten aus. Diese Identitäten wurden im Schema des Datensatzes in Experience Platform definiert. Unter [Verwenden von Identitätszuordnung als Personen-ID](#id-map) finden Sie Informationen zur Verwendung von Identitätszuordnung als Personen-ID.<p>Wenn keine Personen-IDs zur Auswahl stehen, sind im Schema keine Personen-IDs definiert. Weitere Informationen finden Sie unter [Definieren von Identitätsfeldern in der Benutzeroberfläche](https://experienceleague.adobe.com/de/docs/experience-platform/xdm/ui/fields/identity). <p>Beim Wert für die ausgewählte Personen-ID wird zwischen Groß- und Kleinschreibung unterschieden. Beispielsweise sind `abc123` und `ABC123` zwei verschiedene Werte. <p>Wenn ein Eintrag keinen Wert für die Identität enthält, die Sie als Personen-ID für den Profildatensatz ausgewählt haben, wird der Eintrag übersprungen. |
| **[!UICONTROL Feld des globalen Kontos]** | Wählen Sie aus dem Dropdown-Menü der verfügbaren Identitäten ein Feld des globalen Kontos aus, um kontobasiertes Reporting für den Datensatz zu unterstützen. Relevant, wenn Sie Ihrer Verbindung ein globales Konto als Container hinzugefügt haben. |
| **[!UICONTROL Kontofeld]** | Wählen Sie aus dem Dropdown-Menü der verfügbaren Identitäten ein Kontofeld aus, um kontobasiertes Reporting für den Datensatz zu unterstützen. Relevant, wenn Sie Ihrer Verbindung kein globales Konto als Container hinzugefügt haben. |
| **[!UICONTROL Datenquellentyp]** | Wählen Sie einen Datenquellentyp aus. Zu den Arten von Datenquellen gehören: <ul><li>[!UICONTROL Web-Daten]</li><li>[!UICONTROL App-Daten]</li><li>[!UICONTROL PoS-Daten]</li><li>[!UICONTROL CRM-Daten]</li><li>[!UICONTROL Umfragedaten]</li><li>[!UICONTROL Callcenter-Daten]</li><li>[!UICONTROL Produktdaten]</li><li> [!UICONTROL Kontodaten]</li><li> [!UICONTROL Transaktionsdaten]</li><li>[!UICONTROL Kunden-Feedback-Daten]</li><li> [!UICONTROL Sonstige]</li></ul>Dieses Feld wird verwendet, um sich einen Überblick über die verwendeten Datenquellen zu verschaffen. |
| **[!UICONTROL Beschreibung der Datenquelle]** | Eine Beschreibung der Datenquelle, wenn Sie „Sonstige“ als Datenquellentyp ausgewählt haben. |

#### Lookup-Datensatz

Die spezifischen Einstellungen für einen Lookup-Datensatz hängen vom Verbindungstyp ab.

##### Personenbasierte Verbindung

![Einstellungen für Lookup-Ereignis-Datensätze, personenbasiert](assets/lookup-dataset-settings-b2c.png)

Für einen Lookup-Datensatz in einer personenbasierten Verbindung geben Sie Folgendes an:

| Einstellungen | Beschreibung |
|---|---|
| **[!UICONTROL Schlüssel]** | Der für einen Lookup-Datensatz zu verwendende Schlüssel. <p>Wenn ein Eintrag keinen Wert für den Schlüssel enthält, den Sie für den Lookup-Datensatz ausgewählt haben, wird der Eintrag übersprungen. |
| **[!UICONTROL Passender Schlüssel]** | Der passende Schlüssel, nach dem in einem der Ereignisdatensätze verknüpft werden soll. Wenn diese Liste leer ist, haben Sie wahrscheinlich keinen Ereignisdatensatz hinzugefügt oder konfiguriert. |
| **[!UICONTROL Datenquellentyp]** | Wählen Sie einen Datenquellentyp aus. Zu den Arten von Datenquellen gehören: <ul><li>[!UICONTROL Web-Daten]</li><li>[!UICONTROL App-Daten]</li><li>[!UICONTROL PoS-Daten]</li><li>[!UICONTROL CRM-Daten]</li><li>[!UICONTROL Umfragedaten]</li><li>[!UICONTROL Callcenter-Daten]</li><li>[!UICONTROL Produktdaten]</li><li> [!UICONTROL Kontodaten]</li><li> [!UICONTROL Transaktionsdaten]</li><li>[!UICONTROL Kunden-Feedback-Daten]</li><li> [!UICONTROL Sonstige]</li></ul>Dieses Feld wird verwendet, um sich einen Überblick über die verwendeten Datenquellen zu verschaffen. |
| **[!UICONTROL Beschreibung der Datenquelle]** | Eine Beschreibung der Datenquelle, wenn Sie „Sonstige“ als Datenquellentyp ausgewählt haben. |
| **[!UICONTROL Datensatz transformieren]** | Für bestimmte B2B-Lookup-Datensätze können Sie die Umwandlung eines Datensatzes für geeignete personenbasierte B2B-Reporting-Szenarien aktivieren. Weitere Informationen finden Sie unter [Umwandeln von Datensätzen für B2B-Suchen](transform-datasets-b2b-lookups.md). |



##### Kontobasierte Verbindung

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

![Einstellungen für Lookup-Ereignis-Datensätze, kontobasiert](assets/lookup-dataset-settings-b2b.png)

Für einen Lookup-Datensatz in einer kontobasierten Verbindung können Sie Folgendes angeben:

| Einstellungen | Beschreibung |
|---|---|
| **[!UICONTROL Schlüssel]** | Der für einen Lookup-Datensatz zu verwendende Schlüssel. <p>Wenn ein Eintrag keinen Wert für den Schlüssel enthält, den Sie für den Lookup-Datensatz ausgewählt haben, wird der Eintrag übersprungen. |
| **[!UICONTROL Zur Übereinstimmung verwendeter Schlüsseltyp]** | Wählen Sie aus, wie die Datensätze verbunden werden sollen: basierend auf **[!UICONTROL Übereinstimmung nach Feld]** oder **[!UICONTROL Übereinstimmung nach Container]**. Weitere Informationen finden Sie unter [Übereinstimmung nach des Felds](/help/getting-started/cja-b2b-concepts-features.md#match-by-container-or-field). |
| **[!UICONTROL Passender Schlüssel]** | Der passende Schlüssel, nach dem in einem der Ereignisdatensätze verknüpft werden soll. Wenn diese Liste leer ist, haben Sie wahrscheinlich keinen Ereignisdatensatz hinzugefügt oder konfiguriert. <br/><br/>Wählen Sie je nach ausgewähltem **[!UICONTROL zur Übereinstimmung verwendeter Schlüsseltyp]** den entsprechenden Wert aus:<ul><li>**[!UICONTROL Übereinstimmung nach Feld]**: ![Übereinstimmung nach Feld](assets/match-by-field.png)<br/>Wählen Sie ein Feld aus dem Dropdown-Menü **[!UICONTROL Passender Schlüssel]** aus, um es mit einem der Ereignisdatensätze zu verbinden. Wenn diese Liste leer ist, haben Sie wahrscheinlich keinen Ereignisdatensatz hinzugefügt oder konfiguriert.</li><li>**[!UICONTROL Übereinstimmung nach Container]**: ![Übereinstimmung nach Container](assets/match-by-container.png)<br/>Wählen Sie einen Container aus dem Dropdown-Menü **[!UICONTROL Passender Schlüssel]** aus, der zum Verbinden mit einem der Ereignisdatensätze verwendet werden soll. Die Container, die Sie beim Einrichten der Verbindung einbezogen haben, bestimmen die verfügbaren Container, die ausgewählt werden können.</li></ul> |
| **[!UICONTROL Feld des globalen Kontos]** | Die ID des globalen Kontos, das für das kontobasierte Reporting verwendet werden soll. |



#### Zusammenfassungsdatensatz

Die spezifischen Einstellungen für einen Zusammenfassungsdatensatz sind:

| Einstellung | Beschreibung |
|---|---|
| **[!UICONTROL Zeitstempel]** | Diese Einstellung wird automatisch auf das standardmäßige Zeitstempelfeld von ereignisbasierten Schemata in Experience Platform gesetzt. |
| **[!UICONTROL Zeitzone]** | Wählen Sie die entsprechende Zeitzone für die Zeitreihen-Zusammenfassungsdaten aus. |
| **[!UICONTROL Granularität]** | Stellt den Zeitrahmen dar, nach dem die Zusammenfassungsdaten aggregiert werden sollen, derzeit entweder Stunde oder Tag. Aus den Daten im Datensatz abgeleitet. |


#### Ad-hoc-Datensatz

>[!NOTE]
>
>Obwohl es möglich ist, zu konfigurieren und auszuwählen, vermeiden Sie aus Leistungsgründen die Verwendung eines Ad-hoc-Datensatzes für Zeitreihendaten (Ereignis-, Zusammenfassungsdaten). Relationale oder generische XDM-basierte Datensätze eignen sich viel besser für Zeitreihendaten als Ad-hoc-Datensätze.

Die spezifischen Einstellungen für einen Ad-hoc-Datensatz sind:

| Einstellung | Ausgewählter Datensatztyp | Beschreibung |
|---|---|---|
| **[!UICONTROL Typ des Datensatzes]** | -/- | Der Datentyp im Ad-hoc-Datensatz. Mögliche Werte sind: **[!UICONTROL Ereignis]**, **[!UICONTROL Profil]** (für [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} nicht verfügbar), **[!UICONTROL Suche]** und **[!UICONTROL Zusammenfassung]**. Wenn Sie Ad-hoc-Profildaten für eine kontobasierte Verbindung verwenden möchten, wählen Sie **[!UICONTROL Suche]** als **[!UICONTROL Datensatztyp]** aus und verwenden Sie **[!UICONTROL Schlüssel]** und **[!UICONTROL Übereinstimmender Schlüssel]**, um Kontodaten einzubringen. |
| **[!UICONTROL Personen-ID]** | Ereignis, Profil | Wählen Sie ein Feld aus dem Ad-hoc- oder relationalen Schema aus, das die Personen-ID darstellt. Dieses Feld kann ein beliebiges Feld im Datensatz sein. Wählen Sie aus **[!UICONTROL Identity-Namespace]** Feldern oder aus **[!UICONTROL Nicht-Identitätsfeldern]**. <br/>Sie können unter **[!UICONTROL Identity-Namespace]** nur dann eine ID auswählen, wenn mindestens ein Feld im Ad-hoc-Schema als Identität gekennzeichnet ist und einen Identity-Namespace hat. |
| **[!UICONTROL Identity-Namespace]** | Ereignis | Wählen Sie einen Identity-Namespace aus, falls Sie eine Personen-ID aus **[!UICONTROL Nicht-Identitätsfeldern]** ausgewählt haben. |
| **[!UICONTROL Zeitstempel]** | Ereignis, Zusammenfassung | Wählen Sie ein Feld aus dem Ad-hoc-Schema aus, das das Zeitstempelfeld darstellt. Dieses Feld kann eines der verfügbaren Felder vom Typ `DateTime` sein. |
| **[!UICONTROL Schlüssel]** | Lookup | Der für einen Lookup-Datensatz zu verwendende Schlüssel.<br/>Wenn ein Eintrag keinen Wert für den Schlüssel enthält, den Sie für den Lookup-Datensatz ausgewählt haben, wird der Eintrag übersprungen. |
| **[!UICONTROL Passender Schlüssel]** | Lookup | Der passende Schlüssel, nach dem in einem der Ereignis- oder Lookup-Datensätze verknüpft werden soll. Wenn diese Liste leer ist, haben Sie wahrscheinlich keinen Ereignis- oder Lookup-Datensatz hinzugefügt oder konfiguriert. |


#### Relationaler Datensatz

>[!NOTE]
>
>Relationale Datensätze werden hauptsächlich zur Unterstützung der bevorstehenden Experience Platform Data Mirror for Customer Journey Analytics-Funktionen verwendet.
>

{{relational-dataset-important}}

Die spezifischen Einstellungen für einen relationalen Datensatz sind:

| Einstellung | Ausgewählter Datensatztyp | Beschreibung |
|---|---|---|
| **[!UICONTROL Typ des Datensatzes]** | -/- | Der Datentyp im relationalen Datensatz.<br/>Wenn der Datensatz Zeitreihendaten enthält, sind die möglichen Werte **[!UICONTROL Ereignis]** und **[!UICONTROL Zusammenfassung]**. <br/>Wenn der Datensatz Datensatzdaten enthält, lauten die möglichen Werte: **[!UICONTROL Profil]** (für [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} nicht verfügbar) und **[!UICONTROL Suchen]**. Wenn Sie relationale Profildaten für eine kontobasierte Verbindung verwenden möchten, wählen Sie **[!UICONTROL Suche]** als **[!UICONTROL Datensatztyp]** aus und verwenden Sie **[!UICONTROL Schlüssel]** und **[!UICONTROL Übereinstimmender Schlüssel]**, um Kontodaten einzubringen. |
| **[!UICONTROL Personen-ID]** | Ereignis, Profil | Wählen Sie ein Feld aus dem relationalen Schema aus, das die Personen-ID darstellt. Die Auswahl ist auf die Liste der Felder im relationalen Schema beschränkt, die als Identität markiert sind und über einen Identity-Namespace verfügen. |
| **[!UICONTROL Zeitstempel]** | Ereignis, Zusammenfassung | Das Feld, das als Zeitstempeldeskriptor im Schema definiert ist. Dieses Feld wird automatisch ausgefüllt. |
| **[!UICONTROL Schlüssel]** | Lookup | Der für einen Lookup-Datensatz zu verwendende Schlüssel.<br/>Wenn ein Eintrag keinen Wert für den Schlüssel enthält, den Sie für den Lookup-Datensatz ausgewählt haben, wird der Eintrag übersprungen. |
| **[!UICONTROL Passender Schlüssel]** | Lookup | Der passende Schlüssel, nach dem in einem der Ereignisdatensätze verknüpft werden soll. Wenn diese Liste leer ist, haben Sie wahrscheinlich keinen Ereignis- oder Lookup-Datensatz hinzugefügt oder konfiguriert. |


#### Allgemeine Datensatzeinstellungen und -details

Jeder Datensatz (Typ von Datensatz) hat die folgenden allgemeinen Einstellungen:

{{common-dataset-settings}}


### Erneutes Aufnehmen von Daten

Manchmal ist es erforderlich, Daten aus einem oder mehreren Datensätzen erneut in eine Verbindung aufzunehmen. Für Ad-hoc- oder relationale Datensätze müssen Sie [den Datensatz löschen und ihn dann erneut hinzufügen](#edit-a-dataset). Für andere Datensätze können Sie die Einstellungen aktualisieren. Gehen Sie dazu wie folgt vor:

1. Für den Datensatz, für den Sie Daten erneut aufnehmen möchten:

   1. Nehmen Sie eine der folgenden Änderungen vor:

      * Eine Kennung (Personen-ID, Konto-ID oder andere ID) für einen bereits aufgenommenen Ereignisdatensatz.
      * Schlüssel, passender Schlüssel oder zur Übereinstimmung verwendeter Schlüsseltyp (Feld oder Container) für ein bereits aufgenommenes Profil oder einen Lookup-Datensatz.

      Alternativ können Sie die Option **[!UICONTROL Aufstockung aller vorhandenen Daten]** für den Datensatz umschalten.

   1. **[!UICONTROL Übernehmen]** Sie die Änderungen für den Datensatz.



1. **[!UICONTROL Speichern]** Sie die Verbindung. Die Daten werden für die jeweiligen Datensätze erneut aufgenommen.


### Löschen eines Datensatzes

Wenn Sie einen Datensatz löschen, werden Sie über die Auswirkungen des Löschens informiert. Das Löschen eines Datensatzes kann sich auf alle verknüpften Verbindungen, Datenansichten und Projekte auswirken. Wenn Sie den einzigen Ereignis- oder Zusammenfassungsdatensatz in Ihrer Verbindung löschen, werden Sie außerdem aufgefordert, einen anderen Ereignis- oder Zusammenfassungsdatensatz hinzuzufügen. Sie können nur eine Verbindung speichern, die mindestens einen Ereignis- oder Zusammenfassungsdatensatz enthält.


### Frühere Aufstockungen

Wenn Sie in der Benutzeroberfläche ![Verlauf](/help/assets/icons/History.svg) **[!UICONTROL Frühere Aufstockungen]** auswählen, zeigt ein Dialogfeld **[!UICONTROL Frühere Aufstockungen: _Name des Datensatzes_]**&#x200B;die neuesten Aufstockungen aus dem Datensatz an.


## Verbindungsvorschau {#preview}

Um die von Ihnen erstellte Verbindung in einer Vorschau anzuzeigen, wählen Sie im Dialogfeld „Verbindungseinstellungen“ ![Seitensuche](/help/assets/icons/PageSearch.svg) **[!UICONTROL Verbindungsvorschau]** aus.

![Verbindungsvorschau](assets/create-conn4.png)

Diese Vorschau enthält einige Spalten zur Verbindungskonfiguration. Welche Spaltentypen angezeigt werden, hängt von Ihren individuellen Datensätzen ab.


## Verbindungszuordnung

Um eine Zuordnung der Beziehungen zwischen den Datensätzen anzuzeigen, die Teil Ihrer Verbindung sind, wählen Sie im Dialogfeld „Verbindungseinstellungen“ ![Diagrammpfade](/help/assets/icons/GraphPathing.svg) **[!UICONTROL Verbindungszuordnung]** aus.

![Verbindungszuordnung](assets/connectionmap.png)

Diese Zuordnung hilft Ihnen zu verstehen, wie Sie Ihre Verbindung definiert haben. Und wie Sie die Beziehung zwischen Ihren Ereignis-, Profil-, Lookup- und Zusammenfassungsdatensätzen mithilfe von Containern und Kennungen eingerichtet haben.


## Verwenden Sie numerische Felder als Suchschlüssel und Nachschlagewerte {#numeric}

Diese Suchfunktion ist nützlich, wenn Sie ein numerisches Feld, z. B. Kosten oder Marge, zu einem zeichenfolgenbasierten Schlüsselfeld hinzufügen möchten. Numerische Werte können als Schlüssel oder als Werte in die Suche einbezogen werden. In Ihrem Lookup-Schema können numerische Werte mit Ihren Produktnamen, COGS, Marketing-Kosten oder Margen verknüpft sein. Im Folgenden finden Sie ein Beispiel für ein Lookup-Schema in Adobe Experience Platform:

![Lookup-Schema](assets/schema.png)

Es wird jetzt unterstützt, dass diese Werte als Metriken oder Dimensionen in Customer Journey Analytics-Berichte eingefügt werden können. Wenn Sie Ihre Verbindung einrichten und Lookup-Datensätze abrufen, können Sie die Datensätze bearbeiten, um die [!UICONTROL Schlüssel] und [!UICONTROL Übereinstimmungsschlüssel] auszuwählen:

![Datensatz bearbeiten](assets/lookup-dataset.png)

Wenn Sie eine Datenansicht einrichten, die auf dieser Verbindung basiert, fügen Sie die numerischen Werte als Komponenten zur Datenansicht hinzu. Jedes Projekt, das auf dieser Datenansicht basiert, kann dann über diese numerischen Werte berichten.

## Verwenden Sie die Identitätszuordnung als Personen-ID {#id-map}

In Customer Journey Analytics kann die Identitätszuordnung als Personen-ID verwendet werden. Identitätszuordnung ist eine Zuordnungs-Datenstruktur, mit der Schlüssel-/Wert-Paare hochgeladen werden können. Die Schlüssel sind Identity-Namespaces und der Wert ist eine Struktur, die den Identitätswert enthält. Die Identitätszuordnung ist für jede hochgeladene Zeile/jedes hochgeladene Ereignis vorhanden und wird für jede Zeile entsprechend aufgefüllt.

Die Identity Map ist für jeden Datensatz verfügbar, der ein auf der [ExperienceEvent XDM](https://experienceleague.adobe.com/de/docs/experience-platform/xdm/home)-Klasse basierendes Schema verwendet. Wenn Sie einen solchen Datensatz für eine Customer Journey Analytics-Verbindung auswählen, können Sie entweder ein Feld als primäre ID oder die Identitätszuordnung auswählen:

![](assets/idmap1.png)

Wenn Sie Identity Map auswählen, erhalten Sie zwei zusätzliche Konfigurationsoptionen:

| Option | Beschreibung |
|---|---|
| **[!UICONTROL Primären Identity-Namespace verwenden]** | Mit dieser Option wird Customer Journey Analytics angewiesen, nach der Identität in der Identitätszuordnung zu suchen, die mit dem Attribut `primary=true` markiert ist, und diese Identität als Personen-ID für die entsprechende Zeile zu verwenden. Diese Identität ist der Primärschlüssel, der in Experience Platform für die Partitionierung verwendet wird. Sie ist auch der Hauptkandidat für die Customer Journey Analytics-Personen-ID (je nachdem, wie der Datensatz in einer Customer Journey Analytics-Verbindung konfiguriert ist). |
| **[!UICONTROL Namespace]** | (Diese Option ist nur verfügbar, wenn Sie den Primären ID-Namespace nicht verwenden.) Identity-Namespaces sind eine Komponente von [Experience Platform Identity Service](https://experienceleague.adobe.com/de/docs/experience-platform/identity/features/namespaces). Namespaces dienen als Indikatoren für den Kontext, auf den sich eine Identität bezieht. Wenn Sie einen Namespace angeben, sucht Customer Journey Analytics in der Identitätszuordnung jeder Zeile nach diesem Namespace-Schlüssel und verwendet die Identität unter diesem Namespace als Personen-ID für die entsprechende Zeile. Da Customer Journey Analytics nicht alle Zeilen in einem Datensatz durchsuchen kann, um festzustellen, welche Namespaces vorhanden sind, werden alle möglichen Namespaces im Dropdown-Menü angezeigt. Sie müssen wissen, welche Namespaces in den Daten angegeben sind. Diese Namespaces werden nicht automatisch erkannt. |

{style="table-layout:auto"}

### Identity Map-Randfälle {#id-map-edge}

In dieser Tabelle werden die beiden Konfigurationsoptionen angezeigt, wenn Randfälle vorhanden sind, und wie sie behandelt werden:

| Option | Keine IDs in der Identitätszuordnung vorhanden | Mehrere IDs, keine als primär markiert | Es wurden mehrere IDs als primär markiert | Einzelne ID, als primär markiert oder nicht | Ungültiger Namespace mit einer als primär markierten ID |
|---|---|---|---|---|---|
| **[!UICONTROL Primären Identity-Namespace verwenden] aktiviert**<br/>![&#x200B; Primären Identity-Namespace verwenden](assets/use-primary-identity-namespace.png) | Customer Journey Analytics ignoriert die Zeile. | Customer Journey Analytics ignoriert die Zeile, da keine primäre ID angegeben ist. | Alle unter allen Namespaces als primär markierten IDs werden in eine Liste extrahiert. Sie werden dann alphabetisch sortiert. Bei dieser neuen Sortierung wird der erste Namespace mit seiner ersten ID als Personen-ID verwendet. | Die einzelne ID wird als Personen-ID verwendet. | Obwohl der Namespace möglicherweise ungültig ist (nicht in Adobe Experience Platform vorhanden), verwendet Customer Journey Analytics die primäre ID unter diesem Namespace als Personen-ID. |
| **[!UICONTROL Spezifischer Identity Map-Namespace] ausgewählt**<br/>![&#x200B; Primären Identity-Namespace nicht verwenden](assets/not-use-primary-identity-namespace.png) | Customer Journey Analytics ignoriert die Zeile. | Alle IDs unter dem ausgewählten Namespace werden in eine Liste extrahiert und die erste wird als Personen-ID verwendet. | Alle IDs unter dem ausgewählten Namespace werden in eine Liste extrahiert und die erste wird als Personen-ID verwendet. | Alle IDs unter dem ausgewählten Namespace werden in eine Liste extrahiert und die erste wird als Personen-ID verwendet. | Alle IDs unter dem ausgewählten Namespace werden in eine Liste extrahiert und die erste wird als Personen-ID verwendet. (Bei der Erstellung der Verbindung kann nur ein gültiger Namespace ausgewählt werden. Daher ist es nicht möglich, einen ungültigen Namespace/eine ungültige ID als Personen-ID zu verwenden.) |

{style="table-layout:auto"}

## Berechnen der durchschnittlichen Anzahl von täglichen Ereignissen {#average-number}

Diese Berechnung wird für jeden Datensatz in der Verbindung durchgeführt.

1. Wechseln Sie zum [Abfrage-Service von Adobe Experience Platform](https://experienceleague.adobe.com/de/docs/experience-platform/query/home) und erstellen Sie eine Abfrage.

   Die Abfrage sieht wie folgt aus:

   ```
   Select AVG(A.total_events) from (Select DISTINCT COUNT (*) as total_events, date(TIMESTAMP) from analytics_demo_data GROUP BY 2 Having total_events>0) A;
   ```

   In diesem Beispiel ist „analytics_demo_data“ der Name des Datensatzes.

2. Um alle in Adobe Experience Platform vorhandenen Datensätze anzuzeigen, führen Sie die Abfrage `Show Tables` durch.


>[!MORELIKETHIS]
>
>* [Datenaufnahme – Überblick](/help/data-ingestion/data-ingestion.md)
>* Blog: [Verwenden von Ereignis-, Lookup- und Profildatensätzen in Adobe Customer Journey Analytics](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/how-to-leverage-event-lookup-and-profile-datasets-in-adobe-customer-journey-analytics-12699?lang=de)

