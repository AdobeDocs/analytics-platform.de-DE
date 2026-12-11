---
title: Rangfolge mehrerer Dimension
description: Mehrdimensionaler Rangfolge-Anwendungsfall für die BI-Erweiterung in verschiedenen BI-Tools in Customer Journey Analytics
solution: Customer Journey Analytics
feature: Data Views
role: User
exl-id: 7c8d01ac-47a3-4348-83ef-fea66695fbb2
autotag-review: '2026-05-19T09:42:58.473Z'
TQID: 'https://experienceleague.adobe.com/MiPO6srBKMG9f9ijpOP7hFEHzewxjcEGVBpFZaWIilw'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: b3197353-f189-4932-8378-3f3bc40e6071
    internal-label: Data management
subfeature_v2:
  - id: f24857a4-4b64-4b25-b237-d43026362144
    internal-label: BI extension
  - id: e1471301-a189-438e-8d48-264a8db508a6
    internal-label: Data views
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: ff8dd2ce69882beaf23249929b0a3803dbec3550
workflow-type: tm+mt
source-wordcount: '1549'
ht-degree: 1%
---
# Rangfolge mehrerer Dimensionen


In diesem Anwendungsbeispiel möchten Sie eine Tabelle anzeigen, in der die Kaufumsätze und -käufe für Produktnamen innerhalb von Produktkategorien für das Jahr 2023 aufgeschlüsselt sind. Darüber hinaus möchten Sie einige Visualisierungen verwenden, um sowohl die Produktkategorieverteilung als auch die Beiträge zu Produktnamen innerhalb jeder Produktkategorie zu veranschaulichen.

+++ Customer Journey Analytics

Ein Beispiel für ein Bedienfeld **[!UICONTROL Mehrere Dimension]** mit Rang für den Anwendungsfall:

![Bedienfeld mit mehreren Dimension-Rängen für Customer Journey Analytics](../assets/cja-multiple-dimension-ranked.png)

+++

+++ BI-Tools

>[!PREREQUISITES]
>
>Stellen Sie sicher, dass Sie [eine erfolgreiche Verbindung validiert haben, Datenansichten auflisten können und eine Datenansicht](connect-and-validate.md) für das BI-Tool verwenden, für das Sie diesen Anwendungsfall ausprobieren möchten.
>

>[!BEGINTABS]

>[!TAB Power BI-Desktop]

1. Um sicherzustellen, dass der Datumsbereich für alle Visualisierungen gilt, ziehen Sie **[!UICONTROL daterangeday]** per Drag-and-Drop aus dem Bereich **[!UICONTROL Daten]** auf **[!UICONTROL Filter auf dieser Seite]**.
   1. Select Der **[!UICONTROL daterangeday ist (alle)]** von **[!UICONTROL Filtern auf dieser Seite]**.
   1. Select **[!UICONTROL Relatives Datum]** als **[!UICONTROL Filtertyp]**.
   1. Filter definieren, um **[!UICONTROL Elemente anzuzeigen, wenn der Wert]** **[!UICONTROL in den letzten]** `1` **[!UICONTROL Kalenderjahren]** liegt.
   1. Select **[!UICONTROL Filter anwenden]**.

1. Im Bereich **[!UICONTROL Daten]**:
   1. Select **[!UICONTROL datarangeday]**.
   1. Select **[!UICONTROL product_category]**.
   1. Select **[!UICONTROL product_name]**.
   1. Select **[!UICONTROL sum Purchase_Revenue]**
   1. Select **[!UICONTROL Einkäufe summieren]**

1. Um das vertikale Balkendiagramm in eine Tabelle zu ändern, stellen Sie sicher, dass Sie die Tabelle ausgewählt haben, und wählen Sie **[!UICONTROL Matrix]** aus dem Bereich **[!UICONTROL Visualisierungen]** aus.
   * Ziehen Sie **[!UICONTROL product_name]** aus **[!UICONTROL Spalten]** und legen Sie das Feld unter **[!UICONTROL product_category]**&#x200B;y in **[!UICONTROL Zeilen]** im Bereich **[!UICONTROL Visualisierung]** ab.

