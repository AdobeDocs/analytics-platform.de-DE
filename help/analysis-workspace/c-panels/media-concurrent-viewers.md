---
title: Bedienfeld „Gleichzeitige Medienbetrachter“
description: Erfahren Sie, wie Sie das Bedienfeld „Gleichzeitige Medienbetrachter“ in Analysis Workspace verwenden und interpretieren.
feature: Panels
exl-id: a442fb9c-165f-4136-95e2-ce92b9280c25
role: User
TQID: 'https://experienceleague.adobe.com/IkzScFK8pyrB-ejW-Kjtgwm-A5XfdLSR-5JqrU30EGw'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: e634a07b-b7ca-4af3-a124-3024ce559e17
    internal-label: Workspace panels
subfeature_v2:
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: ff8dd2ce69882beaf23249929b0a3803dbec3550
workflow-type: tm+mt
source-wordcount: '1215'
ht-degree: 86%
---
# Panel „Gleichzeitige Medienbetrachtende“ {#media-concurrent-viewers-panel}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="workspace_mediaconcurrentviewers_button"
>title="Gleichzeitige Medienbetrachtende"
>abstract="Erstellen Sie ein Panel, um gleichzeitige Betrachtende über einen bestimmten Zeitraum zu analysieren."

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="workspace_mediaconcurrentviewers_panel"
>title="Gleichzeitige Medienbetrachtende"
>abstract="Analysieren Sie die gleichzeitig Betrachtenden im Zeitverlauf, zeigen Sie Informationen zum maximalen gleichzeitigen Zugriff an oder schlüsseln Sie Daten mithilfe von Segmenten, Dimensionen, Dimensionselementen oder Datumsbereichen auf und vergleichen Sie sie."

<!-- markdownlint-enable MD034 -->


>[!BEGINSHADEBOX]

_In diesem Artikel wird das Bedienfeld „Gleichzeitige Medienbetrachter“ in_ ![CustomerJourneyAnalytics](/help/assets/icons/CustomerJourneyAnalytics.svg) _&#x200B;**Customer Journey Analytics**&#x200B;_ dokumentiert.<br/>_Siehe [Bedienfeld „Gleichzeitige Medienbetrachter“](https://experienceleague.adobe.com/de/docs/analytics/analyze/analysis-workspace/panels/media-concurrent-viewers) für die_ ![AdobeAnalytics](/help/assets/icons/AdobeAnalytics.svg) _&#x200B;**Adobe Analytics**-Version dieses Artikels._

>[!ENDSHADEBOX]


>[!NOTE]
>
>Das Panel „Medien-Zielgruppendurchschnitt pro Minute“ ist nur für Kundinnen und Kunden verfügbar, die das Streaming Media Collection-Add-on für Customer Journey Analytics gekauft haben.
>
>Wenden Sie sich an Ihren Adobe-Vertriebskontakt oder Ihr Adobe-Accountteam, um weitere Informationen zu erhalten.
>

Das Panel **[!UICONTROL Gleichzeitige Medienbetrachter]** ermöglicht die Analyse von gleichzeitigen Betrachtenden im Zeitverlauf, mit Details zum maximalen gleichzeitigen Zugriff sowie der Möglichkeit von Aufschlüsselungen und Vergleichen.

Sie können gleichzeitige Betrachtende analysieren, um zu verstehen, wo maximaler gleichzeitiger Zugriff auftrat oder wo es zu Abbrüchen kam. So erhalten Sie wertvolle Erkenntnisse zur Qualität von Inhalten und Interaktion mit Betrachtenden. Sie können das Panel außerdem als Hilfe bei der Fehlerbehebung oder Planung von Volumen oder Skalierung verwenden.

In Analysis Workspace umfasst die Metrik „Gleichzeitige Betrachter“ die Anzahl der Unique Persons, die sich Ihre Medien-Streams unabhängig von der Anzahl der Sitzungen zu einem bestimmten Zeitpunkt ansehen.


>[!BEGINSHADEBOX]

