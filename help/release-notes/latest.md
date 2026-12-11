---
title: Aktuelle Versionshinweise zu Customer Journey Analytics
description: Sehen Sie sich die neuesten Customer Journey Analytics-Versionshinweise an, einschließlich neuer Funktionen, behobener Probleme und verschobener Versionen für den aktuellen Zeitraum.
exl-id: e8eab856-34e0-4875-b441-b1e680b9e111
feature: Release Notes
TQID: 'https://experienceleague.adobe.com/EQKhna8E33DddZQGWe3ASBKMY9r-UsfuUcJg7DMwH0w'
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
  - id: ad333ea6-e90d-4c8f-8d61-9f8690784d6f
    internal-label: Templates
  - id: ad5685a0-8296-4a0c-814c-658c10b4af12
    internal-label: Content Analytics
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: bcaa1b08-8269-4ff3-a0c2-f599783b6107
    internal-label: Filters
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
  - id: d3c978ee-1ff0-4475-968a-721e2dd99ef1
    internal-label: Freeform tables
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: ee41180fa5d78c0f18c0e8b5025c2cb5e9c83c6c
workflow-type: tm+mt
source-wordcount: '1535'
ht-degree: 14%
---
# Aktuelle Customer Journey Analytics-Versionshinweise (Oktober - Dezember 2026)

**Letzte Aktualisierung**: 11. Dezember 2026

Diese Versionshinweise decken den Zeitraum von Oktober bis Dezember 2026 ab. Versionen von Adobe Customer Journey Analytics basieren auf einem [Modell der kontinuierlichen Bereitstellung](releases.md), das einen besser skalierbaren, schrittweisen Ansatz für die Implementierung von Funktionen ermöglicht. Dementsprechend werden diese Versionshinweise mehrmals im Monat aktualisiert. Bitte überprüfen Sie sie regelmäßig.

## Neue oder aktualisierte Funktionen