1. Um die Anzahl der in der Tabelle angezeigten Produkte zu begrenzen, wählen Sie **[!UICONTROL product_name is (All)]** im Bereich **[!UICONTROL Filter]** aus.

   1. Select **[!UICONTROL Erweiterte Filterung]**.
   1. Select **[!UICONTROL Filtertyp]** **[!UICONTROL Top N]** **[!UICONTROL Elemente anzeigen]** **[!UICONTROL Top]** `15` **[!UICONTROL Nach Wert]**.
   1. Ziehen Sie **[!UICONTROL Bestellungen]** aus dem Bereich **[!UICONTROL Daten]** auf die **[!UICONTROL Datenfelder hier hinzufügen]**.
   1. Select **[!UICONTROL Filter anwenden]**.

1. Um die Lesbarkeit zu verbessern, wählen Sie **[!UICONTROL Ansicht]** aus dem oberen Menü aus und wählen Sie **[!UICONTROL Seitenansicht]** > **[!UICONTROL Tatsächliche Größe]** und ändern Sie die Größe der Tabellenvisualisierung.

1. Um die einzelnen Kategorien in der Tabelle aufzuschlüsseln, wählen Sie **[!UICONTROL +]** auf der Ebene der Produktkategorie aus. Ihr Power BI-Desktop sollte wie folgt aussehen.

   ![Ranking-Matrixtabelle für mehrere Dimensionen des Power BI-Desktops](../assets/uc6-powerbi-data.png)

1. Select **[!UICONTROL Startseite]** im oberen Menü, und wählen Sie **[!UICONTROL Neues Bild]**. Ihrem Bericht wird eine neue visuelle Darstellung hinzugefügt.

1. Im Bereich **[!UICONTROL Daten]**:
   1. Select **[!UICONTROL product_category]**.
   1. Select **[!UICONTROL product_name]**.
   1. Select **[!UICONTROL Kauf_Umsatz]**.

1. Um das visuelle Element zu ändern, wählen Sie das Balkendiagramm und dann **[!UICONTROL Treemap]** aus dem Bereich **[!UICONTROL Visualisierungen]** aus.
1. Stellen Sie sicher, dass **[!UICONTROL product_category]** unter **[!UICONTROL Kategorie]** und **[!UICONTROL product_name]** unter **[!UICONTROL Details]** im Bereich **[!UICONTROL Visualisierungen]** aufgeführt ist.

   Ihr Power BI-Desktop sollte wie folgt aussehen.

   ![Power BI Desktop mit mehreren Dimensionen und Ranking-Treemap](../assets/uc6-powerbi-treemap.png)

1. Select **[!UICONTROL Startseite]** im oberen Menü, und wählen Sie **[!UICONTROL Neues Bild]**. Ihrem Bericht wird eine neue visuelle Darstellung hinzugefügt.

1. Im Bereich **[!UICONTROL Daten]**:
   1. Select **[!UICONTROL product_category]**.
   1. Select **[!UICONTROL Kauf_Umsatz]**.
   1. Select **[!UICONTROL Kauf]**.

1. Im Bereich **[!UICONTROL Visualisierungen]**:
   1. Um die Visualisierung zu ändern, wählen Sie **[!UICONTROL Linien- und gestapeltes Säulendiagramm]** aus.
   1. Ziehen Sie **[!UICONTROL sum_of_purchases]** von der **[!UICONTROL Spalten-Y-Achse]** auf die **[!UICONTROL Linien-Y-Achse]**.

1. Im Bericht die einzelnen Visualisierungen neu mischen.

   Ihr Power BI-Desktop sollte wie folgt aussehen.

   ![Power BI-Desktop - Mehrere Dimensionen wurden nach Endgültigkeit sortiert](../assets/uc6-powerbi-final.png)


>[!TAB Tableau-Desktop]

