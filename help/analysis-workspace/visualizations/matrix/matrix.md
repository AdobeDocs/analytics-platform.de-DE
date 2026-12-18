---
title: Übersicht über die Matrixvisualisierung in Analysis Workspace
description: Erfahren Sie mehr über die Matrixvisualisierung in Customer Journey Analytics Analysis Workspace, einschließlich dessen, was sie zeigt, wann sie verwendet wird und wie sie mit anderen Visualisierungen verglichen wird.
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
source-wordcount: '1816'
ht-degree: 2%
---

# Matrixüberblick {#matrix-overview}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_button"
>title="Matrix"
>abstract="Zeigt basierend auf einer von Ihnen ausgewählten Metrik die Überschneidung oder Korrelation von Dimensionselementen aus zwei Dimensionen an."

<!-- markdownlint-enable MD034 -->

Mit der Matrixvisualisierung in Analysis Workspace können Sie sehen, wie sich Dimensionselemente aus zwei Dimensionen überschneiden oder miteinander korrelieren.

Dimension-Elemente für eine Dimension werden als Zeilen (entlang der Y-Achse) angezeigt, während Dimensionselemente für die andere Dimension als Spalten (entlang der X-Achse) angezeigt werden. Jede schneidende Zelle zeigt entweder Überschneidungs- oder Korrelationsdaten an, basierend auf der von Ihnen ausgewählten Metrik.

Beispielsweise zeigt die folgende Matrix-Visualisierung die Überschneidungsanzahl von Ereignissen für Gerätenamen nach Länder-Code.

* Dimension 1 (Zeilendimension): Gerätename

* Dimension 2 (Spaltendimension): Ländercode

* Metrik: Ereignisse

![Übersicht über die Matrix](assets/matrix-overview.png)

## Wichtigste Funktionen

* **Vergleichen von zwei verschiedenen Dimensionen**: Sehen Sie sich an, wie sich Dimensionselemente in einer Dimension auf Dimensionselemente in einer anderen Dimension beziehen.

* **Dimension mit sich selbst vergleichen**: Hier erfahren Sie, wie Dimensionselemente in derselben Dimension miteinander in Beziehung stehen.

* **Zu vergleichende Dimensionselemente auswählen**: Standardmäßig sind die Dimensionselemente mit den höchsten Metrikwerten in der Matrix enthalten. Alternativ können Sie nach den spezifischen Dimensionselementen suchen, die Sie vergleichen möchten. Weitere Informationen finden Sie unter [Erstellen einer Matrixvisualisierung](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization).

