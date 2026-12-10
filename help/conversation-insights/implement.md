---
title: Implementieren von Conversation Insights
description: Erfahren Sie, wie Sie Ihr Agentenprogramm oder Ihren Service für Konversationseinblicke instrumentieren.
solution: Customer Journey Analytics
feature: AI Tools
role: Admin, User
autotag-review: '2026-10-02T07:03:13.165Z'
TQID: 'https://experienceleague.adobe.com/tjjZwA5Ayvtz35ffQAkcCwhCzBUB6X4puMjFsiJ0HUY'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ae3aff40-b2f6-4df1-8c01-0b0720d1510f
    internal-label: AI Tools
  - id: d7a261eb-f9ac-4dd6-bd60-1637efcd3d36
    internal-label: Conversation Insights
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 90c5f500d78fb7a9ff92f33d6e5e7f7c1f1e5043
workflow-type: tm+mt
source-wordcount: '2563'
ht-degree: 5%
---
# Implementieren von Conversation Insights

{{release-limited-testing}}

Um Unterhaltungsdaten als XDM-Erlebnisereignisse zu generieren und sicherzustellen, dass diese Unterhaltungserlebnisereignisse als Datensätze in Adobe Experience Platform landen, instrumentieren Sie Ihre Agenten-Anwendung oder Ihren Service, um Konversationserkenntnisse zu verwenden.

Dieser Artikel dokumentiert die erforderlichen Implementierungsschritte.

>[!PREREQUISITES]
>
>* Sie müssen über eine Experience Platform-Umgebung (Organisation und Sandbox) verfügen, um die Daten zu erfassen.
>* Ihre Adobe-Organisation muss für die Feldergruppen „Agent“ und „Konversation“ aktiviert sein.
>

## Schema und Datensätze