Unter ![VideoCheckedOut](/help/assets/icons/VideoCheckedOut.svg) [Panel Gleichzeitige Medienbetrachter](https://experienceleague.adobe.com/de/docs/analytics-learn/tutorials/analysis-workspace/using-panels/media-concurrent-viewers-panel-in-analysis-workspace){target="_blank"} finden Sie ein Demovideo.

{{videoaa}}

>[!ENDSHADEBOX]

## Verwenden

So verwenden Sie das Panel **[!UICONTROL Gleichzeitige Medienbetrachter]**:

1. Erstellen Sie ein Panel **[!UICONTROL Gleichzeitige Medienbetrachter]**. Informationen zum Erstellen eines Bedienfelds finden Sie unter [Erstellen eines Bedienfelds](panels.md#create-a-panel).

1. Stellen Sie sicher, dass Sie eine Datenansicht für das Panel auswählen, in der Komponenten aus der Streaming-Mediensammlung konfiguriert sind.

1. Legen Sie die [Eingabe](#panel-input) für das Bedienfeld fest.

1. Sehen Sie sich die [Ausgabe](#panel-output) für das Bedienfeld an.

### Panel-Eingabe

Sie können das Panel „Gleichzeitige Medienbetrachtende“ mithilfe der folgenden Eingabeeinstellungen konfigurieren:

| Einstellung | Beschreibung |
|---|---|
| **[!UICONTROL Datumsbereich der Panels]** | Der Datumsbereich des Panels ist standardmäßig „Heute“.  Sie können ihn so verändern, dass Sie einen einzelnen Tag oder viele Monate auf einmal betrachten können. <br> <br>Diese Visualisierung ist auf 1440 Datenzeilen beschränkt (z. B. 24 Stunden bei einer Granularität auf Minutenebene).  Wenn eine Kombination aus Datumsbereich und Granularität mehr als 1.440 Zeilen zur Folge hat, wird die Granularität automatisch aktualisiert, um den vollständigen Datumsbereich anzuzeigen. |
| **[!UICONTROL Granularität]** | Die Standardgranularität ist „Minute“.<br>Diese Visualisierung ist auf 1.440 Datenzeilen beschränkt (z. B. 24 Stunden bei einer Granularität auf Minutenebene).  Wenn eine Kombination aus Datumsbereich und Granularität mehr als 1.440 Zeilen zur Folge hat, wird die Granularität automatisch aktualisiert, um den vollständigen Datumsbereich anzuzeigen. |
| **[!UICONTROL Zusammenfassende Zahlen der Panels]** | Um Details zu Datum und Uhrzeit für gleichzeitige Betrachter anzuzeigen, steht eine Zusammenfassungsnummer zur Verfügung. Das Maximum zeigt Details zu Spitzenzeiten von gleichzeitigen Aufrufen an. **[!UICONTROL Minimum]** zeigt Details für die Talsohle an.  Im Panel wird standardmäßig nur das Maximum angezeigt, Sie können dies jedoch ändern, um nur das Minimum oder sowohl Maximum als auch Minimum anzuzeigen.<br><br>Wenn Sie Aufschlüsselungen verwenden, wird für jede Dimension eine Zusammenfassungsnummer angezeigt. |
| **[!UICONTROL Serienaufschlüsselung]** | Optional können Sie Ihre Visualisierung nach Segmenten, Dimensionen, Dimensionselementen oder Datumsbereichen aufschlüsseln.<br>Sie können bis zu 10 Zeilen auf einmal ansehen. Aufschlüsselungen sind auf eine einzelne Ebene beschränkt.<br>Beim Ziehen einer Dimension werden die oberen Dimensionselemente automatisch anhand des im Panel ausgewählten Datumsbereichs ausgewählt.<br>Ziehen Sie zum Vergleichen von Datumsbereichen zwei oder mehr Datumsbereiche in das Aufschlüsselungssegment der Serie. |

Im Folgenden finden Sie ein Beispiel für das für die Granularität **[!UICONTROL Minute]** konfigurierte Panel mit den Zusammenfassungszahlen für **[!UICONTROL Nur Maximum]**. Und aufgeschlüsselt nach **[!UICONTROL Sonstige]**, **[!UICONTROL Tabelle]**, **[!UICONTROL Handy]**, **[!UICONTROL Spielkonsole]**, **[!UICONTROL Medienplayer]**, **[!UICONTROL Set-top-Box]**, **[!UICONTROL Fernseher]**.

![Die Serienaufschlüsselungsansicht Gleichzeitige Medienbetrachter mit 7 von 10 Dimensionen, Segmenten oder Datumsbereichen.](assets/concurrent-viewers-series-breakdown.png)

### Panel-Ausgabe

Das Panel „Gleichzeitige Medienbetrachtende“ gibt ein Liniendiagramm und Zusammenfassungszahlen zurück, die Details zu maximalen und/oder minimalen gleichzeitigen Betrachtenden enthalten.  Oben im Panel wird eine Zusammenfassungszeile angezeigt, die Sie an die ausgewählten Panel-Einstellungen erinnert.

Sie können jederzeit ![Panel „Gleichzeitige Medienbetrachter“ bearbeiten](/help/assets/icons/Edit.svg) auswählen, um das Panel zu bearbeiten und neu zu erstellen.

Wenn Sie eine Serienaufschlüsselung ausgewählt haben, wird für jeden der folgenden Punkte eine Zeile im Liniendiagramm und eine Zusammenfassungszahl angezeigt:

![Die Ausgabe für Gleichzeitige Medienbetrachter.](assets/concurrent-viewers-output.png)

### Datenquelle

Die einzige Metrik, die in diesem Panel verwendet werden kann, ist **[!UICONTROL Gleichzeitige Betrachter]**:

| Metrik | Beschreibung |
|---|---|
| **[!UICONTROL Gleichzeitige Betrachter]** | Die Anzahl der Unique Persons, die Ihre Medien-Streams zu einem bestimmten Zeitpunkt angesehen haben, unabhängig von der Anzahl der Sitzungen. |

Eine Freiformtabelle ist in dieser Ansicht nicht verfügbar.  Um die Datenquelle anzuzeigen, können Sie die Datenquelle über das Kontextmenü für die Liniendiagrammvisualisierung herunterladen und **[!UICONTROL Daten als CSV herunterladen]** auswählen.  Serienaufschlüsselungen sind enthalten.

![Die Ausgabeoptionen für Gleichzeitige Betrachter mit der hervorgehobenen Option Daten als CSV herunterladen.](assets/concurrent-viewers-download-csv.png)

## Häufig gestellte Fragen (FAQ)

| Frage | Antwort |
|---|---|
| Wo ist die Freiformtabelle? Wie kann ich die Datenquelle anzeigen? | Die Freiformtabelle ist in dieser Ansicht nicht verfügbar.  Sie können die Datenquelle über das Kontextmenü des Liniendiagramms herunterladen und die Option **[!UICONTROL Daten als CSV herunterladen]** auswählen. |
| Warum hat sich meine Granularität verändert? | Diese Visualisierung ist auf 1440 Datenzeilen beschränkt (z. B. 24 Stunden bei einer Granularität auf Minutenebene).  Wenn eine Kombination aus Datumsbereich und Granularität mehr als 1.440 Zeilen zur Folge hat, wird die Granularität automatisch aktualisiert, um den vollständigen Datumsbereich anzuzeigen.<br><br>Wenn Sie von einem größeren zu einem kleineren Datumsbereich wechseln, wird die Granularität auf das niedrigste zulässige Detail aktualisiert, sobald der Datumsbereich geändert wird. Um eine höhere Granularität anzuzeigen, bearbeiten Sie das Panel und erstellen Sie es erneut. |
| Wie vergleiche ich Videonamen, Segmente, Inhaltstypen und andere? | Um diese Elemente in einer einzigen Visualisierung zu vergleichen, ziehen Sie Segmente, Dimensionen oder bestimmte Dimensionselemente in das Aufschlüsselungssegment der Serie.<br><br>Die Ansicht ist auf 10 Aufschlüsselungen beschränkt.  Um mehr als 10 ansehen zu können, müssen Sie mehrere Panels verwenden. |
| Wie vergleiche ich Datumsbereiche? | Um Datumsbereiche in einer einzigen Visualisierung zu vergleichen, verwenden Sie die Serienaufschlüsselungen, indem Sie zwei oder mehr Datumsbereiche in den Serienaufschlüsselungsbereich ziehen.  Diese Datumsbereiche überschreiben den Datumsbereich des Panels. |
| Wie ändere ich den Visualisierungstyp? | Dieses Panel ermöglicht nur die Linienvisualisierung für die Zeitreihe. |
| Kann ich die Anomalieerkennung ausführen? | Nein.  Die Anomalieerkennung ist für dieses Panel nicht verfügbar. |
| Warum sollte ich Unique Persons anstelle von aktiven Sitzungen verwenden? | Die Verwendung von Unique Persons ermöglicht das Entfernen unerwünschter Spitzen an Sendungsgrenzen (wo Sitzungen gleichzeitig enden und beginnen). |
| Was bedeutet es, gleichzeitige Zuschauer mit einer höheren Granularität als Minute zu haben? | Bei einer Granularität von mehr als einer Minute stellen gleichzeitige Betrachter die Summe der gleichzeitigen Unique Viewers für alle Minuten innerhalb dieses Zeitraums dar.  Beispielsweise ist bei einer Granularität auf Stundenebene die Anzahl der gleichzeitigen Betrachter die Summe der gleichzeitigen Unique Persons für alle Minuten innerhalb der Stunde. |
| Zeigt das Arbeitsbereich-Bedienfeld dieselben Informationen wie der Bericht zu gleichzeitigen Betrachtern? | Nein.  In Analysis Workspace ist die Metrik „Gleichzeitige Betrachter“ definiert als die Anzahl der Unique Persons, die sich Ihren Medien-Stream zu einem bestimmten Zeitpunkt ansehen. Unabhängig von der Anzahl der Sitzungen.<br><br>Diese Metrik unterscheidet sich vom Bericht Gleichzeitige Betrachter im Bereich Berichte, wo die gleichzeitigen aktiven Sitzungen zugrunde gelegt werden. Durch die Verwendung von Unique Persons werden unerwünschte Spitzen an Sendungsgrenzen (wo Sitzungen gleichzeitig enden und beginnen) entfernt. |

<!-- For more information about Media Concurrent Viewers, visit [MA doc page]( https://url). -->


>[!MORELIKETHIS]
>
>[Bedienfeld erstellen](/help/analysis-workspace/c-panels/panels.md#create-a-panel)
>[Panel „Bei der Medienwiedergabe verbrachte Zeit“](media-playback-time-spent.md)
>[Panel Medien-Zielgruppendurchschnitt pro Minute](average-minute-audience-panel.md)
>