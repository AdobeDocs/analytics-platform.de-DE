---
title: Erstellen oder Bearbeiten einer Conversation Insights-Konfiguration
description: Erfahren Sie, wie Sie Conversation Insights-Konfigurationen konfigurieren.
solution: Customer Journey Analytics
feature: AI Tools
role: Admin, User
autotag-review: '2026-10-02T07:00:50.074Z'
TQID: 'https://experienceleague.adobe.com/yw5FGvOYbxxpcm3CfDyKed1-T7sGFTIRkvRz3Q4xj4I'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ae3aff40-b2f6-4df1-8c01-0b0720d1510f
    internal-label: AI Tools
  - id: d7a261eb-f9ac-4dd6-bd60-1637efcd3d36
    internal-label: Conversation Insights (CJA)
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 113a215e26092c65d6eaf2c321f60d3f3a5015b8
workflow-type: tm+mt
source-wordcount: '1187'
ht-degree: 18%
---
# Erstellen oder Bearbeiten von Konfigurationen

{{release-limited-testing}}

Mit Conversation Insights können Sie Konversationen aus den Agentenerlebnissen analysieren, die Sie Ihren Kunden anbieten. Diese Agentenerlebnisse können auf großen Sprachmodellen (LLM) oder auf menschlichen Konversationen basieren. Beispielsweise ein Chatbot, der mit einem Kunden oder einem Callcenter interagiert.
Mithilfe von Conversation Insights sind Sie in der Lage, die Auswirkungen von Agenten auf tatsächliche Benutzerergebnisse zu verstehen.

Über die Konfigurationsoberfläche für Conversation Insights können Sie schnell eine Konfiguration und die zugehörigen Artefakte (Verbindung, Datenansichten usw.) erstellen oder bearbeiten.

Wenn Sie eine Conversation Insights-Konfiguration erstellen oder bearbeiten, geben Sie die Sandbox und die Ereignis-Datensätze an, die Eingabeaufforderungen, Antworten und Feedback-Daten enthalten. Sie können auch die Customer Journey Analytics-Verbindung auswählen, der Sie diese Datensätze hinzufügen möchten. Und die Datenansicht, der Sie die Metriken und Dimensionen von Conversation Insights hinzufügen möchten.

Nur Systemadministratoren können Conversation Insights-Konfigurationen erstellen oder bearbeiten.

Sie können Konfigurationen über die [Konfigurationsschnittstelle für Conversation Insights](./manage.md) erstellen oder bearbeiten.

## Fehlenden kombinierten Datensatz wiederherstellen

Wenn Sie eine Konfiguration bearbeiten und der für die Konfiguration generierte gemischte Datensatz nicht mehr vorhanden ist, wählen Sie **[!UICONTROL Wiederherstellen]** aus, um den gemischten Datensatz neu zu generieren.


## Konfigurationsschritte

Für jede Konfiguration:

1. Geben Sie im Abschnitt **[!UICONTROL Details]** die folgenden Informationen an:

   ![Details zu Konversations-Insights](assets/conversation-insights-configuration-details.png)

   | Feld | Beschreibung |
   |---------|----------|
   | **[!UICONTROL Name]** | Geben Sie einen Namen für die Konfiguration an. |
   | **[!UICONTROL Sandbox]** | Select Die Experience Platform-Sandbox, die die Eingabeaufforderungen, Antworten und Feedback-Ereignis-Datensätze enthält, die Sie Ihrer Verbindung hinzufügen möchten. Sie werden benachrichtigt, wenn für die ausgewählte Sandbox keine kompatiblen Datensätze verfügbar sind. |

