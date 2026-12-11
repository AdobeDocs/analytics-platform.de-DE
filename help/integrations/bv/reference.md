---
title: Datensatzreferenz für eingehende Markensichtbarkeit-Integration
description: Erfahren Sie mehr über alle Details der Datensätze, die für die Integration von Markensichtbarkeit mit Customer Journey Analytics verwendet werden
feature: Experience Platform Integration
role: User
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
subfeature_v2:
  - id: d3fb138f-79e4-4a81-aedb-76dd93560085
    internal-label: Experience Platform integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: e3958dfbad19f5fdd78b2755817d21afad8f8e84
workflow-type: tm+mt
source-wordcount: '1894'
ht-degree: 2%
---

# Datensatzreferenz

[Adobe Brand Visibility](https://experienceleague.adobe.com/de/docs/brand-visibility/using/home){target="_blank"} ist eine generative KI-First-Anwendung für die Optimierung von generativen Modulen, die Marken dabei unterstützt, ihre Sichtbarkeit, Genauigkeit und ihren Einfluss in KI-gestützten Suchumgebungen zu verbessern. Markensichtbarkeit bietet Einblicke in das Markenpräsenz in KI-generierte Antworten, bietet präskriptive Inhaltsempfehlungen und automatisiert Optimierungskorrekturen.

KI ist zu einem primären Erkennungskanal geworden. Agenten für große Sprachmodelle (LLM) wie ChatGPT, Claude, Copilot und Perplexity crawlen Markeninhalte.

>[!PREREQUISITES]
>
>Sie benötigen ein kostenpflichtiges Markensichtbarkeit-Angebot. Anschließend [konfigurieren und aktivieren Sie](./configure.md) die Adobe Brand Visibility-Quelle in Ihrer Experience Platform-Sandbox.
>


>[!IMPORTANT]
>
>Im Rahmen dieser Integration findet in den Vereinigten Staaten eine zeitweilige Verarbeitung von Markensichtbarkeit-Daten statt. Die Daten werden letztendlich in der von Ihnen festgelegten Region gespeichert, wie in Ihrem Customer Journey Analytics-Vertrag konfiguriert.


## Über den Datensatz

Siehe [Übersicht](./bv.md) für weitere Informationen zu den Anwendungsfällen für die Integration von eingehenden und ausgehenden Daten von Markensichtbarkeit in Customer Journey Analytics.

Markensichtbarkeit liest Server-seitig CDN-Zugriffsprotokolle und extrahiert Datensätze, bei denen es sich bei der anfragenden Partei um einen Bot oder einen automatisierten Agenten handelt. Da die Daten von der CDN-Ebene stammen, erfasst Markensichtbarkeit Anfragen von Bots, die kein JavaScript-Tag auslösen. Standard-Web-Analyse-Tools übersehen diesen Traffic vollständig.

Der Datensatz verwendet die Feldergruppe **CDN-Anfragen - Zusammenfassung**. Jedes Feld befindet sich unter einem `cdn`-Objekt, daher haben die Feldnamen in den Tabellen unten die Form <code>cdn._name_</code>, beispielsweise `cdn.url` und `cdn.botType`.

Jeder Datensatz beschreibt eine Kombination aus Host, URL-Pfad, Bot-Typ, CDN-Provider, Status-Code, Referrer, weitergeleitetem Host und Zeit bis zum ersten Byte für eine Stunde. Wenn dieselbe Kombination mehrmals pro Stunde angezeigt wird, kombiniert Customer Journey Analytics diese Datensätze zu einer Zeile und erhöht die Anzahl der Anfragen. Verwenden Sie die Metrik **CDN-Anfragenanzahl**, um das Volumen zu messen. Zeilenanzahl nicht verwenden.

## Dimensionen

Die folgenden Dimensionen können als Komponenten in einer Datenansicht verwendet werden, sobald Sie eine Verbindung eingerichtet haben, die einen Markensichtbarkeit-Datensatz enthält. Die Spalte **Feld** zeigt das Quellfeld in der Feldergruppe „Zusammenfassung von CDN-Anfragen“ an.

| Dimension | Feld | Beschreibung |
|-----------|-------|-------------|
| CDN-URL | `cdn.url` | Die normalisierte vollständige URL für die Anfrage, die als Join-Schlüssel vorgesehen ist. Markensichtbarkeit kombiniert den Host und den angeforderten Pfad in einer einzigen URL und normalisiert sie so, dass sie mit dem vollständigen URL-Formular übereinstimmt, das Customer Journey Analytics für Web-Daten speichert. Verwenden Sie diese Dimension, um den Markensichtbarkeit-Lookup-Datensatz mit einem Ereignis-Datensatz zu verbinden, der ein entsprechendes vollständiges URL-Feld hat. Sie enthält den Host und den Pfad, aber nicht das Schema. |
| CDN-URL-Pfad | `cdn.path` | Der Pfad der Roh-URL und die vom Agenten angeforderte Abfragezeichenfolge, wie vom CDN bereitgestellt. Enthält weder das Schema noch den Host. Verwenden Sie diese Option, wenn Sie den exakten angeforderten Pfad anstelle des normalisierten Join-Schlüssels benötigen. |
| CDN-Host | `cdn.host` | Der Hostname, der die Anfrage erhalten hat, z. B. www.example.com. Dieser Host ist auch Teil des CDN-URL-Join-Schlüssels. Ein Datensatz kann mehrere Hosts enthalten, wenn eine Organisation mehrere Subdomains im selben CDN-Konto hat. |
| CDN-Bot-Typ | `cdn.botType` | Markensichtbarkeit-Klassifizierung des anfragenden Agenten. Die Werte umfassen klassische Such-Crawler, KI-Index-Crawler und KI-Live-Fetch-Agenten. Die vollständige Taxonomie finden Sie unten in den [Bot-Agent-Kategorien](#bot-agent-categories). |
| CDN-Benutzeragent | `cdn.userAgent` | Die unformatierte Benutzeragenten-Zeichenfolge aus dem CDN-Protokoll. Nützlich für die Unterscheidung von Untertypen innerhalb einer Bot-Klassifizierung oder für die Validierung der Klassifizierung, die durch Markensichtbarkeit zugewiesen wird. |
| CDN-HTTP-Status | `cdn.status` | Der HTTP-Antwort-Status-Code. Gibt an, ob der Bot den angeforderten Inhalt erhalten hat. Siehe [Status-Codes](#status-codes) unten für Interpretationsanleitungen, die speziell für KI-Traffic gelten. |
| CDN-Anbieter | `cdn.cdnProvider` | Welches CDN die Anfrage verarbeitet hat. Werte sind `akamai`, `byocdn-akamai`, `byocdn-fastly` und `byocdn-cloudfront`. Das Präfix `byocdn-` gibt den Protokollerfassungspfad an, nicht einen anderen CDN-Anbieter. Ein Datensatz kann mehrere Werte enthalten, wenn eine Organisation Hosts hinter verschiedenen CDN-Konfigurationen hat. |
| CDN-Referrer | `cdn.referer` | Der Wert der HTTP-Referer-Kopfzeile aus dem CDN-Protokoll. Oft leer für Bot-Traffic. Wenn vorhanden, kann es angeben, welches KI-Produkt oder welche Domain den Abruf ausgelöst hat. Beispiel: chat.openai.com. |
| CDN-Weiterleitungs-Host | `cdn.xForwardedHost` | Der Header-Wert für X-Forwarded-Host, falls vorhanden. Relevant, wenn die Anfrage vor dem Erreichen des Ursprungs über einen Reverse-Proxy oder eine CDN-Abschirmschicht weitergeleitet wurde. |
| CDN-Ereignisdatum | Abgeleitet vom Zeitstempel des Datensatzes | Der Datumsteil des stündlichen Batch-Zeitstempels für diesen Datensatz. |
| CDN-Ereignisstunde | Abgeleitet vom Zeitstempel des Datensatzes | Der Stundenteil des stündlichen Batch-Zeitstempels für diesen Datensatz. |

### Bot-Agentenkategorien

Die Dimension **CDN-Bot-Typ** organisiert Agenten in drei Kategorien. Jede Kategorie beantwortet eine andere analytische Frage.

**Classic Search-Crawler** indizieren Inhalte für herkömmliche Suchmaschinen. Verwenden Sie diese Kategorie, um zu messen, wie sichtbar Ihre Inhalte für traditionelle Suchmaschinen sind.

| Bot-Typwert | Anbieter | Beschreibung |
|---|---|---|
| `GoogleBot` | Google | Googles Hauptsuchindex-Crawler. Dient auch Google Discover und Google News. |
| `BingBot` | Microsoft | In: Bing’s Search Index Crawler. Außerdem wird der Web-Basisindex von Microsoft Copilot befüllt. |

**KI-Index-Crawler** crawlen Inhalte, um den Trainings-Corpus oder Suchindex eines KI-Produkts zu erstellen oder zu aktualisieren. Diese Crawler bereiten die Wissensdatenbank eines Modells vor und reagieren nicht auf eine Live-Benutzeranfrage. Wenn eine URL ein hohes Crawler-Volumen hat, halten KI-Anbieter diese Inhalte für indizierenswert. Wenn eine URL ein geringes Crawler-Volumen, aber ein hohes Live-Abrufvolumen aufweist, nutzt das Modell das zwischengespeicherte Wissen, anstatt neue Inhalte abzurufen.

| Bot-Typwert | Anbieter | Beschreibung |
|---|---|---|
| `GPTBot` | OpenAI | OpenAIs primäre Crawler für Modellschulungsdaten und Wissensdatenbankerstellung. |
| `OAI-SearchBot` | OpenAI | OpenAI-Crawler für das Websuchprodukt von ChatGPT. Anders als GPTBot. Dieser Agent erstellt den Echtzeit-Suchindex, nicht den Trainings-Corpus. |
| `ClaudeBot` | menschenliebend | Anthropics primäre Crawler für Modelltrainingsdaten. |
| `Claude-SearchBot` | menschenliebend | Crawler von Anthropic für Claudes Such- und Abrufindex. Unterscheidet sich von ClaudeBot. |
| `PerplexityBot` | Verwirrung | Index-Crawler der Ratlosigkeit. Perplexity verwendet diesen Agenten, um den Korpus für die Antworterstellung zu erstellen. |

**AI-Live-Abrufe** treten auf, wenn ein echter Benutzer eine Eingabeaufforderung an einen KI-Assistenten sendet und der Assistent die Seite live abruft, bevor er antwortet. Verwenden Sie diese Kategorie, um die direkte Benutzernachfrage zu messen, die über KI-Assistenten eingeht.

| Bot-Typwert | Anbieter | Beschreibung |
|---|---|---|
| `ChatGPT-User` | OpenAI | Ein Benutzer hat ChatGPT eine Frage gestellt. ChatGPT hat diese URL abgerufen, um sie zu lesen und ihre Antwort zu erhalten. |
| `ChatGPT Clients` | OpenAI | Die Mobile App ChatGPT (iOS und Android) führt einen Live-Abruf durch. Die Benutzeragenten-Zeichenfolge enthält die App-Version und das Gerät. |
| `Claude-User` | menschenliebend | Ein Benutzer oder eine Anwendung, der/die Claude live nutzt, hat diese URL abgerufen. Die user-agent-Zeichenfolge kann das spezifische Claude-Produkt identifizieren, z. B. Claude-Code. |
| `Perplexity-User` | Verwirrung | Ein Benutzer stellte „Perplexität“ eine Frage. Diese URL wurde von der Unübersichtlichkeit abgerufen, um ihre Antwort zu verfälschen. |
| `Google-NotebookLM` | Google | Ein Benutzer hat Google NotebookLM geöffnet und diese Domain bezogen. NotebookLM ruft jede erreichbare URL innerhalb einer Quell-Domain ab. |
| `Google-ai-mode` | Google | Die Funktion KI-Übersichten von Google Search hat diese URL abgerufen, um sie in ein von KI generiertes Antwortfeld in die Suchergebnisse aufzunehmen. |
| `Gemini-Deep-Research` | Google | Ein Benutzer führte eine Gemini Deep Research Session durch. Deep Research führt viele sequenzielle Abrufe aus mehreren Quellen durch, um einen Forschungsbericht zu erstellen. |
| `GoogleAgent-URLContext` | Google | Ein Benutzer gab eine URL für Gemini frei und stellte Fragen zu dieser Seite. Gemini hat die URL live abgerufen, um Fragen zu diesem spezifischen Inhalt zu beantworten. |
| `Amzn-User` | Amazon | Ein Amazon Alexa- oder Amazon AI-Agent hat diese URL live abgerufen. Wird normalerweise in Referenz- und Dokumentationsinhalten angezeigt. |
| `MistralAI-User` | Mistral | Ein Live-Abruf von einem Mistral-gestützten Produkt oder API-Verbraucher. |

Wenn das Markensichtbarkeit einen Benutzeragenten nicht mit einem erkannten Muster abgleichen kann, wird der Wert `Unknown` zugewiesen. Sie können die Dimension **CDN-Benutzeragent** verwenden, um zu ermitteln, welcher Agent diese Anfragen gestellt hat.

### Status-Codes

HTTP-Status-Codes in diesem Datensatz geben an, ob der KI-Agent den angeforderten Inhalt erhalten hat.

| Status | Name | Interpretation |
|--------|------|----------------|
| 200 | OK | Der Bot erhielt die vollständige Antwort. Der Inhalt war für die KI verfügbar. |
| 304 | Nicht geändert | Der Bot hat bestätigt, dass sich der Inhalt nicht geändert hat und seine zwischengespeicherte Version verwendet. Der Inhalt war verfügbar. |
| 301 | Dauerhaft verschoben | Der Bot wurde an eine neue URL umgeleitet. Jede Umleitung fügt eine zusätzliche Hin- und Rückfahrt hinzu. Ein hohes 301-Volumen bei häufig crawlen URLs bedeutet, dass die Umleitung auf CDN-Ebene aufgelöst werden sollte. |
| 302 | gefunden (temporäre Umleitung) | Latenzstrafe wie 301. Im Gegensatz zu 301 signalisiert es keine dauerhafte Verschiebung, sodass Bots weiterhin die ursprüngliche URL erreichen. |
| 403 | Verboten | Das CDN oder der Ursprung hat den Bot blockiert. Dies kann absichtlich sein, z. B. durch robots.txt-Regeln oder WAF-Richtlinien, oder unbeabsichtigt, z. B. durch zu weit gefasste Ratenbeschränkungen. Wenn KI-Abrufe blockiert werden, kann dieser Inhalt nicht in KI-Antworten angezeigt werden. |
| 404 | Nicht gefunden | URL existiert nicht. Ein hohes Volumen von 404 bei KI-Agententypen deutet darauf hin, dass der Index der KI veraltete URLs enthält. Verwenden Sie den 410-Status, um den Crawler mitzuteilen, eine URL dauerhaft aus ihrem Index zu entfernen. |
| 429 | Zu viele Anfragen | Der Bot wurde durch die CDN-Rate eingeschränkt. Anhaltende 429-Fehler bei Live-Fetch-Agententypen bedeuten, dass Benutzende, die KI-Assistenten Fragen zu Ihren Inhalten stellen, unvollständige oder fehlende Antworten erhalten. |
| 504 | Gateway-Zeitüberschreitung | Das CDN hörte auf, auf eine Antwort des Ursprungs zu warten. Der Inhalt hat die KI nicht erreicht. Wenn für eine Seite eine Zeitüberschreitung auftritt, kann die KI nicht auf ihren Inhalt zugreifen und ihn nicht in eine Antwort einschließen. Ein hohes 504-Volumen bei Live-Fetch-Agententypen ist ein Risiko für die direkte KI-Sichtbarkeit. |

## Metrik

Die folgenden Metriken können als Komponenten in einer Datenansicht verwendet werden, sobald Sie eine Verbindung eingerichtet haben, die einen Markensichtbarkeit-Datensatz enthält. Die Spalte **Feld** zeigt das Quellfeld in der Feldergruppe „Zusammenfassung von CDN-Anfragen“ an.

| Metrik | Feld | Beschreibung |
|--------|-------|-------------|
| CDN-Anfragenanzahl | `cdn.requests` | Die Gesamtzahl der CDN-Anfragen, zusammengefasst aus dem Anfragefeld über alle Zeilen hinweg. Verwenden Sie diese Metrik immer, um das Volumen zu messen. Zeilenanzahl nicht verwenden. |
| CDN-Fehleranzahl | `cdn.status`, `cdn.requests` | Die Anzahl der Anfragen, die einen HTTP-Status-Code 4xx oder 5xx zurückgegeben haben. |
| CDN-Fehlerrate | Abgeleitet von CDN-Fehleranzahl | Die Fehleranzahl als Prozentsatz der gesamten Anfragen. |
| Durchschn. CDN-Zeit bis zum ersten Byte | `cdn.timeToFirstByte` | Die durchschnittliche Zeit in Millisekunden ab dem Zeitpunkt, zu dem das CDN eine Anfrage empfangen hat, bis zum ersten Byte der Antwort. CDN-zwischengespeicherte Antworten dauern in der Regel weniger als 50 ms. Die von der Quelle gesendeten Antworten betragen normalerweise 300 ms bis 700 ms. KI-Live-Fetch-Agenten weisen häufig deutlich höhere Werte auf, die mit einer Zeitüberschreitung oder sehr langsamen Ursprungsreaktionen korrespondieren. Hohe Durchschnittswerte für Live-Fetch-Agententypen sind es wert, als Risiko für die KI-Sichtbarkeit untersucht zu werden. |

## Grenzen

Dieser Datensatz erfasst nur Traffic von Bots aus CDN-Zugriffsprotokollen. Sie enthält nicht Folgendes:

* **Benutzersitzungen, Konversionen oder Interaktionsdaten.** Ein Benutzer, der auf eine KI-Antwort klickt, führt die JavaScript auf Ihrer Seite aus, sodass der Besuch in Ihren vorhandenen Web-Daten erfolgt und nicht in diesem Datensatz. Sie können beide Datensätze in Customer Journey Analytics importieren und sie für dieselbe URL und denselben Host vergleichen.
* **Personenkennung wie ECID.** Aus diesem Datensatz kann kein Join auf Personenebene durchgeführt werden. Der Join wird auf URL- und Host-Ebene ausgeführt.
* **Granularität bei Subsekundenzeit.** Der Zeitstempel ist stündlich. Sie können den Traffic nicht innerhalb einer Stunde in Minuten oder Sekunden unterteilen.
* **Seiteninhalt oder gerenderte HTML.** Dieser Datensatz zeichnet die Tatsache des Abrufs und dessen Ergebnis auf, nicht das, was die KI von der Seite gelesen hat.
* **Konversionsdaten.** Dieser Datensatz sagt Ihnen nicht, ob eine KI-Antwort eine Person veranlasst hat, Ihre Site zu besuchen oder zu konvertieren. Es enthält aggregierte CDN-Zusammenfassungsdaten, keine personenbasierten Ereignisdaten, sodass keine Anfrage mit einer einzelnen Person oder Sitzung verknüpft wird.