1. Select verwendet unten die Registerkarte **[!UICONTROL Blatt 1]**, um aus **[!UICONTROL Datenquelle]** zu wechseln. In der Ansicht **[!UICONTROL Blatt 1]**:
   1. Ziehen Sie den Eintrag **[!UICONTROL daterange]** aus der Liste **[!UICONTROL Tabellen]** in den Bereich **[!UICONTROL Daten]** und legen Sie ihn auf dem Regal **[!UICONTROL Filter]** ab.
   1. Wählen Sie im Dialogfeld **[!UICONTROL Filterfeld \[Daterange\]]** **[!UICONTROL Datumsbereich]** und wählen Sie **[!UICONTROL Weiter >]**.
   1. Wählen Sie im Dialogfeld **[!UICONTROL Filter \[Daterange\]]** **[!UICONTROL relative Datumswerte]**, **[!UICONTROL Jahre]** und geben Sie **[!UICONTROL Vorjahr]** an. Select **[!UICONTROL Anwenden]** und **[!UICONTROL OK]**.

      Ihr Tableau-Desktop sollte wie folgt aussehen.

      ![Tableau Desktop-Filter mit mehreren Dimension-Rankings](../assets/uc6-tableau-filter.png)

   1. **[!UICONTROL Produktkategorie]** ziehen und neben **[!UICONTROL Spalten]** ablegen.
   1. **[!UICONTROL Kaufumsatz]** ziehen und neben **[!UICONTROL Zeilen]** ablegen. Der Wert ändert sich in **[!UICONTROL SUM(Kaufumsatz)]**.
   1. Bestellungen ziehen und neben **[!UICONTROL Zeilen]** ablegen. Der Wert ändert sich in **[!UICONTROL SUMME(Bestellungen)]**.
   1. Select **[!UICONTROL SUM(Purchases)]** und wählen Sie aus dem Dropdown-Menü **[!UICONTROL Doppelachse]** aus.
   1. Select **[!UICONTROL SUM(Purchases)]** in **[!UICONTROL Mark]** und wählen Sie **[!UICONTROL Line]** aus dem Dropdown-Menü aus.
   1. Select **[!UICONTROL SUM(Purchase Revenue)]** in **[!UICONTROL Mark]** und wählen Sie **[!UICONTROL Bar]** aus dem Dropdown-Menü aus.
   1. Select **[!UICONTROL Gesamte Ansicht]** im Menü **[!UICONTROL Anpassen]**.
   1. Select den Titel **[!UICONTROL Kaufumsatz]** im Diagramm und stellt sicher, dass der Kaufumsatz in aufsteigender Reihenfolge vorliegt.

      Ihr Tableau-Desktop sollte wie folgt aussehen.

      ![Tableau-Desktop mit mehreren Dimensionen und Ranking-Kategorie](../assets/uc6-tableau-category.png)

1. Benennen Sie die aktuelle Tabelle **[!UICONTROL Blatt 1]** in `Category` um.
1. Select **[!UICONTROL Neues Arbeitsblatt]**, um ein neues Arbeitsblatt zu erstellen, und benennen Sie es in `Data` um.

   1. Ziehen Sie den Eintrag **[!UICONTROL daterange]** aus der Liste **[!UICONTROL Tabellen]** in den Bereich **[!UICONTROL Daten]** und legen Sie ihn auf dem Regal **[!UICONTROL Filter]** ab.
   1. Wählen Sie im Dialogfeld **[!UICONTROL Filterfeld \[Daterange\]]** **[!UICONTROL Datumsbereich]** und wählen Sie **[!UICONTROL Weiter >]**.
   1. Wählen Sie im Dialogfeld **[!UICONTROL Filter \[Daterange\]]** **[!UICONTROL relative Datumswerte]**, **[!UICONTROL Jahre]** und geben Sie **[!UICONTROL Vorjahr]** an. Select **[!UICONTROL Anwenden]** und **[!UICONTROL OK]**.
   1. Ziehen Sie **[!UICONTROL Kaufumsatz]** aus dem Bereich **[!UICONTROL Daten]** in **[!UICONTROL Spalten]**. Der Wert ändert sich in **[!UICONTROL SUM(Kaufumsatz)]**.
   1. Ziehen Sie **[!UICONTROL Kauf]** aus dem Bereich **[!UICONTROL Daten]** in **[!UICONTROL Spalten]** neben **[!UICONTROL Kaufumsatz]**. Der Wert ändert sich in **[!UICONTROL SUMME(Bestellungen)]**.
   1. Ziehen Sie **[!UICONTROL Produktkategorie]** aus dem Bereich **[!UICONTROL Daten]** in **[!UICONTROL Zeilen]**.
   1. Ziehen Sie **[!UICONTROL Produktname]** aus dem Bereich **[!UICONTROL Daten]** in **[!UICONTROL Zeilen]** neben **[!UICONTROL Produktkategorie]**.
   1. Um die beiden horizontalen Balken in eine Tabelle zu ändern, wählen Sie **[!UICONTROL Texttabelle]** aus **[!UICONTROL Anzeigen]**.
   1. Um die Anzahl der Produkte zu begrenzen, wählen Sie **[!UICONTROL Käufe]** in **[!UICONTROL Werte messen]**. Wählen Sie aus dem Dropdown-Menü **[!UICONTROL Filter]** aus.
   1. Wählen Sie im Dialogfeld **[!UICONTROL Filter \[Bestellungen\]]** **[!UICONTROL Mindestens]** aus und geben Sie `7000` ein. Select **[!UICONTROL Anwenden]** und **[!UICONTROL OK]**.
   1. Select **[!UICONTROL Breite anpassen]** aus dem **[!UICONTROL Dropdown-Menü „Anpassen“]**.

      Ihr Tableau-Desktop sollte wie folgt aussehen.

      ![Tableau-Desktop mit mehreren Dimension-Rangdaten](../assets/uc6-tableau-data.png)

