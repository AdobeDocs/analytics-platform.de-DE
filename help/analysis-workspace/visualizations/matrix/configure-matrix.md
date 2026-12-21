---
title: Konfigurieren einer Matrixvisualisierung in Analysis Workspace
description: Erfahren Sie, wie Sie die Matrixvisualisierung in Customer Journey Analytics Analysis Workspace konfigurieren, einschließlich der Komponenten, Anzeigeoptionen und Einstellungen.
feature: Visualizations
role: User
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
subfeature_v2:
  - id: ddf59f64-0e46-4986-a525-056acc143c70
    internal-label: Workspace visualizations
  - id: bee1d787-7e5f-52f2-a27b-db3204cbc423
    internal-label: Visualizations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: f0d52263c41937e480bca0da7f5884c49c3fec11
workflow-type: tm+mt
source-wordcount: '2077'
ht-degree: 11%
---

# Konfigurieren einer Matrix-Visualisierung

Die Matrix-Visualisierung ist ein Raster von Werten, das zeigt, wie Dimensionselemente aus zwei Dimensionen sich überschneiden oder miteinander korrelieren. Jede Zelle zeigt die Schnittmenge eines Zeilen- und eines Spaltendimensionselements an.

![Matrix-Visualisierung](assets/matrix-overview.png)

## Matrixüberblick

Weitere Informationen zur Matrixvisualisierung finden Sie unter [Matrix-Übersicht](/help/analysis-workspace/visualizations/matrix/matrix.md), einschließlich:

* Wichtigste Funktionen

* Potenzielle Erkenntnisse

* Unterschiede zwischen Matrix-, Freiformtabellen-, Venn- und Streuvisualisierungen

## Erstellen einer Matrix-Visualisierung