| Funktion und Beschreibung | [Rollout-Beginn](releases.md) | [Allgemeine Verfügbarkeit](releases.md) |
| -----------|-----------|-----------|
| **Schreibgeschützte Berechtigung für den Customer Journey Analytics MCP-Server**<br/> Administratoren können Benutzenden jetzt schreibgeschützten Zugriff auf den Customer Journey Analytics MCP-Server gewähren. Das neue Berechtigungselement [!UICONTROL Nur-Lese-Zugriff für MCP] bietet Benutzern Zugriff auf alle schreibgeschützten Tools, ohne dass sie Projekte, Segmente oder berechnete Metriken erstellen können.<p>Das vorhandene Berechtigungselement [!UICONTROL MCP-Zugriff] wird in [!UICONTROL MCP-Vollzugriff] umbenannt. Benutzende mit dieser Berechtigung behalten Zugriff auf alle Tools, einschließlich Tools zum Erstellen, Ändern oder Löschen von Komponenten.</p><p>Weitere Informationen finden Sie unter [Einrichten von Berechtigungen](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) in der Dokumentation zum Customer Journey Analytics MCP-Server.</p> | | &#x200B;6. Oktober 2026 |
| **LLM-Kundenerlebnisse in Analysis Workspace mit Conversation Insights analysieren**<br/> Customer Journey Analytics bringt jetzt unstrukturierte Chat-Daten in Analysis Workspace ein, sodass Sie Berichte über LLM-gestützte Browser- und Kauferlebnisse in Ihren Properties erstellen können.<p>Mit dieser Funktion können Sie:</p><ul><li>Sammeln Sie Eingabeaufforderungen, Antworten und Agentenmetadaten von Gesprächsagenten (entweder den benutzerdefinierten Agenten Ihres Unternehmens oder Adobe Brand Concierge) über Web SDK.</li><li>Analysieren Sie Absicht, Tonfall und Sentiment, damit Sie verstehen können, was Kunden fragen, wie Ihr Agent reagiert und wie Ihre Kunden über ihre Interaktionen denken.</li><li>Analysieren Sie im benötigten Umfang anhand Ihres vorhandenen Schemas, Ihrer Datensätze und Datenansichten und nutzen Sie dann die Gelegenheit, Einblicke in Analysis Workspace zu gewinnen.</li><li>Verknüpfen Sie Konversationen mit Ergebnissen, indem Sie Agenteninteraktionen mit Ihren allgemeinen Journey-Kunden verknüpfen, damit Sie echte Auswirkungen auf Konversion, Interaktion und mehr messen können.</li></ul><p>Zuvor waren LLM-gestützte Erlebnisse schwer zu messen und es war nahezu unmöglich, eine Verbindung zu den Journey-Systemen Ihrer bestehenden Kunden herzustellen.</p><p>Weitere Informationen finden Sie unter [Unterhaltungs-Insights](/help/conversation-insights/overview.md).</p> | &#x200B;29. Oktober 2026<p>(Ursprünglich für den 22. September 2026 geplant)</p> | TBD |
| **Adobe Brand Visibility-Integration**<br/> Verbinden Sie Adobe Brand Visibility mit den Customer Journey Analytics-Daten Ihres Unternehmens, damit Sie messen können, wie sich die KI-gesteuerte Erkennung in echte Website-Interaktion und Geschäftsergebnisse niederschlägt.<p>Weitere Informationen finden Sie unter [Adobe Brand Visibility-Integration](/help/integrations/bv/bv.md).</p> | | &#x200B;8. Oktober 2026 |
| **Journey-Arbeitsfläche: Prozentsätze vergleichen**<br/> Beim Vergleichen einer Journey mit einem vorherigen Zeitraum können Sie jetzt die neue Option [!UICONTROL Prozentsätze vergleichen] aktivieren, um die Änderung in Prozentpunkten für jeden Knoten, jeden Pfeil und jeden Fallout anzuzeigen. Dies ist beim Vergleich von Raten nützlich, z. B. bei der Bindung zwischen Knoten oder beim Fallout, da der Vergleich auch dann genau bleibt, wenn die Anzahl der Personen auf dem Journey zwischen Datumsbereichen unterschiedlich ist.<p>Weitere Informationen finden Sie unter „Prozentsätze vergleichen“ in [Konfigurieren einer Journey-Arbeitsflächen-Visualisierung](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings).</p> | | &#x200B;19. Oktober 2026 |
| **Präzise Legendenbeschriftungen in Visualisierungen**<br/> Sie können jetzt die Beschriftungen von Visualisierungslegenden kürzen, damit Sie sie auf einen Blick auseinanderhalten können. Die Einstellung [!UICONTROL Präzise Beschriftungen] konzentriert sich intelligent auf die Informationen, die eine Beschriftung von einer anderen unterscheiden, indem sie Metrik-, Segment-, Dimensionselement- oder Datumsbereichsnamen entfernt, die jede Beschriftung freigibt.<p>Ohne knappe Beschriftungen wiederholt jede Legendenbeschriftung die freigegebenen Namen, was zu langen Beschriftungen führen kann, deren Unterschiede nur beim Bewegen des Mauszeigers sichtbar sind.</p><p>Präzise Beschriftungen sind standardmäßig deaktiviert und stehen für Visualisierungen von Bereichen, Balken, Kombinationsfeldern, Ringdiagrammen, Histogrammen, horizontalen Balken, Linien und Venn zur Verfügung, einschließlich gestapelter Versionen.</p><p>Weitere Informationen finden Sie unter [Präzise Beschriftungen](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels).</p> | | &#x200B;29. Oktober 2026 |
| **Beschreibungen für Komponenten und Projekte automatisch generieren** <br/>Sie können jetzt automatisch Beschreibungen für Dimensionen, Metriken, berechnete Metriken, Segmente und Datumsbereiche generieren. Auf diese Weise können Workspace-Benutzende verstehen, welche Komponenten verwendet werden sollen, insbesondere in Organisationen mit großen Komponentenbibliotheken. <p>Sie können für eine einzelne Komponente eine Beschreibung oder für viele Komponenten gleichzeitig Beschreibungen erstellen. Weitere Informationen finden Sie unter [Beschreibungen automatisch generieren](/help/components/add-component-descriptions.md#automatically-generate-descriptions).</p><p>Sie können auch Beschreibungen für Workspace-Projekte generieren, wenn Sie ein Projekt [speichern](/help/analysis-workspace/build-workspace-project/save-projects.md) oder über [Projektinformationen und -einstellungen](/help/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings).</p> | &#x200B;29. Oktober 2026 | &#x200B;18. November 2026 |
| **CX Enterprise Coworker: Fragen zu Ihrem Inhalt stellen** <br/>Sie können jetzt den Coworker Chat verwenden, um von Content Analytics präzise Antworten auf Ihre Inhalte zu erhalten. Stellen Sie eine spezifische Frage, z. B.: „Welche Bilder haben im letzten Quartal den höchsten Umsatz erzielt?“ oder eine allgemeine Frage, z. B.: „Welche Inhalte sollte ich priorisieren?“. Ein Mitarbeiter weiß, wie Content Analytics-Daten strukturiert sind, und wendet die Berichtsregeln an, die ein erfahrener Analyst anwenden würde, sodass Marketing-Experten und andere Geschäftsbenutzer ohne fundiertes Content Analytics-Fachwissen zuverlässige Ergebnisse erhalten.<p>Weitere Informationen finden Sie unter [Stellen von Fragen zu Ihrem Inhalt mit dem Coworker Chat](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-insights/content-performance/ask-content-questions).</p> | &#x200B;14. Oktober 2026 | &#x200B;3. November 2026 |
| **Das produktinterne Erlebnis für Kollegen**<br/> Kollegen ist jetzt in einem Chat-Bedienfeld in Analysis Workspace verfügbar. Ein Mitarbeiter verwendet das Projekt, das Sie geöffnet haben, als Kontext, sodass Sie Fragen zu Ihrer Analyse stellen können, ohne zu erklären, was das Projekt enthält.<p>Mithilfe des produktinternen Erlebnisses für Kollegen können Sie:</p><ul><li>Fassen Sie das geöffnete Projekt zusammen, finden Sie Erkenntnisse und führen Sie eine Ursachenanalyse durch.</li><li>Erstellen und bearbeiten Sie das Projekt mit Eingabeaufforderungen in natürlicher Sprache. Sie können beispielsweise Bedienfelder und Tabellen hinzufügen, Daten aufschlüsseln, Visualisierungstypen und Datumsbereiche ändern und Segmente erstellen.</li></ul><p>Weitere Informationen finden Sie unter [Verwenden des produktinternen Erlebnisses für Kollegen](/help/analysis-workspace/coworker.md).</p> | &#x200B;29. Oktober 2026 | &#x200B;7. Dezember 2026 |
| **Customer Journey Analytics-API: Erweiterte Trend-Datumsberichte**<br/> In einem neuen Handbuch werden die erweiterten Funktionen von Trend-Datumsberichten beschrieben, einschließlich Datumsbereichsvergleichen und Hinzufügen von Segmenten.<p>Weitere Informationen finden Sie unter [Erweiterte Datums-Trend-Berichte](https://developer.adobe.com/cja-apis/docs/endpoints/reporting/advanced) in der Dokumentation zur Customer Journey Analytics-API.</p> | | &#x200B;1. November 2026 |



### Fehlerbehebungen in Customer Journey Analytics

<!--The following list is up to Dec 11 @3:25pm-->

**Analysis Workspace**: AN-512027, AN-506723, AN-509075, AN-509084, AN-506166, AN-503554, AN-504059, AN-504714, AN-503131, AN-503120, AN-497754, AN-496202, AN-492837, AN-493675, AN-514215, AN-496176, AN-514246, AN-514354, AN-499785, AN-468343, AN-454991, AN-468242, AN-467910, AN-AN-510057, AN-, AN-ALL-AN-ALL
**Komponenten**:
**Verbindungen**: AN-511812, AN-510612
**Content Analytics**: AN-497715
**Geführte Analyse**: AN-504083, AN-504730
**Exporte**: AN-508165, AN-505906, AN-501209, AN-509041, AN-502746, AN-495079, AN-493500, AN-498685, AN-513644, AN-497063
**Datenansichten**: AN-511664, AN-506759, AN-505157, AN-501126, AN-503546, AN-504076, AN-504527, AN-497685, AN-497088, AN-496558, AN-460972, AN-442279, AN-517985
**Datenaufnahme**: AN-506709, AN-504179, AN-503622, AN-504626, AN-504563, AN-502231, AN-500536, AN-498557, AN-496372, AN-499561, AN-499778, AN-494240, AN-492237, AN-494263, AN-498784, AN-512235, AN-490474, AN-512119, AN-499061, AN-491239, AN-513388, AN-509825, AN-
**Implementierung**:
**Report Builder**: AN-507040, AN-503623, AN-498671, AN-496203, AN-495591, AN-499565, AN-499494, AN-502100, AN-513348, AN-452887, AN-441864, AN-377504
**Berichterstellung**: AN-507802, AN-506816, AN-508473, AN-508011, AN-502941, AN-501642, AN-501548, AN-505577, AN-501963, AN-501894, AN-501767, AN-497724, AN-499369, AN-496254, AN-501809, AN-494375, AN-499212, AN-512476, AN-498854, AN-495639, AN-496975, AN-462471, AN-463210, AN-511755, AN--ALL
**Segmentierung**: AN-501768, AN-504667, AN-510436, AN-510285, AN-513289, AN-458284, AN-463078, AN-465305
**Terminierte Berichte**: AN-512029, AN-509009, AN-498635, AN-494373, AN-493900
**Freigegebene Metriken und Dimensionen**: AN-503177, AN-496649, AN-512578
**Zielgruppenanalyse**: AN-503070, AN-502214, AN-498642, AN-430065
**Sonstige**: AN-458463

## Zurückgestellte Funktionen

| Funktion und Beschreibung | [Rollout-Beginn](releases.md) | [Allgemeine Verfügbarkeit](releases.md) |
| -----------|-----------|-----------|
| **Berichte zur Gesamtpopulation**<br/> Sie können jetzt in Profil- und Lookup-Datensätzen definierte Entitäten analysieren und Berichte dazu erstellen, die in einer Customer Journey Analytics-Verbindung vorhanden sind. Diese Analyse und das Reporting gehen über zeitbasierte Ereignisreihen aus Ereignisdatensätzen hinaus. <p>Diese Funktion ermöglicht neue Klassen von Abfragen, Metriken und Zielgruppendefinitionen, die den gesamten Umfang des Kundenstamms eines Unternehmens widerspiegeln.</p><p>(Link zur Dokumentation folgt.)</p> | | TBD<p>(Ursprünglich für den 22. September 2026 geplant)</p> |
| **Streaming-Mediendienste: Unterstützung von Zeitplandaten** <br/>Sie können jetzt Zeitplandaten von früheren Live-Inhalten von Streaming-Medien hochladen, um Zuschauerzahlen einfacher und genauer zu verfolgen.<p>Im Folgenden finden Sie Beispiele für Live-Inhalte, die beim Hochladen von Zeitplandaten unterstützt werden:</p><ul><li>FAST-Plattformen (Free Ad-Supported TV)</li><li>Lokale Datenströme</li><li>Live-Sportübertragungen</li></ul><p>Durch das Hochladen von Zeitplandaten können Sie die Zuschauerzahlen für einzelne Programme verfolgen, die in dem von Ihnen in der Upload-Datei angegebenen Zeitraum gelaufen sind. Sie können sogar Zuschauerzahlen für bestimmte Themen oder Programmsegmente erfassen.</p><p>Diese Funktionen sind unabhängig davon verfügbar, wie Sie die Erfassung von Streaming-Medien implementiert haben.</p><p>Zuvor war es bei der Analyse von Live-Inhalten schwierig, eine bestimmte Sitzung genau mit bestimmten Programmen zu verknüpfen, und es war nicht möglich, eine bestimmte Sitzung mit einzelnen Themen oder Programmsegmenten zu verknüpfen.</p><p>Weitere Informationen finden Sie unter [Plandaten zum Tracking von Live-Inhalten hochladen](https://experienceleague.adobe.com/de/docs/media-analytics/using/media-use-cases/track-schedule-data).</p> | &#x200B;29. Oktober 2025 | TBD<p>(Ursprünglich für den 29. Oktober 2025 geplant)</p> |

>[!MORELIKETHIS]
>
>* [Frühere Versionshinweise zu Customer Journey Analytics für 2026](/help/release-notes/2026.md)
>* [Versionshinweise zu Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/release-notes/latest.html?lang=de)
>* [Versionshinweise zur Streaming Media Collection](https://experienceleague.adobe.com/docs/media-analytics/using/additional-resources/release-notes.html?lang=de)
>* [Versionshinweise zu CX Enterprise](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=de)
>* [Aktualisierungen der Dokumentation zu Customer Journey Analytics](/help/release-notes/doc-changes.md)