Konfigurieren Sie Datensätze für die primären Konversationsereignisse: Aufforderung, Antwort, Feedback. Die Eingabeaufforderungen-, Antwort- und Feedback-Datensätze müssen das XDM-Erlebnisereignis-Basisschema mit der [Feldergruppe „Konversationsereignis“](#conversation-event-field-group) erweitern und können optional die [Feldergruppe für Agenteninformationen](#agentic-information-field-group) und andere [zusätzliche Feldergruppen](#additional-field-groups) enthalten.

Sie können separate Datensätze für Eingabeaufforderungen, Antworten und Feedback definieren oder Daten zu Datensätzen kombinieren. Verwenden Sie beispielsweise einen Datensatz für Eingabeaufforderungen und Antworten und einen anderen Datensatz für Feedback. Oder verwenden Sie einen separaten Datensatz für jeden Konversationsereignistyp, wie in [Funktionsweise](/help/conversation-insights/overview.md#how-it-works) dargestellt.

Verwenden Sie zur Veranschaulichung Folgendes:

* **Diskrete Datensatzimplementierung**. Trennen Sie Datensätze für Eingabeaufforderung, Antwort und Feedback-Ereignisse. Folgen Sie diesem Implementierungsansatz, wenn Sie:

  * Sie möchten einen geringeren Status bei Ihrer Client-Implementierung beibehalten.
  * Senden Sie sofortige Daten, unabhängig von einer verzögerten oder nicht vorhandenen Antwort.

* **Implementierung kombinierter Datensätze**. Beispielsweise einen kombinierten Datensatz mit Eingabeaufforderungs- und Antwortereignissen und einen separaten Datensatz mit Feedback-Ereignissen.  Folgen Sie diesem Implementierungsansatz, wenn Sie:

  * Wir möchten Aufrufe reduzieren, da Ihre Implementierung vollständige Kurven unterstützt.
  * Beachten Sie die Latenz beim Warten auf das Eintreffen von Antworten.

>[!IMPORTANT]
>
>Verwenden Sie dasselbe zugrunde liegende Schema für die Datensätze.
>

Das Datensatzlayout und die Bereitstellung von Konversationsereignissen in diesen Datensätzen sind separate Anliegen. Senden Sie jedes Konversationsereignis, sobald Daten verfügbar sind, um stabile Konversationsidentifikatoren und Turnidentifikatoren sicherzustellen. Stabile Kennungen ermöglichen eine ordnungsgemäße Korrelation durch den [Conversation Blender-Service](#data-blending) über Datensätze hinweg.


### Feldergruppe „Konversationsereignis“

Die Feldergruppe **[!UICONTROL Konversationsereignis]** ist eine erforderliche Feldergruppe und verwendet das Objekt `conversation`.

Das Konversationsobjekt erfasst Daten für:

#### Konversation

Eine eindeutige `conversationID` identifiziert eine Konversation. Beispiel: `conversationID = "conv-001"`. Mit `conversationID` können alle verwandten Turns-Ereignisse in dasselbe Konversationserlebnis gruppiert werden.

Das Schema unterstützt auch `conversationName`. Ein für Menschen lesbarer Name, der den Gesamtkontext der Konversation beschreibt, z. B.: `France Geography Q&A`. Der Name der Konversation wird automatisch generiert, Sie können den generierten Namen jedoch aktualisieren. Der Name der Konversation wird ebenfalls mit `signals[].name` ausgefüllt. Adobe füllt `conversationName` mit demselben Wert wie das Signal `signals[].name` = „title“. Sie können `conversation.conversationName` für jeden Datensatz festlegen, den Sie ausfüllen, und den von Adobe bereitgestellten Wert überschreiben.

#### abbiegen

Ein Zug ist ein Interaktionszyklus innerhalb eines Gesprächs.

`turnID` Eine eindeutige `turnID` identifiziert eine Wendung. Beispiel:

`conversationID = "conv-001"`
`turnID = "turn-001"`

Dieselben `conversationID` und `turnID` werden verwendet, um die Aufforderung, die Antwort und das Feedback zu korrelieren, die mit diesem Zug verbunden sind. Diese Korrelation funktioniert über Datensätze hinweg, die separat bereitgestellt werden oder in verschiedenen Datensätzen enden. Eine `turnId` muss nur innerhalb derselben Konversation eindeutig sein, kann aber in allen Konversationen wiederverwendet werden. Beispielsweise können Sie `turn-001` als `turnID` in Gesprächen mit `conversationID` `conv-001` und `conv-002` haben.


#### Eingabeaufforderung

Eine Eingabeaufforderung ist die Eingabe, die an den Agenten gesendet wird. In den meisten Kundenszenarien ist diese Eingabe die Frage, Anfrage, Anweisung oder Nachricht des Benutzers.

Die Eingabeaufforderung verwendet die folgende Darstellung: `conversation.prompt`

Wichtige Eingabeaufforderungsfelder sind:

| Feld | Bedeutung |
|---|---|
| `prompt.source` | Wer oder was die Eingabeaufforderung hervorgebracht hat, in der Regel Endbenutzer. |
| `prompt.raw[]` | Ein oder mehrere Raw-Inhaltssegmente. |
| `prompt.raw[].text` | Der tatsächliche Aufforderungstext oder Link zum Inhalt (z. B. ein Screenshot). |
| `prompt.raw[].purpose` | Der Zweck des Inhalts, z. B. Benutzereingabe oder Link. |

Eine Eingabeaufforderung kann mehrere Rohsegmente enthalten. Beispiel: Ein Benutzer gibt Text ein und fügt eine URL hinzu.

* `Prompt`
  * `"What is the capital of France"`
  * `"https://example.com/france"`


#### Antwort

Eine Antwort ist der Inhalt, der vom Agenten oder einer anderen antwortenden Partei zurückgegeben wird.

`conversation.response` Eine eindeutige `responseID` stellt die Antwort dar.

Wichtige Antwortfelder sind:

| Feld | Bedeutung |
|---|---|
| `response.source` | Wer oder was die Antwort hervorgebracht hat. |
| `response.raw[]` | Ein oder mehrere Segmente für Antwort-Inhalt |
| `response.raw[].text` | Der Antworttext oder -inhalt. |
| `response.raw[].purpose` | Der Zweck des Inhaltssegments. |

Zu den dokumentierten Quelltypen gehören:

<!-- randy buck to provide additional details -->

| Quelle | Bedeutung |
|---|----|
| `bot` | Automatisierte Agentenantwort. |
| `canned` | Vordefinierte oder vorlagenbasierte Antwort. |
| `concierge` | Reaktion menschlicher Erreger. |
| `end-user` | Nutzergenerierte Inhalte, sofern zutreffend. |

#### Feedback

Feedback ist die explizite Bewertung oder Reaktion des Benutzers auf die Interaktion.

Die Feedback-Struktur umfasst: `conversation.feedback`.

Beispiele:

* `feedback.raw[].text: "Great help"`
* `feedback.rating.score:` 1
* `feedback.rating.classification`: `"Thumbs Up"`
* `feedback.rating.reasons[]: ["Accurate", "Quick response"]`

Der dokumentierte Bewertungsbereich liegt zwischen `-1.0` und `1.0`.

Ein Feedback-Ereignis kann als reines Feedback-Ereignis dargestellt werden, indem `eventType = "conversation.feedback"` verwendet wird.

Wenn das Feedback für einen bestimmten Zug gilt, bewahren Sie die entsprechenden `conversationID` und `turnID` auf, damit der Konversationsmischer das Feedback mit der relevanten Interaktion verknüpfen kann.


#### Signal

Ein Signal ist eine strukturierte analytische Beobachtung über Konversationsinhalte. Der [Signalextraktions-Service](#signal-extraction) bietet vorkonfigurierte Signale. Es ist keine Aktion erforderlich, um Signale bereitzustellen. Sie können jedoch Signale als Teil der Integration hinzufügen.

Ein Signal weist die folgenden Felder auf.

| Feld | Bedeutung |
|---|----|
| `scope` | Der Eingangsbereich, der zum Ableiten des Signals verwendet wird, z. B. „An“ oder „Konversation bis dato“. |
| `name` | Die Signalkennung, z. B. Motive, Absichten, Töne oder Sentiment. Herstellerdefinierte Signalnamen werden ebenfalls unterstützt. |
| `type` | Der Werttyp: Zeichenfolge, Zahl oder Boolescher Wert. |
| `values[]` | Ein oder mehrere dem Signal zugeordnete Werte. |
| `stringValue` | Ein Zeichenfolgensignalwert, z. B. Intent, Ton oder Betreff. |
| `numberValue` | Ein numerischer Signalwert, z. B. eine Sentiment-Bewertung. |
| `booleanValue` | Ein Wert für true/false Signal. |
| `confidence` | Optionales Herstellervertrauen in den Signalwert, normalerweise zwischen 0 und 1. |
| `qualifiers[]` | Optionale Deskriptoren, die einem Signalwert Kontext hinzufügen. |
| `metadata[]` | Optionale, vom Produzenten definierte Schlüssel/Wert-Metadaten. |


Der Signalextraktions-Service füllt das Objekt `signals` für den Signaldatensatz.

Der vorherige Container `signals[].attributes.{subjects,intents,tones,sentiment}` wird nicht mehr unterstützt.

#### Typ der Quelle

Sie müssen einen Wert für `source` für jedes `prompt`-, `response`- oder `feedback`-Objekt in einem Ereignis festlegen. Jeder Wert ist zulässig. Verwenden Sie Werte, die Ihnen dabei helfen zu verstehen, woher Daten stammen. Beispiel:

| Wert | Beschreibung |
|---|---|
| `end-user` | Benutzereingabe. |
| `agent` | Agent-Eingabe. |
| `bot` | Automatisierte Agentenantwort. |
| `canned-prompt` | Vordefinierte/vorlagenbasierte Antwort. |
| `concierge` | Reaktion menschlicher Erreger. |

#### Art des Zwecks (Rohtext)

Für jedes Element des `raw`-Objekts in einem `prompt`-, `response`- oder `feedback`-Objekt muss ein Wert für das `purpose`-Attribut festgelegt werden. Jeder Zeichenfolgenwert ist zulässig. In diesem Feld wird unterschieden, was im Rohtext gespeichert wird. Die nützlichen Werte sind unten aufgeführt, andere Werte sind gleichermaßen gültig:

| Wert | Beschreibung |
|---|---|
| `free-form-text` | Freiformtext . |
| `screenshot` | Details zum Screenshot. |
| `attachment` | Details zum Anhang. |
| `link` | Externe Links. |
| `url` | URL. |
| `image-link` | Link zum Bild. |
| `citation` | Zitierung. |
| `media` | Medien. |



#### Konversation

Unten finden Sie die vollständigen Details eines Konversationsobjekts.

+++ Details 

| Feldpfad (Punktnotation) | Typ | Beispielwert | Hinweise |
|---|---|---|---|
| `conversationID` | string | `"conv-001"` | Gruppiert mehrere Kurven. |
| `conversationName` | string | `"France Geography Q&A"` | **Neu.** Name, der einem Gespräch mit dem allgemeinen Kontext gegeben wurde. |
| `turnID` | string | `"turn-001"` | Eindeutige ID für diesen Zug. |
| `prompt.source` | string | `"end-user"` | Source der Eingabeaufforderung, andere Optionen können einen zwischengespeicherten Wert, einen eingesparten Wert usw. umfassen. |
| `prompt.raw[]` | array | Siehe Rohobjekt unten | Rohe Eingabeaufforderungsdaten. |
| `prompt.raw[].text` | string | `"What is the capital of France?"` | Tatsächlicher Textinhalt. |
| `prompt.raw[].purpose` | string | `"User Input"` | Zweck dieses Textsegments. |
| `response.source` | string | `"bot"` | Source der Antwort. |
| `response.raw[]` | array | Siehe Rohobjekt unten | Rohe Antwortdaten. |
| `response.raw[].text` | string | `"The capital of France is Paris."` | Inhalt des Antworttextes. |
| `response.raw[].purpose` | string | `"main"` | Zweck des Antwortsegments. Andere Optionen können Links, Bilder usw. sein. |
| `feedback.source` | string | `"end-user"` | Source des Feedbacks. |
| `feedback.raw[]` | array | Siehe Rohobjekt unten | Rohe Feedback-Daten . |
| `feedback.raw[].text` | string | `"Great help"` | Feedback-Text. |
| `feedback.raw[].purpose` | string | `"free-form text"` | Zweck des Feedback-Segments, andere Optionen können Screenshots, Medien usw. sein. |
| `feedback.rating.score` | number | `1` | Numerischer Bewertungswert von `-1.0` bis `1.0`. |
| `feedback.rating.classification` | string | `"Thumbs Up"` | Klassifizierung der Bewertung. |
| `feedback.rating.reasons[]` | array | `["Accurate", "Quick response"]` | Array von Bewertungsgründen. |
| `signals[]` | array | Siehe Signalobjekt unten | Abgeleitete Signale, die auf diesem Ereignis und der bisherigen Konversation basieren. Jeder Eintrag ist ein einzelnes benanntes Signal mit einem eigenen Umfang. |
| `signals[].scope` | string | `"turn"` | Umfang der Eingänge, aus denen dieser Signalsatz abgeleitet wird (Kurve, Konversation bis dato, letzte n-Windungen, Feedback). |
| `signals[].attributes` | Objekt | Siehe Attribute unten | **Veraltet.** Container für Signalattribute. Jedes Attribut ist ein Objekt mit Werten darin. Damit soll der erwarteten Notwendigkeit Rechnung getragen werden, eine Population von ML/Agent-Informationen zu unterstützen, die zur Erzeugung des Signals verwendet werden. |
| `signals[].attributes.subjects` | Objekt | Siehe Themen unten | **Veraltet.** Betreff-Container. |
| `signals[].attributes.subjects.values[]` | array | Siehe Betreffwerte unten | **Veraltet.** Array von Betreffwerten. |
| `signals[].attributes.subjects.values[].phrase` | string | `"product pricing"` | **Veraltet.** Eine Phrase oder ein Keyword, die bzw. das aus der Eingaben im Umfang extrahiert wurde. |
| `signals[].attributes.subjects.values[].qualifiers[]` | array | `["important", "urgent"]` | **Veraltet.** Liste der Kriterien für die Phrase |
| `signals[].attributes.intents` | Objekt | Siehe Absichten unten | **Veraltet.** Absichtscontainer. |
| `signals[].attributes.intents.values[]` | array | `["make a purchase", "learn more"]` | **Veraltet.** Aus der erfassten Eingabe abgeleitete Intents. |
| `signals[].attributes.tones` | Objekt | Siehe Töne unten | **Veraltet.** Tonbehälter. |
| `signals[].attributes.tones.values[]` | array | `["thrilled", "contemplative"]` | **Veraltet.** Aus der erfassten Eingabe abgeleitete Töne. |
| `signals[].attributes.sentiment` | Objekt | Siehe Sentiment unten | **Veraltet.** Sentiment-Container |
| `signals[].attributes.sentiment.value` | number | `0.71` | **Veraltet.** Wert von `-1` (negativ) bis `1` (positiv) für Sentiment. |
| `signals[].name` | string | `"sentiment"` | **Neu** (ersetzt den veralteten `attributes`-Container). Kennung für dieses Signal, z. B. „Subjekte“, „Absichten“, „Töne“, &quot;Sentiment&quot; oder ein beliebiger Herstellername. Produzenten können neue Signaltypen ohne Schemaänderung hinzufügen. |
| `signals[].type` | string | `"number"` | **Neu.** Datentyp der Werte dieses Signals (`string`, `number` oder `boolean`). Teilt Verbrauchern mit, welches eingegebene Wertfeld bei jedem Eintrag von `values[]` ausgefüllt wird. |
| `signals[].values[]` | array | Siehe Objektwerte weiter unten | Ein oder mehrere Werte für dieses Signal. |
| `signals[].values[].stringValue` | string | `"curious"` | Ausgefüllt, wenn `type` eine Zeichenfolge ist. Kategorialer Wert wie Intent, Ton oder extrahierte Phrase/ |
| `signals[].values[].numberValue` | number | `0.71` | Ausgefüllt, wenn `type` eine Zahl ist. Beispiel: eine Sentiment-Bewertung von `-1` bis `1` oder eine Intensität/ |
| `signals[].values[].booleanValue` | boolean | `true` | Befüllt, wenn `type` boolesch ist. Eine `true`-/`false`-Markierung |
| `signals[].values[].confidence` | number | `0.9` | **Neu.** Konfidenz, die der Hersteller diesem Wert zuweist, von `0` bis `1`. |
| `signals[].values[].qualifiers[]` | array | `["important", "urgent"]` | Zusätzliche Deskriptoren für diesen Wert, ähnlich wie Keywords, aber aussagekräftiger/ |
| `signals[].values[].metadata[]` | array | Siehe Parameter unten | **Neu.** Produzenten-definierte Metadaten für diesen Wert als Schlüssel/Wert-Paare, z. B. Kontext zu dem ML/Agent, der das Signal/die |

+++



### Agent-Informationsfeldgruppe

Die Feldergruppe **[!UICONTROL Agenteninformationen]** ist eine optionale Feldergruppe und verwendet das Objekt `agenticExperience`. Erwägen Sie die Verwendung dieser Feldergruppe, wenn Sie agentische Informationen verfolgen möchten.

+++ Details

| Feldpfad (Punktnotation) | Typ | Beispielwert | Hinweise |
|---|---|---|---|
| `conciergeID` | string | `"concierge-abc123"` | **Neu.** Eindeutige Kennung für den Concierge |
| `name` | string | `"Brand Concierge"` | Name des Concierge, der eine Reihe von Agents kombiniert |
| `version` | string | `"1.0.0"` | Die Concierge-Version, die eine Reihe von Agents kombiniert |
| `environment` | string | `"prod"` | Umgebung, aus der dieses Ereignis stammt (dev, stage, prod) |
| `mode` | string | `"release"` | Modus, in dem sich der Agent befindet (Test, Vorschau, Freigabe) |
| `agents[]` | array | Siehe Agent-Objekt unten | Array der verwendeten Agenten |
| `agents[].agentID` | string | `"agent-001"` | **Neu.** Eindeutige Kennung für den Agenten, unten referenziert durch `skills[].agentID` |
| `agents[].name` | string | `"Chatbot Assistant"` | Agent-Name |
| `agents[].version` | string | `"2.1.3"` | Agent-Version |
| `agents[].score` | number | `0.92` | Agent-Konfidenzwert in den zurückgegebenen Werten |
| `agents[].skills[]` | array | Siehe Skill-Objekt unten | **Veraltet**. Verwenden Sie stattdessen das unten stehende `skills[]`-Array der obersten Ebene, das die vollständige Liste der Qualifikationsaufrufe besitzt und jedes über `agentID` mit seinem Agenten verknüpft. |
| `agents[].skills[].name` | string | `"Intent Recognition"` | Qualifikationsname (veraltetes Array) |
| `agents[].skills[].version` | string | `"1.0.0"` | SKILL version (veraltetes Array) |
| `agents[].skills[].score` | number | `0.95` | SKILL Confidence Score (0-1) (veraltetes Array) |
| `agents[].skills[].parameters[]` | array | Siehe Parameter unten | Parameter, die an die Qualifikation gesendet werden (Schlüssel-Wert-Paare) (veraltetes Array) |
| `agents[].skills[].parameters[].key` | string | `"language"` | Parameterschlüssel |
| `agents[].skills[].parameters[].value` | string | `"en-US"` | Parameterwert |
| `skills[]` | array | Siehe SKILL Invocation-Objekt weiter unten | **Neu, experimentell.** Vollständige, sortierte Liste der Skill-Aufrufe für dieses Erlebnis für alle Agenten. Ersetzt das veraltete pro Agent `agents[].skills[]`-Array. |
| `skills[].skillID` | string | `"skill-intent-recognition"` | Kennung der Qualifikationsdefinition, die aufgerufen wurde |
| `skills[].skillInvocationID` | string | `"inv-9f2a-001"` | Eindeutige Kennung für diesen individuellen SKILL-Aufruf, auch konsistent mit erneuten Sendungen. Deduplizierungsschlüssel beim Zusammenführen von Qualifikations-Arrays nachgelagert |
| `skills[].name` | string | `"Intent Recognition"` | Name der aufgerufenen Kenntnisse |
| `skills[].version` | string | `"1.0.0"` | Version der aufgerufenen Kenntnisse |
| `skills[].agentID` | string | `"agent-001"` | Kennung des Agenten, der diese Qualifikation aufgerufen hat, korreliert mit `agents[].agentID`. Die Gruppierung wichtiger Konsumenten verwendet , um Fähigkeiten innerhalb eines Agenten zu sortieren, da Subagenten parallel ausgeführt werden |
| `skills[].invocationSource` | string | `"main"` | Ob durch die Hauptagentenschleife (`main`) oder durch einen Subagenten (`subagent`) aufgerufen |
| `skills[].score` | number | `0.95` | Punktzahl, die sich aus dem Abgleichen der Qualifikation ergibt |
| `skills[].failed` | boolean | `false` | Markierung, die angibt, dass die Ausführung der Qualifikation fehlgeschlagen ist |
| `skills[].errorReason` | string | `"timeout"` | Grund für fehlgeschlagene Kenntnisse, wenn `failed` „true“ ist |
| `skills[].sequenceNumber` | Ganzzahl | `1` | Monoton steigender Index dieses Qualifikationsaufrufs innerhalb einer einzelnen Agentenausführung. Dieser Index ist nicht rundum global, da die Subagenten parallel laufen. Verbraucher bestellen nach `agentID`, dann `sequenceNumber`, dann `timestamp` als Tiebreak. Optional |
| `skills[].timestamp` | Zeichenfolge (Datum-Uhrzeit) | `"2026-09-11T00:03:15Z"` | Zeitpunkt, zu dem die Kenntnis aufgerufen wurde, ISO 8601 UTC. Nach `sequenceNumber` verwendeter Bestellschlüssel. Die Hersteller sollten dies immer befüllen |
| `skills[].skillSource` | string | `"inline"` | Wie die Qualifikationsdefinition an die Laufzeit übermittelt wurde: `inline` (inline in den Kontext geladen) oder `deferred` (bei Bedarf geladen) |
| `skills[].executionContext` | string | `"inline"` | Die Ausführung der Kenntnis erfolgt relativ zum aufrufenden Agenten: `inline` oder `forked` (in einem abgespalteten Subagenten-Kontext) |
| `skills[].reasoning.narration` | string | `"Recognized an intent to verify a geography fact"` | Eine natürliche Erklärung, warum diese Fähigkeit genannt wurde |
| `skills[].parameters[]` | array | Siehe Parameter unten | An die Qualifikation übergebene Parameter |
| `skills[].parameters[].key` | string | `"language"` | Parameterschlüssel |
| `skills[].parameters[].value` | string | `"en-US"` | Parameterwert |

+++

Um Ereignisse zu implementieren, die die Feldgruppe Agenteninformationen mit Daten weitergeben, sollten Sie Folgendes sicherstellen:

* Agent-Konfiguration

  * Jeder Agent verfügt über eine eindeutige Kombination aus AgentID, Name und Version.
  * Agent-Scores werden zwischen `0.0` und `1.0` normalisiert.
  * Verwenden Sie die `agentID`, um Agenten durch Kompetenzaufruf zu referenzieren.

* Aufruf von Skills

  * Geben Sie nur einen Eintrag pro Qualifikationsaufruf für alle Agenten aus, anstatt Kenntnisse unter jedem Agenten zu verschachteln.
  * Füllen Sie die skillInvocationID, damit nachgelagerte Zusammenfügungen doppelte erneut bereitgestellte Ereignisse entfernen können.
  * Sorgfältige Bestellung der Verbraucher. Gruppieren nach `agentID`, dann Sortieren nach `sequenceNumber`, mit einem Fallback auf `timestamp`. Die Sortierung ist erforderlich, da Subagenten parallel ausgeführt werden können
  * Verwenden Sie `invocationSource` und `executionContext`, um zwischen Primär- und Subagenten-Fertigkeiten sowie zwischen Inline- und Fork-Ausführung zu unterscheiden.
  * Verwenden Sie nicht das veraltete Array `agents[].skills[]`. Wenn Sie das -Array in der Vergangenheit verwendet haben, behandeln Sie das -Array als schreibgeschütztes Objekt.

* SKILL Parameters

  * Parameter verwenden den XDM-Schlüssel-Wert-Datentyp von Adobe und verwenden gängige Parametertypen für Spracheinstellungen, Schwellenwerte und Modellkonfigurationen. Beispiel: `"key":"language", "value":"en-US"`.

+++ Beispielverwendung der Feldergruppe Agenteninformationen . 

```json
{
  "_id":"a33e1068-3966-468b-8682-e5e493827ffe",
  "timestamp":"2026-09-11T00:03:15Z",
  "eventType":"agent.interaction",
  "identityMap":{
    "ECID":[
      {
        "id": "12345678901234567890123456789012345678",
        "primary": true
      }
    ]
  },
  "agenticExperience":{
    "conciergeID":"concierge-abc123",
    "name":"Customer Support Experience",
    "version":"1.0.0",
    "environment":"dev",
    "mode":"preview",
    "agents":[
      {
        "agentID":"agent-001",
        "name":"Chatbot Assistant",
        "version":"2.1.3",
        "score":0.92
      },
      {
        "agentID":"agent-002",
        "name":"Voice Assistant",
        "version":"3.0.0",
        "score":0.88
      }
    ],
    "skills":[
      {
        "skillID":"skill-intent-recognition",
        "skillInvocationID":"inv-9f2a-001",
        "name":"Intent Recognition",
        "version":"1.0.0",
        "agentID":"agent-001",
        "invocationSource":"main",
        "score":0.95,
        "failed":false,
        "sequenceNumber":1,
        "timestamp":"2026-09-11T00:03:14Z",
        "skillSource":"inline",
        "executionContext":"inline",
        "reasoning":{
          "narration":"Recognized an intent to verify a geography fact"
        },
        "parameters":[
          { "key":"language", "value":"en-US" },
          { "key":"confidenceThreshold", "value":"0.8" }
        ]
      },
      {
        "skillID":"skill-faq-retrieval",
        "skillInvocationID":"inv-9f2a-002",
        "name":"FAQ Retrieval",
        "version":"1.2.0",
        "agentID":"agent-001",
        "invocationSource":"main",
        "score":0.89,
        "failed":false,
        "sequenceNumber":2,
        "timestamp":"2026-09-11T00:03:15Z",
        "skillSource":"inline",
        "executionContext":"forked",
        "parameters":[
          { "key":"maxResults", "value":"5" }
        ]
      },
      {
        "skillID":"skill-speech-recognition",
        "skillInvocationID":"inv-9f2a-003",
        "name":"Speech Recognition",
        "version":"2.0.1",
        "agentID":"agent-002",
        "invocationSource":"main",
        "score":0.91,
        "failed":false,
        "sequenceNumber":1,
        "timestamp":"2026-09-11T00:03:15Z",
        "skillSource":"deferred",
        "executionContext":"inline",
        "parameters":[
          { "key":"languageModel", "value":"general" },
          { "key":"noiseSuppression", "value":"true" }
        ]
      }
    ]
  }
}
```

+++

### Zusätzliche Feldergruppen

Sie können dem Schema, das Sie für Eingabeaufforderungen, Antworten und Feedback-Datensätze verwenden, optionale Feldergruppen hinzufügen. Beispiel:

* **Web-Details** Feldergruppe. Um Details der Web-Seite zu erfassen, in die die Konversation eingebettet wurde.
* **Commerce-Details**-Feldergruppe. So erfassen Sie die Produktdetails des empfohlenen Produkts, das im Rahmen des Gesprächs erwähnt wird.

Der Kunde ist für die Erstellung der Quell-Konversationsereignisse verantwortlich. Adobe führt eine Signalextraktion und Datenmischung durch. Der Kunde muss die Signalextraktions- oder Mischdienste nicht implementieren.

### Ereignistyp

Für jedes Konversationsereignis muss einer der folgenden Werte für `eventType` (Zeichenfolge) festgelegt werden:

| Wert | Erklärung |
|---|---|
| `conversation.turn` | Vollständige Konversation mit sofortiger und schneller Antwort. |
| `conversation.recommendation` | Konversationsbasierte Empfehlung. |
| `conversation.feedback` | Konversations-Feedback-Ereignis. |


### Beispiel

Unten finden Sie ein Beispiel für die Verwendung der Feldergruppe „Konversationsereignis“ in verschiedenen Szenarien.

+++ Details 

>[!BEGINTABS]

>[!TAB Ereignisbeispiel drehen]

```json
{
  "_id":"a33e1068-3966-468b-8682-e5e493827fff",
  "timestamp":"2026-09-11T00:03:15Z",
  "eventType":"conversation.turn",
  "identityMap":{
    "ECID":[
      { "id": "12345678901234567890123456789012345678", "primary": true }
    ]
  },
  "web": {
    "webPageDetails": { "URL": "https://www.adobe.com/de", "name": "Home Page" }
  },
  "agenticExperience":{
    "conciergeID":"concierge-abc123",
    "name":"Customer Support Experience",
    "version":"1.0.0",
    "environment":"dev",
    "mode":"preview",
    "agents":[
      { "agentID":"agent-001", "name":"Chatbot Assistant", "version":"2.1.3", "score":0.92 }
    ]
  },
  "conversation": {
    "conversationID": "conv-001",
    "conversationName": "France Geography Q&A",
    "turnID": "int-001",
    "prompt": {
      "source": "end-user",
      "raw": [
        { "text": "What is the capital of France? This link says it is Lyon.", "purpose": "User Input" },
        { "text": "https://wrong.geography.com/france", "purpose": "link" }
      ]
    }
  }
}
```

>[!TAB Beispiel für ein  Antwortereignis]

```json
{
  "_id":"a33e1068-3966-468b-8682-e5e493827ffd",
  "timestamp":"2026-09-11T00:03:16Z",
  "eventType":"conversation.turn",
  "identityMap":{
    "ECID":[
      { "id": "12345678901234567890123456789012345678", "primary": true }
    ]
  },
  "web": {
    "webPageDetails": { "URL": "https://www.adobe.com/de", "name": "Home Page" }
  },
  "agenticExperience":{
    "conciergeID":"concierge-abc123",
    "name":"Customer Support Experience",
    "version":"1.0.0",
    "environment":"dev",
    "mode":"preview",
    "agents":[
      { "agentID":"agent-001", "name":"Chatbot Assistant", "version":"2.1.3", "score":0.92 }
    ]
  },
  "conversation": {
    "conversationID": "conv-001",
    "conversationName": "France Geography Q&A",
    "turnID": "int-001",
    "response": {
      "source": "concierge",
      "raw": [
        { "text": "The capital of France is Paris.", "purpose": "main" },
        { "text": "Would you like to plan a trip to Paris?", "purpose": "advertisement" },
        { "text": "https://en.wikipedia.org/wiki/France", "purpose": "citation" }
      ]
    }
  }
}
```

>[!TAB Beispiel für ein  Feedback-Ereignis]

```json
{
  "_id":"a33e1068-3966-468b-8682-e5e493827ffb",
  "timestamp":"2026-09-12T00:03:15Z",
  "eventType":"conversation.feedback",
  "identityMap":{
    "ECID":[
      { "id": "12345678901234567890123456789012345678", "primary": true }
    ]
  },
  "web": {
    "webPageDetails": { "URL": "https://www.adobe.com/de", "name": "Home Page" }
  },
  "conversation": {
    "conversationID": "conv-001",
    "conversationName": "France Geography Q&A",
    "feedback": {
      "source": "end-user",
      "raw": [
        { "text": "Great help", "purpose": "text box" }
      ],
      "rating": {
        "score": 1,
        "classification": "Thumbs Up",
        "reasons": ["Accurate", "Quick response"]
      }
    }
  }
}
```

>[!TAB Ereignisbeispiel für Produktempfehlungen]

```json
{
  "_id":"a33e1068-3966-468b-8682-e5e493827ffa",
  "timestamp":"2026-09-11T00:03:15Z",
  "eventType":"conversation.recommendation",
  "identityMap":{
    "ECID":[
      { "id": "12345678901234567890123456789012345678", "primary": true }
    ]
  },
  "web": {
    "webPageDetails": { "URL": "https://www.adobe.com/de", "name": "Home Page" }
  },
  "agenticExperience":{
    "conciergeID":"concierge-xyz789",
    "name":"Product Concierge",
    "version":"1.0.0",
    "environment":"prod",
    "mode":"release",
    "agents":[
      { "agentID":"agent-010", "name":"Product Advisor", "version":"1.0.0", "score":0.92 }
    ]
  },
  "conversation": {
    "conversationID": "conv-001",
    "turnID": "int-099",
    "prompt": {
      "source": "end-user",
      "raw": [
        { "text": "What product do you recommend for a new user trying to create a poster?", "purpose": "User Input" }
      ]
    },
    "response": {
      "source": "concierge",
      "raw": [
        { "text": "To create a poster, we would recommend Adobe Express - https://express.adobe.com.", "purpose": "main" },
        { "text": "https://express.adobe.com", "purpose": "link" }
      ]
    }
  },
  "productListItems": [
    { "SKU": "express" }
  ]
}
```

>[!ENDTABS]

+++

## Datenerfassung

Verwenden Sie die folgende Datenerfassungsstrategie für Konversationseinblicke.

### Ereignistypen

Ihr Agent-Programm oder Service sendet ein Ereignis so bald wie möglich. Stellen Sie sicher, dass die App oder der Service nicht auf eine Antwort wartet, bevor die Eingabeaufforderung mit den zum Zeitpunkt des Ereignisses verfügbaren Informationen an gesendet wird.

Diese Empfehlung impliziert Folgendes:

* Eingabeaufforderungs-, Antwort- und Feedback-Objekte werden unabhängig voneinander ausgefüllt und sollten nicht gezwungen werden, Teil eines einzelnen Ereignisses zu sein.
* Es werden mehrere Ereignisse mit demselben `conversationID` und `turnID` über Datensätze hinweg erwartet.

### Ereigniskorrelation

Die Agentenanwendung oder der Service muss stabile Kennungen für alle zugehörigen Ereignisse beibehalten.

| Feldpfad | Beschreibung |
|---|---|
| `conversation.conversationID` | Eindeutige Kennung für die gesamte Konversation. |
| `conversation.turnID` | Eindeutige Kennung für einen einzelnen Zug innerhalb des Gesprächs. |
| `_id` | Kennung des Erlebnisereignis-Datensatzes. |
| `timestamp` | Zeitpunkt, zu dem das Ereignis aufgetreten ist. |
| `eventType` | Identifiziert den Typ des Konversationsereignisses. |

* Derselbe `conversationID` muss für alle Ereignisse verwendet werden, die zu derselben Konversation gehören.

* Derselbe `turnID` muss für die Eingabeaufforderung, die Antwort und jedes Feedback verwendet werden, das mit derselben Runde verknüpft ist. In den Eingabeaufforderungen-, Antwort- und Feedback-Datensätzen können mehrere Ereignisse mit derselben `turnID` vorhanden sein.

Die Agentanwendung oder der Service generiert IDs, die bei weiteren Zustellversuchen oder erneuten Sendungen stabil bleiben. Dies ermöglicht die nachgelagerte Verarbeitung, um Ereignisse korrekt zu verknüpfen und unbeabsichtigte doppelte Ereignisse zu vermeiden.

## Signalextraktion

Die Signalextraktion erfolgt nach der Datenerfassung. Ihre Agentanwendung oder Ihr Service kann zusätzliche Signale ausfüllen.

### Signalname

Sie müssen einen Wert für `signals[].name` festlegen. Jeder Zeichenfolgenwert ist akzeptabel. Adobe füllt jedoch die folgenden Namen während des Signalextraktionsprozesses. Diese Werte sollten für `name` nicht für von Ihnen gesendete Signale verwendet werden, da diese Werte überschrieben werden.

* `intents`
* `sentiment`
* `tones`
* `topics`
* `keywords`
* `title`

### Signalumfang

Jeder Zeichenfolgenwert ist akzeptabel. Adobe füllt jedoch während des Signalextraktionsprozesses die folgenden Bereiche. Diese Werte sollten für `scope` nicht für von Ihnen gesendete Signale verwendet werden, da diese Werte überschrieben werden.

* `turn`
* `feedback`

+++ Beispiel-Drehereignis mit Signalen

```json
{
  "_id":"a33e1068-3966-468b-8682-e5e493827fff",
  "timestamp":"2026-09-11T00:03:15Z",
  "eventType":"conversation.turn",
  "identityMap":{
    "ECID":[
      { "id":"12345678901234567890123456789012345678", "primary":true }
    ]
  },
  "web":{
    "webPageDetails":{ "URL":"https://www.adobe.com/de", "name":"Home Page" }
  },
  "agenticExperience":{
    "conciergeID":"concierge-abc123",
    "name":"Customer Support Experience",
    "version":"1.0.0",
    "environment":"dev",
    "mode":"preview",
    "agents":[
      { "agentID":"agent-001", "name":"Chatbot Assistant", "version":"2.1.3", "score":0.92 }
    ],
    "skills":[
      {
        "skillID":"skill-intent-recognition",
        "skillInvocationID":"inv-9f2a-001",
        "name":"Intent Recognition",
        "version":"1.0.0",
        "agentID":"agent-001",
        "invocationSource":"main",
        "score":0.95,
        "sequenceNumber":1,
        "timestamp":"2026-09-11T00:03:14Z",
        "skillSource":"inline",
        "executionContext":"inline"
      }
    ]
  },
  "conversation":{
    "conversationID":"conv-001",
    "conversationName":"France Geography Q&A",
    "turnID":"int-001",
    "signals":[
      {
        "scope":"turn",
        "name":"subjects",
        "type":"string",
        "values":[
          { "stringValue":"capital of France", "confidence":0.93, "qualifiers":["geographical","factual-question"] },
          { "stringValue":"Lyon", "confidence":0.87, "qualifiers":["incorrect","misinformation"] }
        ]
      },
      {
        "scope":"turn",
        "name":"intents",
        "type":"string",
        "values":[
          { "stringValue":"seek-information" },
          { "stringValue":"verify-facts" }
        ]
      },
      {
        "scope":"turn",
        "name":"tones",
        "type":"string",
        "values":[
          { "stringValue":"curious" },
          { "stringValue":"uncertain" }
        ]
      },
      {
        "scope":"turn",
        "name":"sentiment",
        "type":"number",
        "values":[
          { "numberValue":0.1 }
        ]
      },
      {
        "scope":"conversation-to-date",
        "name":"subjects",
        "type":"string",
        "values":[
          { "stringValue":"unreliable source", "qualifiers":["external-link","potentially-misleading"] },
          { "stringValue":"geography knowledge", "qualifiers":["educational","basic-facts"] }
        ]
      },
      {
        "scope":"conversation-to-date",
        "name":"intents",
        "type":"string",
        "values":[
          { "stringValue":"fact-checking" },
          { "stringValue":"learn-correct-information" }
        ]
      },
      {
        "scope":"conversation-to-date",
        "name":"tones",
        "type":"string",
        "values":[
          { "stringValue":"questioning" },
          { "stringValue":"seeking-clarification" }
        ]
      },
      {
        "scope":"conversation-to-date",
        "name":"sentiment",
        "type":"number",
        "values":[
          { "numberValue":0.3 }
        ]
      }
    ],
    "prompt":{
      "source":"end-user",
      "raw":[
        { "text":"What is the capital of France? This link says it is Lyon.", "purpose":"User Input" },
        { "text":"https://wrong.geography.com/france", "purpose":"link" }
      ]
    }
  }
}
```

+++

## Datenmischung

Der Conversation Blender-Service führt Ereignisse aus Eingabeaufforderungs-, Antwort-, Feedback- und Signalereignis-Datensätzen in einem dedizierten Blended Conversation-Ereignisdatensatz zusammen. Dieser Datensatz wird in Customer Journey Analytics als Teil einer Verbindung verwendet. Die Komponenten in diesem Datensatz werden zu den Datenansichten hinzugefügt, die Sie für eine Conversation Insights-Konfiguration angegeben haben.
