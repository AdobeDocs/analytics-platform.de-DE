---
title: Automatische Konfiguration für bezahlte Medien in Content Analytics
description: Erfahren Sie mehr über die automatische Konfiguration von Datensätzen, Verbindungen, Datenansichten und mehr.
solution: Customer Journey Analytics
feature: Content Analytics
role: Admin
source-git-commit: 7dc0d254bfdf55d9b0b9a13587292b4dab59af30
workflow-type: tm+mt
source-wordcount: '2545'
ht-degree: 2%
---
# Automatische Konfiguration für bezahlte Medien

Wenn Sie den Paid-Media-Kanal in Content Analytics aktivieren und die Konfiguration speichern, aktualisiert Adobe die ausgewählten Verbindungs- und Datenansichten mit der Berichtskonfiguration für die Paid-Media-Datensätze. Sie müssen die Standarddimensionen, Metriken, Lookup-Logik oder Zusammenfassungsdatengruppen nicht selbst neu erstellen.

Es werden drei Ebenen von Objekten erstellt:

| Objekte | Enthält | Zweck |
| --- | --- | --- |
| Zusammenfassungsdatensätze | Advertising-Netzwerkleistungsdaten auf Anzeigen-, Erlebnis-Platzierungs- oder Asset-Ebene, wobei separate demografische/geografische Aufschlüsselungen unterstützt werden. | Ermöglicht die Messung des Versands, der Klicks, der Ausgaben und der Ergebnisse von Werbenetzwerken |
| Metadaten- und Attributsuchdatensätze | Konto-, Kampagnen-, Anzeigengruppen-, Anzeigen-, Erlebnis- und Asset-Details; Content Analytics-Kreativattribute. | Ermöglicht Ihnen, Berichte mit erkennbaren Namen, kreativen Details, Miniaturen und Inhaltsattributen zu erstellen, anstatt Kennungen zu verwenden. |
| Komponenten und Konfiguration der Datenansicht | Dimensionen, Metriken, berechnete Metriken, abgeleitete Felder und Zusammenfassungsdatengruppen. | Mit können Sie Workspace-Analysen erstellen, ohne die Beziehungen zwischen diesen Datensätzen manuell neu erstellen zu müssen. |

Durch die Aktivierung von Paid Media werden die Paid-Media-Daten nicht automatisch mit den Bestellungen, Buchungen oder dem Umsatz Ihrer Site verbunden. Die Korrelation zwischen Ihren Erlebnisereignisdaten und Paid-Media-Daten erfordert eine kundenspezifische Tracking-Key-Zuordnung und Reporting-Konfiguration.

## Zusammenfassungsdatensätze

Die folgende Abbildung zeigt, wie Zusammenfassungsdatensätze generiert werden, wenn Sie den ersten Paid-Media-Anzeigen-Connector (z. B. für Google Ads oder Meta Ads) in Experience Platform einrichten. Die entsprechenden APIs aus den verfügbaren Werbenetzwerken werden zum Herunterladen von Erlebnis-, Asset- und Anzeigendaten verwendet. Diese Daten werden in eine gemeinsame Datenstruktur normalisiert und in sechs zusammenfassenden Datensätzen gespeichert.

![Generierung von Zusammenfassungsdatensätzen über bezahlte Medien](/help/content-analytics/assets/paid-media-generation-of-datasets.png)

Alle sechs Zusammenfassungsdatensätze werden standardmäßig erstellt. Ob jeder Datensatz mit Daten gefüllt wird, hängt vom Anzeigennetzwerk ab.

In der folgenden Tabelle finden Sie eine Übersicht über die Zusammenfassungsdatensätze mit den folgenden Informationen:

* Name des Zusammenfassungsdatensatzes, Komponenten-Suffix, Entität (und Aufschlüsselungen).
* Welche Datensätze werden befüllt ![Häkchen](/help/assets/icons2/Checkmark.svg) für die folgenden Netzwerke:
  * ![MetaSolid](/help/assets/icons2/MetaSolid.svg) Meta
  * ![GoogleAdsMulti](/help/assets/icons2/GoogleAdsMulti.svg) Google
  * ![PinterestMulti](/help/assets/icons2/PinterestMulti.svg) Pinterest
  * ![Snapchat](/help/assets/icons2/Snapchat.svg) Snapchat
  * ![TikTok](/help/assets/icons2/TikTok.svg) TikTok

    >[!AVAILABILITY]
    >
    >Pinterest, Snapchat und TikTok befinden sich in der eingeschränkten Testphase der Veröffentlichung und sind möglicherweise noch nicht in Ihrer Umgebung verfügbar. Diese Anmerkung wird entfernt, wenn die Funktionen allgemein verfügbar sind. Informationen zum Customer Journey Analytics-Veröffentlichungsprozess finden Sie unter [Customer Journey Analytics-Funktionsversionen](/help/release-notes/releases.md)
    >