1. Fügen Sie Ihrem Projekt ein leeres Bedienfeld hinzu, wählen Sie in der linken Leiste das Symbol [!UICONTROL **Visualisierungen**] aus und ziehen Sie dann die Visualisierung [!UICONTROL **Matrix**] in das Bedienfeld. <!-- FOLLOW-UP: add the Matrix icon before the name when it's available in help/assets/icons. -->

   Oder

   Sie können eine Matrixvisualisierung auf eine der Arten hinzufügen, die im Abschnitt [Hinzufügen von Visualisierungen zu einem Bedienfeld](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#add-visualizations-to-a-panel) in der [Übersicht über Visualisierungen](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md) beschrieben sind.

   <!-- add screenshot of the Matrix configuration fields -->

1. Geben Sie die folgenden Informationen an, um die Matrixvisualisierung zu konfigurieren. Beispielkonfigurationen finden Sie unter [Potenzielle Einblicke](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights) in der [Matrix-Übersicht](/help/analysis-workspace/visualizations/matrix/matrix.md).

   | Feld | Funktion |
   |---------|----------|
   | [!UICONTROL **Matrixtyp**] | Ob die Matrix-Visualisierung Überschneidungsanzahl oder Korrelationsstärke zeigt. Einige Einstellungen sind nur für einen Typ verfügbar.<ul><li>[!UICONTROL **Überschneidungsanzahl**]: Jede Zelle zeigt an, wie stark sich das Zeilendimensionselement und das Spaltendimensionselement als Wert der ausgewählten Metrik überschneiden.</li><li>[!UICONTROL **Korrelationsstärke**]: Jede Zelle zeigt an, wie nah das Zeilendimensionselement und das Spaltendimensionselement im Zeitverlauf für die ausgewählte Metrik zusammen tendieren.</li></ul><p>Weitere Informationen finden Sie unter [Überschneidungsanzahl und Korrelationsstärke verstehen](#understand-overlap-count-and-correlation-strength).</p><!-- FOLLOW-UP: Placeholder. The field name, its options, its position in the build settings, and the default type are TBD. --> |
   | [!UICONTROL **Zeilendimension**] | Die Dimension, deren Elemente als Zeilen in der Matrix angezeigt werden. |
   | [!UICONTROL **Spaltendimension**] | Die Dimension, deren Elemente als Spalten in der Matrix angezeigt werden. <p>Wenn Sie dieselbe Dimension sowohl für die Zeilendimension als auch für die Spaltendimension auswählen, vergleicht die Matrixvisualisierung die Dimensionselemente miteinander. Wenn beispielsweise beide Dimensionen _Gerätetyp_ sind, zeigt jede Zelle die Überschneidung oder Korrelation zwischen zwei Gerätetypen an, z. B. _Mobiltelefon_ und _Tablet_. Die Werte über und unter der Diagonale spiegeln sich gegenseitig.</p> |
   | [!UICONTROL **Metrik**] | Die Metrik, die jede Zelle für die Kombination ihres Zeilen- und Spaltendimensionselements anzeigt.<ul><li>**Überschneidungsanzahl:** Die Metrik wird für die Personen, Sitzungen oder Ereignisse (je nach Container) berechnet, die sowohl das Zeilendimensionselement als auch das Spaltendimensionselement enthielten. Mit dem Personen- oder Sitzungs-Container umfasst dies alle Ereignisse aus diesen Personen oder Sitzungen, einschließlich Ereignisse mit anderen Dimensionselementen. Um die Personen oder Sitzungen selbst zu zählen, wählen Sie _Personen_ oder _Sitzungen_.</li><li>**Korrelationsstärke:** Die Metrik wird für jedes Dimensionselement im Zeitverlauf beobachtet.</li></ul><p>Weitere Informationen finden Sie unter [Überschneidungsanzahl und Korrelationsstärke verstehen](#understand-overlap-count-and-correlation-strength).</p> |
   | [!UICONTROL **Container**]<p>Nur für Überschneidungszählung verfügbar</p> | Der Container, der den Umfang der Überschneidung zwischen Zeilen- und Spaltendimensionselementen bestimmt. Jede Zelle funktioniert wie ein Segment der Personen, Sitzungen oder Ereignisse, die beide Dimensionselemente hatten, und zeigt den Wert der ausgewählten Metrik für dieses Segment an. (Wenn sich Ihre Container-Namen von den unten gezeigten Standardnamen unterscheiden, wurden sie in Ihrer Datenansicht angepasst.)<ul><li>**Person:** (Standard) Ein Zeilendimensionselement und ein Spaltendimensionselement überschneiden sich, wenn dieselbe Person beide in beliebiger Reihenfolge und über eine beliebige Anzahl von Sitzungen hinweg hatte. Beispielsweise Produkte, die von derselben Person angesehen oder gekauft wurden.</li><li>**Sitzung:** Ein Zeilendimensionselement und ein Spaltendimensionselement überschneiden sich, wenn beide in derselben Sitzung in beliebiger Reihenfolge auftreten. Beispiel: Produkte werden in derselben Sitzung angezeigt.</li><li>**Ereignis:** Ein Zeilendimensionselement und ein Spaltendimensionselement überschneiden sich, wenn beide im selben Ereignis auftreten. Zum Beispiel Produkte, die in derselben Bestellung gekauft wurden.</li></ul><!-- SME CHECK: Person container behavior was confirmed in the UI (Dec 7, 2026). Confirm Session and Event container behavior. --> |

1. (Optional) Wählen Sie aus, welche Dimensionselemente als Zeilen oder Spalten angezeigt werden. Standardmäßig zeigt die Matrix-Visualisierung die Dimensionselemente mit den höchsten Werten für die ausgewählte Metrik an. So zeigen Sie stattdessen bestimmte Dimensionselemente oder nur Dimensionselemente an, die einer Suche entsprechen:

   1. Select das Symbol **Filter** ![Filter](/help/assets/icons/Filter.svg) neben dem Feld [!UICONTROL **Zeilendimension**] oder dem Feld [!UICONTROL **Spaltendimension**]. Das Symbol wird angezeigt, nachdem Sie eine Dimension ausgewählt haben. Für Zeitdimensionen wie _Tag_ oder _Woche_ ist sie nicht verfügbar.

   1. Geben Sie im Dialogfeld [!UICONTROL **Suchen**] ein Wort oder eine Phrase in [!UICONTROL **Wort oder Phrase suchen**] ein.

      Um nach mehr als einem Kriterium zu suchen oder bestimmte Dimensionselemente immer auszuschließen, wählen Sie [!UICONTROL **Erweitert anzeigen**] aus. Die erweiterten Optionen sind die gleichen wie beim Filtern einer Freiformtabelle. Weitere Informationen finden Sie unter [Anwenden einfacher oder erweiterter Filter auf eine Tabelle](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md#apply-simple-or-advanced-filtering-to-a-table).

      Um bestimmte Dimensionselemente anzuzeigen, fügen Sie für jedes Dimensionselement ein Kriterium [!UICONTROL **Gleich**] hinzu und wählen Sie dann [!UICONTROL **Wenn ein Kriterium erfüllt ist**] für [!UICONTROL **Übereinstimmung**].

   1. Wählen Sie [!UICONTROL **Anwenden**] aus.

   <!-- SME CHECK: Does Row limit still apply to the dimension items that match the search (for example, 15 matches show only the top 10)? Is there a column limit (a built Matrix showed 10 rows but 9 columns)? The Include unspecified (none) check box appeared unavailable in the Search dialog; when is it available? Does the Filter icon change to show that a search is applied? -->

1. (Optional) Ändern Sie eine der folgenden Einstellungen:

   | Feld | Funktion |
   |---------|----------|
   | [!UICONTROL **Zeilenbegrenzung**] | Die maximale Anzahl von Zeilen, die die Matrix-Visualisierung anzeigt. Der Standardwert ist 10 und der Höchstwert 25. |
   | [!UICONTROL **Palette überschneiden**]<p>Nur für Überschneidungszählung verfügbar</p> | Die Farbskala für Zellen, die eine [Überschneidungsanzahl](#understand-overlap-count-and-correlation-strength) aufweisen. |
   | [!UICONTROL **Korrelationspalette**]<p>Nur für Korrelationsstärke verfügbar</p> | Die Farbskala für Zellen mit [Korrelationsstärke](#understand-overlap-count-and-correlation-strength). Negative und positive Korrelationen verwenden unterschiedliche Farben. |
   | [!UICONTROL **Korrelationsgranularität**]<p>Nur für Korrelationsstärke verfügbar</p> | Die Zeitgranularität, die zur Berechnung der [Korrelationsstärke](#understand-overlap-count-and-correlation-strength) verwendet wird. Standardmäßig wird die Granularität ausgewählt, die dem Datumsbereich des Bedienfelds am besten entspricht. Sie können eine andere Granularität auswählen. <p>Die folgenden Granularitäten sind verfügbar:</p><ul><li>[!UICONTROL **Stunde**]: Der Standardwert für Datumsbereiche von 7 Tagen oder weniger</li><li>[!UICONTROL **Tag**]: Der Standardwert für Datumsbereiche, die länger als 7 Tage sind, bis zu 3 Monate</li><li>[!UICONTROL **Woche**]: Der Standardwert für Datumsbereiche, die länger als 3 Monate sind, bis zu 1 Jahr</li><li>[!UICONTROL **Monat**]: Der Standardwert für Datumsbereiche, die länger als 1 Jahr sind</li></ul><p>Weitere Informationen darüber, wie sich die Granularität auf die Korrelation auswirkt, finden Sie unter [Überschneidungsanzahl und Korrelationsstärke verstehen](#understand-overlap-count-and-correlation-strength).</p><!-- SME CHECK: The SME said on Dec 4, 2026 that this setting will be a drop-down list where users choose the granularity, with a default based on the panel date range (the prototype set it automatically). The SME is confirming which granularity options will be available. Also confirm the default for each date range (the thresholds in this list are a best guess; a 14-day panel date range used Day in the prototype), and whether a granularity that you select changes if you later change the panel date range. --> |
   | [!UICONTROL **Diagonale Zellenwerte**] | Die Matrix-Visualisierung zeigt Zellen, wo ein Dimensionselement auf sich selbst trifft. Diese Einstellung ist nur verfügbar, wenn die Zeilendimension und die Spaltendimension identisch sind.<ul><li>**[!UICONTROL Anzeigen]:** Zeigt den Wert an.</li><li>**[!UICONTROL Bindestrich]:** Zeigt einen Bindestrich anstelle des Werts an.</li><li>**[!UICONTROL Leer]:** Lässt die Zelle leer.</li></ul> |

1. Wählen Sie [!UICONTROL **Erstellen**] aus.

   <!-- add screenshot -->

1. Fahren Sie mit dem folgenden Abschnitt fort: [Überschneidungszählung und Korrelationsstärke verstehen](#understand-overlap-count-and-correlation-strength).

## Anzahl der Überschneidungen und Korrelationsstärke

<!-- FOLLOW-UP: This popover was written for the info icon on the overlap/correlation toggle, which was removed. Confirm where the info icon appears now (for example, next to the Matrix type field in the build settings). -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_overlap_correlation"
>title="Anzahl der Überschneidungen im Vergleich zur Korrelationsstärke"
>abstract="<p>**Anzahl der Überschneidungen** ist der Wert der ausgewählten Metrik für die Personen, Sitzungen oder Ereignisse (je nach Container), die sowohl das Zeilendimensionselement als auch das Spaltendimensionselement aufwiesen. Bei Personen und Sitzungen umfasst dies alle ihre Ereignisse und nicht nur die Ereignisse mit diesen beiden Dimensionselementen.</p><p>Die **Korrelationsstärke** ist eine lineare Korrelation, die von -1 bis +1 angibt, wie stark sich die beiden Dimensionselemente im Zeitverlauf für die Metrik gemeinsam bewegen. Ein Wert von +1 bedeutet, dass sie gemeinsam steigen und fallen, 0 bedeutet, dass es keine Beziehung gibt, und -1 bedeutet, dass sie sich in entgegengesetzte Richtungen bewegen. Die Korrelationsstärke wird getrennt von der Überschneidung berechnet, sodass Dimensionselemente mit geringer Überschneidung weiterhin eine starke Korrelation aufweisen können.</p>"

<!-- markdownlint-enable MD034 -->

Beim [Erstellen einer Matrixvisualisierung](#build-a-matrix-visualization) legen Sie fest, ob im Feld [!UICONTROL **Matrixtyp**] Überschneidungsanzahl oder Korrelationsstärke angezeigt wird.

* [!UICONTROL **Überschneidungsanzahl**]: Zeigt an, wie viele Überschneidungen für jedes Zeilendimensionselement mit jedem Spaltendimensionselement innerhalb des ausgewählten Containers vorhanden sind. Jede Zelle zeigt den Wert der ausgewählten Metrik für die Personen, Sitzungen oder Ereignisse (je nach Container) an, die sowohl das Zeilendimensionselement als auch das Spaltendimensionselement enthielten. Mit dem Personen- oder Sitzungs-Container umfasst dies alle Ereignisse aus diesen Personen oder Sitzungen, einschließlich Ereignisse mit anderen Dimensionselementen. Um zu ändern, welche Personen, Sitzungen oder Ereignisse als Überschneidungen gelten, ändern Sie die Einstellung [!UICONTROL **Container**]. Weitere Informationen finden Sie unter [Erstellen einer Matrixvisualisierung](#build-a-matrix-visualization).

* [!UICONTROL **Korrelationsstärke**]: Zeigt an, wie genau sich jedes Zeilendimensionselement und jedes Spaltendimensionselement über den Datumsbereich des Bedienfelds für die ausgewählte Metrik gemeinsam bewegen, und zwar als lineare Korrelation von -1 bis +1. Ein Wert von +1 bedeutet, dass die beiden Dimensionselemente immer ansteigen und zusammenfallen, 0 bedeutet, dass es keine Beziehung gibt, und -1 bedeutet, dass sie sich immer in entgegengesetzte Richtungen bewegen. Die Korrelationsstärke wird getrennt von der Überschneidung berechnet, sodass Dimensionselemente mit geringer Überschneidung weiterhin eine starke Korrelation aufweisen können. <!-- SME CHECK: Confirm that the linear correlation is Pearson. -->

  Die Korrelation wird anhand der Zeitgranularität berechnet, die in der Einstellung [!UICONTROL **Korrelationsgranularität**] ausgewählt wird. Dies kann sich auf das Ergebnis auswirken. Beispielsweise schwanken Tagesdaten in der Regel stärker als monatliche Daten, sodass dieselben beiden Dimensionselemente eine schwächere Korrelation mit der Granularität von Tagen und eine stärkere Korrelation mit der Granularität von Monaten aufweisen können. Standardmäßig basiert die Granularität auf dem Datumsbereich des Bedienfelds. Daher kann eine Änderung des Datumsbereichs auch die Korrelationsstärke ändern. Um die Korrelation mit einer anderen Granularität anzuzeigen, ändern Sie die Einstellung [!UICONTROL **Korrelationsgranularität**]. Weitere Informationen finden Sie unter [Bearbeiten der Matrixeinstellungen](#edit-the-matrix-settings).

Eine Legende in der oberen rechten Ecke der Matrixvisualisierung zeigt die Farbskala: niedrig zu hoch für die Überlappungsanzahl oder negativ (-1) zu positiv (+1) für die Korrelationsstärke.

Beispielkonfigurationen finden Sie unter [Potenzielle Einblicke](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights) in der [Matrix-Übersicht](/help/analysis-workspace/visualizations/matrix/matrix.md).

## Anzeigen von Einblicken

<!-- FOLLOW-UP: Draft based on a prototype screenshot. Add a screenshot of the insight card. -->

Eine insight-Karte am unteren Rand der Matrixvisualisierung beschreibt bemerkenswerte Muster in den Matrixdaten.

<!-- SME CHECK: How are insights generated (AI)? What does the label on the card (such as ABSOLUTE) mean, and what other labels are there? Do the insights differ between the Overlap count and Correlation strength views? Are they updated when you change the settings or the panel date range? Can you hide the card? Are any permissions, entitlements, or AI settings required? -->

So zeigen Sie Erkenntnisse an:

1. In einer Matrix-Visualisierung sehen Sie sich die insight-Karte unten in der Visualisierung an.

1. Verwenden Sie die Pfeile auf der insight-Karte, um durch die verfügbaren Einblicke zu blättern.

## Bearbeiten der Matrix-Einstellungen

Nachdem Sie eine Matrix-Visualisierung erstellt haben, können Sie deren Einstellungen ändern, z. B. den Matrixtyp, die Dimensionen, die Metrik oder den Container.

So bearbeiten Sie die Matrix-Einstellungen:

1. Wählen Sie in einer Matrixvisualisierung das Symbol **Bearbeiten** ![Bearbeiten](/help/assets/icons/Edit.svg) neben dem Untertitel oben in der Visualisierung aus. Der Untertitel fasst die aktuellen Einstellungen wie die Metrik und die Dimensionen zusammen.

1. Ändern Sie eine der Einstellungen, die unter [Erstellen einer Matrixvisualisierung](#build-a-matrix-visualization) beschrieben sind.

1. Wählen Sie [!UICONTROL **Erstellen**] aus.

<!-- SME CHECK: Confirm that the Edit icon reopens the build settings. Can you change the Matrix type when you edit the settings (the writer assumes yes), or do you need to build a new Matrix visualization? -->

## Anzeigen von Trend-Daten

Sie können die Trenddaten für eine Zelle in einer [Linienvisualisierung](/help/analysis-workspace/visualizations/line.md) anzeigen. Die Linienvisualisierung zeigt, wie sich die ausgewählte Metrik über den Datumsbereich des Bedienfelds ändert. Die angezeigten Zeilen hängen davon ab, ob die Matrix [Überschneidungsanzahl oder Korrelationsstärke](#understand-overlap-count-and-correlation-strength) anzeigt.

So zeigen Sie Trenddaten an:

1. Klicken Sie in einer Matrix-Visualisierung mit der rechten Maustaste auf die Zelle, für die Sie Trenddaten anzeigen möchten.

1. Wählen Sie [!UICONTROL **Trend**] aus.

   Dem Bedienfeld wird eine Linienvisualisierung über der Matrixvisualisierung hinzugefügt:

   * [!UICONTROL **Überschneidungsanzahl**]: Eine einzelne Zeile zeigt die ausgewählte Metrik an, gefiltert nach dem Zeilendimensionselement und dem Spaltendimensionselement.

   * [!UICONTROL **Korrelationsstärke**]: Zwei Zeilen zeigen die ausgewählte Metrik an, eine für das Dimensionselement Zeile und eine für das Dimensionselement Spalte. Vergleichen Sie die Linien, um zu sehen, wie eng die beiden Dimensionselemente zusammen tendieren.

   <!-- SME CHECK: Does the overlap count filter use the Matrix container? Is the time granularity the panel default or the Correlation granularity? Can you select multiple cells? Is the option available for diagonal cells? -->

## Überschneidung in einer Venn-Visualisierung anzeigen

Sie können die Überschneidung zwischen dem Zeilendimensionselement und dem Spaltendimensionselement für eine Zelle in einer [Venn-Visualisierung](/help/analysis-workspace/visualizations/venn.md) anzeigen.

Weitere Informationen dazu, wann eine Matrixvisualisierung oder eine Venn-Visualisierung verwendet werden sollte, finden Sie unter [Auswählen zwischen Matrix-, Freiformtabellen-, Venn- oder Streuvisualisierungen](/help/analysis-workspace/visualizations/matrix/matrix.md#choose-between-matrix-freeform-table-venn-or-scatter-visualizations) in der [Matrix-Übersicht](/help/analysis-workspace/visualizations/matrix/matrix.md).

So zeigen Sie die Überschneidung in einer Venn-Visualisierung an:

1. Klicken Sie in einer Matrix-Visualisierung mit der rechten Maustaste auf die Zelle, deren Überschneidung angezeigt werden soll.

1. Select [!UICONTROL **In Venn anzeigen**].

   Dem Bedienfeld wird eine Venn-Visualisierung hinzugefügt. Ein Kreis stellt das Zeilendimensionselement dar, und der andere Kreis stellt das Spaltendimensionselement dar. Die Venn -Visualisierung verwendet dieselbe Metrik wie die Matrixvisualisierung. <!-- SME CHECK: Where is the Venn visualization added? Are segments created for each dimension item, and do they use the Matrix container? Is the option available for diagonal cells and in the Correlation strength view? -->

## Anwenden einer Aufschlüsselung

Sie können die Daten für eine Zelle nach einer anderen Dimension aufschlüsseln, um zu sehen, welche Dimensionselemente zum Zellwert beitragen.

So wenden Sie eine Aufschlüsselung an:

1. Klicken Sie in einer Matrix-Visualisierung mit der rechten Maustaste auf die Zelle, für die Sie eine Aufschlüsselung anwenden möchten.

1. Wählen Sie [!UICONTROL **Aufschlüsselung**] aus.

1. Wählen Sie die Dimension aus, die Sie für die Aufschlüsselung verwenden möchten.

   Die obersten Dimensionselemente für die Aufschlüsselungsdimension werden in einer neuen Freiformtabelle angezeigt. <!-- SME CHECK: Where is the table added? Does the breakdown use the Matrix metric and container? Can you select multiple cells? Is the option available for diagonal cells and in the Correlation strength view? -->

## Erstellen eines Segments

Sie können ein Segment erstellen, das auf dem Zeilendimensionselement und dem Spaltendimensionselement für eine Zelle basiert. Nachdem das Segment erstellt wurde, können Sie es an einer beliebigen Stelle in Analysis Workspace verwenden.

<!-- SME CHECK: Is the segment definition the row dimension item AND the column dimension item? Does it use the Matrix container (Person, Session, or Event)? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Confirm the exact menu label. -->

So erstellen Sie ein Segment:

1. Klicken Sie in einer Matrix-Visualisierung mit der rechten Maustaste auf die Zelle, die Sie zum Erstellen des Segments verwenden möchten.

1. Select [!UICONTROL **Segment erstellen**].

   Segment Builder wird geöffnet. Im Abschnitt [!UICONTROL **Definition**] wird die Segmentdefinition basierend auf dem Zeilendimensionselement und dem Spaltendimensionselement für die ausgewählte Zelle erstellt.

1. Geben Sie einen Titel für das Segment an und nehmen Sie bei Bedarf weitere Änderungen vor. Weitere Informationen zum Erstellen eines Segments finden Sie unter [Segment Builder](/help/components/segments/seg-builder.md).

1. Wählen Sie [!UICONTROL **Speichern**] aus, um das Segment zu speichern.

## Erstellen einer Zielgruppe

Sie können eine Zielgruppe der Personen erstellen, die in einer Zelle enthalten sind, basierend auf dem Zeilendimensionselement und dem Spaltendimensionselement für die Zelle.

<!-- SME CHECK: Does the audience definition use the row dimension item AND the column dimension item, and the Matrix container? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Does the Journey canvas note about calculated metrics and summary dataset metrics apply here? Confirm the exact menu label. -->

So erstellen Sie eine Zielgruppe:

1. Klicken Sie in einer Matrix-Visualisierung mit der rechten Maustaste auf die Zelle, für die Sie eine Zielgruppe erstellen möchten.

1. Select [!UICONTROL **Zielgruppe erstellen**].

1. Fahren Sie mit dem Erstellen und Veröffentlichen der Zielgruppe fort, wie in [Erstellen und Veröffentlichen von Zielgruppen](/help/components/audiences/publish.md) beschrieben.