* **Überschneidung**: Sehen Sie sich den Wert Ihrer ausgewählten Metrik für die Personen, Sitzungen oder Ereignisse an, die sowohl ein Zeilendimensionselement als auch ein Spaltendimensionselement enthalten. Weitere Informationen finden Sie unter [Überschneidungsanzahl und Korrelationsstärke verstehen](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

* **Korrelation**: Sehen Sie, wie nah sich Dimensionselemente zusammen entwickeln, auf einer Skala von -1 (Bewegung immer in verschiedene Richtungen) bis +1 (Bewegung immer zusammen). Weitere Informationen finden Sie unter [Überschneidungsanzahl und Korrelationsstärke verstehen](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

* **Heatmap-Farben**: Die Zellfarbe gibt an, ob die Überschneidung hoch oder niedrig ist oder ob die Korrelation positiv oder negativ ist und wie stark sie ist. Überlappung und Korrelation haben separate Farbpaletten. Weitere Informationen finden Sie unter [Überschneidungsanzahl und Korrelationsstärke verstehen](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

## Potenzielle Erkenntnisse

### Überschneidungen

Wählen Sie [!UICONTROL **Überschneidungsanzahl**], wenn Sie die Matrixvisualisierung erstellen, um zu ermitteln, wo Dimensionselemente zusammen im ausgewählten Container auftreten.

| Erkenntnisse | Beispiele | Matrix-Konfiguration |
|---------|----------|---------|
| Analysieren, welche Produkte zusammen gekauft oder angesehen werden. | <ul><li>Welche Produkte werden in derselben Bestellung zusammen gekauft?</li><li>Welche Produktpaare sehen die gleichen Personen, fügen sie in ihren Warenkorb oder kaufen sie in beliebiger Kombination?</li></ul> | Wenn Sie beispielsweise [die Matrixvisualisierung konfigurieren](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), können Sie die folgenden Komponenten und Werte verwenden, um zu sehen, welche Produkte in derselben Reihenfolge gekauft werden:<ul><li>[!UICONTROL **Matrixtyp**]: [!UICONTROL **Überschneidungsanzahl**]</li><li>[!UICONTROL **Zeilendimension**]: _Produktname_</li><li>[!UICONTROL **Spaltendimension**]: _Produktname_</li><li>[!UICONTROL **Metrik**]: _Bestellungen_</li><li>[!UICONTROL **Container**]: [!UICONTROL **Ereignis**]</li></ul><p>Jede Zelle zeigt die Anzahl der Bestellungen an, die beide Produkte enthalten haben.</p><p>Um zu sehen, mit welchen Produktpaaren dieselben Personen interagieren, verwenden Sie _Personen_ als Metrik und [!UICONTROL **Person**] als Container. Jede Zelle zeigt die Anzahl der Personen an, die beide Produkte bei einem ihrer Ereignisse hatten, z. B. beim Ansehen eines Produkts und beim Kauf des anderen.</p> |
| Kanalübergreifendes Verhalten analysieren. | <ul><li>Wie viele Personen kamen aus jeder Kombination von Marketing-Kanälen?</li><li>Wie viele Benutzer verwenden in derselben Sitzung jede Kombination von Geräten oder Datenquellen (z. B. ein Mobiltelefon und ein Tablet)?</li></ul> | Wenn Sie beispielsweise [die Matrixvisualisierung konfigurieren](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), können Sie die folgenden Komponenten und Werte verwenden, um zu sehen, wie viele Personen aus jeder Kombination von Marketing-Kanälen stammen:<ul><li>[!UICONTROL **Matrixtyp**]: [!UICONTROL **Überschneidungsanzahl**]</li><li>[!UICONTROL **Zeilendimension**]: _Marketing-Kanal_</li><li>[!UICONTROL **Spaltendimension**]: _Marketing-Kanal_</li><li>[!UICONTROL **Metrik**]: _Personen_</li><li>[!UICONTROL **Container**]: [!UICONTROL **Person**]</li></ul><p>Jede Zelle zeigt die Anzahl der Personen an, die aus beiden Marketing-Kanälen kamen.</p><p>Sie können die folgenden Komponenten und Werte verwenden, um zu sehen, wie viele Personen jede Kombination von Geräten oder Datenquellen (z. B. ein Mobiltelefon und ein Tablet) in derselben Sitzung verwenden:</p> <ul><li>[!UICONTROL **Matrixtyp**]: [!UICONTROL **Überschneidungsanzahl**]</li><li>[!UICONTROL **Zeilendimension**]: _Gerät_</li><li>[!UICONTROL **Spaltendimension**]: _Gerät_</li><li>[!UICONTROL **Metrik**]: _Personen_</li><li>[!UICONTROL **Container**]: [!UICONTROL **Sitzung**]</li></ul> <p>In jeder Zelle wird die Anzahl der Personen angezeigt, die beide Geräte in derselben Sitzung verwendet haben.</p> |
| Finden Sie Muster und Lücken in zwei Dimensionen. | <ul><li>Welche Kampagnen funktionieren in einigen Regionen gut, in anderen nicht?</li><li>Welche Inhaltstypen schneiden bei jedem Gerätetyp am besten ab?</li></ul> | Wenn Sie beispielsweise [die Matrixvisualisierung konfigurieren](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), können Sie die folgenden Komponenten und Werte verwenden, um zu sehen, welche Kampagnen in einigen Regionen eine gute Leistung erbringen, in anderen jedoch nicht:<ul><li>[!UICONTROL **Matrixtyp**]: [!UICONTROL **Überschneidungsanzahl**]</li><li>[!UICONTROL **Zeilendimension**]: _Kampagne_</li><li>[!UICONTROL **Spaltendimension**]: _Region_</li><li>[!UICONTROL **Metrik**]: _Bestellungen_</li><li>[!UICONTROL **Container**]: [!UICONTROL **Sitzung**]</li></ul><p>Jede Zelle zeigt die Bestellungen aus Sitzungen an, die sowohl die Kampagne als auch die Region umfassten. Vergleichen Sie die Zellen in der Zeile einer Kampagne, um die Regionen zu sehen, in denen die Kampagne gute oder schlechte Ergebnisse erzielt.</p> |

{style="table-layout:auto"}

### Korrelation

Wählen Sie [!UICONTROL **Korrelationsstärke**], wenn Sie die Matrixvisualisierung erstellen, um Dimensionselemente zu finden, deren Trendlinien sich zusammen oder in entgegengesetzte Richtungen bewegen. Sie können mit der rechten Maustaste auf eine beliebige Zelle in der Visualisierung klicken, um die Trenddaten [&#128279;](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#view-trend-data) anzuzeigen.

| Erkenntnisse | Beispiele | Matrix-Konfiguration |
|---------|----------|---------|
| Marketing-Ausgaben nach Kanal vergleichen, z. B. die Ausgabendaten, die Sie in [Adobe Marketing Campaign Analytics](https://experienceleague.adobe.com/de/docs/marketing-campaign-analytics/using/overview) verwenden. | <ul><li>Welche Marketing-Kanäle haben Beträge ausgegeben, die zusammen tendieren? Dies könnte Ihnen dabei helfen, Fragen zu verstehen wie: Steigen die Ausgaben für Fernsehen und bezahlte Social während einer Urlaubskampagne?</li><li>Welche Kanäle haben Ausgaben, die sich unabhängig von anderen Kanälen bewegen, oder in die entgegengesetzte Richtung? Das könnte Ihnen dabei helfen, Fragen zu verstehen wie: Wenn man das Budget vom Fernsehen auf bezahlte Social Media verschiebt, sinken dann die TV-Ausgaben, wenn die bezahlten Social Spends steigen?</li></ul> | Wenn Sie beispielsweise [die Matrixvisualisierung konfigurieren](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), können Sie die folgenden Komponenten und Werte verwenden, um zu sehen, welche Marketing-Kanäle Ausgabenbeträge aufweisen, die sich im Trend befinden:<ul><li>[!UICONTROL **Matrixtyp**]: [!UICONTROL **Korrelationsstärke**]</li><li>[!UICONTROL **Zeilendimension**]: _Marketing-Kanal_</li><li>[!UICONTROL **Spaltendimension**]: _Marketing-Kanal_</li><li>[!UICONTROL **Metrik**]: _Ausgaben_</li></ul><p>Jede Zelle zeigt an, wie nahe die beiden Marketing-Kanal-Trends zusammen sind, von -1 bis +1.</p> |
| Vergleichen Sie den Trend von Seiten oder Produkten. | <ul><li>Welche Seiten haben Seitenansichten, die zusammen einen Trend aufweisen? Dies könnte Ihnen dabei helfen, Fragen zu verstehen, wie z. B. ob, wenn die Seitenansichten für eine neue Produktseite nach einem Launch ansteigen, auch die Seitenansichten für die häufig gestellten Fragen des Produkts ansteigen?</li><li>Welche Produkte haben einen gemeinsamen Verkaufstrend, und welche in entgegengesetzte Richtungen? Dies könnte Ihnen helfen, Fragen zu verstehen, wie z. B.: Wenn der Verkauf eines neuen Telefonmodells steigt, sinken die Verkäufe des vorherigen Modells?</li></ul> | Wenn Sie beispielsweise [die Matrixvisualisierung konfigurieren](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), können Sie die folgenden Komponenten und Werte verwenden, um zu sehen, welche Seiten Seitenansichten haben, die einen gemeinsamen Trend aufweisen:<ul><li>[!UICONTROL **Matrixtyp**]: [!UICONTROL **Korrelationsstärke**]</li><li>[!UICONTROL **Zeilendimension**]: _Seite_</li><li>[!UICONTROL **Spaltendimension**]: _Seite_</li><li>[!UICONTROL **Metrik**]: _Seitenansichten_</li></ul><p>Jede Zelle zeigt an, wie nahe die Seitenansichten für die beiden Seiten zusammen im Trend liegen, von -1 bis +1.</p> |
| Finden Sie einen gemeinsamen äußeren Einfluss, z. B. die Saisonabhängigkeit oder eine Kampagne. Dimension-Elemente können einen Trend gemeinsam aufweisen, auch wenn sie selten gemeinsam auftreten. | <ul><li>Welche Produkte verkaufen sich gemeinsam, obwohl sie selten zusammen gekauft werden? Das könnte Ihnen helfen, Fragen zu verstehen wie: Steigen der Verkauf von Sonnenschutzmitteln und Badebekleidung beide im Sommer?</li></ul> | Wenn Sie beispielsweise [die Matrixvisualisierung konfigurieren](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), können Sie die folgenden Komponenten und Werte verwenden, um zu sehen, welche Produkte zusammen einen Umsatz haben, der steigt und fällt:<ul><li>[!UICONTROL **Matrixtyp**]: [!UICONTROL **Korrelationsstärke**]</li><li>[!UICONTROL **Zeilendimension**]: _Produktname_</li><li>[!UICONTROL **Spaltendimension**]: _Produktname_</li><li>[!UICONTROL **Metrik**]: _Umsatz_</li></ul><p>Jede Zelle zeigt, wie stark sich der Umsatz für die beiden Produkte von -1 bis +1 zusammen entwickelt. Eine starke Korrelation zwischen Produkten, die selten zusammen gekauft werden, kann auf einen gemeinsamen äußeren Einfluss hindeuten, wie z. B. die Saisonabhängigkeit.</p> |

{style="table-layout:auto"}

<!-- SME CHECK: The SME said that marketing spend by channel (for Marketing Campaign Analytics) is one of the main use cases. Where does the spend data come from (such as summary data), and which metric and dimension do users typically choose (the table uses Marketing Channel and Spend as placeholders)? Is there a reason to call out, such as channels whose spend moves together being hard to separate in a mix model? Marketing Campaign Analytics spend data is often weekly. Should the doc tell users to select Week or a coarser Correlation granularity for spend data to correlate meaningfully? -->

## Wählen Sie zwischen Matrix-, Freiformtabellen-, Venn- oder Streuvisualisierungen

Die Matrix-Visualisierung weist Ähnlichkeiten mit [der Verwendung mehrerer Dimensionsspalten in einer Freiformtabelle](/help/analysis-workspace/visualizations/freeform-table/freeform-table-multidimensions.md), der [Venn-Visualisierung](/help/analysis-workspace/visualizations/venn.md) und der [Streuvisualisierung](/help/analysis-workspace/visualizations/scatterplot.md) auf. Alle diese Visualisierungen zeigen, wie Komponenten miteinander in Beziehung stehen, aber sie unterscheiden sich bezüglich der verwendeten Komponenten und der Anzeige der Ergebnisse.

### Verwendung der einzelnen Visualisierungen

Wählen Sie die Visualisierung aus, die am besten zu Ihrer Analyse passt:

| Visualisierung | Verwendungsbereiche |
| --- | --- |
| **Matrix** | Sehen Sie für eine bestimmte Metrik, wie sich jedes Dimensionselement in einer Dimension auf jedes Dimensionselement in einer anderen Dimension bezieht, einschließlich Lücken und Dimensionselemente, die zusammen einen Trend aufweisen.<p>![Matrix-Visualisierung, die ein Raster von Dimensionselementen aus 2 Dimensionen anzeigt](assets/matrix-overview.png){width="600"}</p> |
| **Freiformtabelle mit mehreren Dimensionsspalten** | Sie können einer Freiformtabelle bis zu 5 Dimensionen als separate Spalten hinzufügen. Dimension-Elemente, die in derselben Tabellenzeile angezeigt werden, werden verkettet. Fügen Sie der Tabelle eine beliebige Anzahl von Metriken hinzu, um Metrikdaten für jedes verkettete Dimensionselement anzuzeigen. Filtern, Sortieren und Hinzufügen von Aufschlüsselungen zu verketteten Dimensionselementen.<p>![Freiformtabelle mit mehreren Dimensionsspalten, wobei jede Zeile ein Dimensionselement aus jeder Dimension kombiniert](../freeform-table/assets/multi-dim-example.png){width="600"}</p> |
| **Venn** | Zeigen Sie für eine einzelne Metrik die Überschneidung von bis zu drei Segmenten an.<p>![Venn-Visualisierung, die die Überschneidung von 3 Segmenten anzeigt](../assets/venn.png){width="600"}</p> |
| **Streuung** | Vergleichen Sie Dimensionselemente über zwei oder drei Metriken hinweg, um Muster und Ausreißer zu finden.<p>![Streuvisualisierung, die Dimensionselemente nach 2 Metriken grafisch darstellt](../assets/scatter.png){width="600"}</p> |

{style="table-layout:auto"}

### Informationen zu den Unterschieden

<!-- SME CHECK: Confirm the Matrix cells: segments can't be used as rows or columns. Container row: confirm that freeform combinations are based on the dimension items that apply to each event. -->

| Funktion | Matrix | Mehrere Dimensionsspalten in einer Freiformtabelle | Venn | Streuung |
| --- | --- | --- | --- | --- |
| Verwendete **Komponenten** | 2 Dimensionen; 1 Metrik<p>Vergleicht Dimensionselemente aus zwei Dimensionen oder aus einer Dimension mit sich selbst.</p> | Bis zu 5 Dimensionen; beliebig viele Metriken<p>Dimension-Elemente, die in derselben Zeile angezeigt werden, sind verkettet und verhalten sich wie ein einzelnes Dimensionselement. Verkettete Zeilen werden anhand ihrer Metrikwerte verglichen.</p> | Bis zu 3 Segmente; 1 Metrik<p>Vergleicht die Überschneidung zwischen Segmenten.</p> | 1 Dimension; bis zu 3 Metriken<p>Vergleicht Dimensionselemente über Metriken hinweg.</p> |
| **Container** | In der Visualisierung festgelegt: Person (Standard), Sitzung oder Ereignis<p>Dimension-Elemente überschneiden sich nur, wenn beide für dieselbe Person, in derselben Sitzung oder im selben Ereignis vorhanden sind. Für Person und Sitzung können die Dimensionselemente in jeder beliebigen Reihenfolge auftreten. Jede Zelle funktioniert wie ein Segment, das beide Dimensionselemente im Container enthält.</p><p>Nur für Überschneidungszählung verfügbar.</p> | Keine Container-Einstellung<p>Jede Zeile kombiniert die Dimensionselemente, die für dasselbe Ereignis gelten. Die ausgewählte Metrik, z. B. Personen oder Sitzungen, bestimmt, was gezählt wird.</p> | In jedem Segment festlegen<p>Jedes Segment verwendet seinen eigenen [Container](/help/components/segments/seg-overview.md#containers) (Person, Sitzung oder Ereignis). Die Metrik bestimmt, was in jeder Überschneidung gezählt wird.</p> | Keine Container-Einstellung<p>Die von Ihnen gewählten Metriken bestimmen, was gezählt wird.</p> |
| **Layout** | Raster, ähnlich wie eine Pivot-Tabelle<p>Dimension-Elemente aus einer Dimension sind Zeilen, und Dimensionselemente aus der anderen Dimension sind Spalten.</p> | Liste<p>Jede Zeile kombiniert ein Dimensionselement aus jeder Dimensionsspalte.</p> | Überlappende Kreise | Punkte auf einer X- und einer Y-Achse |
| **Überschneidung anzeigen** | Ja<p>Zeigt die Überschneidung zwischen jedem Dimensionselement in den Zeilen und jedem Dimensionselement in den Spalten.</p><p>Beim Erstellen der Matrix die Anzahl der **[!UICONTROL Überschneidungen]** auswählen.</p> | Ja<p>Zeigt die Metrik für jede Kombination von Dimensionselementen, eine Kombination pro Zeile.</p> | Ja<p>Zeigt die Überschneidung zwischen Segmenten an.</p> | Nein |
| **Korrelation anzeigen** | Ja, zwischen Dimensionselementen<p>Zeigt, wie stark sich Dimensionselemente im Zeitverlauf gemeinsam entwickeln, auf einer Skala von -1 (entgegengesetzte Richtungen) bis +1 (zusammen).</p><p>Wählen Sie **[!UICONTROL Korrelationsstärke]** beim Erstellen der Matrix.</p> | Nein | Nein | Ja, zwischen Metriken<p>Zeigt, wie Metriken miteinander in Beziehung stehen. Jeder Punkt ist ein Dimensionselement, das durch bis zu drei Metriken dargestellt wird.</p> |

{style="table-layout:auto"}