* Was jede Zeile in einem Zusammenfassungsdatensatz darstellt.

| Zusammenfassungsdatensatz <br/>`Component suffix`<br/>*Entität (Aufschlüsselungen)* | ![MetaMulti](/help/assets/icons2/MetaSolid.svg) | ![GoogleAdsMulti](/help/assets/icons2/GoogleAdsMulti.svg) | ![PinterestMulti](/help/assets/icons2/PinterestMulti.svg) | ![Snapchat](/help/assets/icons2/Snapchat.svg) | ![TikTok](/help/assets/icons2/TikTok.svg) | Jede Zeile stellt Folgendes dar |
|---|:---:|:---:|:---:|:---:|:---:|---|
| **Anzeigenzusammenfassung**<br/>`\| Ad Summary`<br/>* Anzeige (keine)* | ![Häkchen](/help/assets/icons2/Checkmark.svg) | ![Häkchen](/help/assets/icons2/Checkmark.svg) | ![Häkchen](/help/assets/icons2/Checkmark.svg) | ![Häkchen](/help/assets/icons2/Checkmark.svg) | ![Häkchen](/help/assets/icons2/Checkmark.svg) | Die tägliche Leistung einer Anzeige ohne demografische oder geografische Aufschlüsselungen. |
| **Werbedemo**<br/> `ad.demographics`<br/>`\| Ad Demo`<br/>*Anzeige (Alter, Geschlecht)* | ![Häkchen](/help/assets/icons2/Checkmark.svg) | | ![Häkchen](/help/assets/icons2/Checkmark.svg) | ![Häkchen](/help/assets/icons2/Checkmark.svg) | ![Häkchen](/help/assets/icons2/Checkmark.svg) | Die tägliche Leistung einer Anzeige<br/> aufgeschlüsselt nach Alter und Geschlecht. |
| **Geografische Anzeige**<br/>`\| Ad Geo`<br/>* Anzeige (Land, Region)* | ![Häkchen](/help/assets/icons2/Checkmark.svg) | | ![Häkchen](/help/assets/icons2/Checkmark.svg) | ![Häkchen](/help/assets/icons2/Checkmark.svg) | ![Häkchen](/help/assets/icons2/Checkmark.svg) | Die tägliche Leistung einer Anzeige<br/> aufgeschlüsselt nach Land und Region. |
| **Erlebnisplatzierung**<br/>`\| Experience Placement`<br/>* Erlebnis (Plattform, Position)* | ![Häkchen](/help/assets/icons2/Checkmark.svg) | ![Häkchen](/help/assets/icons2/Checkmark.svg) | ![Häkchen](/help/assets/icons2/Checkmark.svg) | ![Häkchen](/help/assets/icons2/Checkmark.svg) | ![Häkchen](/help/assets/icons2/Checkmark.svg) | Tägliche Leistung, die<br/> mit dem kreativen Erlebnis einer Anzeige verbunden ist,<br/> aufgeschlüsselt nach Plattform und Position. |
| **Asset-Zusammenfassung**<br/>`\| Asset Summary`</br>* Asset (keine)* | ![Häkchen](/help/assets/icons2/Checkmark.svg) | ![Häkchen](/help/assets/icons2/Checkmark.svg) | | | ![Häkchen](/help/assets/icons2/Checkmark.svg) | Tägliche Leistung auf Asset-Ebene<br/>im Anzeigen-/Kampagnenkontext<br/>ohne demografische oder geografische Aufschlüsselung. |
| **Assets-Demo**<br/>`\| Asset Demo`<br/>* Asset (Alter, Geschlecht)* | ![Häkchen](/help/assets/icons2/Checkmark.svg) | | | | | Tägliche Leistung auf Asset-Ebene<br/>im Anzeigen-/Kampagnenkontext<br/>aufgeschlüsselt nach Alter und Geschlecht. |

