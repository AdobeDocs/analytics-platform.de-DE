---
description: Verwenden Sie die Kartenvisualisierung, um Daten in einer geografischen Kartenvisualisierung darzustellen.
title: Zuordnung
feature: Visualizations
role: User, Admin
exl-id: 6656b34a-ae1e-4f9f-9c6d-13c54e49625c
TQID: 'https://experienceleague.adobe.com/HFEY-P7m7s0Mukkzw-vWL7I5-WHSncEppX-basxJHGw'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: ad333ea6-e90d-4c8f-8d61-9f8690784d6f
    internal-label: Templates
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: e44e560d-5e5c-4a5f-9a87-eb8adbb817af
    internal-label: Calculated metrics
  - id: fa6ac035-8403-478b-9ce1-3fe29d211fca
    internal-label: Annotations
  - id: bee1d787-7e5f-52f2-a27b-db3204cbc423
    internal-label: Visualizations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: ff8dd2ce69882beaf23249929b0a3803dbec3550
workflow-type: tm+mt
source-wordcount: '2815'
ht-degree: 10%
---
# Zuordnung {#map}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="workspace_map_button"
>title="Zuordnung"
>abstract="Diese Visualisierung stellt Metriken dar, indem sie sie auf einer Karte überlagert. Dies ist nützlich, um Daten über verschiedene geografische Regionen hinweg zu identifizieren."

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="workspace_map_bubbles"
>title="Blasen"
>abstract="Plotten Sie Ereignisse mithilfe von Blasen."

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="workspace_map_heatmap"
>title="Heatmap"
>abstract="Plotten Sie Ereignisse mithilfe einer Heatmap."

<!-- markdownlint-enable MD034 -->

>[!BEGINSHADEBOX]

_In diesem Artikel wird die Kartenvisualisierung in_ ![CustomerJourneyAnalytics](/help/assets/icons/CustomerJourneyAnalytics.svg) _&#x200B;**Customer Journey Analytics** dokumentiert._<br/>_Siehe [Map](https://experienceleague.adobe.com/de/docs/analytics/analyze/analysis-workspace/visualizations/map-visualization) für die_ ![AdobeAnalytics](/help/assets/icons/AdobeAnalytics.svg) _&#x200B;**Adobe Analytics**-Version dieses Artikels._

>[!ENDSHADEBOX]

Mit der ![Globus](/help/assets/icons/Globe.svg)-**[!UICONTROL Karten]**-Visualisierung in Analysis Workspace können Sie eine visuelle Zuordnung einer beliebigen Metrik (einschließlich berechneter Metriken) erstellen. Sie ist hilfreich bei der Identifizierung und dem Vergleich von Metriken über verschiedene geografische Regionen hinweg.

>[!BEGINSHADEBOX]

