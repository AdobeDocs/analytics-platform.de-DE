---
title: Anwenden von Datenumwandlungen für Daten-Feeds
description: Erfahren Sie mehr über die verschiedenen Möglichkeiten, Daten-Feed-Daten mithilfe von Komponenteneinstellungen, abgeleiteten Feldern oder SQL umzuwandeln.
hide: true
feature: Components
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 6db3ace5744a4277477c2a712c12fdd9a5f57c82
workflow-type: tm+mt
source-wordcount: '1689'
ht-degree: 5%
---
# Anwenden von Datenumwandlungen für Daten-Feeds

{{release-limited-testing}}

Sie können Ihre Daten-Feed-Daten mit einer der folgenden Methoden umwandeln:

* [Einstellungen der Datenansichtskomponente](/help/data-views/component-settings/overview.md)

* [Abgeleitete Felder](/help/data-views/derived-fields/derived-fields.md)

* SQL

Jede Methode hat Vor- und Nachteile. In den folgenden Abschnitten werden die Kompromisse sowohl allgemein als auch für bestimmte Umwandlungen verglichen.

## Datenumwandlungsmethoden allgemein vergleichen

In der folgenden Tabelle werden die Vor- und Nachteile jeder Methode im Allgemeinen verglichen.

| Methode | Vorteile | Nachteile |
| --- | --- | --- |
| **Einstellungen der Komponente** | <ul><li>Wird zum Zeitpunkt der Berichterstellung angewendet, bevor Ihr Daten-Feed bereitgestellt wird.</li><li>Dieselbe Logik gilt konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe.</li><li>Verbraucht keines der eingeschränkten abgeleiteten Felder Ihres Kontos.</li><li>Die Anzahl der Komponenteneinstellungen, die Sie verwenden können, ist unbegrenzt.</li><li>Zusätzlicher Verarbeitungsaufwand, der sich auf die Leistung der Daten-Feed-Bereitstellung auswirken kann</li></ul> | <ul><li>Nur für den spezifischen Satz von Einstellungen verfügbar, den jede Komponente unterstützt. Nicht so flexibel wie das Erstellen benutzerdefinierter Logik mit einem abgeleiteten Feld.</li></ul> |
| **Abgeleitete Felder** | <ul><li>Wird zum Zeitpunkt der Berichterstellung angewendet, bevor Ihr Daten-Feed bereitgestellt wird.</li><li>Dieselbe Logik gilt konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe.</li><li>Unterstützt eine flexiblere, benutzerdefinierte Logik als jede einzelne Komponenteneinstellung, z. B. verkettete bedingte Regeln.</li><li>Einige Umwandlungen, insbesondere solche, die von einer Bereichseinstellung abhängen oder eine URL analysieren, sind in SQL schwer zu replizieren.</li><li>Zusätzlicher Verarbeitungsaufwand, der sich auf die Leistung der Daten-Feed-Bereitstellung auswirken kann</li></ul> | <ul><li>Zusätzlicher Verarbeitungsaufwand, der sich auf die Leistung der Daten-Feed-Bereitstellung auswirken kann.<!--Under a future usage-based pricing model, this could also add cost.--></li><li>Verwendet eines der eingeschränkten abgeleiteten Felder Ihres Kontos. Wenn eine Komponenteneinstellung dieselbe Transformation durchführen kann, verwenden Sie stattdessen diese.</li></ul> |
| **SQL** | <ul><li>Nicht beschränkt durch die Funktions- und Operatorbeschränkungen, die für abgeleitete Felder gelten.</li><li>Hat keine Auswirkungen auf die Leistung der Daten-Feed-Bereitstellung.</li></ul> | <ul><li>Wird angewendet, nachdem Ihr Daten-Feed bereits bereitgestellt wurde.</li><li>Logik gilt nicht in Analysis Workspace, daher müssen Sie sie dort separat duplizieren.</li><li>Einige Umwandlungen sind schwierig oder nicht praktikabel zu replizieren, insbesondere diejenigen, die von einer Bereichseinstellung abhängen, eine URL analysieren oder einen Wert deduplizieren oder über einen Bereich hinweg beibehalten.</li></ul> |

{style="table-layout:auto"}

## Vergleichen von Datenumwandlungsmethoden nach Umwandlungstyp