Diese Tabelle beschreibt die Datensatzabdeckung, keine Garantie dafür, dass jedes Metrik- oder Metadatenfeld von einem bestimmten Netzwerk ausgefüllt wird. Überprüfen Sie die für Ihre Analyse erforderlichen Felder. Ein nicht verfügbares Feld oder eine nicht unterstützte Aufschlüsselung ist nicht dasselbe wie ein gemessener Nullwert für ein Feld.

Durch die Gruppierung von Zusammenfassungsdaten werden äquivalente Dimensionen zusammengeführt. Die Gruppierung ergibt nicht die sechs Leistungsmetriken insgesamt.

## Datensätze nachschlagen

Separate Lookup-Datensätze beschreiben Konto, Kampagne, Anzeigengruppe, Anzeige, Erlebnis und Asset. Sie stellen Namen und Metadaten mithilfe von Entitäts-GUIDs bereit. Es gibt keine Eins-zu-eins-Paarung zwischen den Zusammenfassungsdatensätzen und den sechs Lookup-Datensätzen.

Die Lookup-Datensätze verwenden einen gemeinsamen Baustein mit Paid-Media-Kernmetadaten. Dieser Block enthält einen von Adobe generierten globalen Schlüssel und eine plattformnative ID für jede Entität, z. B.: `accountID` und `accountGUID`, `campaignID` und `campaignGUID` und mehr. Der Block speichert auch allgemeine beschreibende Felder wie Name, Status, Ziel, Optimierungsziel, Gebotsstrategie, Budgettyp, Budgetwerte, Währung, Zeitzone, Serving-Status, Daten und Netzwerk, Kanal, Hierarchiepfad, Netzwerk- und Portfolio-IDs.

| Lookup-Datensatz | Wichtige Inhalte |
|---|---|
| Konto-Suche | Metadaten auf Kontoebene wie Name, Währung, Zeitzone, Status, Ausgabenlimit und Erstellungsdaten |
| Kampagnensuche | Kampagneneinstellungen für Budget, Planung, Targeting, Konversionsverfolgung, Attribution, Platzierungen, hochgestufte Objekte, Ziel und Katalog- oder Store-IDs |
| Anzeigengruppen-Suche | Anzeigengruppen-Metadaten wie Kampagnenverknüpfung, Status, Budget, Optimierungsziele und Zielgruppenbestimmung |
| Anzeigensuche | Kreative Details zur Anzeige wie Assets, Varianten, Dimensionen, Tracking-URLs, call to action, Textkörper, Titel, Ziel-URL, Versandstatus und Prüfungsstatus |
| Asset-Suche | Asset-Eigenschaften wie Dimensionen, Dateidetails, Bildeigenschaften, Medien-URLs, Nutzungsmetadaten, Videometadaten, Beschreibung, Untertyp, Titel und Typ |
| Erlebnissuche | Kreative Gruppierungen auf Erlebnisebene wie Erlebnis-ID, Assets, Titel, Beschreibung und call to action |


## Komponenten

Nachdem Sie den Kanal für bezahlte Medien in Content Analytics aktiviert haben, werden eine Reihe von Datenansichtskomponenten generiert. Diese Komponenten werden mit einem Komponenten-Suffix versehen, um ähnliche benannte Komponenten voneinander zu unterscheiden.

### Metrik

Verschiedene Anzeigennetzwerke geben unterschiedliche Leistungsaufschlüsselungen zurück. Content Analytics behält diese Unterscheidungen bei, anstatt jede Version einer Metrik als austauschbar zu behandeln.

Beispiel:

| Komponente | Datensatz | Angemessene Startanalyse |
| --- | --- | --- |
| Klicks \| Anzeigenzusammenfassung | Klicks, die auf der Nicht-Aufschlüsselungsebene der Anzeige gemeldet werden | Kampagnen- oder Anzeigenleistung |
| Klicks \| Asset-Zusammenfassung | Klicks auf Asset-Ebene | Creative-Asset-Performance |
| Klicks \| Anzeigen-Geo | Klicks aus dem AD-Geography-Bericht | Leistung nach Land oder Region |
| Klicks \| Erlebnis-Platzierung | Klicks aus dem Experience-Platzierungs-Bericht | Creative-Leistung nach Platzierung |