1. Select **[!UICONTROL Neues Arbeitsblatt]**, um ein neues Arbeitsblatt zu erstellen und es in **[!UICONTROL Treemap]** umzubenennen.
   1. Ziehen Sie den Eintrag **[!UICONTROL daterange]** aus der Liste **[!UICONTROL Tabellen]** in den Bereich **[!UICONTROL Daten]** und legen Sie ihn auf dem Regal **[!UICONTROL Filter]** ab.
   1. Wählen Sie im Dialogfeld **[!UICONTROL Filterfeld \[Daterange\]]** **[!UICONTROL Datumsbereich]** und wählen Sie **[!UICONTROL Weiter >]**.
   1. Wählen Sie im Dialogfeld **[!UICONTROL Filter \[Daterange\]]** **[!UICONTROL relative Datumswerte]**, **[!UICONTROL Jahre]** und geben Sie **[!UICONTROL Vorjahr]** an. Select **[!UICONTROL Anwenden]** und **[!UICONTROL OK]**.
   1. Ziehen Sie **[!UICONTROL Kaufumsatz]** aus dem Bereich **[!UICONTROL Daten]** in **[!UICONTROL Zeilen]**. Die Werte ändern sich in **[!UICONTROL SUM(Kaufumsatz)]**.
   1. Ziehen Sie **[!UICONTROL Kauf]** aus dem Bereich **[!UICONTROL Daten]** in **[!UICONTROL Zeilen]** neben **[!UICONTROL Kaufumsatz]**. Der Wert ändert sich in **[!UICONTROL SUMME(Bestellungen)]**.
   1. Ziehen Sie **[!UICONTROL Produktkategorie]** aus dem Bereich **[!UICONTROL Daten]** in **[!UICONTROL Spalten]**.
   1. Ziehen Sie **[!UICONTROL Produktname]** aus dem Bereich **[!UICONTROL Daten]** in **[!UICONTROL Spalten]**.
   1. Um die beiden vertikalen Balkendiagramme in eine Baumkarten zu ändern, wählen Sie **[!UICONTROL Baumkarten]** aus **[!UICONTROL Anzeigen]**.
   1. Um die Anzahl der Produkte zu begrenzen, wählen Sie **[!UICONTROL Käufe]** in **[!UICONTROL Werte messen]**. Wählen Sie aus dem Dropdown-Menü **[!UICONTROL Filter]** aus.
   1. Wählen Sie im Dialogfeld **[!UICONTROL Filter \[Bestellungen\]]** **[!UICONTROL Mindestens]** aus und geben Sie `7000` ein. Select **[!UICONTROL Anwenden]** und **[!UICONTROL OK]**.
   1. Select **[!UICONTROL Breite anpassen]** aus dem Dropdown-Menü **[!UICONTROL Anpassen]**.

      Ihr Tableau-Desktop sollte wie folgt aussehen.

      ![Tableau-Desktop mit mehreren Dimension-Rangdaten](../assets/uc6-tableau-treemap.png)