In der folgenden Tabelle sind spezifische Datenumwandlungen aufgeführt, die zeigen, welche Methode (oder Methoden) jede durchführen kann, wie schwierig es wäre, in SQL zu replizieren, und welche Methode empfohlen wird. <!--A few transformations are still being confirmed with the engineering team and are marked as open questions — don't treat those as confirmed to affect data feed output until that's resolved.-->

| Umwandlung | Komponenteneinstellung (in CJA) | Abgeleitetes Feld (in CJA) | Empfohlene Methode (in CJA) | Schwierigkeiten bei SQL | Zu beachten |
| --- | --- | --- | --- | --- | --- |
| **Bedingte Logik anwenden oder Werte nach Kriterien filtern** | [Werte einschließen/ausschließen](/help/data-views/component-settings/include-exclude-values.md) | [Fall wenn](/help/data-views/derived-fields/derived-fields.md#casewhen) | Komponenteneinstellung<p>Empfohlen, da keines Ihrer eingeschränkten abgeleiteten Felder verbraucht wird.</p> | Einfach für Saiten<p>Mittel bis schwierig für Metriken (erfordert eine `CASE`-Anweisung kombiniert mit einer `COUNT`)</p> | |
| **Attributionsgutschrift für ein Erfolgsereignis** | [Attribution](/help/data-views/component-settings/attribution.md) | Nicht verfügbar | Komponenteneinstellung | Nicht zutreffend | Gilt nur für Dimensionen in Daten-Feeds. Bei Metriken gibt es kein Daten-Feed-Verhalten, das repliziert werden kann. |
| **Numerische Werte in Bereiche aufteilen** | [Wert-Bucketing](/help/data-views/component-settings/value-bucketing.md) | Manueller [Fall wenn](/help/data-views/derived-fields/derived-fields.md#casewhen) | Komponenteneinstellung<p>Empfohlen für die Benutzerfreundlichkeit und den Umstand, dass es keines Ihrer eingeschränkten abgeleiteten Felder verbraucht.</p> | diffizil | Die Komplexität steigt von Komponenteneinstellung (am einfachsten) auf abgeleitetes Feld (moderat, unter Verwendung eines manuellen Anwendungsfalls) auf SQL (am komplexesten). |
| **Werte mithilfe einer Zuordnung im Lookup-Stil klassifizieren** | Nicht verfügbar | [Klassifizieren](/help/data-views/derived-fields/derived-fields.md#classify) | Abgeleitetes Feld <p>Empfohlen, da dieselbe Logik konsistent sowohl in Analysis Workspace als auch in Ihrer Daten-Feed-Ausgabe gilt.</p> | Einfach/Mittel | |
| **Feldwerte mit einem Trennzeichen kombinieren** | Nicht verfügbar | [Verketten](/help/data-views/derived-fields/derived-fields.md#concatenate) | Abgeleitetes Feld<p>Empfohlen, da dieselbe Logik konsistent sowohl in Analysis Workspace als auch in Ihrer Daten-Feed-Ausgabe gilt.</p> | Einfach/Mittel | Spiegelt die Funktionalität zum Hinzufügen mehrerer Dimensionsspalten zu einer Freiformtabelle wider, die auf den vollständigen Tabellenexport beschränkt ist. Ein abgeleitetes Feld stellt eine ähnliche Ausgabe in einem Daten-Feed zur Verfügung. |
| **Datentyp eines Felds konvertieren** | Nicht verfügbar | [Typecast](/help/data-views/derived-fields/derived-fields.md#typecast) | Abgeleitete Felder<p>Empfohlen, da dieselbe Logik konsistent sowohl in Analysis Workspace als auch in Ihrer Daten-Feed-Ausgabe gilt.</p> | Einfach/Mittel | |
| **Metrikvorfälle zählen (Werte vs. Instanzen)** | [Verhalten](/help/data-views/component-settings/behavior.md) | Benutzerdefinierte mathematische Problemumgehung | Komponenteneinstellung<p>Empfohlen, weil:</p><ul><li>Dieselbe Logik gilt konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe (mit SQL nicht möglich)</li><li>Es verbraucht keines Ihrer eingeschränkten abgeleiteten Felder.</li></ul> | Einfach/Mittel | |
| **Wert innerhalb eines Bereichs deduplizieren** | [Deduplizierung der Metrik](/help/data-views/component-settings/metric-deduplication.md) | [Deduplizieren](/help/data-views/derived-fields/derived-fields.md#dedup) | Komponenteneinstellung<p>Empfohlen, da keines Ihrer eingeschränkten abgeleiteten Felder verbraucht wird.</p> | diffizil | Hängt von einer Bereichseinstellung ab. Siehe [Auswirkungen der Bereichseinstellungen auf Daten-Feeds](#scope-settings). |
| **Die Tiefe eines Felds innerhalb einer Sitzung ermitteln** | Nicht verfügbar | [Tiefe](/help/data-views/derived-fields/derived-fields.md#depth) | Abgeleitetes Feld<p>Empfohlen für Benutzerfreundlichkeit und da dieselbe Logik konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe gilt.</p> | diffizil | <!-- Open question as of 2026-09-09: does the Depth counter carry over across an hourly/daily feed boundary using lookback-window context, or does it restart? Pending confirmation from engineering (Ron Fulkerson / Nate Purser). How the counter behaves when a session spans a feed-delivery boundary is still being confirmed with engineering. --> <p>Hängt von einer Bereichseinstellung ab (verwendet eine Sitzung als Bereich und kann nicht konfiguriert werden). Siehe [Auswirkungen der Bereichseinstellungen auf Daten-Feeds](#scope-settings).</p> |
| **Literalwert suchen und ersetzen** | Nicht verfügbar | [Suchen und Ersetzen](/help/data-views/derived-fields/derived-fields.md#find-and-replace) | Abgeleitetes Feld<p>Empfohlen für Benutzerfreundlichkeit und da dieselbe Logik konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe gilt.</p> | Einfach/Mittel | |
| **Wert für Anzeige formatieren** | [Format](/help/data-views/component-settings/format.md) | Nicht verfügbar | Komponenteneinstellung<p>Empfohlen für Benutzerfreundlichkeit und da dieselbe Logik konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe gilt.</p> | diffizil | <!-- Date-time formatting isn't yet reflected in data feed output — feeds currently show the standard timestamp regardless of this setting, though Adobe plans to support this for general availability. Whether numeric formats (decimal, currency, percent) on metrics affect data feed output is still being confirmed with the team.--> |
| **Gruppendimensionen aus Zusammenfassungsdatensätzen** | Nicht zutreffend | Nicht zutreffend | Nicht zutreffend | Nicht zutreffend | Zusammenfassungsdatengruppen gelten nur für Zusammenfassungsdatensätze, die nicht mit Daten-Feeds verwendet werden. Diese Umwandlung gilt nicht für die Ausgabe von Daten-Feeds. |
| **Leeres Feld („kein Wert„) verarbeiten** | [Keine Wertoptionen](/help/data-views/component-settings/no-value-options.md)<br/>Die Option [!UICONTROL **„Kein Wert“ als Wert behandeln**] gilt für Daten-Feeds, während die Optionen [!UICONTROL **Standardmäßig „Kein Wert“ anzeigen**] und [!UICONTROL **Standardmäßig „Kein Wert“ anzeigen**] nicht für Daten-Feeds gelten. | Nicht verfügbar | Komponenteneinstellung | Nicht möglich | Alle „Keine Werte“ werden in der endgültigen Daten-Feed-Ausgabe als NULL zurückgegeben statt als Zeichenfolge „Kein Wert“. |
| **Wert aus einem Lookup-Datensatz nachschlagen** | Nicht verfügbar | [Suche](/help/data-views/derived-fields/derived-fields.md#lookup) | Abgeleitetes Feld<p>Empfohlen für Benutzerfreundlichkeit und da dieselbe Logik konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe gilt.</p> | Einfach/Mittel<p>Eine Lookup-Tabelle muss bereits vorhanden sein.</p> | |
| **Zeichenfolge in Kleinbuchstaben** | [Verhalten](/help/data-views/component-settings/behavior.md) | [Kleinbuchstaben](/help/data-views/derived-fields/derived-fields.md#lowercase) | Komponenteneinstellung<p>Empfohlen, weil:</p><ul><li>Dieselbe Logik gilt konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe (mit SQL nicht möglich)</li><li>Es verbraucht keines Ihrer eingeschränkten abgeleiteten Felder.</li></ul> | Einfach/Mittel | |
| **Mehrere Felder zu einem zusammenführen** | Nicht verfügbar | [Felder zusammenführen](/help/data-views/derived-fields/derived-fields.md#merge) | Abgeleitetes Feld<p>Empfohlen für Benutzerfreundlichkeit und da dieselbe Logik konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe gilt.</p> | Einfach/Mittel | |
| **Eine URL in ihre Komponenten analysieren** | [Teilzeichenfolge](/help/data-views/component-settings/substring.md) (URL-Analysemethode) | [URL-Analyse](/help/data-views/derived-fields/derived-fields.md#urlparse) | Komponenteneinstellung<p>Empfohlen, da keines Ihrer eingeschränkten abgeleiteten Felder verbraucht wird.</p> | diffizil<p>Erfordert ein benutzerdefiniertes Zeichenfolgen-Parsing, um dieselben Komponenten zu extrahieren.</p> | <!-- Possible discrepancy: in the component settings meeting, Matt and Derek described all Substring methods, including URL parse, as roughly interchangeable across component setting, derived field, and SQL ("either one would work... maybe a preference"), which is a looser SQL-difficulty read than "Difficult." Flagged for Luke to reconcile; not changed without confirmation. --> |
| **Einfache Mathematik für numerische Felder durchführen** | Nicht verfügbar | [Mathematisch](/help/data-views/derived-fields/derived-fields.md#math) | Abgeleitetes Feld<p>Empfohlen für Benutzerfreundlichkeit und da dieselbe Logik konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe gilt.</p> | Einfach/Mittel | |
| **Dimensionswert über Ereignisse hinweg beibehalten** | [Persistenz](/help/data-views/component-settings/persistence.md) | Derzeit nicht verfügbar <!-- Derek: considering adding this to FDL and surfacing it in derived fields; not currently possible. --> | Komponenteneinstellung<p>Empfohlen für die Benutzerfreundlichkeit und den Umstand, dass es keines Ihrer eingeschränkten abgeleiteten Felder verbraucht.</p> | diffizil | Interagiert mit dem Verarbeitungsfenster auf die gleiche Weise wie die bereichsabhängigen abgeleiteten Feldfunktionen. Siehe [Verarbeitungsfenster verstehen](/help/components/exports/cja-data-feeds/create-feed.md#data-feed-processing-window). |
| **Wert durch regulären Ausdruck ersetzen** | [Teilzeichenfolge](/help/data-views/component-settings/substring.md) (Regex-Methode) | [Regex ersetzen](/help/data-views/derived-fields/derived-fields.md#regex-replace) | Komponenteneinstellung<p>Alle drei Ansätze führen zum gleichen Ergebnis, bevorzugen jedoch aus folgenden Gründen die Komponenteneinstellung:</p><ul><li>Dieselbe Logik gilt konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe (mit SQL nicht möglich)</li><li>Es verbraucht keines Ihrer eingeschränkten abgeleiteten Felder.</li></ul> | Einfach/Mittel | |
| **Nächsten oder vorherigen Wert in einer Sitzung auflösen** | Nicht verfügbar | [Nächste oder vorherige](/help/data-views/derived-fields/derived-fields.md#next-previous) | Abgeleitetes Feld<p>Empfohlen für Benutzerfreundlichkeit und da dieselbe Logik konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe gilt.</p> | diffizil | Hängt von einer Bereichseinstellung ab. Siehe [Auswirkungen der Bereichseinstellungen auf Daten-Feeds](#scope-settings). |
| **Gibt die Differenz zwischen zwei Daten zurück** | Nicht verfügbar | [Datumsmathematik](/help/data-views/derived-fields/derived-fields.md#datemath) | Abgeleitetes Feld<p>Empfohlen für Benutzerfreundlichkeit und da dieselbe Logik konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe gilt.</p> | diffizil | Hängt von einer Bereichseinstellung ab. Siehe [Auswirkungen der Bereichseinstellungen auf Daten-Feeds](#scope-settings). |
| **Metriken als Ereignis-, Profil- oder gesamtbasiert erfassen** | [Anwendungsbereich](/help/data-views/component-settings/scope.md) | Nicht verfügbar | | | <!--Not yet discussed with the team. Don't assume this affects data feed output until confirmed.--> |
| **Aufspaltung eines durch Trennzeichen getrennten Werts** | [Teilzeichenfolge](/help/data-views/component-settings/substring.md) (Trennzeichen oder Von der Left/Right-Methode) | [Aufspaltung](/help/data-views/derived-fields/derived-fields.md#split) | Komponenteneinstellung<p>Empfohlen, weil:</p><ul><li>Dieselbe Logik gilt konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe (mit SQL nicht möglich)</li><li>Es verbraucht keines Ihrer eingeschränkten abgeleiteten Felder.</li></ul> | Einfach/Mittel | |
| **Wert über einen Bereich hinweg zusammenfassen oder aggregieren** | Nicht verfügbar | [Zusammenfassen](/help/data-views/derived-fields/derived-fields.md#summarize) | Abgeleitetes Feld<p>Empfohlen für Benutzerfreundlichkeit und da dieselbe Logik konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe gilt.</p> | diffizil | Hängt von einer Bereichseinstellung ab. Siehe [Auswirkungen der Bereichseinstellungen auf Daten-Feeds](#scope-settings). |
| **Zeichen aus einer Zeichenfolge kürzen** | [Teilzeichenfolge](/help/data-views/component-settings/substring.md) (Trim-Methode) | [Zuschneiden](/help/data-views/derived-fields/derived-fields.md#trim) | Komponenteneinstellung<p>Empfohlen, weil:</p><ul><li>Dieselbe Logik gilt konsistent sowohl für Analysis Workspace als auch für Ihre Daten-Feed-Ausgabe (mit SQL nicht möglich)</li><li>Es verbraucht keines Ihrer eingeschränkten abgeleiteten Felder.</li></ul> | Einfach/Mittel | |

{style="table-layout:auto"}

### Auswirkungen der Bereichseinstellungen auf Daten-Feeds {#scope-settings}

Datumsmathematik, Deduplizierung, Nächstes oder vorheriges Datum und Zusammenfassen hängen von einer [!UICONTROL **Umfang**]-Einstellung für Ereignis, Sitzung oder Person ab (die verfügbaren Optionen variieren je nach Funktion). Die Tiefe hat kein konfigurierbares Feld für den Umfang, ist jedoch inhärent an die Sitzung gebunden, ähnlich der standardmäßigen Dimension „Ereignistiefe“. Jedes Feld mit einem Bereich schreibt denselben Wert in jede Zeile innerhalb dieses Bereichs. Dieser Wert hängt von den Daten im [Verarbeitungsfenster](/help/components/exports/cja-data-feeds/create-feed.md#data-feed-processing-window) ab.
<!-- Open question as of 2026-09-09: is the lookback date range boundary anchored to a fixed point (e.g., midnight), or does it float with the feed run time, and is this configurable? Pending confirmation from Ron Fulkerson. -->

Da das Verarbeitungsfenster bei jedem Daten-Feed-Versand nach vorne verschoben wird, kann dasselbe Feld bei einem späteren Versand einen anderen Wert zurückgeben, auch für Ereignisse, die bereits aufgetreten sind.

Das Risiko steigt mit der Größe des Umfangs: Der Umfang einer Person ist mit mehr Risiko verbunden als der Sitzungsumfang, da die Historie einer Person innerhalb eines Feed-Durchgangs keine natürliche Zeitgrenze hat.

## Abgeleitete Feldfunktionsvorlagen

[Mit Funktionsvorlagen für abgeleitete Felder](/help/data-views/derived-fields/derived-fields.md#templates) können Sie schnell ein abgeleitetes Feld für einen bestimmten Anwendungsfall erstellen, z. B. zum Erstellen von Marketing-Kanälen, zum Erkennen von Bots oder zum Extrahieren eines UTM-Parameters aus einer URL. Da eine Vorlage aus einer Kette vordefinierter Regeln erstellt wird, ist es fast immer vorzuziehen, dieselbe Logik in SQL von Grund auf neu zu verwenden, wie bei `Marketing Channel Template`.

Wenn eine Vorlage eine Funktion enthält, die von einer Bereichseinstellung abhängig ist, erbt die Vorlage die Bereichsvorsicht dieser Funktion. Siehe [Auswirkungen der Bereichseinstellungen auf Daten-Feeds](#scope-settings).