Jede Klicks-Metrik-Komponente liefert einen anderen Berichtskontext. Sie können diese Metrikkomponenten nicht in einer Gesamtsumme summieren. Dieselbe zugrunde liegende Werbeaktivität kann in mehr als einem Zusammenfassungsdatensatz dargestellt werden. Aufgrund des Berichtsverhaltens von Werbenetzwerken kann es sein, dass die Aggregationswerte für Datensatzzeilen geografischer oder demografischer Aufschlüsselung nicht mit den Aggregationswerten des Nicht-Aufschlüsselungs-Datensatzes übereinstimmen. Dies ist der Grund für separate Aufschlüsselungs-Zusammenfassungsdatensätze.

### Dimensionen

Jeder Zusammenfassungsdatensatz enthält IDs und GUIDs. Die ID ist die Identität (für Konto, Kampagne, Anzeigengruppe, Anzeige, Erlebnis und Asset), die vom Anzeigennetzwerk bereitgestellt wird, und ist **innerhalb** der Anzeigennetzwerkdaten eindeutig. Die GUID ist eine von Adobe bereitgestellte Identität (für Konto, Kampagne, Anzeigengruppe, Anzeige, Erlebnis und Asset) und ist **in** Anzeigennetzwerken eindeutig. GUIDs werden verwendet, um die entsprechenden Namen und Metadaten zu suchen.

### Abgeleitete Felder

Abgeleitete Felder sind Teil der automatischen Berichtskonfiguration. Abgeleitete Felder übersetzen Kennungen in Namen und Metadaten, stellen kreative Attribute zur Verfügung und unterstützen die entsprechenden Dimensionen, die in Berichtsquellen verwendet werden. Sie erstellen keine zusätzliche Werbeaktivität und weisen nicht automatisch eine Website-Konversion zu.

Verwenden Sie dieselbe Aufschlüsselung für die Metriken innerhalb einer Analyse und die von dieser Aufschlüsselung unterstützten Dimensionen. Beachten Sie, dass demografische und geografische Gesamtwerte nicht unbedingt den Gesamtwerten ohne Aufschlüsselung für ein Werbenetzwerk entsprechen und nicht auf einen Aufnahmefehler hindeuten.

## Reporting und Analyse

Nachdem Sie die Einrichtung und Aufnahme bezahlter Content Analytics-Medien abgeschlossen haben, können Sie mit der Berichterstellung und Analyse beginnen. In der folgenden Tabelle finden Sie einige Beispiele. Verwenden Sie, sofern verfügbar, die kanonisch gruppierten Dimensionen und wählen Sie Metriken aus der entsprechenden Berichterstellungsebene.

| Geschäftsfrage | Startebene | Zeilen und Aufschlüsselungen | Starten von Metriken | Wichtige Grenze |
| --- | --- | --- | --- | --- |
| Wie entwickeln sich meine Kampagnen und Anzeigen? | Anzeigenzusammenfassung | Kampagnenname, Anzeigengruppenname, Anzeigenname; optional Anzeigennetzwerk und Kontoname | Impressionen \| Anzeigenübersicht, Klicks \| Anzeigenübersicht, Ausgaben \| Anzeigenübersicht, Übereinstimmung mit CTR und CPC | Verwenden Sie eine Ebene für Versand-/Ausgabensummen; überprüfen Sie die Währung, bevor Sie Konten kombinieren |
| Welche Kreativ-Assets erhalten die stärkste Resonanz? | Asset-Zusammenfassung | Asset-Name (bezahlte Medien), Asset-Identität; optional Anzeigennetzwerk | Impressionen \| Asset-Zusammenfassung, Klicks \| Asset-Zusammenfassung, Clickthrough-Rate \| Asset-Zusammenfassung | Dies ist die vom Netzwerk gemeldete Asset-Leistung und kein Nachweis für eine spätere Konversion vor Ort |
| Welche Bildmerkmale sind mit der Leistung verbunden? | Asset-Zusammenfassung | Asset-Tags, Asset-Objekte, Asset-Personenkategorien, Asset-Szenen oder andere verfügbare Asset-Attribute | Asset-Zusammenfassungs-Impressionen, -Klicks und CTR | Attributextraktion muss verfügbar sein; Attributkategorien mit mehreren Werten können sich überschneiden |
| Welche Messaging-Merkmale sind mit gebührenpflichtiger Leistung verbunden? | Erlebnisplatzierung | Erlebnis-Keywords, Erlebnis-Töne, Erlebnis-Überzeugungsstrategien oder andere verfügbare Erlebnisattribute; optional Plattform und Platzierung | Impressions \| Erlebnisplatzierung, Klicks \| Erlebnisplatzierung, übereinstimmender CTR | Erfordert ausgefüllte Erlebnisattribute. Die Ergebnisse sind platzierungsspezifisch und beschreiben den Zusammenhang, nicht die kausalen Auswirkungen |
| Welche Platzierungen funktionieren am besten? | Erlebnisplatzierung | Erlebnisname, Plattform, Platzierung | Impressions \| Erlebnisplatzierung, Klicks \| Erlebnisplatzierung, übereinstimmender CTR | Platzierungsdefinitionen und verfügbare Werte variieren je nach Werbenetzwerk |
| Wie lassen sich Anzeigen/Assets/Erlebnisse in Meta und Google vergleichen? | Anzeigenzusammenfassung, Asset-Zusammenfassung oder Erlebnisplatzierung, die für die Frage ausgewählt wurden | Fügen Sie das Netzwerk mit der entsprechenden Kampagnen-, Asset- oder Erlebnisdimension hinzu | Gleiche Ebene und Metrikdefinition für beide Netzwerke | Nur Felder vergleichen, die von beiden Netzwerken ausgefüllt werden. Google füllt nicht die drei demografischen/geografischen Zusammenfassungen in diesem Modell. |

