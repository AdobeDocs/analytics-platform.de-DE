---
title: Customer Journey Analytics – Aktualisierungen der Dokumentation
description: Listet Inhaltsaktualisierungen für das Customer Journey Analytics-Dokumentationsset auf, die seit Dezember 2019 erfolgt sind.
exl-id: 1cfb9810-e083-4a68-9c58-295e674da8d7
solution: Customer Journey Analytics
feature: Release Notes
autotag-review: '2026-05-19T11:00:09.733Z'
TQID: 'https://experienceleague.adobe.com/hHcvSYqGtYuKbPLvtu2qALBNLA0cogWxEUYxu-ktUvM'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b743a5d9-dc51-41ed-8b2f-86a1f8de430f
    internal-label: Analytics dashboards
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
  - id: e634a07b-b7ca-4af3-a124-3024ce559e17
    internal-label: Workspace panels
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
  - id: eb00932f-4d46-46bc-b1d8-10de7588db8d
    internal-label: Data governance
subfeature_v2:
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: acf1605d9a65fb7b9dde7cd890e3ebfb3acd6274
workflow-type: tm+mt
source-wordcount: '7634'
ht-degree: 90%
---

# Customer Journey Analytics – Aktualisierungen der Dokumentation

Die folgenden Aktualisierungen wurden seit der ersten Erstellung der Customer Journey Analytics-Dokumentation vorgenommen.

## 2026

