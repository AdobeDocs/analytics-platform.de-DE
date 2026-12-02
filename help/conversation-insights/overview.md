---
title: Konversation - Einblicke - Übersicht
description: Erfahren Sie mehr über den Wert und die Terminologie von Conversation Insights und lernen Sie, wie Conversation Insights funktioniert.
solution: Customer Journey Analytics
feature: AI Tools
role: Admin, User
autotag-review: '2026-10-02T07:02:10.598Z'
TQID: 'https://experienceleague.adobe.com/5PahkoK4v7-PemV3onXn-CWL66hqVGuNauDBDlAeoeo'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ae3aff40-b2f6-4df1-8c01-0b0720d1510f
    internal-label: AI Tools
  - id: d7a261eb-f9ac-4dd6-bd60-1637efcd3d36
    internal-label: Conversation Insights (CJA)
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
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: b8df7948f34976921078790fe74b57bf4489173b
workflow-type: tm+mt
source-wordcount: '1179'
ht-degree: 1%
---
# Konversationserkenntnisse

{{release-limited-testing}}

Mit Conversation Insights können Sie Konversationen aus den Agentenerlebnissen analysieren, die Sie Ihren Kunden anbieten. Diese Agentenerlebnisse können auf großen Sprachmodellen (LLM) oder auf menschlichen Konversationen basieren. Beispielsweise ein Chatbot, der mit einem Kunden oder einem Callcenter interagiert.

Conversation Insights analysiert die Konversationen in großem Maßstab und bietet Kontext für diese Konversationen innerhalb der vollständigen Kunden-Journey. Mithilfe von Conversation Insights sind Sie in der Lage, die Auswirkungen von Agenten auf tatsächliche Benutzerergebnisse zu verstehen.

Conversation Insights behandelt Probleme, die auftreten können. z. B.:

* Sie haben keine insight darüber, was passiert, wenn Kunden mit Agenten (LLM oder Menschen) im Kontext des Journey interagieren.
* Sie sind nicht in der Lage, Folgendes zu verstehen:
  * Was Agenten Kunden in großem Maßstab erzählen.
  * Interaktion von Kunden mit Agenten in großem Maßstab.
  * Wie wirken sich diese Interaktionen insgesamt auf KPIs aus?
* Sie erstellen agentische Erlebnisse, um sich ändernden Benutzerpräferenzen Rechnung zu tragen.

Mit Conversation Insights können Sie Folgendes verstehen:

* Was Agenten den Benutzern mitteilen.
* Was Benutzende von Agenten anfragen.
* Auswirkungen der Konversationen auf Ihre KPIs.

Sie können feststellen, wie Ihre Agenten die Richtlinien einhalten, wie genau die Agenten die Markenrichtlinien einhalten und ob die Ergebnisse die Kosten für die Ausführung von Agenten rechtfertigen.

>[!IMPORTANT]
>
>Sie sind dafür verantwortlich, sicherzustellen, dass die Konversationsdaten, die Sie Adobe zur Verfügung stellen, Ihren geltenden Datenschutz- und Datenschutzverpflichtungen entsprechen, einschließlich der Entfernung oder anderweitigen Adressierung von personenbezogenen Daten (PII), sofern erforderlich. Adobe scannt Konversationsdaten nicht auf personenbezogene Daten oder andere vertrauliche Informationen und bereinigt, redigiert oder entfernt diese Informationen nicht automatisch aus den von Ihnen bereitgestellten Daten.



## Konzepte