Diese Berichte können Zuordnungen zwischen kreativen Attributen und Leistung aufdecken, aber nicht beweisen, dass ein Attribut ein Ergebnis verursacht hat.

Vermeiden Sie inkompatible Kombinationen: Asset-Name (bezahlte Medien) mit Anzeigenzusammenfassungsmetriken ist kein Ersatz für einen Asset-Bericht. Verwenden Sie Asset-Zusammenfassungsmetriken für die Asset-Analyse und Ad-Geography-Metriken für die Regionsanalyse. Leere oder Null-Zellen aus einer inkompatiblen Paarung sollten nicht als Beweis für fehlende Aktivität interpretiert werden.

### Beispiele

Im Folgenden finden Sie Beispiele für die Berichterstellung und Analyse der Paid-Media-Leistung und für die Kombination von Erlebnis- und Asset-Daten aus Content Analytics mit Paid-Media-Daten.

#### Anzeigenkampagnenleistung

Sie möchten einen Bericht über die Kampagnenleistung auf Anzeigenebene erstellen. Verwenden Sie in Analysis Workspace den Kampagnennamen als Dimension (Zeilen) und verwenden Sie die Metriken wie in der folgenden Tabelle beschrieben. Jede Metrik hat dasselbe Komponenten-Suffix.

| Metrik | Berichterstellungsebene |
| --- | --- |
| Impressionen | Anzeigenzusammenfassung |
| Klicks | Anzeigenzusammenfassung |
| Ausgaben | Anzeigenzusammenfassung |
| Clickthrough-Rate | Anzeigenzusammenfassung |
| Kosten pro Klick | Anzeigenzusammenfassung |

Optional können Sie den Kampagnennamen nach Anzeigenamen aufschlüsseln, aber behalten Sie alle fünf Spalten auf der Ebene der Anzeigenzusammenfassung bei.

Um einzelne Assets zu untersuchen, verwenden Sie eine separate Tabelle mit dem Asset-Namen (bezahlte Medien) und den entsprechenden Spalten mit der Asset-Zusammenfassung. Addieren Sie nicht die Summen der beiden Tabellen.

#### Identifizieren von Anzeigen mit der besten Leistung

Sie möchten wissen, wo Ihre Meta-Anzeigen am besten abschneiden?

Verwenden Sie zur Untersuchung zusätzliche Aufschlüsselungen für Geografie und Demografie. Verwenden Sie den Kampagnennamen oder Anzeigenamen als Dimension und verwenden Sie die Metriken wie in der folgenden Tabelle beschrieben. Jede Metrik hat dasselbe Komponenten-Suffix.

| Metrik | Berichterstellungsebene |
| --- | --- |
| Impressionen | Geografie hinzufügen |
| Klicks | Geografie hinzufügen |
| Ausgaben | Geografie hinzufügen |
| Clickthrough-Rate | Geografie hinzufügen |
| Kosten pro Klick | Geografie hinzufügen |