| Funktion | Beschreibung |
|---|---|
| **Dezember 2026** | |
| Daten transformieren und filtern | Es wurden [Daten transformieren und filtern](/help/getting-started/transform-filter-data.md) hinzugefügt, die die Optionen zum Transformieren und Filtern von Daten in Experience Platform und Customer Journey Analytics vergleichen. Für jede Option wird in dem Artikel erläutert, wo sie im Datenfluss gilt, ob sie sich auf historische Daten und andere Experience Platform-Anwendungen auswirkt und welche Vorteile und Einschränkungen sie hat. |
| Leitplanken für die Zuordnung von B2B-Personen zu Konten | Es wurden [Leitplanken](/help/technotes/guardrails.md) für berichtspflichtige Zeilen pro Konto und für die B2B-Person zum Kontozuordnungs-Lookback-Fenster und zur Wiederholungshäufigkeit hinzugefügt. Entfernte auch doppelte Zeilen und präzisierte die Namen der Datenansichts-Leitplanken. |
| Leitplanken für Zeilen pro Verbindung pro Jahr | Die [Leitplanke für Zeilen pro Verbindung pro Jahr](/help/technotes/guardrails.md#data-transfer-limits) mit höheren Grenzwerten für einige Rechenzentren wurde aktualisiert. |
| **November 2026** | |
| Bei der Aktualisierung auf Customer Journey Analytics Kollegen verwenden | Das [Upgrade von Adobe Analytics auf Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-recommendations.md) wurde mit Links zu neuen Adobe CX Enterprise Coworker-Funktionen aktualisiert, z. B. zum Generieren von Upgrade-Schritten und zum Überprüfen Ihrer Daten. |
| Metrik-Deduplizierungsumfang | Der Warnhinweis wurde entfernt, der angewendet wurde, wenn der Deduplizierungsbereich einer [Metrik auf Person](/help/data-views/component-settings/metric-deduplication.md) festgelegt wurde. Darin wurde angegeben, dass die Metrik nach vollständigen Kalendermonaten ausgewertet wurde. Für eine Metrik mit dem Deduplizierungsumfang „Person“ wird die Deduplizierung jetzt nur noch innerhalb des ausgewählten Reporting-Fensters angewendet. |
| **Oktober 2026** | |
| Leitplanken für Datenansichten | Die [Leitplanke](/help/technotes/guardrails.md) für die maximale Anzahl von Datenansichten für eine Organisation (von 2.000 auf 5.000) wurde aktualisiert. |
| Paid-Media-Daten mit Web-Daten verbinden | [Leitfaden für Anwendungsfälle](/help/use-cases/cross-channel/paid-media-web.md), wie Sie bezahlte Mediendaten mit Web-Daten verbinden. |
| Auswahl für Visualisierungen sperren | Umstrukturierung von [Datenquellen verwalten](/help/analysis-workspace/visualizations/t-sync-visualization.md), um die Konfiguration von Datenquelleneinstellungen von der Sperrung der Auswahl zu trennen. Es wurde auch klargestellt, wie die [Auswahl sperren](/help/analysis-workspace/visualizations/t-sync-visualization.md#lock-selection) funktioniert, wenn eine Visualisierung in Zeilen in einer Freiformtabelle gesperrt ist, einschließlich der Schritte, die passieren, wenn gesperrte Aufschlüsselungszeilen nicht mehr in der Tabelle vorhanden sind. |
| Groß-/Kleinschreibung für Segmentoperatoren | Es wurde klargestellt, dass bei Verwendung von [Standardoperatoren](/help/components/segments/seg-operators.md#standard-operators) die Ergebnisse nicht zwischen Groß- und Kleinschreibung unterscheiden, mit Ausnahme von **[!UICONTROL Übereinstimmungen]** und **[!UICONTROL stimmt nicht überein]**. |
| Tastaturnavigation für Tabellenspalten | Es wurde dokumentiert, wie die [Größe](/help/analysis-workspace/workspace-faq/aw-accessibility.md#resize-columns) geändert und [Tabellenspalten in Analysis Workspace mithilfe der Tastatur neu angeordnet werden können, einschließlich Rückmeldung durch Bildschirmlesehilfen. &#x200B;](/help/analysis-workspace/workspace-faq/aw-accessibility.md#rearrange-columns)Es wurde auch ein Abschnitt [Tabellenspaltenaktionen](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#table-column-actions) zu Hotkeys hinzugefügt. |
| KI-Assistent und Data Insights Agent durch Kollegen ersetzt | Die Artikel zum KI-Assistenten und zu Data Insights Agent wurden entfernt. Adobe CX Enterprise Coworker ersetzt beide Funktionen. Weitere Informationen finden Sie unter [Analysieren von Daten mit dem Kollegen-Chat](https://experienceleague.adobe.com/de/docs/coworker/content/chat/use-cases/data-insights/analytics-overview). Die [Customer Journey Analytics-Funktionsunterstützung](/help/getting-started/aa-vs-cja/cja-aa.md#cja-not-aa) wurde ebenfalls aktualisiert, um die Änderung widerzuspiegeln. |
| Bezahlter Content Analytics-Medienkanal | Umfassende [Dokumentation](/help/content-analytics/config/paid-media.md) zur automatischen Konfiguration von Datensätzen und Datenansichtskomponenten, die aus der Verwendung eines Paid-Media-Quell-Connectors (wie Google Ads oder Meta Ads) und der Konfiguration und Aktivierung des Paid-Media-Kanals von Content Analytics resultieren. |
| Konversationserkenntnisse | [Dokumentation](/help/conversation-insights/overview.md) für Conversation Insights. |
| Brand Visibility | Die Dokumentation zur [eingehenden Markensichtbarkeit-Integration](/help/integrations/bv/bv.md#inbound-integration) wurde mit weiteren Details aktualisiert. |
| **September 2026** | |
| Journey-Leinwandvergleich bei Pfeilen und Fallout | Die Einstellung &quot;[!UICONTROL Vergleichen mit]&quot; in [Konfigurieren einer Journey-Arbeitsflächen-Visualisierung](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings) wurde aktualisiert, um anzuzeigen, dass die prozentuale Änderung zwischen Datumsbereichen jetzt auf jedem Knoten, Pfeil und Fallout auf der Journey angezeigt wird. |
| Integrierte Blog-Beiträge | Folgende Blog-Beiträge wurden eingefügt:<ul><li>[Das vollständige Playbook für die Verarbeitung von „Kein Wert“ in Adobe CJA](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/the-complete-playbook-for-handling-no-value-in-adobe-cja-12769?lang=de#M598)</li><li>[Detaillierte Einblicke in die Anwendungsfälle für den Datenausgang von Adobe Experience Platform und Customer Journey Analytics](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/adobe-experience-platform-customer-journey-analytics-data-egress-use-cases-deep-dive-12725?lang=de)</li></ul>in unserem [Datenexport](/help/use-cases/data-export/overview.md)-Anwendungsfällen und einem neuen [Artikel zu Anwendungsfällen ohne Wert](/help/use-cases/data-views/no-value.md). |
| Neue Tastenkombinationen zum Ändern der Größe | Mit den neuen Tastaturbefehlen in Analysis Workspace können Sie jetzt die Größe eines Bedienfelds oder einer Visualisierung [ändern](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#resize-panel-or-visualization), die breiter, schmaler, größer oder kleiner ist. |
| **August 2026** | |
| Es wurden Informationen zum Aktualisieren von Zielgruppen klargestellt | Beim [Veröffentlichen von Zielgruppen](/help/components/audiences/publish.md#audience-builder) wurde klargestellt, dass die Anzahl der Zielgruppen, für die eine Aktualisierung geplant werden kann, von Ihrer Customer Journey Analytics-Berechtigung abhängt und zwischen 75 und 150 liegt. |
| **Juli 2026** | |
| Brand Visibility | Dokumentation für die Integration der eingehenden [Markensichtbarkeit-Daten](/help/integrations/bv/bv.md#inbound-integration). |
| Benutzeroberfläche | Aktualisierungen der Dokumentation zur [Benutzeroberfläche](/help/connections/manage-connections.md#usage) für Verbindungen. |
| Analyse der Unterereignisse | Dokumentation für [Analyse von Unterereignissen](/help/components/segments/sub-event.md) und [benutzerdefinierte Container](/help/data-views/create-dataview.md#custom-containers). |
| Inline-Klassifizierungen | Dokumentation für [Inline-Klassifizierungen](/help/analysis-workspace/visualizations/freeform-table/column-row-settings/table-settings.md#inline-classifications). |
| **Juni 2026** | |
| Neuer GA4-Leitfaden | [Übergang von Google Analytics 4 zu Customer Journey Analytics](https://experienceleague.adobe.com/de/docs/analytics-platform/using/compare-aa-cja/ga-to-cja/home) hinzugefügt. |
| **Mai 2026** | |
| JavaScript-Bibliothek für Content Analytics | Dokumentation zur Implementierung von Content Analytics für den Web-Kanal mithilfe der [Content Analytics-JavaScript-Bibliothek](/help/content-analytics/config/tags-agnostic.md) ohne Experience Platform-Datenerfassungs-Tags. |
| Überlegungen zu Data Mirror | [Dokumentation](/help/data-mirror/considerations.md), in der Faktoren beschrieben werden, die Sie beim Einrichten von [Data Mirror-Datensätzen](/help/data-mirror/data-mirror.md) berücksichtigen sollten. |
| Content Analytics – Mobiler Kanal | Aktualisierungen der [Content Analytics-Dokumentation](/help/content-analytics/content-analytics.md), um die Funktionen und die Konfiguration des mobilen Kanals von Content Analytics zu beschreiben. |
| **April 2026** | |
| Richtlinien für abgeleitete Felder | Ein Artikel mit [Richtlinien](/help/use-cases/data-views/derived-fields/guidelines.md) (Best Practices, Schutzmechanismen und häufige Fallstricke) für die Arbeit mit abgeleiteten Feldern wurde hinzugefügt. |
| Fehlende Dokumentation für zwei Datensätze hinzugefügt, die bei der Integration von Journey Optimizer einbezogen werden können | [Zwei zusätzliche vom System und nicht profilgenerierte Datensätze](/help/integrations/ajo.md#high-throughput-add-on-datasets) werden in die Verbindung aufgenommen, wenn das Add-on für Transaktionsnachrichten mit hohem Durchsatz für Ihre IMS-Organisation aktiviert ist. |
| Aktualisierte Anwendungsfälle für die Kohortenanalyse | Auf der Grundlage des Feedbacks wurden Analysis Workspace-Beispiele zu den Anwendungsfällen der Kohortenanalyse hinzugefügt. |
| **März 2026** | |
| Aufschlüsseln eines Panels | Die Dokumentation um den [Ablagebereich für ein Panel](/help/analysis-workspace/c-panels/panels.md#drop-zone) wurde neu strukturiert, um die neue Funktion [Aufschlüsseln](/help/analysis-workspace/c-panels/panels.md#break-down-a-panel) zu unterstützen. |
| Technote zu fehlerhaften IDs (BAVIDs) | Neue [Technote zu fehlerhaften IDs](/help/technotes/badids.md). In der Technote wird erläutert, wie eine fehlerhafte ID definiert wird, wo in der Customer Journey Analytics-Benutzeroberfläche fehlerhafte IDs verwendet werden und wie Daten in Ihrer Verbindung auf fehlerhafte IDs untersucht werden. |
| Neugestaltung der Datensatzvorschau in Verbindungen | Die Dokumentation für ein verbessertes Datenvorschau-Erlebnis beim [Hinzufügen](/help/connections/create-connection.md#add-datasets) oder [Bearbeiten](/help/connections/create-connection.md#edit-a-dataset) von Datensätzen in einer personenbasierten Verbindung wurde aktualisiert, einschließlich der Dokumentation zum zusätzlichen [Zuordnen von Vorschauinformationen](/help/stitching/use-stitching-ui.md#datasets-preview) für Datensätze mit aktivierter Zuordnung. |
| Content Analytics-Miniaturen und -Vorschauen | Dokumentation zu [Miniaturen](/help/content-analytics/report/report.md#thumbnails) und [Vorschauen](/help/content-analytics/report/report.md#previews) für zusätzliche Visualisierungen in Content Analytics. |
| **Februar 2026** | |
| Überschreibungen des Headers | Dokumentation zur zusätzlichen [Konfiguration von Header-Überschreibungen](/help/content-analytics/config/guided.md#header-overrides) für Content Analytics. |
| Schutzmechanismus für berechnete Metriken | Der [Schutzmechanismus für die maximale Anzahl berechneter Metriken für eine Organisation](/help/technotes/guardrails.md#segments-and-calculated-metrics) wurde aktualisiert. Der Maximalwert beträgt jetzt 50.000. |
| Eigenständige Content Analytics-Konfiguration | Eine Dokumentation für eine [eigenständige Konfiguration von Content Analytics](/help/content-analytics/config/standalone.md) wurde hinzugefügt. |
| **Januar 2026** | |
| Schema planen | Wesentliche Informationen und Kontext für die [Planung eines Schemas zur Verwendung mit Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-schema-architect.md) wurden hinzugefügt. |


## 2025

| Funktion | Beschreibung |
| --- | --- |
| **Dezember 2025** | |
| Auswirkungen von Sandbox-Änderungen | Die Auswirkungen des Löschens oder Zurücksetzens einer Sandbox wurden zum Artikel [Auswirkungen des Löschens und Zurücksetzens](/help/technotes/deletion.md) hinzugefügt. |
| **November 2025** | |
| Schutzmechanismus für Zeilen pro Tag in einer Verbindung | Es wurden [Informationen zu Leitlinien für Datenübertragungsbeschränkungen](/help/technotes/guardrails.md) bezüglich der maximalen durchschnittlichen Anzahl von Zeilen pro Tag in einer Verbindung hinzugefügt. |
| **Oktober 2025** | |
| Verwalten Sie den Zugriff auf den Data Insights Agent | Die [Berechtigungsanforderungen und der Prozess zum Aktivieren von Datenansichten](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2c-overview/data-analysis-ai) wurden aktualisiert. |
| Attributionskonfiguration | Zusätzliche Aktualisierungen, um die neuen Attributionskonfigurationsoptionen für Modell, Container und Lookback-Fenster widerzuspiegeln. |
| Aufnehmen und Verwenden von Experience Platform-Zielgruppen | Der Artikel zu Anwendungsfällen im Zusammenhang mit der [Aufnahme und Verwendung von Experience Platform-Zielgruppen](/help/use-cases/data-ingestion/ingest-aep-segments.md) wurde aktualisiert. |
| Bereiten Sie Ihre Organisation auf das Upgrade auf Customer Journey Analytics vor | Es wurden Informationen zum [Vorbereiten einer Organisation für das Upgrade auf Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-org-readiness.md) hinzugefügt. |
| Bericht zu LLM- und KI-generiertem Traffic | Es wurde ein [Artikel zu Anwendungsfällen](/help/use-cases/data-views/derived-fields/ai-traffic.md) hinzugefügt, in dem beschrieben wird, wie Sie auf Grundlage von abgeleiteten Feldern über LLM- und KI-generierten Traffic berichten. Der Artikel basiert auf dem Blog-Artikel zu [Tracking und Analyse von LLM- und KI-generiertem Traffic in Adobe Customer Journey Analytics](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/tracking-and-analyzing-llm-and-ai-generated-traffic-in-adobe/ba-p/771967?profile.language=de). |
| **September 2025** | |
| Daten vor 1900 | Ein [Hinweis](/help/connections/create-connection.md#datasets), wie Daten vor 1900 von Customer Journey Analytics verarbeitet werden, wurde hinzugefügt. |
| Echtzeit-Reporting | Es wurde Dokumentation zum [Echtzeit-Reporting](/help/components/real-time/real-time.md) in Customer Journey Analytics hinzugefügt. |
| Benutzeroberfläche | Es wurde eine Dokumentation für die aktualisierte [Benutzeroberfläche](/help/connections/manage-connections.md#usage) in Verbindungen hinzugefügt. |
| Verknüpfen von Journey Optimizer-Datensätzen | Dokumentierte [Liste der automatisch generierten Journey Optimizer-Datensätze](/help/stitching/overview.md#journey-optimizer-datasets), die beim Zusammenfügen verwendet werden können. |
| Kontext-Labels | Es wurden weitere Hintergrundinformationen zur Verwendung und zum Zweck von [Kontext-Labels](/help/data-views/component-settings/overview.md#context-labels) in Datenansichtskomponenten hinzugefügt. |
| **August 2025** | |
| Neue Integration mit Adobe Advertising | Es wurden Informationen zur [Integration mit Adobe Advertising](/help/integrations/advertising.md) hinzugefügt. |
| Neue abgeleitete Feldfunktionen | Dokumentation für die neuen abgeleiteten Feldfunktionen: [Datumsberechnung](/help/data-views/derived-fields/derived-fields.md#date-math), [Tiefe](/help/data-views/derived-fields/derived-fields.md#depth) und [Typecast](/help/data-views/derived-fields/derived-fields.md#typecast). |
| **Juli 2025** | |
| Debugger | Neuer Artikel zum Aktivieren, Verwenden und Deaktivieren des Projekt-Debuggers in Analysis Workspace. |
| Empfehlung zur Leistung der Flussvisualisierung | Informationen wurden hinzugefügt, die darauf hinweisen, dass sich die Anzeige von mehr als 10 erweiterten Knoten in einer einzigen Flussvisualisierung auf die Reporting-Zeit auswirken kann. |
| Alternative Methode, um der Adobe Azure-App Zugriff auf Ihren Schlüssel zu gewähren | Informationen zum Gewähren von Berechtigungen per Autorisierungseinverständnis beim [Einrichten von kundenseitig verwalteten Schlüsseln](/help/privacy/cmk.md#set-up-customer-managed-keys-for-customer-journey-analytics-on-azure) für Customer Journey Analytics auf Azure wurden hinzugefügt. |
| **Juni 2025** | |
| Neue Tastaturbefehle | Neue Tastaturbefehle in Analysis Workspace ermöglichen jetzt das [Verschieben von Workspace-Panels](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#move-panel-actions) in einem Projekt nach oben und unten. |
| **Mai 2025** | |
| Customer Journey Analytics [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} | Dokumentationsentwurf zur kommenden Customer Journey Analytics B2B Edition, einschließlich: <ul><li>neuer [Übersicht](/help/getting-started/cja-b2b-edition.md), [Konzepten und Funktionen](/help/getting-started/cja-b2b-concepts-features.md), [Schnellstartanleitung](/help/getting-started/cja-b2b-quick-start-guide.md), [Übergangshandbuch](/help/getting-started/cja-b2b-transition.md) und Artikeln zu [Anwendungsfällen](/help/use-cases/b2b/b2b-edition/use-cases-overview.md) sowie</li><li>zahlreichen Aktualisierungen der vorhandenen Dokumentation.</li></ul>Die Dokumentation, die Artikel und die Funktionen von Customer Journey B2B Edition sind mit dem Badge [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} gekennzeichnet. |
| Validieren der Zuordnung | Es wurde Dokumentation hinzugefügt, um zu [validieren](/help/stitching/validate.md), wie die Identitätszuordnung die Erfolgsraten der Authentifizierung und die Gesamtleistung der Personenidentifizierung beeinflusst. |
| Dimension „Ereignistiefe“ | Dokumentation zur neuen Dimension „Ereignistiefe“ als Teil der [Standarddimensionen](/help/components/dimensions/overview.md#standard-dimensions) einer Datenansicht. |
| **April 2025** | |
| Höhere Limits für vollständige Tabellenexporte | Die [Anzahl der Spalten](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/export/export-cloud#comparison-of-full-table-export-in-customer-journey-analytics-to-data-warehouse-in-adobe-analytics), die Kundinnen und Kunden für vollständige Tabellenexporte zur Verfügung steht, wurde von 5 Dimensionen und 5 Metriken auf 10 Dimensionen und 10 Metriken erhöht. |
| Verbindungen | Die Dokumentation zu Customer-Journey-Verbindungen wurde für die kommende Customer Journey Analytics B2B Edition überarbeitet und aktualisiert. |
| Anwendungsfall für Produkt-Analyse | Es wurde die [Produktanalyse in Customer Journey Analytics](/help/use-cases/product-analysis.md) hinzugefügt. |
| Freigegebene Metriken und Dimensionen | Es wurde eine Dokumentation für die Funktion [Freigegebene Metriken und Dimensionen](/help/data-views/shared-metrics-dimensions/smd-overview.md) hinzugefügt. |
| Report Builder | Die Dokumentation zum [Report Builder](/help/report-builder/rb-overview.md) wurde überarbeitet und aktualisiert. |
| Nutzung anzeigen und verwalten | Die Dokumentation zur [Anzeige](/help/connections/manage-connections.md#usage) und [Verwaltung](/help/technotes/estimate-usage.md) der Customer Journey Analytics-Nutzung wurde überarbeitet |
| Adobe Content Analytics | Mit [Content Analytics](/help/content-analytics/content-analytics.md) können Sie schnell und einfach große Mengen an Inhaltsdaten untersuchen, um Trends aufzudecken, Anomalien zu erkennen, Content-Ermüdung zu identifizieren und Erkenntnisse aus der Bereitstellung von Inhalten zu gewinnen. |
| Aktualisierte XDM-Felder zum Erfassen von Streaming-Mediendaten in Adobe Experience Platform | Beim Erfassen von Streaming-Mediendaten in Adobe Experience Platform sollten die XDM-Feldpfade unter der Überschrift „XDM-Feldpfad“ in der Dokumentation zu den Streaming-Medienparametern nicht mehr verwendet werden. Diese Feldpfade befinden sich auf den folgenden Seiten und sind als „veraltet“ gekennzeichnet: [Audio- und Videoparameter](https://experienceleague.adobe.com/de/docs/media-analytics/using/implementation/variables/audio-video-parameters), [Anzeigenparameter](https://experienceleague.adobe.com/de/docs/media-analytics/using/implementation/variables/ad-parameters), [Kapitelparameter](https://experienceleague.adobe.com/de/docs/media-analytics/using/implementation/variables/chapter-parameters), [Player-Statusparameter](https://experienceleague.adobe.com/de/docs/media-analytics/using/implementation/variables/player-state-parameters) und [Qualitätsparameter](https://experienceleague.adobe.com/de/docs/media-analytics/using/implementation/variables/quality-parameters). |
| Media Collection: Updates des Adobe-Quell-Connectors für das neue Media Reporting XDM | Der Analytics Source Connector ordnet Streaming-Mediendaten in Adobe Analytics automatisch den Feldern zu, die vom Web SDK verwendet werden. Zuvor wurden die Daten sowohl den alten als auch den neuen Speicherorten zugeordnet, in Zukunft wird jedoch nur der neue Speicherort verwendet. [Weitere Informationen](https://experienceleague.adobe.com/de/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| Terminologieänderung: „Filter“ in „Segmente“ | Zuvor wurden in Adobe Customer Journey Analytics Segmente als „Filter“ bezeichnet. Diese Terminologie wurde nun an Adobe Analytics angepasst. „Filter“ werden jetzt als „Segmente“ bezeichnet. (Natürlich werden Suchfilter weiterhin als „Filter“ bezeichnet.) Die Benutzeroberfläche und die Dokumentation wurden aktualisiert. |
| **März 2025** | |
| Anwendungsfälle für Quantum Metric | Es wurden Anwendungsfälle für die Erfassung von Daten aus der [Quantum Metric](/help/use-cases/third-party/quantum-metric/qm-overview.md) hinzugefügt. |
| Vorlage „Produktnutzung“ | Mit einer neuen Workspace-Vorlage können Sie anzeigen, wie das Customer Journey Analytics-Produkt in Ihrer Organisation verwendet wird. [Weitere Informationen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/templates/use-templates). |
| Leitfaden für das Upgrade auf Customer Journey Analytics | Ermöglicht die Erstellung eines schrittweisen Leitfadens für das Upgrade von Adobe Analytics auf Customer Journey Analytics. Um mit der Erstellung Ihres benutzerdefinierten Leitfadens zu beginnen, melden Sie sich bei [!DNL Customer Journey Analytics] an und wählen Sie dann auf der Registerkarte **[!UICONTROL Arbeitsbereich]** die Option **[!UICONTROL Upgrade auf Customer Journey Analytics]** aus. [Weitere Informationen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/compare-aa-cja/upgrade-to-cja/cja-upgrade-recommendations#upgrade-process) |
| Aktualisierungen des Zeileneintrags „Kein Wert“ in numerischen Dimensionen | Bei numerischen Dimensionen können Sie dank dieser Aktualisierung das Dimensionselement „Kein Wert“ in einem Segment verwenden und eine Aufschlüsselung in einem Bericht für den Zeileneintrag „Kein Wert“ durchführen. [Weitere Informationen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-dataviews/component-settings/no-value-options#numeric) |
| Mediensammlung: Adobe-Quell-Connector-Aktualisierungen für neues Medien-Reporting-XDM | Der Analytics Source Connector ordnet Streaming-Mediendaten in Adobe Analytics automatisch den Feldern zu, die vom Web SDK verwendet werden. Zuvor wurden die Daten sowohl den alten als auch den neuen Speicherorten zugeordnet, in Zukunft wird jedoch nur der neue Speicherort verwendet. [Weitere Informationen](https://experienceleague.adobe.com/de/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| **Februar 2025** |  |
| Mediensammlung: Adobe-Quell-Connector-Aktualisierungen für neues Medien-Reporting-XDM | Der Analytics Source Connector [ordnet Streaming-Mediendaten in Adobe Analytics](https://experienceleague.adobe.com/de/docs/analytics/implementation/aep-edge/xdm-var-mapping?lang=de) automatisch den Feldern zu, die vom Web SDK verwendet werden. Zuvor wurden die Daten sowohl den alten als auch den neuen Speicherorten zugeordnet, in Zukunft wird jedoch nur der neue Speicherort verwendet. |
| BI-Erweiterung – Erweiterte Unterstützung | Die BI-Erweiterung für Customer Journey Analytics unterstützt jetzt [Looker, Jupyter Notebook und R Studio](/help/use-cases/data-views/bi-extension-usecases.md). |
| **Januar 2025** |  |
| Das Erlebnis zur Nutzung von Verbindungen wurde aktualisiert | Die Registerkarte [Nutzung](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-connections/manage-connections?lang=de#connections-usage) unter „Verbindung“ bietet jetzt erweiterte Visualisierungen für diese Arten von berichtsfähigen Zeilen: Kern-, aufgenommene und historische Daten. Sie können die Nutzungsdaten auch nach Verbindung, Datensatz, Sandbox oder Tag anzeigen und aufschlüsseln. |
| Nutzungsmetriken | Die Dokumentation zur verbesserten Benutzeroberfläche [Nutzungsmetriken](/help/connections/manage-connections.md#usage) wurde aktualisiert. |
| Produktnutzung | [Produktnutzung](https://experienceleague.adobe.com/de/docs/analytics-platform/using/tools/product-usage/usage-overview) zeigt Ihnen, wie Ihre Organisation Customer Journey Analytics verwendet. |
| Geführte Analyse | Die Dokumentation wurde mit Angaben zur Verfügbarkeit der [geführten Analyse](/help/guided-analysis/overview.md) innerhalb der geführten Analyse aktualisiert. |
| Dokumentation zur Verwendung benutzerdefinierter Vorlagen aus Customer Journey Analytics auf der Seite „Berichte“ in Journey Optimizer | Sie können jetzt die neue Berichterstellungsoberfläche in Adobe Journey Optimizer anpassen, indem Sie [eine Vorlage in Customer Journey Analytics erstellen oder bearbeiten](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/templates/create-templates?lang=de) und anschließend die Vorlage speichern, um sie auf der Seite „Berichte“ in Journey Optimizer zu verwenden. Zuvor konnte die neue Berichterstellungsoberfläche in Adobe Journey Optimizer nicht angepasst werden. |
| Vorlagen in Analysis Workspace | In Customer Journey Analytics sind jetzt [vordefinierte Vorlagen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/templates/use-templates) und [Unternehmensvorlagen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/templates/create-templates?lang=de) verfügbar. |
| Intelligente Beschriftungen v2 | [Intelligente Beschriftungen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/visualizations/intelligent-captions?lang=de) werden jetzt für die folgenden Visualisierungen unterstützt: Mehrzeilig, Balken, Horizontalbalken, Ringdiagramme, Fläche, Fluss und Fallout. Sie können auswählen, ob alle intelligenten Beschriftungen gleichzeitig in einer erweiterten Ansicht angezeigt werden sollen, oder Sie können einzelne intelligente Beschriftungen einzeln anzeigen. |

## 2024

| Funktion | Beschreibung |
| --- | --- |
| **November 2024** | |
| Anwendungsfälle für BI-Erweiterungen | Dokumentation zu mehreren [Anwendungsfällen für BI-Erweiterungen](/help/use-cases/data-views/bi-extension-usecases.md) für BI-Tools wie Power BI Desktop und Tableau Desktop. |
| Zuordnungen und Datenschutzanfragen | Es wurde ein Hinweis zu [bevorstehenden Änderungen des Verfahrens zum Aufheben der Zuordnung](/help/stitching/faq.md#frequently-asked-questions) hinzugefügt, die sich aufgrund von Datenschutzanfragen ergeben. |
| **Oktober 2024** | |
| Visualisierung der Journey-Arbeitsfläche | Die [Journey-Arbeitsfläche](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/visualizations/journey-canvas/journey-canvas?lang=de) ist eine Visualisierung in Analysis Workspace, mit der Sie analysieren können, wie Benutzende eine definierte Journey durchlaufen oder aus dieser aussteigen. |
| Asset-Übertragung | Diese Funktion ermöglicht die [Übertragung der Eigentümerschaft](https://experienceleague.adobe.com/de/docs/analytics-platform/using/tools/asset-transfer/transfer-assets) an Komponenten wie Projekten, Segmenten und berechneten Metriken auf andere Benutzende, um Kontinuität und einen angemessenen Zugriff sicherzustellen. |
| Verbesserte Benutzeroberfläche „Nutzung“ | Der Artikel zur verbesserten Benutzeroberfläche wurde aktualisiert, um die [Verwendung aufgenommener und berichtsfähiger Zeilen über alle Verbindungen hinweg](/help/connections/manage-connections.md#usage) anzuzeigen. |
| Gemeinsam verwendete Geräte | Es wurde ein [Anwendungsfall-Artikel](/help/use-cases/stitching/shared-devices.md) hinzugefügt, der Informationen zu gemeinsam verwendeten Geräten bietet. Außerdem wird erklärt, wie Daten von gemeinsam verwendeten Geräten mithilfe von Zuordnungen gehandhabt und eingeschränkt werden und wie sich gemeinsam verwendete Geräte auf Daten auswirken. Hierzu wird der Abfrage-Service genutzt. |
| Neue Informationen zu Anfragefaktoren in der Leistung von Analysis Workspace | In einem neuen Abschnitt [Anfragefaktoren](/help/technotes/optimizing-performance.md#request-factors) im Artikel [Optimieren der Leistung von Analysis Workspace](/help/technotes/optimizing-performance.md) wird erläutert, wie Anfragen verarbeitet werden und welche Faktoren die Verarbeitungszeiten beeinflussen. |
| Workspace und Komponenten | Die Dokumentation zu Analysis Workspace-Projekten (Projekte, Visualisierungen und Panels) und Komponenten (Anmerkungen, Dimensionen, berechnete Metriken, Segmente, Datumsbereiche, Warnmeldungen, geplante Projekte und Zielgruppen) wurde aktualisiert. |
| Geführte Analyse | Die Dokumentation wurde mit der Verfügbarkeit der [geführten Analyse](/help/guided-analysis/overview.md) von Analysis Workspace aus aktualisiert. |
| Aktualisierung der Zielgruppen-Dokumentation | Beim [Erstellen einer Zielgruppe](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-components/audiences/publish?lang=de) aus einer Visualisierung in Analysis Workspace werden Panel- und Spaltensegmente nun als zusätzliche Kriterien einbezogen. |
| **September 2024** | |
| Aktualisierung der Zusammenfassungsdaten | Die Zusammenfassungsdatenartikel wurden mit Informationen zur ordnungsgemäßen Verwendung von [Lookup-Daten](/help/data-views/summary-data.md#lookup-data) bei der Berichterstellung für Zusammenfassungsdaten aktualisiert. |
| Aktualisierung der BI-Erweiterung | Der Abschnitt [Standardwerte und Begrenzungen](/help/data-views/bi-extension.md#defaults-and-limitations) wurde zur Dokumentation zur BI-Erweiterung hinzugefügt. |
| Warnhinweise | Es wurde eine Dokumentation für die Funktion [Warnhinweise](/help/components/c-intelligent-alerts/intelligent-alerts.md) hinzugefügt, die jetzt in Customer Journey Analytics verfügbar ist. |
| Zusätzliche Informationen in der Spalte „Verwendet in“ im Manager für berechnete Metriken und im Segment-Manager | Die Spalte „Verwendet in“ im [Manager für berechnete Metriken](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager?lang=de) und im [Segmemt-Manager](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-components/cja-filters/manage-filters?lang=de) enthält die folgenden neuen Reporting-Bereiche: Report Builder und Ad-hoc-Komponenten. |
| **August 2024** | |
| Beispiel für ein B2B-Projekt | Es wurde ein [Anwendungsfall](/help/use-cases/b2b/example.md) hinzugefügt, in dem beschrieben wird, wie B2B-Daten auf Profilebene (Person) eingerichtet, konfiguriert und in Berichten verwendet werden, wobei die neue Funktion zur [Transformation von Datensätzen für B2B-Suchvorgänge](/help/connections/transform-datasets-b2b-lookups.md) verwendet wird. |
| Die Anwendungsfälle für den Datenexport wurden aktualisiert | Es wurden ausführlichere Abfragebeispiele zu [Abfrage-Service (Data Distiller) und Export-Datensätzen](/help/use-cases/data-export/queryservice-export-datasets.md) hinzugefügt, um zu veranschaulichen, wie die Attribution sitzungsübergreifend mithilfe eines Lookback-Fensters ordnungsgemäß angewendet wird. |
| Zusammenfassungsdaten | Es wurde eine Dokumentation zu [Zusammenfassungsdaten](/help/data-views/summary-data.md), [Einstellungen für die Komponenten von Zusammenfassungsdatengruppen](/help/data-views/component-settings/summary-data-group.md) und einem [Anwendungsfall für Zusammenfassungsdaten](/help/use-cases/data-views/summary-data.md) hinzugefügt. |
| **Juli 2024** | |
| Informationen zu schnell berechneten Metriken hinzugefügt | Die Informationen in [Metriken](/help/components/apply-create-metrics.md) wurden aktualisiert, um den Unterschied zwischen [berechneten Metriken, die im Generator für berechnete Metriken erstellt werden](/help/components/apply-create-metrics.md#create-calculated-metrics-for-all-projects), und [Metriken, die in einem einzelnen Projekt als schnell berechnete Metriken erstellt werden](/help/components/apply-create-metrics.md#create-calculated-metrics-for-a-single-project), zu klären. Darüber hinaus wurden weitere Details dazu hinzugefügt, wie schnell berechnete Metriken erstellt werden.<p>Berechnete Metriken, die im Generator für berechnete Metriken erstellt werden, stehen in der Komponentenliste zur Verfügung und können in der gesamten Organisation auf Projekte angewendet werden. Demgegenüber sind berechnete Metriken, die als schnell berechnete Metriken erstellt werden, nur in dem Projekt verfügbar, in dem sie erstellt wurden.</p><p>Außerdem wurden Informationen in [Erstellen von Metriken](/help/components/calc-metrics/cm-workflow/cm-build-metrics.md) aktualisiert, um ähnliche Klarstellungen vorzunehmen.</p> |
| Deduplizierungsfunktion für abgeleitete Felder | Es wurde eine Dokumentation für die Funktion [Deduplizieren](/help/data-views/derived-fields/derived-fields.md#deduplicate) für das abgeleitete Feld hinzugefügt. |
| Aktualisierte allgemeine Fehlermeldungen | Es wurden kleinere Aktualisierungen an den [allgemeinen Fehlermeldungen](/help/analysis-workspace/workspace-faq/error-messages.md) vorgenommen. |
| **Juni 2024** | |
| Aktualisierter Produktname, der sich auf die Funktion zum Streaming von Medien bezieht | Instanzen von „Media Analytics“ und „Streaming Media“ wurden durch den Namen „Add-on für Streaming Media Collection“ und „Streaming Media Collection“ ersetzt, wenn auf die Reihe von Funktionen zum Streaming von Medien verwiesen wird, die Streaming-Mediendaten erfassen und in Analysis Workspace anzeigen. <p>Diese Aktualisierungen sind in der gesamten Dokumentation zu Customer Journey Analytics sowie in der [Dokumentation zu Streaming Media Collection](https://experienceleague.adobe.com/de/docs/media-analytics/using/media-overview) verfügbar.</p> |
| Grafikbasierte Zuordnung | Die [Dokumentation zur Zuordnung](/help/stitching/overview.md) wurde mit der Einführung der grafikbasierten Zuordnung aktualisiert und umstrukturiert. |
| KI-Assistent | Es wurde eine [Dokumentation](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-overview/cja-b2c-overview/ai-assistant) zum KI-Assistenten für Customer Journey Analytics hinzugefügt. |
| Transformieren der Datensätze für B2B-Suchvorgänge | Es wurde eine Dokumentation hinzugefügt, in der beschrieben wird, wie Sie [personenbasierte Suchen nach B2B-Daten](/help/connections//transform-datasets-b2b-lookups.md) (einschließlich Konten, Opportunitys, Marketing-Listen und Kampagnen) mithilfe der Transformation von B2B-Lookup-Datensätzen unterstützen. |
| Abgeleitete Feldfunktionen und Funktionsvorlagen | Es wurde eine Dokumentation zu den zusätzlichen abgeleiteten Feldfunktionen ([Mathematik](/help/data-views/derived-fields/derived-fields.md#math), [Weiter oder zurück](/help/data-views/derived-fields/derived-fields.md#next-or-previous) und [Zusammenfassen](/help/data-views/derived-fields/derived-fields.md#summarize)) und [Funktionsvorlagen](/help/data-views/derived-fields/derived-fields.md#function-templates) hinzugefügt. |
| **Mai 2024** | |
| Target-Integration | Es wurde ein [Artikel zum Abschnitt „Adobe-Integration“](/help/integrations/at.md) über die Integration von Target in Customer Journey Analytics hinzugefügt. |
| Erforderliche Informationen für den Export von Customer Journey Analytics-Berichten nach Google Cloud Platform unter Verwendung von Einschränkungen durch Organisationsrichtlinien | Die Organisations-ID der Adobe-eigenen Google Cloud Platform wurde zur Dokumentation [Cloud-Exportspeicherorte konfigurieren](/help/components/exports/cloud-export-locations.md) hinzugefügt, um Customer Journey Analytics-Berichte nach Google Cloud Platform zu exportieren. <p>Diese Informationen sind nur für Organisationen erforderlich, die [Organisationsrichtlinieneinschränkungen](https://cloud.google.com/storage/docs/org-policy-constraints) in Google Cloud Platform verwenden.</p> |
| Dokumentation zum Hinzufügen von Komponenten zu Projekten | Es wurden allgemeine Informationen zum [Hinzufügen der verschiedenen Komponententypen zu Projekten in Analysis Workspace](/help/components/use-components-in-workspace.md) hinzugefügt. |
| Anwendungsfälle für den Datenexport | Ein Satz neuer Artikel, in denen [Anwendungsbeispiele für den Datenexport](/help/use-cases/data-export/overview.md) und die Verwendung von Experience Platform- und Customer Journey Analytics-Funktionen zur Implementierung dieser Anwendungsfälle beschrieben werden. |
| Neue Dokumentation für die Aktualisierung von Adobe Analytics auf Customer Journey Analytics | Für Organisationen, die von Adobe Analytics auf Customer Journey Analytics umsteigen möchten, gibt es mehrere Aktualisierungsoptionen und viele Überlegungen, die abhängig von der aktuellen Adobe Analytics-Implementierung und den langfristigen Zielen der Organisation berücksichtigt werden sollten.<p>Es stehen nun neue Dokumentationsressourcen zur Verfügung, die Ihnen helfen, Folgendes besser zu verstehen:</p><ul><li>Die verschiedenen vorhandenen Aktualisierungspfade</li><li>Welche Aktualisierungspfade auf der Grundlage der aktuellen Adobe Analytics-Implementierung einer Organisation verfügbar sind</li><li>Die Vor- und Nachteile jedes Aktualisierungspfads</li><li>Eine schrittweise Anleitung für jeden Aktualisierungspfad</li><li>Überlegungen zum Umgang mit historischen Daten</li><li>Und vieles mehr!</li></ul><p>[Erste Schritte mit dem Upgrade auf Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-getstarted.md).</p> |
| Aktualisierte Dokumentation zu benutzerdefinierten Datumsbereichen | Es wurden Screenshots und Verfahren im Zusammenhang mit [Datumsbereichs-Beispielen](/help/components/date-ranges/custom-date-ranges.md) aktualisiert, um den aktuellen Produktfunktionen und dem Design zu entsprechen. |
| Überblick über Dimensionen | Es wurden Informationen zu [Dimensionen](/help/components/dimensions/overview.md) hinzugefügt. |
| Beispiele für Quell-Connectoren | Es wurden Beispiele für Quell-Connectoren hinzugefügt, die verfügbar sind, wenn die [Verwendung eines Quell-Connectors](/help/data-ingestion/sources.md#use-a-source-connector) zur Aufnahme von Daten verwendet wird. |
| **April 2024** | |
| Statistische Verfahren für die Prognose | Es wurde ein Artikel hinzugefügt, der die [im Prognosedienst verwendeten statistischen Verfahren](../analysis-workspace/c-forecast/statistics-forecasting.md) beschreibt. |
| Es wurden Informationen hinzugefügt, die einen vollständigen Tabellenexport für Dimensionen mit hoher Kardinalität empfehlen. | Es wurde ein Aufzählungspunkt in [Best Practices für Dimensionen mit hoher Kardinalität](/help/components/dimensions/high-cardinality.md) hinzugefügt, um die Verwendung des vollständigen Tabellenexports für Dimensionen mit hoher Kardinalität zu empfehlen. |
| Es wurde eine Dokumentation zu Intelligent Captions in Mobile Scorecards hinzugefügt. | [Intelligente Beschriftungen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-dashboards/manage-scorecard#captions) können Personen ohne Analysekenntnisse dabei helfen, ihre Daten ohne die Hilfe von Analystinnen und Analysten besser zu verstehen. |
| Neue Dokumentation für Adobe Product Analytics-Funktionen | <ul><li>[Funktionsmatrix](/help/guided-analysis/types/funnel.md)</li><li>Verbesserte [Bindung](/help/guided-analysis/types/retention.md)</li><li>[Erweiterte Einblicke im Trichter](/help/guided-analysis/types/funnel.md)</li><li>Vergleichen von Ereignissen innerhalb eines einzelnen Trichterschritts</li></ul> |
| **März 2024** | |
| Nutzungsinformationen zur Spalte „Verwendet in“ sind erst ab September 2023 verfügbar. | Es wurde klargestellt, dass die Nutzungsinformationen zur Spalte **Verwendet in** auf der [Projekte-Landingpage](/help/getting-started/landing.md) nur bis September 2023 zurückreichen. |
| Es wurde eine Dokumentation zur Erweiterung der Berechtigungen für projektspezifische Workspace-Komponenten hinzugefügt | Wenn Sie ein Projekt für andere Benutzende freigeben, können diese Benutzenden [Schnellsegmente](/help/components/segments/seg-quick.md) und andere projektspezifische Komponenten bearbeiten, die in das freigegebene Projekt eingebettet sind. |
| **Februar 2024** | |
| Aktualisierungen der Dokumentation zur Projektfreigabe | Es wurden Informationen zum [Anzeigen von für Sie freigegebenen Projekten](/help/analysis-workspace/curate-share/share-projects.md#view-projects-shared-with-you) hinzugefügt.<p>Außerdem wurden die Informationen zum [Freigeben einzelner oder mehrerer Projekte](/help/analysis-workspace/curate-share/share-projects.md#share-a-specific-project-role) optimiert.</p> |
| Es wurden Berechtigungsanforderungen für das Hochladen von Dateien auf Azure SAS und Azure RBAC beim Konfigurieren von Speicherorten für Cloud-Exporte hinzugefügt. | Es wurden genaue Berechtigungsanforderungen für das Hochladen von Dateien auf Azure SAS und Azure RBAC beim [Konfigurieren von Konten für Cloud-Exporte](/help/components/exports/cloud-export-accounts.md) und beim [Konfigurieren von Speicherorten für Cloud-Exporte](/help/components/exports/cloud-export-locations.md) hinzugefügt. |
| Es wurden Berechtigungsanforderungen für das Hochladen von Dateien auf Amazon S3 Role ARN und GCP-Buckets beim Konfigurieren von Speicherorten für Cloud-Exporte hinzugefügt. | Es wurden genaue Berechtigungsanforderungen für das Hochladen von Dateien auf Amazon S3 Role ARN und Google Cloud Platform-Buckets beim [Konfigurieren von Speicherorten für Cloud-Exporte](/help/components/exports/cloud-export-locations.md) hinzugefügt. |
| Es wurde klargestellt, dass Produktadmins immer Zugriff auf den Export vollständiger Tabellen haben. | Es wurden folgende Änderungen vorgenommen, um klarzustellen, dass Benutzende, denen die Rolle „Produktadmin“ zugewiesen wurde,  standardmäßig Zugriff zum Exportieren vollständiger Tabellen aus Analysis Workspace haben: <ul><li>Es wurde ein neuer Aufzählungspunkt zu den [Standardberechtigungen für „Produktadmin“](/help/technotes/access-control.md#product-admin-default-permissions) hinzugefügt.</li><li>Es wurde ein Hinweis unter den [Mindestanforderungen für den Export vollständiger Tabellen in die Cloud](/help/analysis-workspace/export/export-cloud.md#minimum-requirements) hinzugefügt.</li></ul> |
| Es wurde klargestellt, dass Segmente während der Komponenten-Migration aus Adobe Analytics neu erstellt werden. | Im [Benutzerhandbuch für Adobe Analytics-Benutzende](/help/getting-started/aa-to-cja-user.md) wurde klargestellt, dass Segmente im Rahmen des Komponenten-Migrationsprozesses automatisch neu erstellt werden und nicht manuell neu erstellt werden müssen. |
| Informationen zu übersprungenen Einträgen | Es wurde eine Dokumentation zu der Funktion für Informationen zu übersprungenen Einträgen unter „Verbindungen“ hinzugefügt. Weitere Informationen finden Sie im Abschnitt [Verbindungsdetails](../connections/manage-connections.md#connection-details). |
| **Januar 2024** | |
| Prognose | Es wurde eine Dokumentation zu [Prognosen](../analysis-workspace/c-forecast/forecasting.md), der neuen Funktion in Analysis Workspace, hinzugefügt. Mit dieser Funktion kann eine standardmäßige oder berechnete Metrik mit beliebiger unterstützter Zeitgranularität (stündlich, täglich, wöchentlich, monatlich und jährlich) für Freiformtabellen und Liniendiagramme prognostiziert werden. |
| Die Dokumentation zum Hinzufügen von Konten und Speicherorten beim Exportieren vollständiger Tabellen wurde aktualisiert. | Die Dokumentation wurde aktualisiert, um kleinere Aktualisierungen der Benutzeroberfläche beim Konfigurieren eines neuen Kontos oder Speicherorts beim [Exportieren vollständiger Tabellen aus Analysis Workspace](/help/analysis-workspace/export/export-cloud.md#export-full-tables-from-analysis-workspace) widerzuspiegeln.<p>Eine neue Option [!UICONTROL **Konto hinzufügen**] ist jetzt im Dropdown-Menü [!UICONTROL **Konto**] verfügbar. Die Option [!UICONTROL **Speicherort hinzufügen**], die zuvor als Schaltfläche neben dem Dropdown-Menü [!UICONTROL **Name des Speicherorts**] verfügbar war, ist jetzt im Menü selbst verfügbar. |
| Neue Informationen zur Komponentenmigration bei der Migration von Adobe Analytics | Es wurden Informationen zur [Weiterentwicklung von Adobe Analytics](/help/getting-started/aa-to-cja.md) hinzugefügt, die auf die neuen Funktionen zur [Komponentenmigration](https://experienceleague.adobe.com/de/docs/analytics/admin/admin-tools/component-migration/prepare-component-migration) verweisen, die im Admin-Handbuch für Adobe Analytics dokumentiert sind. |
| Es wurde klargestellt, dass bestimmte Informationen nur für Admins verfügbar sind. | Es wurden Informationen hinzugefügt, aus denen hervorgeht, dass die Spalten „Zuletzt verwendet“ und „Verwendet in“, die unter [Manager für berechnete Metriken](/help/components/calc-metrics/cm-workflow/cm-manager.md) und [Segment-Manager](/help/components/segments/seg-manage.md) beschrieben sind, nur für Systemadmins verfügbar sind. |
| Für das Exportieren von Datensätzen erforderliche Berechtigungen | Es wurden Informationen hinzugefügt, die die [erforderlichen Berechtigungen](/help/technotes/access-control.md) zum Exportieren von Datensätzen in Cloud-Ziele erläutern. |
| Verwalten von Verbindungen | Der Artikel [Verwalten von Verbindungen](../connections/manage-connections.md) wurde auf der Grundlage des Kunden-Feedbacks aktualisiert. |
| Abgeleitete Felder | Es wurden eine Zusammenfassung der Funktion [Einschränkungen](/help/data-views/derived-fields/derived-fields.md#limitations) und eine Erklärung zur Bestimmung der Anzahl der in einer Funktion verwendeten [Operatoren](/help/data-views/derived-fields/derived-fields.md#operators) hinzugefügt. |

{style="table-layout:auto"}


## 2023

| Funktion | Beschreibung |
| --- | --- |
| **Dezember 2023** | |
| Rechenzentren | Es wurde ein Artikel zum [Hosting von Speicherorten](../technotes/data-centers.md) in Customer Journey Analytics hinzugefügt. |
| Leitlinien | Es wurde ein Artikel mit [Leitlinien](../technotes/guardrails.md) für Customer Journey Analytics hinzugefügt. |
| Aktualisierungen für die Währungsumrechnung | Die Dokumentation zum [Konfigurieren der Währungsumrechnung](/help/data-views/component-settings/format.md) wurde klarer formuliert. |
| Aktualisierungen der Dokumentation zur Anomalieerkennung | Die Dokumentation zur Anomalieerkennung war zuvor in einem Abschnitt zu Virtual Analyst enthalten. Die folgenden Änderungen wurden vorgenommen: <ul><li>Der Begriff „Virtual Analyst“ wurde aus der Dokumentation entfernt.</li><li>Der Abschnitt zur [Anomalieerkennung](/help/analysis-workspace/c-anomaly-detection/anomaly-detection.md) wurde direkt unter den Abschnitt zu Analysis Workspace verschoben.</li></ul> |
| **Oktober 2023** | |
| Verwenden abgeleiteter Felder zum Festlegen von Zielen | Es wurde ein Artikel [Anwendungsfälle](/help/use-cases/data-views/derived-fields/goals-using-derived-fields.md) hinzugefügt, in dem erläutert wird, wie abgeleitete Felder zum Festlegen von Zielen und zum Reporting für diese verwendet werden. |
| Exportieren von vollständigen Tabellen in die Cloud | Es wurde eine Dokumentation zum Exportieren vollständiger Tabellen mit Millionen von Workspace-Zeilen in Cloud-Ziele hinzugefügt. <p>Der Export vollständiger Tabellen bietet einen einmaligen oder geplanten Versand von Datentabellen, die in Workspace entwickelt wurden. Dabei werden bis zu fünf Aufschlüsselungen, fünf Metriken, Segmente und berechnete Metriken in einer verketteten Tabelle unterstützt. Es ist die Weiterentwicklung von Data Warehouse-Berichten in Adobe Analytics, mit vielen neuen, häufig angeforderten Funktionen, die heute nicht in Data Warehouse verfügbar sind.</p><p>Weitere Informationen finden Sie unter [Exportieren von Customer Journey Analytics-Berichten in die Cloud](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/export-cloud.html?lang=de). |
| Reporting Activity Manager | Es wurde eine Dokumentation für den Reporting Activity Manager hinzugefügt. <p>Der Reporting Activity Manager zeigt die Berichtskapazität für jede Verbindung in Ihrer Organisation an. Er bietet Admins detaillierte Einblicke in die Berichtsnutzung und hilft ihnen, Kapazitätsprobleme bei Spitzen während der Berichterstellung mühelos zu diagnostizieren und zu beheben.</p> <p>Die folgenden neuen Artikel wurden hinzugefügt:<ul><li>[Überblick über den Reporting Activity Manager](/help/reporting-activity-manager/reporting-activity-overview.md)</li><li>[Anzeigen der Berichtsaktivität im Reporting Activity Manager](/help/reporting-activity-manager/reporting-activity.md)</li><li>[Abbrechen von Anfragen im Reporting Activity Manager](/help/reporting-activity-manager/reporting-activity-cancel-requests.md)</ul> |
| Neue Spalten auf Verwaltungsseiten | Es wurden neue Spalten dokumentiert, die jetzt im [Manager für berechnete Metriken](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager.html?lang=de) und im [Segment-Manager](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-filters/manage-filters.html?lang=de) verfügbar sind. |
| Vergleich mit Adobe Analytics | Es wurde eine [Übersichtsseite](../getting-started/aa-vs-cja/overview.md) hinzugefügt, die als Einführung in den Vergleich und das Verständnis der Unterschiede zwischen Customer Journey Analytics und Adobe Analytics dient. |
| Zusätzliche Funktionen für abgeleitete Felder | Die Dokumentation für die neue [`Lookup`](/help/data-views/derived-fields/derived-fields.md#lookup)-Funktion wurde aktualisiert. |
| **September 2023** | |
| Die Struktur der Artikel für das Panel „Bei Medienwiedergabe verbrachte Zeit“ wurde aktualisiert | Der Ordner „Bei Medienwiedergabe verbrachte Zeit“ wurde entfernt und der Inhalt des Ordners in einem einzigen Artikel zusammengefasst: [Bedienfeld „Bei Medienwiedergabe verbrachte Zeit“](/help/analysis-workspace/c-panels/media-playback-time-spent.md). <p>Diese Änderung entspricht eher der Dokumentation für andere Bedienfelder.</p> |
| Zusätzliche Funktionen für abgeleitete Felder | Aktualisierte Dokumentation für die neuen Funktionen [`Lowercase`](/help/data-views/derived-fields/derived-fields.md#lowercase) und [`Trim`](/help/data-views/derived-fields/derived-fields.md#trim) und für die zusätzlichen CSV-Funktionen, die der [`Classify`](/help/data-views/derived-fields/derived-fields.md#classify)-Funktion hinzugefügt wurden. |
| Regionale Datenerfassung | Die [Häufig gestellte Fragen](../getting-started/cja-faq.md#12-regional-data-collection) wurden mit Informationen zur regionalen Datenerfassung bei der Verwendung von Customer Journey Analytics aktualisiert. |
| **August 2023** | |
| Panel „Bei Medienwiedergabe verbrachte Zeit“ | Inhalt für [Bedienfeld „Bei Medienwiedergabe verbrachte Zeit“](/help/analysis-workspace/c-panels/media-playback-time-spent.md) wurde aktualisiert, um die Lesbarkeit zu verbessern. |
| Report Builder-Verbesserungen | Inhalt für [Planen von Arbeitsmappen](/help/report-builder/schedule-reportbuilder.md) wurde aktualisiert, um Informationen zum Herunterladen geplanter Aufgaben bereitzustellen. Inhalt für [Erstellen eines Datenblocks](/help/report-builder/create-a-data-block.md) wurde aktualisiert, um Informationen zur Verwendung des Startdatums als Dimension bereitzustellen. |
| Inhalte zur Verwaltung terminierter Projekte verschoben | Es wurde ein neuer Artikel mit dem Titel [Terminierte Projekte](/help/components/scheduled-projects-manager.md) im Handbuch zu den Analytics-Komponenten hinzugefügt. Diese Inhalte befanden sich zuvor im Artikel [Planen von Projekten](/help/analysis-workspace/export/t-schedule-report.md) im Handbuch zu Analytics-Tools. |
| Unterstützte Funktionen in Adobe Customer Journey Analytics | Es wurden weitere Informationen in der Tabelle *Auf neue Weise unterstützt* zu den Sitzungsfunktionen in Customer Journey Analytics im Vergleich zu Adobe Analytics hinzugefügt. [Weitere Informationen](../getting-started/aa-vs-cja/cja-aa.md#supported-in-a-new-way) |
| Weiterentwicklung von Adobe Analytics | Der Abschnitt *(Neu-)Konfigurieren von Marketing-Kanälen* wurde mit einem Verweis auf die Vorlage „Abgeleitete Felder – Funktion von Marketing-Kanälen“ aktualisiert. [Weitere Informationen](../getting-started/aa-to-cja.md#3-reconfigure-your-marketing-channels) |
| Schnellstartanleitungen zur Datenaufnahme für Mobile Apps und andere Plattformen | Es wurden zusätzliche Schnellstartanleitungen zur Datenaufnahme hinzugefügt, in denen erläutert wird, wie Daten von Mobile Apps oder anderen Plattformen (z. B. Desktop-Anwendungen, Spiele auf Konsolen, Anwendungen auf Set-Top-Boxen und IoT-Geräte) in Customer Journey Analytics aufgenommen und verwendet werden. [Weitere Informationen](../data-ingestion/data-ingestion.md) |
| **Juli 2023** | |
| Sitzungseinstellungen | Es wurde ein Thema für diese Datenansichtseinstellung hinzugefügt. [Weitere Informationen](/help/data-views/session-settings.md) |
| Adobe Product Analytics | Adobe Product Analytics ist eine neue Möglichkeit, in Customer Journey Analytics mit kanalübergreifenden Daten und Erkenntnissen zu interagieren. Diese neuen Funktionen ermöglichen es Produkt-Teams, Daten und Erkenntnisse zu ihrem Produkterlebnis mithilfe [geführter Analyse](/help/guided-analysis/overview.md)-Workflows bereitzustellen. |
| Abgeleitete Felder | Bei einem [abgeleiteten Feld](/help/data-views/derived-fields/derived-fields.md) können Sie mithilfe eines anpassbaren Regel-Builders spontan (häufig komplexe) Datenbearbeitungen definieren. |
| Erweiterte Lookup-Unterstützung für Profil- und Lookup-Daten | Bietet die Möglichkeit, Datensätze als Lookups von Feldern in Profil- oder Lookup-Datensätzen hinzuzufügen. Zuvor wurden nur Ereignisdatensätze unterstützt. [Weitere Informationen](/help/connections/create-connection.md) |
| Report Builder-Verbesserungen | <ul><li>[Filtern aus einer Zelle nach mehreren Datenblöcken](/help/report-builder/select-data-view.md)</li><li>[Ein- und Ausblenden von Zeilen- und Spaltenüberschriften](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-reportbuilder/create-a-data-block#build-the-data-block)</li></ul> |
| Edge Network Geo-Lookups | [Datenstromeinstellungen](https://experienceleague.adobe.com/docs/experience-platform/edge/datastreams/configure.html?lang=de): wie eine Geo-Suche über einen Dienst verfügt, der einheitliche geografische Daten bereitstellt. |
| **Juni 2023** | |
| Cross-Channel-Analyse und Zuordnung | Um die bevorstehenden Änderungen vorwegzunehmen, die die Zuordnung ermöglichen, und um weiter zu klären, wie die kanalübergreifende Analyse mithilfe der Zuordnung erhöht werden kann, wurde die Dokumentation zur Funktionalität der Cross-Channel-Analyse überarbeitet. Sie verweist nun auf die [Cross-Channel-Analyse](../use-cases/cross-channel/cross-channel.md) als Fähigkeit und Anwendungsfall von Customer Journey Analytics sowie auf die [Zuordnung](../stitching/overview.md) als eine wichtige Funktionalität zur Erreichung dieses Ziels. |
| Zugriff von PowerBI und Tableau auf Customer Journey Analytics-Datenansichten | Die BI-Erweiterung für Customer Journey Analytics ermöglicht den SQL-Zugriff auf Datenansichten, die Sie in Customer Journey Analytics definiert haben. [Weitere Informationen](/help/data-views/bi-extension.md) |
| Adobe Journey Optimizer-Datenansichten | Customer Journey Analytics-Admins haben in Customer Journey Analytics Zugriff auf einige zusätzliche Datenansichten mit dem Titel „AJO-Datenansicht (Sandbox-Name)“. [Weitere Informationen](https://experienceleague.adobe.com/de/docs/journey-optimizer/using/reporting/channel-report/reporting-configuration). |
| Währungsumrechnung | Die Dokumentation zur Unterstützung der [Währungsumrechnung](../data-views/component-settings/format.md#currency) wurde aktualisiert. |
| Aktualisierungen zu berechneten Metriken | Die Dokumentation zu berechneten Metriken wurde wie folgt aktualisiert, um sie an die aktuellen Customer Journey Analytics-Funktionen anzupassen: <ul><li>Aktualisierte Liste der in Customer Journey Analytics verfügbaren [standardmäßig berechneten Metriken](/help/components/calc-metrics/default-calcmetrics.md)</li><li>Aktualisierte Screenshots und Verfahren in verschiedenen Artikeln zu berechneten Metriken </li></ul> |
| **Mai 2023** | |
| Dokumentation zu Deep-Linking (Mobile App) | Ermöglicht Benutzenden das Senden von Links zu Scorecards, die sie direkt zum Scorecard-Projekt in der App führen. [Weitere Informationen](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=de#share-scorecards-using-a-shareable-link) |
| Dokumentation zu „Datenansicht aus Zelle auswählen“ in Report Builder | Mit dieser Funktion können Benutzerinnen oder Benutzer die Datenansicht für einen Datenblock aus einer Zelle auswählen. [Weitere Informationen](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/select-data-view.html?lang=de) |
| Dokumentation für die aktualisierte Startseite der Analytics-Dashboards-App (Mobile App) | Mit der neuen, aktualisierten Startseite können Sie alle Ihre Scorecards in einer konsolidierten Scorecard-Liste anzeigen. [Weitere Informationen](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/executive.html?lang=de#use-dashboards) |
| Update zur Optimierung | Artikel zur [Optimierung der Leistung von Customer Journey Analytics](/help/technotes/optimizing-performance.md) wurde aktualisiert |
| Analysis Workspace – Überblick | Die [Übersicht über Analysis Workspace](/help/analysis-workspace/home.md) wurde aktualisiert, um allgemeinere Übersichtsinformationen und Links zu relevanten Inhalten einzuschließen. |
| Erstellen von Projekten | Es wurde ein neuer Artikel erstellt, in dem das [Erstellen von Projekten](/help/analysis-workspace/build-workspace-project/create-projects.md) in Analysis Workspace ausführlich erklärt wird. |
| Sortieren der Komponenten in der linken Leiste | Es wurden Informationen zum Sortieren der Komponentenliste in der linken Leiste hinzugefügt.Siehe Abschnitt „Suchen, Filtern und Sortieren der Komponentenliste“ in [Komponentenübersicht](/help/components/overview.md). |
| Löschen von Zeilen, die dynamische Dimensionen enthalten, aus einer Freiformtabelle | Informationen hinzugefügt, wie Sie mithilfe des Symbols „x“ schnell bestimmte Zeilen löschen können, die dynamische Dimensionen enthalten. Siehe den Abschnitt „Schnelles Ausschließen bestimmter Zeilen aus einer Tabelle“ in [Tabellen filtern und sortieren](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md). |
| Schaltfläche zum Hinzufügen einer Visualisierung in einem Panel | Es wurden Informationen zu einer neuen Schaltfläche am unteren Rand jedes Panels in Analysis Workspace hinzugefügt, mit der Sie schnell eine Visualisierung hinzufügen können. Siehe den Abschnitt „Hinzufügen von Visualisierungen zu einem Panel“ in [Überblick über Visualisierungen](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md). |
| Dokumentation zu intelligenten Untertiteln | Bereichern Sie mit der Zusammenfassung einer Linienvisualisierung in [natürlicher Sprache](/help/analysis-workspace/visualizations/intelligent-captions.md) das Storytelling für Benutzerinnen und Benutzer. |
| Abgeleitete Felder | Es wurde eine Dokumentation für die Funktion [Abgeleitete Felder](../data-views/derived-fields/derived-fields.md) hinzugefügt. |
| **April 2023** |  |
| Video zur Verwendung von Segmenten als Dimensionen | Das Video zur Verwendung von Segmenten als Dimensionen wurde aktualisiert. <p>Dieses Video ist über die Seite [Erstellen von Segmenten](/help/components/segments/seg-create.md) verlinkt.</p> <p>Im Folgenden finden Sie einen direkten Link zum Video: [Verwenden von Segmenten als Dimensionen in Analysis Workspace](https://experienceleague.adobe.com/docs/customer-journey-analytics-learn/tutorials/components/filters/use-filters-as-dimensions.html?lang=de).</p> |
| Segmentdokumentation | Es wurde ein Artikel zur Verwendung des [Segment Builder](/help/components/segments/seg-builder.md) hinzugefügt. <p>Die Dokumentation unter [Erstellen von Segmenten](/help/components/segments/seg-create.md) und [Überblick über die Segmentierung](/help/components/segments/seg-overview.md) wurde vereinheitlicht.</p> |
| Aktualisierung der Dokumentation zum Experimentier-Panel | Es wurde ein Abschnitt zu [Interpretieren nicht-randomisierter Dimensionen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/panels/experimentation#non-randomized) hinzugefügt. |
| Projektsegmente (Ad-hoc- und Schnellsegmente) | Die Dokumentation zu Projektsegmenten wurde vereinheitlicht und doppelte Informationen wurden entfernt. Die Schritte zum Erstellen von Ad-hoc-Segmenten sind jetzt mit den Schritten zum [Erstellen von Schnellsegmenten](/help/components/segments/seg-quick.md) zusammengelegt. |
| **März 2023** | |
| Integrieren von Entscheidungs-Management-Daten | Es wurden Inhalte hinzugefügt, die die [Integration von Entscheidungs-Managament-Daten aus Adobe Journey Optimizer in Customer Journey Analytics](/help/integrations/ajo-od.md) erläutern. |
| Erstellen von Daten-Storys in Mobile Scorecards | Eine [Daten-Story](/help/mobile-app/create-scorecard.md#create-data-stories) ist eine Sammlung unterstützender Datenpunkte, Geschäftskontexte und verwandter Metriken, die auf einem zentralen Thema oder einer zentralen Metrik basieren. |
| Aktualisierte Funktionsunterstützung | Die [Funktionsunterstützung für Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md) wurde mit einer Tabelle von Funktionen aktualisiert, die in Customer Journey Analytics, aber nicht in AA verfügbar sind oder unterstützt werden. |
| Standardmäßig berechnete Metriken | Inhalt zur Erläuterung der [von Adobe bereitgestellten standardmäßigen berechneten Metriken](/help/components/calc-metrics/default-calcmetrics.md) hinzugefügt. |
| Datenwörterbuch | <p>Eine neue Dokumentation für das Datenwörterbuch wurde hinzugefügt, einschließlich Informationen zur [Übersicht](/help/components/data-dictionary/data-dictionary-overview.md), [Anzeige](/help/components/data-dictionary/view-data-dictionary.md), [Bearbeitung](/help/components/data-dictionary/edit-entries-data-dictionary.md) und [Überwachung](/help/components/data-dictionary/monitor-data-dictionary-health.md) des Datenwörterbuchs.</p><p>Die Informationen unter [Hinzufügen von Komponentenbeschreibungen](/help/components/add-component-descriptions.md) wurden im Hinblick auf die Datenwörterbuchfunktionalität aktualisiert.</p> |
| Link-Freigabe für Projekte (keine Anmeldung erforderlich) | <p>Die vorhandene Dokumentation wurde aktualisiert, um zu erklären, wie ein schreibgeschützter Link eines Projekts für Personen freigegeben werden kann, die keinen Zugriff auf Analysis Workspace haben.</p> <p>Die aktualisierte Benutzerdokumentation enthält die Themen [Freigeben von Projekten](/help/analysis-workspace/curate-share/share-projects.md) und [Erstellen von freigabefähigen Links](/help/analysis-workspace/curate-share/shareable-links.md).</p> <p>Es wurden Optionen für Admins zu den [Voreinstellungen](/help/analysis-workspace/user-preferences.md) hinzugefügt.</p> |
| **Februar 2023** | |
| Vergleichen von Customer Journey Analytics mit BI-Lösungen | Neues Dokument über einen [Vergleich](../getting-started/cja-vs-bi.md) von Customer Journey Analytics mit typischen BI-Lösungen. |
| Aktualisierung der Zielgruppen-Dokumentation | Neuer Abschnitt zu [Latenzüberlegungen](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-components/audiences/publish#latency). |
| Aktualisierung der Zielgruppen-Dokumentation | Nachdem Sie eine Zielgruppe erstellt haben, erstellt Adobe für Experience Platform ein [Streaming-Segment für jede neue Customer Journey Analytics-Zielgruppe](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/publish.html?lang=de#after-audience-created). |
| Workspace-Kalender und Datumsbereiche | Inhalt aktualisiert, um relative Datumsbereiche, Aktualisierungen der Formelberechnung und Änderungen an der Kalenderbenutzeroberfläche zu beschreiben. Siehe [Über relative Panel-Datumsbereiche](/help/components/date-ranges/overview.md#custom-date-ranges). |
| Mobile Scorecards | Neuer Dokumentationsabschnitt, um zu beschreiben, wie Sie Vergleichsdatumsbereiche ein- und ausblenden. Siehe [Anzeigen von Vergleichsdatumsbereichen](/help/mobile-app/create-scorecard.md#show-comparison-dates) in Customer Journey Analytics. |
| **Januar 2023** | |
| Filtern und Sortieren von Tabellen | Inhalt (einschließlich des Hinzufügens von Verfahren und der Erläuterung der verfügbaren Optionen) im Artikel [Filtern und Sortieren von Tabellen](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md) aktualisiert. Dieser Artikel wurde von „Paginierung, Filterung und Sortierung von Tabellen“ umbenannt. |
| Schnellstartanleitungen zur Datenaufnahme | Neuer Dokumentationsabschnitt zum Thema [Aufnahme und Verwendung von Daten](/help/data-ingestion/data-ingestion.md) in Customer Journey Analytics. |
| Workspace-Ordner | Eigene Seiten für die [Ordnerverwaltung](/help/analysis-workspace/build-workspace-project/workspace-folders/about-folders.md). |
| Benutzereinstellungen in Workspace | In den [Voreinstellungen](/help/analysis-workspace/user-preferences.md) sind jetzt viele weitere Benutzereinstellungen verfügbar. |
| Automatisches Speichern für Workspace-Projekte | Der Inhalt wurde aktualisiert und enthält jetzt in [Projekte speichern](/help/analysis-workspace/build-workspace-project/save-projects.md) eine Funktion zum automatischen Speichern. |
| Landingpage | Neue Landingpage-Updates [Landingpage](/help/getting-started/landing.md). |
| Erstellen von Zeitplänen für Arbeitsmappen | Spezifische Seite, auf der das [Planen von Arbeitsmappen](/help/report-builder/schedule-reportbuilder.md) in Report Builder beschrieben wird. |
| Objekt-Array-Unterstützung für Profil- und Lookup-Datensätze | [Verwenden von Objekt-Arrays](/help/use-cases/object-arrays.md) und [Aufnehmen von Adobe Experience Platform-Zielgruppen](/help/use-cases/data-ingestion/ingest-aep-segments.md) wurden aktualisiert und enthalten nun Informationen zur Objekt-Array-Unterstützung für Profil- und Lookup-Datensätze. |

{style="table-layout:auto"}

## 2022

| Datum | Beschreibung der Aktualisierung |
| --- | --- |
| **Dezember 2022** |  |
| &#x200B;16. Dezember 2022 | Neues Thema zum [Verwalten der Customer Journey Analytics-Datennutzung](/help/technotes/estimate-usage.md). |
| **Oktober 2022** | |
| Oktober 2022 | Neuer Artikel zum [Passwortschutz geplanter Projekte](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/t-schedule-report.htm?lang=del#password). Diese Funktion dient zur Unterstützung der [HIPAA-Bereitschaft](https://www.adobe.com/trust/compliance/hipaa-ready.html). |
| Oktober 2022 | Neuer Artikel zu [kundenverwalteten Schlüsseln](/help/privacy/cmk.md). Diese Funktion dient zur Unterstützung der [HIPAA-Bereitschaft](https://www.adobe.com/trust/compliance/hipaa-ready.html). |
| Oktober 2022 | Neues Thema zu [Auditprotokoll für Customer Journey Analytics](/help/privacy/audit-log.md). |
| Oktober 2022 | Neuer Artikel zur Visualisierung der [Zusammenfassung der Schlüsselmetriken](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/visualizations/key-metric.html?lang=de). |
| Oktober 2022 | Neuer Abschnitt zu den [Funktionen „Datum“ und „Datum-Uhrzeit“ in Datenansichten](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-usecases/data-views/data-views-usecases#date) |
| Oktober 2022 | Mobile App: Neuer Artikel zu [benutzerdefinierten Detailansichten](https://experienceleague.adobe.com/de/docs/analytics/analyze/mobapp/create-scorecard#view-detail-slides). |
| Oktober 2022 | Aktualisierungen des Artikels [Funktionsunterstützung für Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md). |
| **September 2022** | |
| September 2022 | Neuer Anwendungsfall zum [Migrieren von Google Analytics-Daten nach Customer Journey Analytics](/help/use-cases/third-party/ga/overview.md). |
| September 2022 | Neues Thema zu [Kombinationsdiagrammen](/help/analysis-workspace/visualizations/combo-charts.md) in Workspace. |
| September 2022 | Neues Thema zu [Experimentations-Panel](/help/analysis-workspace/c-panels/experimentation.md) in Workspace. |
| **August 2022** | |
| August 2022 | Adobe Experience Platform-Artikel zum Thema [Regionsübergreifende Unterstützung für den Analytics-Quell-Connector](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics.html?lang=de). |
| August 2022 | Erheblich aktualisierter Artikel über die [Customer Journey Analytics-Zugriffskontrolle](/help/technotes/access-control.md). |
| August 2022 | Neuer Artikel zu [Customer Journey Analytics-Unterstützung für Data-Governance-Beschriftungen und -Richtlinien](/help/data-views/data-governance.md). |
| August 2022 | Neuer Artikel zum Thema [Vergleich der Terminologie für Analytics-Daten, die durch den Analytics-Quell-Connector übergeben werden](/help/getting-started/aa-vs-cja/terminology.md). |
| August 2022 | Neue Dokumentation zu [Zielgruppenveröffentlichung im Echtzeit-Kundenprofil](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/audiences-overview.html?lang=de). |
| **Juli 2022** | |
| Juli 2022 | Dokumentation zum [Panel „Mit Medienwiedergabe verbrachte Zeit“](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-playback-timespent/media-playback-time-spent.html?lang=de). |
| Juli 2022 | Dokumentation zum [Panel „Gleichzeitige Medienbetrachter“](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-concurrent-viewers.html?lang=de). |
| Juli 2022 | [Erste Sitzung](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=de#new-repeat) mit der Reporting-Dokumentation. |
| **Juni 2022** | |
| Juni 2022 | Neuer Artikel zum Thema [AAID, ECID, AACUSTOMID und der Analytics-Quell-Connector](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/cja-aa-comparison/aaid-ecid-adc.html?lang=de) |
| Juni 2022 | Neuer Artikel zum Thema [Adobe Analytics-Verarbeitungsregeln, VISTA und Klassifizierungen vs. Datenvorbereitung für den Analytics-Quell-Connector](/help/getting-started/aa-vs-cja/pr-vista-dataprep.md). |
| Juni 2022 | Neuer Artikel zu [virtuellen Reporting-Umgebungen und Sandbox-Umgebungen](/help/getting-started/aa-vs-cja/vrs-dataview-sandbox-adc.md). |
| Juni 2022 | Neuer Artikel zum [Vergleich der Datenverarbeitung zwischen den Berichtsfunktionen von Adobe Analytics und Customer Journey Analytics](/help/getting-started/aa-vs-cja/data-processing-comparisons.md). |
| Juni 2022 | Neuer Artikel zum [Kombinieren von Report Suites mit verschiedenen Schemas](/help/use-cases/aa-data/combine-report-suites.md). |
| Juni 2022 | Neuer Artikel zum [Freigeben von Anmerkungen in mobilen Scorecards](/help/components/annotations/mobile-annotations.md). |
| Juni 2022 | Neuer Artikel zu [Analytics-Labs in Customer Journey Analytics](/help/labs/labs.md). |
| Juni 2022 | Neuer Abschnitt zur [Unterstützung für numerische Felder als Lookup-Schlüssel und Lookup-Werte](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=de#numeric). |
| Juni 2022 | Aktualisierungen am [Workflow für die Flussvisualisierung](/help/analysis-workspace/visualizations/c-flow/create-flow.md). |
| **Mai 2022** | |
| Mai 2022 | Erheblich aktualisierter Artikel zum [Erstellen von Verbindungen](/help/connections/create-connection.md) in Customer Journey Analytics. |
| Mai 2022 | Neuer Artikel zum [Verwalten von Datenblöcken in Customer Journey Analytics Report Builder](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/manage-reportbuilder.html?lang=de). |
| Mai 2022 | Neuer Artikel zum [Aufnehmen von Adobe Experience Platform-Zielgruppen in Customer Journey Analytics](/help/use-cases/data-ingestion/ingest-aep-segments.md). |
| **April 2022** | |
| April 2022 | Dokumentation zu [Dimensionszeichenfolgen](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/substring.html?lang=de). |
| April 2022 | Neues [Benutzerhandbuch zu Customer Journey Analytics für Adobe Analytics-Benutzende](/help/getting-started/aa-to-cja-user.md). |
| **März 2022** | |
| März 2022 | Neue [Dokumentation zur Customer Journey Analytics Annotations-API](https://developer.adobe.com/cja-apis/docs/endpoints/annotations/). |
| März 2022 | Neue Dokumentation zu [Anmerkungen in Workspace](/help/components/annotations/overview.md). |
| März 2022 | Stark aktualisierte Inhalte über die [Schätzung der Verbindungsgröße](/help/getting-started/cja-faq.md). |
| **Februar 2022** | |
| Februar 2022 | Ein neues Handbuch für Admins, die von Adobe Analytics zu Customer Journey Analytics wechseln: [Umstieg von Adobe Analytics auf Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/aa-to-cja.html?lang=de) |
| **Januar 2022** | |
| Januar 2022 | Neues Anwendungsbeispiel zum [Verwenden von Bindungsdimensionen und Metriken in Customer Journey Analytics](/help/use-cases/data-views/binding-dimensions-metrics.md) |
| Januar 2022 | Es wurde eine neue Funktionsdokumentation zu [Binding-Dimensionen und -Metriken](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/persistence.html?lang=de#binding-dimension) und zu den neuen Zuordnungseinstellungen [[!UICONTROL Erster bekannter] und [!UICONTROL Letzter bekannter] hinzugefügt](/help/data-views/component-settings/persistence.md#allocation-settings) |
| Januar 2022 | Es wurde ein Artikel zum [Vergleichen Ihrer Adobe Analytics-Daten mit Analytics-Daten in Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/troubleshooting/compare.html?lang=de) hinzugefügt |

{style="table-layout:auto"}

## 2021

| Datum | Beschreibung der Aktualisierung |
| --- | --- |
| **November 2021** | |
| November 2021 | Die Dokumentation zu [[!UICONTROL Übersprungene Einträge]](/help/connections/manage-connections.md) auf der Seite „Verbindungsdetails“ wurde aktualisiert. |
| **Oktober 2021** | |
| Oktober 2021 | Dokumentation für [Report Builder](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/rb-overview.html?lang=de#) in Customer Journey Analytics. |
| Oktober 2021 | Customer Journey Analytics: [Administratorprotokoll](https://adobe.io/cja-apis/docs/endpoints/auditlogs/)-API-Dokumentation |
| Oktober 2021 | Dokumentierte [Visualisierungen für Analytics-Dashboards](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=de#apply-visualizations) |
| Oktober 2021 | Dokument für rollierendes Fenster für [!UICONTROL Verbindung] – [Datenaufbewahrung](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=de#set-rolling-window-for-connection-data-retention). |
| **September 2021** | |
| September 2021 | [Metrikdeduplizierung](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/metric-deduplication.html?lang=de) doc |
| September 2021 | [Unterstützung der Sommerzeit beim Reporting](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=de#calendar) |
| September 2021 | [Kundenkalender](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=de#calendar) – Dokumentation |
| September 2021 | [Boolesche Felder](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/behavior.html?lang=de) – Dokumentation |
| September 2021 | Aufschlüsselung der Komponenteneinstellungen in Datenansichten in einzelne Dateien:<ul><li>[[!UICONTROL Komponenteneinstellungen] - Übersicht](/help/data-views/component-settings/overview.md)</li><li>[[!UICONTROL &#x200B; Attribution] – Komponenteneinstellungen](/help/data-views/component-settings/attribution.md)</li><li>[[!UICONTROL Verhalten] – Komponenteneinstellungen](/help/data-views/component-settings/behavior.md)</li><li>[[!UICONTROL Format] – Komponenteneinstellungen](/help/data-views/component-settings/format.md)</li><li>[[!UICONTROL Einschließen/ausschließen] – Komponenteneinstellungen](/help/data-views/component-settings/include-exclude-values.md)</li><li>[[!UICONTROL Metrik-Deduplizierung] – Komponenteneinstellungen](/help/data-views/component-settings/metric-deduplication.md)</li><li>[[!UICONTROL Kein Wert] – Komponenteneinstellungen](/help/data-views/component-settings/no-value-options.md)</li><li>[[!UICONTROL Persistenz] – Komponenteneinstellungen](/help/data-views/component-settings/persistence.md)</li><li>[[!UICONTROL Wert-Bucketing] – Komponenteneinstellungen](/help/data-views/component-settings/value-bucketing.md)</li></ul> |
| September 2021 | Neuer Abschnitt über die [Auswirkungen der Zusammenführung von Report Suites](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-faq.html#?lang=de6.-considerations-when-merging-report-suites-in-cja) in Customer Journey Analytics. |
| **August 2021** | |
| August 2021 | Neuer Abschnitt zum Erlebnis mit erweiterten [Verbindungen](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=de) in Customer Journey Analytics. |
| August 2021 | Neuer Abschnitt zu [Groß-/Kleinschreibung in Datenansichtsdimensionen](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=de#configure-behavior-settings). |
| **Juni 2021** | |
| Juni 2021 | Neue Dokumentation zu [früheren Projektversionen](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/build-workspace-project/save-projects.html?lang=de#previous-version) in Arbeitsbereich. |
| **April 2021** | |
| April 2021 | Neues Thema zu [Persistenz](/help/data-views/component-settings/persistence.md). |
| April 2021 | Neue Dokumentation zur Unterstützung geplanter Projekte in Analysis Workspace. |
| April 2021 | Neue Themen zum verbesserten Erlebnis mit [Datenansichten](/help/data-views/data-views.md). |
| April 2021 | Neue Themen zum [Aufnehmen von Google Analytics-Daten](/help/use-cases/third-party/ga/overview.md) und [Analysieren dieser Daten](/help/use-cases/third-party/ga/report.md). |
| April 2021 | Zusätzliches Thema zu [terminierten Berichten](/help/analysis-workspace/export/t-schedule-report.md) in Arbeitsbereich. |
| April 2021 | Neues Thema zu [Dimensionen mit hoher Kardinalität in Customer Journey Analytics](/help/components/dimensions/high-cardinality.md). |
| **März 2021** | |
| März 2021 | Zusätzliches Thema zur Unterstützung für [Analytics-Dashboards](/help/mobile-app/home.md) (Mobile App). |
| März 2021 | Neues Thema zu [Benutzereinstellungen](/help/analysis-workspace/user-preferences.md) in Arbeitsbereich. |
| **Februar 2021** | |
| Februar 2021 | Neues Thema zur Verwendung von [Marketing-Kanal-Dimensionen in Adobe Experience Platform](/help/use-cases/aa-data/marketing-channels.md). |
| Februar 2021 | Die neue Dokumentation zur [Customer Journey Analytics-API](https://www.adobe.io/cja-apis/docs/) wurde veröffentlicht. |
| **Januar 2021** | |
| Januar 2021 | Neues Thema zum [Hinzufügen von Standardsuchen zu Ihrem Datensatz](/help/connections/standard-lookups.md). |

{style="table-layout:auto"}

## 2020

| Datum | Beschreibung der Aktualisierung |
| --- | --- |
| 13. November 2020 | Neue Themen zur [kanalübergreifenden Analyse](/help/stitching/overview.md), mit denen Sie die Personen-ID eines Datensatzes neu zuweisen und eine nahtlose Kombination mehrerer Datensätze ermöglichen. |
| 13. November 2020 | Ein neues Anwendungsbeispiel für das [Importieren von Callcenter- und Web-Daten](/help/use-cases/cross-channel/call-center.md) wurde hinzugefügt. |
| 10. November 2020 | Ein Abschnitt über die Auswirkungen des Löschens von Datenkomponenten wurde den [FAQ](/help/getting-started/cja-faq.md) hinzugefügt. |
| 2. November 2020 | Aktualisierung der Seite [Funktions-Unterstützung für Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md). |
| November 2020 | Es wurde Inhalt zu [Entfernen von Einschränkungen bei der Aufstockung](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=de#backfill-historical-data) für Verbindungen hinzugefügt. |
| 7. Oktober 2020 | Es wurde ein Thema zu [kombinierten Ereignis-Datensätzen](/help/connections/combined-dataset.md) hinzugefügt. |
| 15. September 2020 | Es wurde ein Thema zu [Datenerfassung](/help/data-ingestion/data-ingestion.md) hinzugefügt. |
| 2. September 2020 | Der Abschnitt zu [Benutzerberechtigungen](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-overview.html?lang=de) wurde aktualisiert. |
| Juli 2020 | Es wurden Informationen zur Option [Identitätszuordnung für Personen-ID](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=de) hinzugefügt. |
| Juli 2020 | Neues Thema zu [Objekt-Arrays](/help/use-cases/object-arrays.md) oder „Datenhierarchien“ hinzugefügt. |
| &#x200B;14. April 2020 | Aktualisierungen der neuesten Benutzeroberfläche im Thema [Verbindungen erstellen](/help/connections/create-connection.md). |
| 27. Februar 2020 | Aktualisierungen an der [Funktionsunterstützung für Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md) |
| Dezember 2019 | Erster Entwurf der Dokumentation zu Customer Journey Analytics |

{style="table-layout:auto"}