Ein Demovideo finden Sie unter ![VideoCheckedOut](/help/assets/icons/VideoCheckedOut.svg) [Kartenvisualisierung](https://experienceleague.adobe.com/de/docs/customer-journey-analytics-learn/tutorials/analysis-workspace/visualizations/configure-and-use-the-map-visualization){target="_blank"}.

>[!ENDSHADEBOX]

## Voraussetzungen

### Hinzufügen von Kontextbezeichnungen in Datenansichten

In den Einstellungen für Datenansichten in Customer Journey Analytics können Admins [Kontextbeschriftungen](/help/data-views/component-settings/overview.md) zu einer Dimension oder Metrik hinzufügen, und Customer Journey Analytics-Services wie die [!UICONTROL Zuordnungs]-Visualisierung können diese Beschriftungen für ihre Zwecke verwenden.

#### Erforderliche Kontextbeschriftungen für Breiten- und Längengrad in der Kartenvisualisierung

Kontextbeschriftungen sind erforderlich, damit die Kartenvisualisierung funktioniert. Ohne die folgenden Kontextkennzeichnungen funktioniert die Kartenvisualisierung nicht, da keine Breiten- und Längengraddaten zur Verfügung stehen.

* [!UICONTROL Geo: Breitengrad]
* [!UICONTROL Geo: Längengrad]

So fügen Sie diese Kontextbeschriftungen hinzu:

1. Wählen Sie in Customer Journey Analytics **[!UICONTROL Daten-Management]** > **[!UICONTROL Datenansichten]** aus.

1. Wählen Sie auf der Seite Datenansichten die Datenansicht aus, die Daten enthält, die Sie in der Kartenvisualisierung analysieren möchten.

1. Wählen Sie die Registerkarte **[!UICONTROL Komponenten]** aus.

1. (Bedingt) Wenn Sie Web SDK verwenden und Sie Breiten- und Längengrad so konfiguriert haben, dass diese Daten in Ihren Datenstrom eingefügt werden, oder wenn Sie Analytics Source Connector zum Ausfüllen von Ereignisdaten verwenden, sollten die Breiten- und Längengradfelder bereits in Ihrem Schema verfügbar sein und mit den richtigen Kontextkennzeichnungen ausgefüllt werden.

   Suchen Sie diese Schemafelder **[!UICONTROL Breitengrad]** und **[!UICONTROL Längengrad]** (in **[!UICONTROL Ereignis-Datensätzen]** > **[!UICONTROL placeContext]** > **[!UICONTROL geo]** > **[!UICONTROL _schema]**) und ziehen Sie sie als Dimensionen in Ihre Datenansicht, wenn sie noch nicht vorhanden sind.

   Wenn diese Schemafelder als Dimensionen in Ihrer Datenansicht vorhanden sind, werden ihre Kontextbeschriftungen automatisch angewendet, und die Zuordnungsvisualisierung verwendet sie ohne zusätzliche Konfiguration.

   ![Schemafelder für Breiten- und Längengrad zur Datenansicht hinzufügen](assets/dataview-lat-long-default.png)

1. (Bedingt) Wenn Sie benutzerdefinierte Dimensionen haben, die Sie für Breiten- und Längengrad-Daten verwenden möchten, können Sie die Kontextkennzeichnungen in den benutzerdefinierten Feldern konfigurieren:

   1. Wählen Sie im Abschnitt **[!UICONTROL Dimensionen]** die Dimension aus, die die Längengraddaten enthält.

   1. Beginnen Sie im Abschnitt **[!UICONTROL Komponenteneinstellungen]** in der rechten Leiste im Feld **[!UICONTROL Kontextkennzeichnungen]** mit der Eingabe von `Longitude` und wählen Sie es dann aus dem Dropdown-Menü aus.

      ![Kontextkennzeichnungen für Breiten- und Längengrad](assets/map-context-labels-lat-long.png)

   1. Wiederholen Sie diesen Vorgang, um die Kontextbeschriftung **[!UICONTROL Breitengrad]** zur Dimension hinzuzufügen, die die Breitengraddaten enthält.

   1. (Optional) Standardmäßig sind diese Dimensionen auf die Stadt- oder Postleitzahlebene in der Kartenvisualisierung genau und zeigen in Workspace-Berichten zwei Dezimalstellen an. Sie können sie in der Kartenvisualisierung innerhalb eines Meters genau anpassen und so 5 Dezimalstellen in Workspace-Berichten anzeigen. Weitere Informationen zum Anpassen der Präzisionsstufe finden Sie unter [Konfigurieren präziser Positionen für Dimensionen](#configure-precise-locations-for-dimensions).

1. Select **[!UICONTROL Speichern und fortfahren]** > **[!UICONTROL Speichern und beenden]**.

#### Erforderliche Kontextbeschriftungen für Geo-Vorlagen

Adobe bietet mehrere [vorgefertigte Vorlagen](/help/analysis-workspace/templates/use-templates.md#web-audience), die die Zuordnungsvisualisierung verwenden. Um jede Vorlage zu verwenden, müssen Sie die entsprechende Kontextbeschriftung zu einer Dimension in Ihrer Datenansicht hinzufügen.

Im Folgenden finden Sie die Vorlagen und die erforderliche Kontextbeschriftung. Ohne diese Beschriftungen funktionieren die Vorlagen nicht, da keine Geodaten vorhanden sind, mit denen gearbeitet werden kann.

| Vorlagenname | Erforderlicher Kontexttitel |
|---------|----------|
| Geo-Länder | [!UICONTROL Geo: Geo-Land] |
| Geo-Regionen | [!UICONTROL Geo: Geo-Region] |
| Geo-Städte | [!UICONTROL Geo: Geo-Stadt] |
| Geo-Bundesstaaten der USA | [!UICONTROL Geo: Geo-Status] |
| DMA zu Geo-USA | [!UICONTROL Geo: Geo-DMA] |

So fügen Sie diese Kontextbeschriftungen hinzu:

1. Wählen Sie in Customer Journey Analytics **[!UICONTROL Daten-Management]** > **[!UICONTROL Datenansichten]** aus.

1. Wählen Sie auf der Seite Datenansichten die Datenansicht aus, die Daten enthält, die Sie mit vordefinierten Vorlagen analysieren möchten, die die Zuordnungsvisualisierung verwenden. Wählen Sie in dieser Datenansicht fünf Dimensionen aus: eine mit den Länderdaten, eine mit den Regionsdaten, eine mit den Stadtdaten, eine mit den Bundesstaatsdaten und eine mit den DMA-Daten. Geben Sie diesen Dimensionen dann die entsprechende Kontextbeschriftung.

1. Wählen Sie die Registerkarte **[!UICONTROL Komponenten]** aus.

1. (Bedingt) Wenn Sie Web SDK verwenden und Geofelder konfiguriert haben, die in Ihrem Daten-Stream ausgefüllt werden sollen, oder wenn Sie Analytics Source Connector zum Ausfüllen von Ereignisdaten verwenden, sollten Geofelder bereits in Ihrem Schema verfügbar sein und mit den richtigen Kontextkennzeichnungen ausgefüllt werden.

   Suchen Sie die entsprechenden Schemafelder, z. B. **[!UICONTROL Stadt]**, **[!UICONTROL Postleitzahl]**, **[!UICONTROL Bundesland oder Provinz]** (in **[!UICONTROL Ereignisdatensätzen]** > **[!UICONTROL placeContext]** > **[!UICONTROL geo]**) und ziehen Sie sie als Dimensionen in Ihre Datenansicht, wenn sie noch nicht vorhanden sind.

   Wenn diese Schemafelder als Dimensionen in Ihrer Datenansicht vorhanden sind, werden ihre Kontextbeschriftungen automatisch angewendet, und die Geo-Vorlagen verwenden sie ohne zusätzliche Konfiguration.

   ![Geo-Schemafelder zur Datenansicht hinzufügen](assets/dataview-geo-default.png)

1. (Bedingt) Wenn Sie benutzerdefinierte Dimensionen haben, die Sie für Geodaten verwenden möchten, können Sie die Kontextbeschriftungen für die benutzerdefinierten Felder konfigurieren:

   1. Select : Die Dimension, die die Länderdaten enthält.

   1. Beginnen Sie im Abschnitt **[!UICONTROL Komponenteneinstellungen]** in der rechten Leiste im Feld **[!UICONTROL Kontextkennzeichnungen]** mit der Eingabe von `Geo Country` und wählen Sie es dann aus dem Dropdown-Menü aus.

      ![Kontextkennzeichnungen für Vorlagen](assets/map-context-labels-templates.png)

   1. Wiederholen Sie diesen Vorgang, um jeder Dimension, die die entsprechenden Daten enthält, die Kontextkennzeichnung **[!UICONTROL Geo: Geo-Region]**, **[!UICONTROL Geo: Geo-Stadt]**, **[!UICONTROL Geo: Geo-Status]** und **[!UICONTROL Geo: DMA]** hinzuzufügen.

1. Select **[!UICONTROL Speichern und fortfahren]** > **[!UICONTROL Speichern und beenden]**.

### Grafiktreiber müssen WebGL-Rendering unterstützen

Die Kartenvisualisierung verwendet WebGL für die Anzeige von Grafiken. Wenn Ihre Grafiktreiber das WebGL-Rendering nicht unterstützen, müssen Sie möglicherweise Ihre Treiber aktualisieren.

## Kartenvisualisierung in Customer Journey Analytics im Vergleich zu Adobe Analytics

Die Zuordnungsvisualisierung in Customer Journey Analytics unterscheidet sich von der Zuordnungsvisualisierung in Adobe Analytics folgendermaßen:

| Funktion | Customer Journey Analytics | Adobe Analytics |
|---------|----------|---------|
| Datenquelle | Verwenden Sie ein beliebiges Segment, das in Ihrer Datenansicht verfügbar ist, als Datenquelle. | Bietet die folgenden Optionen: <ul><li>Mobiler Breitengrad/Längengrad</li><li>Geografische Dimension<br/>Stellt Geosegmentierungsdaten über den Besucherstandort basierend auf der IP-Adresse des Besuchers dar. </li></ul> |
| Genauigkeit | Bei Datensätzen mit hoher Präzision können Sie die Dimensionen in Ihrer Datenansicht so konfigurieren, dass bis zu 5 Dezimalstellen angezeigt werden. Dadurch kann die Kartenvisualisierung innerhalb eines einzigen Meters genau sein. <p>Weitere Informationen finden Sie unter [Konfigurieren präziser Speicherorte für Dimensionen](#configure-precise-locations-for-dimensions).</p> | Die Daten sind auf die Ebenen [!UICONTROL Land], [!UICONTROL Region] und [!UICONTROL Stadt] korrekt. (Es geht nicht auf die Ebene DMA oder Postleitzahl.) |
| Segment aus einer Auswahl erstellen | Erstellen Sie ein Segment basierend auf einem bestimmten Bereich, den Sie in der Kartenvisualisierung auswählen. <p>Weitere Informationen finden Sie unter [Erstellen eines Segments aus der Zuordnungsvisualisierung](#create-a-segment-from-the-map-visualization).</p> | Erstellen Sie ein Segment basierend auf den Daten, die in der Kartenvisualisierung im Allgemeinen gemeldet werden. |
| Erstellen einer Audience aus einer Auswahl | Erstellen Sie eine Zielgruppe basierend auf einem bestimmten Bereich, den Sie in der Kartenvisualisierung auswählen. <p>Weitere Informationen finden Sie unter [Erstellen einer Zielgruppe aus der Kartenvisualisierung](#create-an-audience-from-the-map-visualization). | Es kann keine Zielgruppe aus der Zuordnungsvisualisierung erstellt werden. |
| Erstellen eines Trends aus einer Auswahl | Erstellen Sie eine Trend-Liniendiagramm-Visualisierung basierend auf einem bestimmten Bereich, den Sie in der Kartenvisualisierung auswählen. <p>Weitere Informationen finden Sie unter [Erstellen eines Trend-Liniendiagramms aus der Kartenvisualisierung](#create-a-trended-line-chart-from-the-map-visualization). <!-- is this correct? --> | Es kann kein Trend aus der Kartenvisualisierung erstellt werden. |
| Aufschlüsselung aus einer Auswahl hinzufügen | Schlüsseln Sie ein bestimmtes Dimensionselement, eine bestimmte Metrik, ein bestimmtes Segment oder einen bestimmten Datumsbereich auf, den Sie in der Kartenvisualisierung auswählen. <p>Weitere Informationen finden Sie unter [Aufschlüsselung aus der Kartenvisualisierung hinzufügen](#add-a-breakdown-from-the-map-visualization). | Es kann keine Aufschlüsselung aus der Kartenvisualisierung hinzugefügt werden. |

## Eine Kartenvisualisierung aufbauen {#begin-building-map}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="workspace_map_panel"
>title="Konfigurieren der Kartenvisualisierung"
>abstract="Wählen Sie die Metrik oder die berechnete Metrik aus, die als Grundlage für die Kartenvisualisierung verwendet wird. Sie können auch ein Segment hinzufügen, wenn Sie sich auf eine bestimmte Teilmenge der Daten konzentrieren möchten.<p>Sie können diese Informationen jederzeit aktualisieren, nachdem die Visualisierung gerendert wurde.</p>"

<!-- markdownlint-enable MD034 -->

1. Klicken Sie in der linken Leiste auf das Symbol [!UICONTROL **Visualisierungen**] und ziehen Sie die Visualisierung **[!UICONTROL Zuordnung]** ![Zuordnung](/help/assets/icons/Globe.svg) dann per Select in ein Bedienfeld, das eine Freiformtabelle enthält.

   Oder

   Fügen Sie eine Zuordnungsvisualisierung auf eine der Arten hinzu, die im Abschnitt [Hinzufügen von Visualisierungen zu einem Bedienfeld](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#add-visualizations-to-a-panel) in der [Übersicht über Visualisierungen](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md) beschrieben sind.

   ![Zuordnungskonfiguration](assets/map-configuration.png){width="50%"}

1. Geben Sie die folgenden grundlegenden Informationen an, um die Zuordnungsvisualisierung zu konfigurieren:

   * **[!UICONTROL Metrik hinzufügen]**: Wählen Sie in der Dropdown-Liste der Metriken eine Metrik oder berechnete Metrik aus. (Sie können eine Metrik auch aus der linken Leiste ziehen.)

     >[!IMPORTANT]
     >
     >Wenn Sie eine Metrik auswählen, auf die [Attribution angewendet wird](/help/data-views/component-settings/attribution.md#attribution-models), wird dieselbe Attribution auf die Breiten- und Längengrad-Paare im aktuellen Ansichtsfenster der Kartenvisualisierung angewendet.
     >

     <!-- Only choose metrics that use Last Touch as the [attribution model](/help/data-views/component-settings/attribution.md#attribution-models) (this is the default attribution model for all metrics). Choosing a metric that has an attribution model other than Last Touch results in inaccurate map data, because attribution is applied to the latitude and longitude pairs. -->

   * **[!UICONTROL Segment hinzufügen]**: (Optional) Wählen Sie in der Dropdown-Liste des Segments ein Segment aus. Oder ziehen Sie ein Segment aus der Segmentliste in den Arbeitsbereich.

   Sie können diese Informationen nach der Erstellung der Visualisierung aktualisieren, indem Sie in der Visualisierungskopfzeile das Bearbeitungssymbol ![Bearbeiten](/help/assets/icons/Edit.svg) auswählen.

1. Wählen Sie **[!UICONTROL Erstellen]** aus.

   Es wird eine Weltkartenvisualisierung mit Blasen generiert.

   ![](assets/map-visualization.png)

1. Fahren Sie mit [Kartenvisualisierung anzeigen](#view-a-map-visualization) und [Visualisierungseinstellungen konfigurieren](#configure-visualization-settings) fort.

## Anzeigen einer Kartenvisualisierung

1. Falls noch nicht geschehen, erstellen Sie eine Kartenvisualisierung, wie in [Erstellen einer Kartenvisualisierung](#begin-building-a-map-visualization) beschrieben.

1. Führen Sie in der Kartenvisualisierung in Analysis Workspace einen der folgenden Schritte aus:

   * **Einzoomen**: Sie können die Karte vergrößern, um bestimmte Bereiche auf eine der folgenden Arten zu vergrößern:

     * Doppelklicken Sie mit der Maus auf die Karte.

     * Verwenden Sie das Mausrad oder eine ähnliche Aktion auf Ihrem Trackpad.

     * Select das Pluszeichen ![Vergrößerungssymbol](assets/map-zoomin-icon.png) in der Kartenvisualisierung.

     Die Karte zoomt entsprechend. Die erforderliche Dimension (Land > Bundesland > Stadt) wird basierend auf der Zoomstufe automatisch aktualisiert.

   * **Verkleinern**: Sie können die Karte verkleinern, um größere Bereiche auf eine der folgenden Arten anzuzeigen:

     * Halten Sie die Umschalttaste gedrückt und doppelklicken Sie mit der Maus auf die Karte.

     * Verwenden Sie das Mausrad oder eine ähnliche Aktion auf Ihrem Trackpad.

     * Select das Minussymbol ![Auszoom-Symbol](assets/map-zoomout-icon.png) in der Kartenvisualisierung.

     Die Karte zoomt entsprechend. Die erforderliche Dimension (Land > Bundesland > Stadt) wird basierend auf der Zoomstufe automatisch aktualisiert.

   * **Drehen**: Sie können die Karte in 2D oder 3D drehen, indem Sie die [!UICONTROL Strg]-Taste gedrückt halten, während Sie die Karte mit der Maus ziehen.

     Um die Karte auf ihre ursprüngliche Nordausrichtung zurückzusetzen, wählen Sie das Kompasssymbol ![Kompasssymbol](assets/map-compass-icon.png) aus.

   * **Auswahlwerkzeug**: Sie können einen Bereich der Zuordnung auswählen, um [ein Segment zu erstellen](#create-a-segment-from-the-map-visualization), [einen Trend zu erstellen](#create-a-trended-line-chart-from-the-map-visualization), oder [eine Aufschlüsselung hinzuzufügen](#add-a-breakdown-from-the-map-visualization).

     Klicken Sie auf das Auswahlwerkzeug ![Zuordnungsauswahlsymbol](assets/map-selection-icon.png) und ziehen Sie dann die Maus, um den gewünschten Bereich auszuwählen.

   * **Vergleichen**: Sie können zwei oder mehr Kartenvisualisierungen im selben Projekt vergleichen, indem Sie sie nebeneinander platzieren.

   * **Vergleiche von Zeiträumen über Zeiträume anzeigen (z. B. von Jahr zu Jahr)**:

     * Negative Zahlen anzeigen.

       Wenn Sie beispielsweise eine Metrik im Jahresvergleich darstellen, kann die Karte -33 % über New York anzeigen.

     * Mit Metriken des Typs *Prozent* werden die Prozentanzeigen mit Durchschnitten gebündelt.

     * Ein grünes und rotes Farbschema zeigt positiv und negativ an.

   * **Zusätzliche Visualisierungseinstellungen**: Klicken Sie auf das Einstellungssymbol ![Einstellung](/help/assets/icons/Setting.svg) in der Visualisierungskopfzeile, um zusätzliche Einstellungen für die Kartenvisualisierung anzuzeigen. Weitere Informationen finden Sie unter [Visualisierungseinstellungen konfigurieren](#configure-visualization-settings).

1. **Speichern** Sie das Projekt, um alle Zuordnungseinstellungen (Koordinaten, Zoom, Drehung) zu speichern.
1. (Optional) Die Freiformtabelle unter der Visualisierung kann ausgefüllt werden, indem Standortdimensionen und Metriken aus der linken Leiste gezogen werden.

## Konfigurieren von Visualisierungseinstellungen

So konfigurieren Sie Einstellungen für die Zuordnungsvisualisierung:

1. Öffnen Sie in Analysis Workspace eine vorhandene Zuordnungsvisualisierung oder erstellen Sie [eine neue](#begin-building-a-map-visualization).

1. Bewegen Sie den Mauszeiger über die Kartenvisualisierung und wählen Sie dann das Einstellungssymbol ![Einstellung](/help/assets/icons/Setting.svg) in der Visualisierungskopfzeile aus.

   Die folgenden Optionen sind verfügbar:

   | Abschnitt | Einstellung | Beschreibung |
   | --- |--- |--- |
   | **[!UICONTROL Zuordnungstyp]** | | |
   | | **[!UICONTROL Blasen]** | Zeichnet Ereignisse mithilfe von Blasen. Ein Blasendiagramm ist ein multivariables Diagramm, das eine Kreuzung zwischen einem Streudiagramm und einem proportionalen Flächendiagramm darstellt. Diese Ansicht ist die Standardansicht. |
   | | **[!UICONTROL Heatmap]** | Zeichnet Ereignisse mithilfe einer Heatmap. Eine Heatmap ist eine grafische Darstellung von Daten, bei der die einzelnen in einer Matrix enthaltenen Werte als Farben dargestellt werden. |
   | **[!UICONTROL Stile]** | | |
   | | **[!UICONTROL Farbschema]** | Zeigt das Farbschema für die Heatmap und die Blasen an. Sie können zwischen Korallen, Rot, Grün oder Blau wählen. Der Standardwert ist „Koralle“. |
   | | **[!UICONTROL Zuordnungsstil]** | Sie können zwischen „Standard“, „Straßen“, „Leuchtend“, „Hell“, „Dunkel“ und „Satellit“ auswählen. |
   | | **[!UICONTROL Cluster-Radius]** | Gruppiert Datenpunkte zusammen, die sich innerhalb der festgelegten Pixel-Anzahl befinden. Die Standardeinstellung ist „50“.<p>Diese Option ist nur verfügbar, wenn **[!UICONTROL Blasen]** als **[!UICONTROL Zuordnungstyp]** ausgewählt ist.</p> |
   | | **[!UICONTROL Benutzerdefinierter Maximalwert]** | Ermöglicht die Änderung des Schwellenwerts für den Maximalwert der Zuordnung. Durch die Anpassung dieses Werts wird der Maßstab für die Blasen- oder Heatmap-Werte (Farbe und Größe) relativ zum von Ihnen festgelegten benutzerdefinierten Maximalwert angepasst. |
   | | **[!UICONTROL Anmerkungen anzeigen]** | Zeigt die Anmerkungen an, die für diese Visualisierung gemacht wurden. |
   | | **[!UICONTROL Titel ausblenden]** | Blendet den Titel der Visualisierung aus. |

## Konfigurieren präziser Positionen für Dimensionen

Wenn Sie über benutzerdefinierte Datensätze mit hoher Präzision verfügen, können Sie die Kartenvisualisierung so konfigurieren, dass die Standortgenauigkeit innerhalb eines Meters erreicht wird.

1. Wählen Sie in Customer Journey Analytics **[!UICONTROL Daten-Management]** > **[!UICONTROL Datenansichten]** aus.

1. Select : Die Datenansicht, die die Dimensionen enthält, die Sie so konfigurieren möchten, dass präzisere Speicherorte verwendet werden.

1. Wählen Sie in der Datenansicht die Registerkarte **[!UICONTROL Komponenten]** aus.

1. Select : Die Dimensionen, die Sie für den Breiten- und Längengrad verwenden, den Sie konfigurieren möchten. Weitere Informationen dazu, welche Dimensionen Sie verwenden, finden Sie unter [Erforderliche Kontextkennzeichnungen für Breiten- und Längengrad in der Kartenvisualisierung](#required-context-labels-for-latitude-and-longitude-in-the-map-visualization).

1. Konfigurieren Sie die Präzision für die Dimension:

   1. Wenn die Dimension, die Sie konfigurieren möchten, weiterhin ausgewählt ist, erweitern Sie den Abschnitt **[!UICONTROL Format]** in der rechten Leiste.

      ![Dimensionselement mit erweitertem Formatabschnitt ausgewählt](assets/map-dimension-format.png)

   1. Ändern Sie im Feld **[!UICONTROL Dezimalstellen]** die Anzahl der Dezimalstellen, um die gewünschte Präzision widerzuspiegeln:

      * **0:** Präzise für die große Region oder Länderebene in der Kartenvisualisierung. Zeigt 0 Dezimalstellen in Workspace-Berichten an.

      * **1:** Präzise für die Region oder Großstadtebene in der Kartenvisualisierung.  Zeigt eine Dezimalstelle in Workspace-Berichten an.

      * **2:** Präzise auf Stadt- oder Postleitzahlebene in der Kartenvisualisierung. Zeigt zwei Dezimalstellen in Workspace-Berichten an.

        Dies ist die Standardauswahl.

      * **3:** Präzise auf die sehr kleine Stadt- oder Nachbarschaftsebene in der Kartenvisualisierung. Zeigt 3 Dezimalstellen in Workspace-Berichten an.

      * **4:** Präzise auf eine bestimmte Parzelle oder Gebäudeebene in der Kartenvisualisierung. Zeigt vier Dezimalstellen in Workspace-Berichten an.

      * **5:** Präzise auf einen einzelnen Meter in der Kartenvisualisierung. Zeigt 5 Dezimalstellen in Workspace-Berichten an.

1. Select **[!UICONTROL Speichern und fortfahren]** > **[!UICONTROL Speichern und beenden]**.

## Erstellen eines Segments aus der Kartenvisualisierung {#map-create-segment}

Sie können ein Segment basierend auf einem bestimmten Bereich erstellen, den Sie in der Kartenvisualisierung auswählen. Wenn Sie ein Segment basierend auf einem ausgewählten Bereich erstellen, werden alle Daten in das Segment aufgenommen, die sich innerhalb des Breiten- und Längengrads Ihrer Auswahl befinden.

So erstellen Sie ein Segment aus der Zuordnungsvisualisierung:

1. Zoomen oder schwenken Sie auf den Bereich der Karte, der die Daten enthält, die Sie für Ihr Segment verwenden möchten.

1. Führen Sie einen der folgenden Schritte aus:

   * **So erstellen Sie ein Segment aus allen aktuell in der Karte angezeigten Elementen:** Klicken Sie mit der rechten Maustaste auf eine beliebige Stelle auf der Karte und wählen Sie dann **[!UICONTROL Segment aus aktueller Ansicht erstellen]** aus.

   * **So erstellen Sie ein Segment für einen spezifischeren Bereich der Karte:** Klicken Sie auf das Auswahlwerkzeug ![Zuordnungsauswahlsymbol](assets/map-selection-icon.png), ziehen Sie die Maus, um den gewünschten Bereich auszuwählen, und wählen Sie dann **[!UICONTROL Segment aus Auswahl erstellen]** aus.

1. Verwenden Sie Segment Builder, um das neue Segment zu definieren. Weitere Informationen finden Sie unter [Segment Builder](/help/components/segments/seg-builder.md).

## Erstellen einer Zielgruppe aus der Kartenvisualisierung

Sie können eine Zielgruppe basierend auf einem bestimmten Bereich erstellen, den Sie in der Kartenvisualisierung auswählen.

So erstellen Sie eine Zielgruppe aus der Kartenvisualisierung:

1. Zoomen oder schwenken Sie auf den Bereich der Karte, der die Daten enthält, die Sie für Ihre Zielgruppe verwenden möchten.

1. Führen Sie einen der folgenden Schritte aus:

   * **Zielgruppe aus allen aktuell in der Karte angezeigten Elementen erstellen:** Klicken Sie mit der rechten Maustaste auf eine beliebige Stelle auf der Karte und wählen Sie dann **[!UICONTROL Zielgruppe aus aktueller Ansicht erstellen]** aus.

   * **So erstellen Sie eine Zielgruppe für einen spezifischeren Bereich der Karte:** Klicken Sie auf das Auswahlwerkzeug ![Zuordnungsauswahlsymbol](assets/map-selection-icon.png), ziehen Sie die Maus, um den gewünschten Bereich auszuwählen, und wählen Sie dann **[!UICONTROL Zielgruppe aus Auswahl erstellen]** aus.

1. Verwenden Sie den Audience Builder, um die neue Audience zu definieren. Weitere Informationen finden Sie unter [Audience Builder](/help/components/audiences/publish.md#audience-builder) in [Erstellen und Veröffentlichen von Zielgruppen](/help/components/audiences/publish.md)

## Erstellen eines Trend-Liniendiagramms aus der Kartenvisualisierung

Sie können eine Trend-Liniendiagramm-Visualisierung für die Daten innerhalb eines bestimmten Bereichs erstellen, den Sie in der Kartenvisualisierung auswählen.

So erstellen Sie ein Trendliniendiagramm anhand der Kartenvisualisierung:

1. Zoomen oder schwenken Sie auf den Bereich der Karte, der die Daten enthält, die Sie für das Trendliniendiagramm verwenden möchten.

1. Führen Sie einen der folgenden Schritte aus:

   * **So erstellen Sie ein Trendliniendiagramm aus allen aktuell in der Karte angezeigten Elementen:** Klicken Sie mit der rechten Maustaste auf eine beliebige Stelle auf der Karte und wählen Sie dann **[!UICONTROL Trend aus der aktuellen Ansicht]**.

   * **So erstellen Sie ein Trendliniendiagramm für einen spezifischeren Bereich der Karte:** Klicken Sie auf das Auswahlwerkzeug ![Zuordnungsauswahlsymbol](assets/map-selection-icon.png), ziehen Sie die Maus, um den gewünschten Bereich auszuwählen, und wählen Sie dann **[!UICONTROL Trend]** aus.

   Es wird eine Linienvisualisierung erstellt, die eine Trendlinie enthält. Weitere Informationen zu dieser Visualisierung finden Sie unter [Linie](/help/analysis-workspace/visualizations/line.md).

<!--

Can you do this?

## Add a breakdown from the map visualization

You can break down a specific dimension item, metric, segment, or date range for the data within a designated area that you select in the map visualization.

To add a breakdown from the map visualization:

1. (Optional) Zoom in on the specific area of the map that contains the data where you want to add the breakdown.

1. Click the selection tool ![map selection icon](assets/map-selection-icon.png), then drag your mouse to select the desired area.

1. Select **[!UICONTROL Add breakdown]**. 

-->

<!--

Can you do this?

## Export the map visualization as a PDF

To export the map visualization in PDF format:

1. how...

-->