#### Paid-Media-Daten mit Erlebnisereignisdaten verbinden

Verbinden Sie Paid Media Performance mit Verhaltensdaten auf der Site, um zu verstehen, wie Kampagnen und Anzeigen mit Website-Interaktion, Konversionen und Umsatz verbunden sind. Vergleichen Sie beispielsweise Klicks auf das Werbenetzwerk und Ausgaben mit Bestellungen, die Besuchen aus derselben Kampagne zugeordnet wurden.

Schließen Sie zum Konfigurieren dieser Berichte die Paid-Media-Zusammenfassungsdatensätze und Ihren Vor-Ort-Ereignisdatensatz in dieselbe Customer Journey Analytics-Verbindung ein. Erfassen Sie stabile Kampagnen-, Anzeigen- oder unterstützte Asset-Kennungen aus Landingpage-URL-Parametern oder vorhandenen Ereignisfeldern. Verwenden Sie nach Bedarf abgeleitete Felder, um diese Werte zu analysieren und den entsprechenden Paid-Media-IDs zuzuordnen, wobei der erforderliche Netzwerk- und Kontenkontext beibehalten wird. Bezeichner als Zeichenfolgen beibehalten. Um die übereinstimmenden Ereignis- und Zusammenfassungsdimensionen zu verknüpfen, konfigurieren Sie eine Zusammenfassungsdatengruppe in der Datenansicht. Durch die Aktivierung des Kanals für bezahlte Medien wird dieses implementierungsspezifische URL-Tracking und -Mapping nicht automatisch konfiguriert.


| Tracking-Option | Zu beachten |
|---|---|
| Meta Ads | Konfigurieren Sie Ziel-URL-Parameter mit dynamischen Kennungen wie `campaign.id`, `adset.id` und `ad.id`, sofern unterstützt. Erfassen Sie die aufgelösten Werte auf Ihrer Website. Durch Aktivierung des Connectors werden diese Parameter nicht automatisch zu Ihren Werbe-URLs hinzugefügt. |
| Google Ads | |
| Einzelne Assets | Für das Reporting auf Asset-Ebene zu nachgelagerten Ergebnissen ist eine erfasste Kennung erforderlich, die dem spezifischen Asset zugeordnet wird, das mit dem Klick verbunden ist. Ein benutzerdefinierter URL-Parameter kann dies unterstützen, wenn das Anzeigenformat ein Asset-spezifisches Tracking zulässt. Eine Anzeigenkennung allein kann nicht mehrere Assets innerhalb einer Anzeige unterscheiden, und ein statischer Asset-Parameter, der auf eine gesamte Multi-Asset-Anzeige angewendet wird, identifiziert nicht, welches Asset mit dem Klick verknüpft war. |

Verwenden Sie in Analysis Workspace **[!UICONTROL Anzeigenzusammenfassungs]**-Metriken für Kampagnen- oder Anzeigenvergleiche und **[!UICONTROL Asset-Zusammenfassung]**-Metriken für unterstützte Asset-Vergleiche. Wenden Sie ein Attributionsmodell und ein Lookback-Fenster auf die Konversionsmetriken auf der Site an, die Ihre Berichtsfrage widerspiegeln.

Beachten Sie Folgendes:

* Bezahlte Mediendaten sind aggregierte Zusammenfassungsdaten ohne Personen-ID. Das Verhalten auf der Site besteht aus Ereignisdaten.
* Das Gruppieren übereinstimmender Dimensionen unterstützt Berichte über diese Quellen hinweg, stimmt jedoch nicht mit individuellen Anzeigennetzwerkkonversionen auf Website-Konversionen überein oder führt Stitching auf Personenebene durch.
* Der Vergleich zeigt einen Zusammenhang, keinen kausalen Anstieg.
* Die Ergebnisse können aufgrund von Konversionsdefinitionen, Attributionsfenstern, View-Through- oder modellierten Konversionen, Einverständnis und Berichtsdaten oder Zeitzonen unterschiedlich sein.
* Validieren der Quelle von Besuchen mit Kampagnen-Tags, wenn Tracking-Parameter kanalübergreifend wiederverwendet werden.


#### Kampagnenleistung mit Bestellungen vor Ort vergleichen