1. Schaltfläche für die Registerkarte &quot;Select **[!UICONTROL Neues Dashboard]**&quot; (unten), um eine neue **[!UICONTROL Dashboard 1]**-Ansicht zu erstellen. In der Ansicht **[!UICONTROL Dashboard 1]**:
   1. Ziehen Sie das Blatt **[!UICONTROL Kategorie]** aus dem Regal **[!UICONTROL Blätter]** auf die Ansicht **[!UICONTROL Dashboard 1]**, auf der *Blätter hier ablegen* steht.
   1. Ziehen Sie das Blatt **[!UICONTROL Treemap]** per Drag-and-Drop aus dem Blatt **[!UICONTROL Blätter]** unter das Blatt **[!UICONTROL Kategorie]** in der Ansicht **[!UICONTROL Dashboard 1]**.
   1. Ziehen Sie das Blatt **[!UICONTROL Daten]** per Drag-and-Drop aus dem Regal **[!UICONTROL Blätter]** unter das Blatt **[!UICONTROL Treemap]** in der Ansicht **[!UICONTROL Dashboard 1]**.
   1. Ändern Sie die Größe der einzelnen Blätter in der Ansicht.

   Ihre Ansicht von **[!UICONTROL Dashboard 1]** sollte wie folgt aussehen.

   ![Tableau-Desktop-Dashboard 1](../assets/uc6-tableau-final.png)


>[!TAB Looker]

1. Stellen Sie in der **[!UICONTROL Explore]**-Benutzeroberfläche von Looker sicher, dass Sie über eine saubere Einrichtung verfügen. Wenn nicht, ![Einstellung wählen](/help/assets/icons/Setting.svg) **[!UICONTROL Felder und Filter entfernen]**.
1. Select **[!UICONTROL + Filter]** unter **[!UICONTROL Filtern]**.
1. Im Dialogfeld **[!UICONTROL Filter hinzufügen]**:
   1. Select **[!UICONTROL ‣ CC-Datenansicht]**
   1. Wählen Sie aus der Liste der Felder **[!UICONTROL , ‣]** und dann **[!UICONTROL Datum]** aus.
      ![Looker-Filter](../assets/uc2-looker-filter.png)
1. Geben Sie den **[!UICONTROL CC-Datenansichtsdatumsbereich-Filter]** als **[!UICONTROL an, der sich im Bereich]** **[!UICONTROL 2023/01/01]** **[!UICONTROL bis (davor)]** **[!UICONTROL 2024/01/01]** befindet.
1. Aus dem Abschnitt &lbrace;0‣cc-Datenansicht **in der linken Leiste:**
   1. Select **[!UICONTROL Produktkategorie]**.
   1. Select **[!UICONTROL Produktname]**.
1. Im Abschnitt **[!UICONTROL ‣ Benutzerdefinierte Felder]** in der linken Leiste:
   1. Select **[!UICONTROL Benutzerdefinierte Kennzahl]** aus dem Dropdown-Menü **[!UICONTROL + hinzufügen]**.
   1. Im Dialogfeld **[!UICONTROL Benutzerdefinierte Kennzahl erstellen]**:
      1. Select **[!UICONTROL Kaufumsatz]** aus dem Dropdown-Menü **[!UICONTROL Zu messende Felder]**.
      1. Select **[!UICONTROL Summe]** aus dem Dropdown-Menü **[!UICONTROL Kennzahlentyp]**.
      1. Geben Sie einen benutzerdefinierten Feldnamen für **[!UICONTROL Name]** ein. Beispiel: `Sum of Purchase Revenue`.
      1. Select: Registerkarte **[!UICONTROL Felddetails]**.
      1. Select **[!UICONTROL Dezimalstellen]** aus dem Dropdown-Menü **[!UICONTROL Format]**. Stellen Sie sicher, dass `0` in **[!UICONTROL Dezimalstellen]** eingegeben ist.
         Benutzerdefiniertes Metrikfeld für ![Looker](../assets/uc5-looker-customfield.png)
      1. Wählen Sie **[!UICONTROL Speichern]** aus.
   1. Select **[!UICONTROL Benutzerdefinierte Kennzahl]** noch einmal aus dem Dropdownmenü **[!UICONTROL + hinzufügen]**. Im Dialogfeld **[!UICONTROL Benutzerdefinierte Kennzahl erstellen]**:
      1. Select **[!UICONTROL Käufe]** aus dem Dropdownmenü **[!UICONTROL Zu messendes Feld]**.
      1. Select **[!UICONTROL Summe]** aus dem Dropdown-Menü **[!UICONTROL Kennzahlentyp]**.
      1. Geben Sie einen benutzerdefinierten Feldnamen für **[!UICONTROL Name]** ein. Beispiel: `Sum of Purchases`.
      1. Select: Registerkarte **[!UICONTROL Felddetails]**.
      1. Select **[!UICONTROL Dezimalstellen]** aus dem Dropdown-Menü **[!UICONTROL Format]**. Stellen Sie sicher, dass `0` in **[!UICONTROL Dezimalstellen]** eingegeben ist.
      1. Wählen Sie **[!UICONTROL Speichern]** aus.
   1. Beide Felder werden automatisch zur Datenansicht hinzugefügt.