1. Geben Sie im Abschnitt **[!UICONTROL Datensätze]** die folgenden Informationen an:

   ![Datensätze für Konversationserkenntnisse](assets/conversation-insights-configuration-datasets.png)

   | Feld | Beschreibung |
   |---------|----------|
   | **[!UICONTROL Eingabeaufforderung für Ereignisdatensatz]** | Select : Der Datensatz, der die Ereignisdaten zu Eingabeaufforderungen enthält. |
   | **[!UICONTROL Ereignis-Datensatz für Antworten]** | Select : Der Datensatz, der die Antwortereignisdaten enthält. |
   | **[!UICONTROL Feedback-Ereignisdatensatz]** | Select : Der Datensatz, der die Feedback-Ereignisdaten enthält. |

   Wenn ein Datensatz sowohl Eingabeaufforderungen als auch Antworten enthält, wählen Sie denselben Datensatz für den Ereignisdatensatz **[!UICONTROL Eingabeaufforderungen]** und den Ereignisdatensatz **[!UICONTROL Antworten]**.

   Die Option zum [Angeben von gemischten Konversationen](#blend-specification) bis **[!UICONTROL Konfigurieren von gemischten Spezifikationen]** ist nur einmal verfügbar:
   * Diese Konfiguration ist abgeschlossen.
   * Alle Datensätze sind verfügbar.
   * Sie verfügen über [Berechtigungen für Customer Journey Analytics zum Bearbeiten von Verbindungen](/help/technotes/access-control.md).

1. Wenn im Abschnitt **[!UICONTROL Verbindung]** noch keine Verbindung konfiguriert ist, wählen Sie mithilfe von **[!UICONTROL Select a-Verbindung]** eine Verbindung aus.

   ![Conversation Insights-Verbindung](assets/conversation-insights-configuration-connection.png)

   Wenn eine Verbindung bereits konfiguriert ist, wählen Sie ![Bearbeiten](/help/assets/icons/Edit.svg) **[!UICONTROL Bearbeiten]** aus, um eine andere Verbindung auszuwählen.

   ![Konversationseinblicke - Verbindung bearbeiten](assets/conversation-insights-configuration-edit-connection.png)

   Im Dialogfeld **[!UICONTROL Select a]**:

   ![Select-Verbindung für Conversation Insights](assets/conversation-insights-configuration-select-connection.png)

   1. Aktivieren Sie in Select das Kontrollkästchen neben der Verbindung, der Sie die Datensätze für Eingabeaufforderungen, Antworten und Feedback-Ereignisse hinzufügen möchten.
   1. Select **[!UICONTROL Verbindung verwenden]**.

   * Um in der Liste der auszuwählenden Verbindungen zu suchen, verwenden Sie das Feld ![Suche](/help/assets/icons/Search.svg).
   * Um zu konfigurieren, welche Spalten in der Tabelle angezeigt werden sollen, wählen Sie ![ColumnSetting](/help/assets/icons/ColumnSetting.svg) aus. Wählen Sie im Dialogfeld **[!UICONTROL Tabelle anpassen]** die anzuzeigenden Spalten aus. Wählen Sie dann **[!UICONTROL Anwenden]**.

1. Wenn im Abschnitt **[!UICONTROL Datenansichten]** noch keine Datenansichten konfiguriert sind, wählen Sie **[!UICONTROL Select-Datenansichten]**, um Datenansichten auszuwählen.

   Wenn Datenansichten bereits konfiguriert sind, wählen Sie ![Bearbeiten](/help/assets/icons/Edit.svg) **[!UICONTROL Auswahl der Datenansicht bearbeiten]**, um die Auswahl der Datenansichten neu zu konfigurieren.

   Im Dialogfeld **[!UICONTROL Select für mehrere Datenansichten]**:

   ![Select-Datenansichten für Conversation Insights](assets/conversation-insights-configuration-select-data-views.png)

   1. Select : Eine oder mehrere Datenansichten, die Sie für die Conversation Insights-Konfiguration verwenden möchten.

   1. Select **[!UICONTROL Datenansichten verwenden]**, um die Datenansichten zu verwenden. Wählen Sie „Abbrechen“ aus, um abzubrechen.

   * Um in der Liste der auszuwählenden Datenansichten zu suchen, verwenden Sie das Feld ![Suche](/help/assets/icons/Search.svg).
   * Um zu konfigurieren, welche Spalten in der Tabelle angezeigt werden sollen, wählen Sie ![ColumnSetting](/help/assets/icons/ColumnSetting.svg) aus. Wählen Sie im Dialogfeld **[!UICONTROL Tabelle anpassen]** die anzuzeigenden Spalten aus. Wählen Sie dann **[!UICONTROL Anwenden]**.

1. So beenden Sie die Konfiguration:

   * Select **[!UICONTROL Verwerfen]** für eine neue Konfiguration, die nicht erstellt wird.

   * Select **[!UICONTROL Für später speichern]** für eine neue Konfiguration, die Sie speichern möchten, für die Sie jedoch kein Artefakt erstellen möchten (z. B. Aktualisierungen an Datenansichten). Sie können die Konfiguration später erneut aufrufen und die tatsächliche Erstellung der Konfiguration abschließen.

   * Select **[!UICONTROL Erstellen]**, um die neue Konfiguration zu erstellen.

   * Select **[!UICONTROL Speichern]** zum Speichern der geänderten Konfiguration.

   * Select **[!UICONTROL Wiederherstellen]**, um die Konfiguration wiederherzustellen und so einen neuen gemischten Datensatz für die Konfiguration neu zu generieren.

   * Select **[!UICONTROL Beenden]**, um Konfigurationsänderungen zu ignorieren.

## Mischspezifikation


>[!CONTEXTUALHELP]
>id="conversationinsights_blend_specification"
>title="Konfigurieren der Mischspezifikation"
>abstract="Sie können die Mischspezifikation erst bearbeiten, wenn Sie diese Konfiguration für Konversationserkenntnisse abgeschlossen haben, alle Datensätze verfügbar sind und Sie über Customer Journey Analytics-Berechtigungen zum Bearbeiten von Verbindungen verfügen."
>additional-url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/technotes/access-control" text="Zugangssteuerung"


>[!CONTEXTUALHELP]
>id="conversationinsights_dataset_winner"
>title="Datensatzgewinner"
>abstract="Wählen Sie den Datensatz aus, der den Wert für entsprechend benannte Felder (wenn es sich um einen Container handelt) im gemischten Konversationsdatensatz bestimmt."

Nachdem Sie eine Konfiguration erstellt haben, können Sie [konfigurieren, wie Konversationen aus den Eingabeaufforderungen, Antworten, Feedback- und Signal-Datensätzen zusammengeführt werden](/help/conversation-insights/overview.md#how-it-works).

Mit dieser Spezifikation können Sie den Datensatz auswählen, der den Wert für entsprechend benannte Felder (wenn es sich um einen Container handelt) im gemischten Konversations-Datensatz bestimmt.

Beispiel: Wenn Sie möchten, dass der Feldname **[!UICONTROL Produziert von]** im gemischten Konversationsdatensatz anhand dieses ähnlichen benannten Felds im Feedback-Datensatz definiert wird, wählen Sie **[!UICONTROL Feedback-Datensatz]** aus dem Dropdown-Menü **[!UICONTROL Datensatzsieger]** für dieses Feld aus.

So geben Sie die gemischte Konversation an:

1. Select **[!UICONTROL Gemischspezifikation konfigurieren]**.

1. Überprüfen Sie im Dialogfeld **[!UICONTROL Mischspezifikation]** für jeden **[!UICONTROL Feldnamen]** den vorgeschlagenen **[!UICONTROL Datensatzsieger]** und wählen Sie optional einen anderen Datensatz aus.

   * Wählen Sie für jedes aktivierte Feld optional einen anderen **[!UICONTROL Datensatzsieger]** aus. Sie können zwischen dem Datensatz **[!UICONTROL Eingabeaufforderungen]**, dem Datensatz **[!UICONTROL Antworten]** und dem Datensatz **[!UICONTROL Feedback]** wählen.
   * Wählen Sie optional für jedes Container-Feld einen anderen **[!UICONTROL Datensatzsieger]** aus, um alle Felder zu aktualisieren, die zum Container gehören. Sie können zwischen dem Datensatz **[!UICONTROL Eingabeaufforderungen]**, dem Datensatz **[!UICONTROL Antworten]** und dem Datensatz **[!UICONTROL Feedback]** wählen.
   * Für Felder, die von den Unterhaltungsdatensätzen gemeinsam verwendet werden (Eingabeaufforderungen, Antworten, Feedback und Signale), kann kein **[!UICONTROL Datensatzsieger]** ausgewählt werden. Diese Felder sind Teil der folgenden Feldgruppen:

     | Feldname | Feldergruppe | Datensatzgewinner |
     |---|---|---|
     | **[!UICONTROL Eingabeaufforderung]** | `conversation.prompt.*` | **[!UICONTROL Eingabeaufforderung für Datensatz]** |
     | **[!UICONTROL response]** | `conversation.response.*` | **[!UICONTROL Antwortdatensatz]** |
     | **[!UICONTROL Feedback]** | `conversation.feedback.*` | **[!UICONTROL Feedback-Datensatz]** |
     | **[!UICONTROL agentExperience]** | `agentExperience.*` | **[!UICONTROL Antwortdatensatz]** |
     | **[!UICONTROL Signale]** | `conversation.signals.*` | **[!UICONTROL Signaldatensatz]** |

   * Für bestimmte Identitätsfelder wie **[!UICONTROL Konversations-ID]** oder **[!UICONTROL Turn-ID]** ist keine Auswahl von **[!UICONTROL Datensatzsiegern]** verfügbar.

1. Select **[!UICONTROL Speichern]**, um die Spezifikation zu speichern. Select **[!UICONTROL Abbrechen]**, um die Spezifikation aufzuheben.

## Verifizierung der Datenansicht

Die Datenansichten, die Sie in [Konfigurationsschritten](#configuration-steps) konfiguriert haben, haben **[!UICONTROL Konversationserkenntnisse]** als Wert für **[!UICONTROL Integrationen]** in [Datenansichten](/help/data-views/manage-dataviews.md).

Für jede der konfigurierten Datenansichten:

* **Container**: Die Registerkarte [Container](/help/data-views/create-dataview.md#containers) enthält einen neuen **[!UICONTROL Container-Namen]**: **[!UICONTROL Konversation]** mit **[!UICONTROL Anzeigename]**: **[!UICONTROL Container]** als zusätzlichen **[!UICONTROL System]**-**[!UICONTROL Container-Typ]**.
* **Komponenten**: Es werden zusätzliche Schemafeldordner angezeigt. Beispiel: agentExperience und Konversation. Darüber hinaus werden die folgenden Komponenten automatisch hinzugefügt:

  | Metrik | Datentyp des Schemas | Pfad des Schemas |
  |---|---|---|
  | Kunden-Feedback | Zeichenfolge | eventType |
  | Positive Sentiments | Zeichenfolge | Abgeleitete Felder |
  | Empfehlungen | Zeichenfolge | eventType |
  | Wendungen | Zeichenfolge | eventType |

  | Dimensionen | Datentyp des Schemas | Pfad des Schemas |
  |---|---|---|
  | Agent-ID | Zeichenfolge | `agenticExperience.agents.agentID` |
  | Agentenname | Zeichenfolge | `agenticExperience.agents.name` |
  | Concierge-Name | Zeichenfolge | `agenticExperience.name` |
  | Concierge-Version | Zeichenfolge | `agenticExperience.version` |
  | Konversations-ID | Zeichenfolge | `conversation.conversationID` |
  | Konversationsname | Zeichenfolge | `conversation.conversationName` |
  | Name des Konversationssignals | Zeichenfolge | `conversation.signals.name` |
  | Boolescher Wert für Konversationszusammenfassung | Boolesch | `conversation.signals.values.booleanValue` |
  | Konfidenz der Konversationszusammenfassung | Double | `conversation.signals.values.confidence` |
  | Metadatenschlüssel für Konversationszusammenfassung | Zeichenfolge | `conversation.signals.values.metadata.key` |
  | Zahlenwert für Konversationszusammenfassung | Double | `conversation.signals.values.numberValue` |
  | Qualifizierer der Konversationszusammenfassung | Zeichenfolge | `conversation.signals.values.qualifiers` |
  | Signale für Ton der Konversation | Zeichenfolge | `conversation.signals.attributes.tones.values` |
  | Umgebung | Zeichenfolge | `agenticExperience.environment` |
  | Feedback-Klassifizierung | Zeichenfolge | Abgeleitete Felder |
  | Klassifizierung der Feedback-Bewertung | Zeichenfolge | `conversation.feedback.rating.classification` |
  | Zweck des Feedback-Abschnitts | Zeichenfolge | `conversation.feedback.raw.purpose` |
  | Feedback-Quelle | Zeichenfolge | `conversation.feedback.source` |
  | Wortgruppe | Zeichenfolge | `conversation.signals.attributes.subjects.values.phrase` |
  | Rohtext der Antwort | Zeichenfolge | `conversation.response.raw.text` |
  | Antwortquelle | Zeichenfolge | `conversation.response.source` |
  | Sentiment-Klassifizierung | Zeichenfolge | Abgeleitete Felder |
  | Skill-Name | Zeichenfolge | `agenticExperience.agents.skills.name` |
  | Skill-Version | Zeichenfolge | `agenticExperience.agents.skills.version` |
  | Wert | String | `agenticExperience.agents.skills.parameters.value` |


<!--

1. In the Data views dialog, select the checkbox next to one or more data views that you want to use when analyzing Experience Platform audience data within Analysis Workspace. These data views are automatically configured with Experience Platform audience data for reporting.

1. Select **[!UICONTROL Use data views]**.

1. Select **[!UICONTROL Create]** to create the configuration.

   >[!IMPORTANT]
   >
   >Because the profile dataset is updated once per day, audiences are available in Customer Journey Analytics data views on the day after you create the audience analysis configuration.


1. After 24 hours, [view audience dimensions in the data view](#view-audience-dimensions-in-the-data-view) to verify that the audience dimensions are available in the data views that you selected. 


## View audience dimensions in the data view

After you [create an audience analysis configuration](#create-an-audience-analysis-configuration), you can verify that audience dimensions were added to the data views that you selected during the configuration.

To view audience dimensions in the data view, you must be a product profile administrator for the product profile that the data view is assigned to. For more information, see [Access control](/help/technotes/access-control.md).

To view the audience analysis dimensions in the data view:

1. In Customer Journey Analytics, select **[!UICONTROL Data Management]** > **[!UICONTROL Data views]**.

1. In the **[!UICONTROL Dimensions]** section, the following dimensions should now be available:

   * **[!UICONTROL Audience Name]**

   * **[!UICONTROL Audience Origin]**

   * **[!UICONTROL Exited Audience Origin]**

   * **[!UICONTROL Exited Audience Name]**

   Note that each of these dimensions was added to the profile dataset that is associated with the merge policy that you selected during the audience analysis configuration, and each was added to the new lookup dataset that was created.

   ![Audience dimensions available in the data view](assets/audience-analysis-dataview-dataset.png)

1. Use the audience analysis dimensions in Analysis Workspace. 

   Users who have access to use the data view in Analysis Workspace can now see the new dimensions and use them in their analyses. For information about how to use the audience analysis dimensions in Analysis Workspace, see [Analyze Experience Platform audiences in Customer Journey Analytics](/help/connections/audience-analysis/analyze-audiences.md).

-->