Eine Landingpage-URL kann mehrere Tracking-Parameter enthalten. In diesem Beispiel wird die Kampagnen-ID in `utm_id` verwendet, um die Kampagnenausgaben mit den Bestellungen auf der Website zu vergleichen.

https://www.example.com/offer?utm_source=facebook&utm_medium=paid_social&utm_campaign=autumn_offer&utm_id=120218706543980215

Der für diesen Vergleich verwendete Parameter: `utm_id=120218706543980215`. Die anderen Parameter beschreiben die Quelle, das Medium und die Kampagnentitel, werden jedoch nicht als übereinstimmendes Feld verwendet, das in diesem Beispiel verwendet wird.

Wenn die URL in Website-Ereignisdaten erfasst wird und sowohl der Website-Ereignisdatensatz als auch die Paid-Media-Datensätze Teil derselben Customer Journey Analytics-Verbindung sind:

1. Identifizieren Sie die Kampagne. Verwenden Sie ein abgeleitetes Feld, um `utm_id` aus der URL zu lesen und den Wert der entsprechenden Kampagnenkennung in den Paid-Media-Daten zuzuordnen.
1. Gruppieren Sie die übereinstimmenden Dimensionen. Fügen Sie in der Datenansicht die Dimension Website-Kampagne zur Dimension `Summary Data Group` der bezahlten Kampagne hinzu, wobei alle vorhandenen Elemente erhalten bleiben.
1. Ausgaben und Bestellungen vergleichen. Verwenden Sie in Analysis Workspace die Dimension Gruppierte Kampagne als Zeilen einer Freiformtabelle. `Ad Summary` Ausgaben und Website `Orders` als Spalten hinzufügen. Attributionsmodell und Lookback-Fenster für `Orders` festlegen.


Die Freiformtabelle zeigt die Ausgaben für Werbung und Netzwerke zusammen mit den Bestellungen der Website an, die jeder Kampagne zugeordnet wurden. Zwei Kampagnen mit ähnlichen Werbeausgaben weisen eine unterschiedliche Anzahl von nachgelagerten Website-Aktionen auf. Verwenden Sie diesen Vergleich, um Kampagnen und Landingpage-Erlebnisse für weitere Untersuchungen oder Tests zu identifizieren, anstatt die Leistung nur anhand von Werbemetriken zu bewerten.

Im Beispiel wird eine Kampagnen-ID verwendet, aber derselbe Ansatz kann Anzeigengruppen-, Anzeigen- oder Asset-Kennungen verwenden, wenn übereinstimmende Werte erfasst werden können. Mit Content Analytics-Attributen wie **[!UICONTROL Asset-Vordergrundfarben]** können Sie kreative Eigenschaften mit der Paid-Media-Leistung vergleichen. Wenn Asset-spezifische Tracking- und übereinstimmende Attributdimensionen für beide Quellen konfiguriert sind, können Sie diesen Vergleich auf zugewiesene Website-Bestellungen erweitern und die Ergebnisse für kreative Tests verwenden.

#### Kombinieren der Asset-Leistung mit Web-Daten

Wenn Sie Berichte und Analysen zur Asset-Leistung in Bezug auf Ihre Paid-Media-Investitionen erstellen möchten, sollten Sie einen bestimmten Asset-UTM-Parameter in Ihrer Paid-Media-Konfiguration für das Werbenetzwerk hinzufügen. Fügen Sie beispielsweise neben dynamischen Standardparametern wie s`ite_source_name`, `campaign.id`, `adset.id` oder `placement` statische benutzerdefinierte Parameter wie `aca_asset_id=999999` hinzu.

Dieser benutzerdefinierte Parameter wird zur Landingpage-URL hinzugefügt. Beispiel: https://www.example.com/home.html?utm_content=120241705099850539%2Caca_asset_id%3D9999999%2Caca_placement%3DFacebook_Desktop_Feed&amp;aca_id_2=8888888&amp;utm_medium=paid&amp;utm_source=fb&amp;utm_id=120241705099830539&amp;utm_term=120241705099840539&amp;utm_campaign=120241705099830539

Sie haben jetzt eine Beziehung zwischen einem Asset auf einer Seite und Ihren Paid-Media-Daten. Verwenden Sie diese Beziehung in Analysis Workspace, um zu sehen, wie Content Analytics-Asset-Metadaten (z. B. **[!UICONTROL Asset-Vordergrundfarben]**) zum Erfolg der Paid-Media-Kampagne beitragen.