1. Wählen Sie im Abschnitt **[!UICONTROL Filter]** **[!UICONTROL + Filter]** aus. Im Dialogfeld **[!UICONTROL Filter hinzufügen]**. Select **[!UICONTROL ‣ Benutzerdefinierte Felder]**, dann **[!UICONTROL Kaufumsatz]**.
1. Select **[!UICONTROL ist >]** und geben Sie `800000` ein, um die Ergebnisse zu begrenzen.
1. Select **[!UICONTROL ausführen]**.
1. Select **[!UICONTROL ‣-Visualisierung]** zum Anzeigen der Linienvisualisierung.
1. Select **[!UICONTROL Bearbeiten]** in **[!UICONTROL Visualisierung]**, um die Visualisierung zu aktualisieren. Im Popupdialogfeld:
   1. Select die Registerkarte **[!UICONTROL Plot]**.
   1. Scrollen Sie nach unten und wählen Sie **[!UICONTROL Diagrammkonfiguration bearbeiten]** aus.
   1. Ändern Sie die JSON-Datei in der **[!UICONTROL Diagrammkonfiguration (Überschreiben)]** wie im folgenden Screenshot und wählen Sie dann **[!UICONTROL Vorschau]** aus.

      ![Looker-Visualisierungskonfiguration](../assets/uc6-looker-visualization.png)

   1. Wählen Sie **[!UICONTROL Anwenden]** aus.
   1. Select ![CrossSize75](/help/assets/icons/CrossSize75.svg) neben **[!UICONTROL Bearbeiten]**, um das Popup-Dialogfeld auszublenden

Es sollte eine Visualisierung und eine Tabelle ähnlich wie unten dargestellt angezeigt werden.

![Looker-Ergebnis, täglicher Trend](../assets/uc6-looker-result.png)


>[!TAB Jupyter-Notebook]

1. Geben Sie die folgenden Anweisungen in eine neue Zelle ein.

   ```
   import seaborn as sns
   import matplotlib.pyplot as plt
   data = %sql SELECT product_category AS `Product Category`, product_name AS `Product Name`, SUM(purchase_revenue) AS `Purchase Revenue`, SUM(purchases) AS `Purchases` \
               FROM cc_data_view \
               WHERE daterange BETWEEN '2023-01-01' AND '2024-01-01' \
               GROUP BY 1, 2 \
               ORDER BY `Purchase Revenue` DESC \
               LIMIT 10;
   df = data.DataFrame()
   df = df.groupby(['Product Category', 'Product Name'], as_index=False).sum()
   plt.figure(figsize=(8, 8))
   sns.scatterplot(x='Product Category', y='Product Name', size='Purchase Revenue', sizes=(10, 200), hue='Purchases', palette='husl', data=df)
   plt.show()
   display(data)
   ```

1. Ausführen der Zelle. Es sollte eine ähnliche Ausgabe wie im folgenden Screenshot angezeigt werden.

   ![Jupyter-Notebook-Ergebnisse](../assets/uc6-jupyter-results.png)


>[!TAB RStudio]

1. Geben Sie den folgenden Code-Block in einen neuen Block ein.

   ```R
   ## Multiple dimensions ranked
   df <- dv %>%
      filter(daterange >= "2023-01-01" & daterange < "2024-01-01") %>%
      group_by(product_category, product_name) %>%
      summarise(purchase_revenue = sum(purchase_revenue), purchases = sum(purchases), .groups = "keep") %>%
      arrange(desc(purchase_revenue), .by_group = FALSE)
   print(df)
   ```

1. Führt den Block aus. Es sollte eine ähnliche Ausgabe wie im folgenden Screenshot angezeigt werden.

   ![RStudio-Ergebnisse](../assets/uc6-rstudio-results.png)


>[!ENDTABS]

+++