Auf einer hohen Ebene in Conversation Insights ist eine [Konversation](#conversation) eine Sequenz von korrelierten [Wendungen](#turn). Jeder Zug kann unabhängig [Eingabeaufforderungen](#prompt), [Antworten](#response) und [Rückmeldungen](#feedback) senden. [Signale](#signal) sind strukturierte Beobachtungen, die aus der Konversation abgeleitet werden, während der gemischte Datensatz die Quellereignisse und Signale für das Reporting zusammenführt.

Conversation Insights analysiert Interaktionen von Agenten auf zwei Ebenen:

* [Konversationsebene](#conversation): Die vollständige Interaktion zwischen einem Benutzer und einem Agenten, die mehrere Runden enthält.
* [Turn](#turn) level: Ein Interaktionszyklus innerhalb dieser Konversation, bestehend aus einer Benutzeraufforderung und einer Agentenantwort.

Die Agent-Anwendung oder der Service gibt konversationsbezogene Erlebnisereignisse in Experience Platform aus. Eingabeaufforderungs-, Antwort- und Feedback-Ereignisdaten können unabhängig voneinander eintreffen. Platform-Services korrelieren und verschmelzen diese Ereignisse zu einem Turn-Level-Datensatz, reichern die Daten optional mit extrahierten Signalen an und stellen die resultierenden Daten für Customer Journey Analytics-Berichte zur Verfügung.

### Konversation

Eine Konversation ist die vollständige Interaktion zwischen einem Benutzer und einem Agenten. Es kann eine oder mehrere Windungen enthalten.

Eine Konversation ist die Container- oder Gruppierungsebene. Dieser Container ist für Fragen nützlich, z. B.:

* Wie viele Gespräche fanden statt?
* Was war das Hauptthema eines Gesprächs?
* Wie hat sich Sentiment in einem Gespräch verändert?
* Welche Gespräche führten schließlich zu einer Konversion?

Details zur Implementierung finden Sie im Objekt [Konversation](./implement.md#conversation) in der Dokumentation [Konversationseinblicke implementieren](./implement.md).

### abbiegen

Ein Zug ist ein Interaktionszyklus innerhalb eines Gesprächs.

Eine typische Wendung besteht aus

* Benutzeraufforderung
* Agent-Antwort
* (optional) Benutzer-Feedback

Der Zug ist das primäre Analyseobjekt für Berichtszwecke. Der Conversation Blender-Service kombiniert die verfügbaren Eingabeaufforderungen, Antwort-, Feedback- und Signalinformationen in Turn-Level-Aufzeichnungen.

Details zur Implementierung finden Sie im Objekt [Turn](./implement.md#turn) in der Dokumentation [Conversation Insights implementieren](./implement.md).

### Eingabeaufforderung

Eine Eingabeaufforderung ist die Eingabe, die an den Agenten gesendet wird. In den meisten Kundenszenarien ist diese Eingabe die Frage, Anfrage, Anweisung oder Nachricht des Benutzers.

Eine Eingabeaufforderung kann mehrere Rohsegmente enthalten. Beispiel: Ein Benutzer gibt Text ein und fügt eine URL hinzu.

* `Prompt`
  * `"What is the capital of France"`
  * `"https://example.com/france"`

Die Eingabeaufforderung ist die primäre Eingabe, aus der Conversation Insights analytische Informationen ableiten kann, z. B.:

* Die Absicht des Benutzers
* Thema oder Thema
* Der Ton des Benutzers
* Die Sentiment des Benutzers
* Andere unterstützte Signale

Details zur Implementierung finden Sie im Objekt [prompt](./implement.md#prompt) in der Dokumentation [Unterhaltungs-Insights implementieren](./implement.md).

### Antwort

Eine Antwort ist der Inhalt, der vom Agenten oder einer anderen antwortenden Partei zurückgegeben wird.

Eine Antwort enthält oft verschiedene Inhaltstypen. Beispiel:

* Hauptantwort
* Zitierung oder Referenz
* Link
* Bild
* Werbeinhalte

Diese Unterscheidung ist nützlich, da die Analyse die Hauptantwort von unterstützenden Links, Zitaten, Anzeigen oder anderen Antwortkomponenten trennen muss.

Details zur Implementierung finden Sie im Objekt [Antwort](./implement.md#response) in der Dokumentation [Unterhaltungs-Insights implementieren](./implement.md).

### Feedback

Feedback ist die explizite Bewertung oder Reaktion des Benutzers auf die Interaktion.

Das Feedback kann Folgendes enthalten:

* Freiform-Feedback-Text
* Eine numerische Bewertung
* Klassifizierung der Alterseinstufung
* Ein oder mehrere Gründe für die Bewertung

Feedback muss nicht unbedingt gleichzeitig mit der Eingabeaufforderung oder der Antwort verfügbar sein. Sie können das Feedback zu einem späteren Zeitpunkt über die Agentenanwendung oder den Service senden, nachdem der Benutzer die Antwort ausgewertet hat.

Details zur Implementierung finden Sie im Objekt [feedback](./implement.md#feedback) in der Dokumentation [Unterhaltungs-Insights implementieren](./implement.md).

### Signal

Ein Signal ist eine strukturierte analytische Beobachtung über Konversationsinhalte. Der Signalextraktionsdienst extrahiert Signale.

Details zur Implementierung finden Sie im Objekt [Signal](./implement.md#signal) in der Dokumentation [Unterhaltungs-Insights implementieren](./implement.md).


### Agent

Um die Agentenanwendung oder den Service zu identifizieren, sind für jedes Conversation Insights-Ereignis (Eingabeaufforderung, Antwort, Feedback, Signal) Agenteninformationen erforderlich.

#### SKILL Invocations

Wenn Ihr Agent-Erlebnisprogramm den Aufruf von Fähigkeiten unterstützt, die während der Verarbeitung aufgerufene Funktionen darstellen, können Sie diese Fähigkeitsaufrufe als Teil der Feldergruppe für Agenteninformationen hinzufügen.

Details zur Implementierung finden Sie in der [Dokumentation zu Implementierungseinblicken](./implement.md) in der [Feldergruppe für Agenteninformationen](./implement.md#agentic-information-field-group).


## Funktionsweise

Conversation Insights basiert auf drei Kernfunktionen:

* **Datenerfassung**: Ermöglicht es Benutzenden zu verstehen, wie gut LLM und Agenten ihre Aufgaben ausführen. Die Datenerfassung ist erforderlich, um alle erforderlichen Datenpunkte zu erfassen.
* **Signalextraktion und Konversationsmischung**: Wandelt die unstrukturierten Eingabeaufforderungen und Antworten (auch als „Turns“ bezeichnet) in reportable Datenpunkte um, z. B. Intent und Sentiment. Damit Anwender in großem Umfang Berichte zu diesen Datenpunkten erstellen können.
* **Berichterstellung**: Um die Effektivität und den ROI eines Agenten zu ermitteln, müssen Konversationen im Kontext der Kunden-Journey analysiert werden.

Der gesamte Prozess der Datenerfassung, Signalextraktion und Konversationsmischung wird im folgenden Abschnitt beschrieben.

![Konversationserkenntnisse: Funktionsweise Abbildung](assets/conversation-insights.png){zoomable="yes"}

| | Beschreibung |
|---|---|
| 1 | Sie instrumentieren Ihre Agentenanwendung oder Ihren Service, um Ereignisse zu erstellen, die Eingabeaufforderungen ![CommentText](/help/assets/icons2/CommentText.svg), Antworten ![CommentReply](/help/assets/icons2/CommentReply.svg) und Feedback-![Feedback](/help/assets/icons2/Feedback.svg)-Datensätze enthalten.<br/>Weitere Informationen zum Instrumentieren der Agentenanwendung oder des Services finden Sie in der [Implementierungsdokumentation](./implement.md). |
| 2 | Der Signalextraktions-Service extrahiert Signale aus den Eingabeaufforderungen ![Kommentartext](/help/assets/icons2/CommentText.svg), Antworten ![KommentarAntwort](/help/assets/icons2/CommentReply.svg) und Feedback-Datensätzen ![Feedback](/help/assets/icons2/Feedback.svg) als Signalereignisse ![OnAir](/help/assets/icons/OnAir.svg) und speichert diese Signalereignisse in einem neuen Datensatz.<br>Dieser Schritt wird als Teil der Definition einer [Conversation Insights-Konfiguration](./configure.md) implementiert. |
| 3 | Der Conversation Blender-Service blendet die Ereignisse aus den Eingabeaufforderungen ![CommentText](/help/assets/icons2/CommentText.svg), den Antworten ![CommentReply](/help/assets/icons2/CommentReply.svg), dem Feedback ![Feedback](/help/assets/icons2/Feedback.svg) und den Signalen ![OnAir](/help/assets/icons/OnAir.svg)-Ereignisdatensätzen zusammen und gibt die gemischten ![Ereignisse zusammenführen](/help/assets/icons/Merge.svg) in einen neuen Datensatz aus.<br>Dieser Schritt wird als Teil der Definition einer [Conversation Insights-Konfiguration](./configure.md) implementiert. |
| 4 | Der gemischte ![Zusammenführungsdatensatz](/help/assets/icons/Merge.svg) wird Teil der Verbindung und die Komponenten, die in dem für den gemischten Datensatz verwendeten Schema definiert sind, werden Teil der Datenansicht.<br>Dieser Schritt wird als Teil der Definition einer [Conversation Insights-Konfiguration](./configure.md) implementiert. |

