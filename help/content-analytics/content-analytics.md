---
title: Übersicht über Content Analytics
description: Erfahren Sie mehr über den Wert und die Terminologie von Content Analytics und lernen Sie, wie Content Analytics funktioniert.
solution: Customer Journey Analytics
feature: Content Analytics
role: Admin, User
exl-id: 0d3be50d-c635-459b-8b01-61d6d4ef0cdf
TQID: https://experienceleague.adobe.com/x5FpRmZ-Wv6pPxYBEAyDzRqUSUpmwHFwbi55FwVKT5A
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: ad5685a0-8296-4a0c-814c-658c10b4af12
    internal-label: Content Analytics
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 9e21b24fa4eb64ff084b406f2f780789e28591c4
workflow-type: tm+mt
source-wordcount: '1020'
ht-degree: 43%
---

# Überblick über Content Analytics

Mit Content Analytics können Marketing-Fachleute nachvollziehen, wie sich Inhalte auf die von einem Unternehmen definierten wichtigsten Leistungsindikatoren auswirken. Zusätzlich zu den Verhaltensdaten erfasst Content Analytics Daten darüber, wie Inhalte genutzt werden und wie sich Inhalte auf die Auswirkungen auswirken. Reagieren Kundinnen und Kunden beispielsweise besser auf einen bestimmten Tonfall, eine bestimmte Farbpalette oder bestimmte Themen? Diese Informationen sowie speziell entwickelte Reporting-Workflows und Vorlagen können Ihnen dabei helfen, noch bessere Analysen durchzuführen und tiefere Einblicke in Customer Journey-Daten in Customer Journey Analytics zu erhalten.

Content Analytics verwendet eine auf KI und maschinellem Lernen basierende **Featurisierungs-Services**, um Inhalte in Komponenten und Attribute aufzuschlüsseln. Durch die Erstellung eines strukturierten Metadatenprofils für alle Ihre Inhalte können Sie analysieren, welche Inhalte und welche Attribute dieser Inhalte Geschäftsergebnisse fördern.

Zusätzlich zur Erstellung dieses strukturierten Metadatenprofils bietet Content Analytics einen **Identity Service** der Assets und Erlebnisse mithilfe einer einzigen Kennung identifiziert. Der Identity Service kann erkennen, wenn dasselbe Asset an mehr als einer Stelle angezeigt wird. In diesem Fall werden die Instanzen dieses Assets als dasselbe Asset behandelt, was eine ganzheitlichere Ansicht der Nutzung und des Verbrauchs von Content ermöglicht.

## Wert

Content Analytics bietet zunehmend Mehrwert:

1. **Inhaltsnutzung**: Mit Content Analytics erhalten Sie Erkenntnisse dazu, welche Assets Impressions erhalten und wo Assets Impressions erhalten. Diese Einblicke helfen Ihnen zu erkennen, ob Assets in Ihren Web- und Mobile-Eigenschaften nicht oder übermäßig verwendet werden.
1. **Interaktionen mit Inhalten**: Content Analytics kann Erkenntnisse zu Interaktionen bieten, z. B. die durchschnittliche Clickthrough-Rate für Assets mit bestimmten Attributen. Diese Einblicke helfen Ihnen, festzustellen, ob bestimmte Arten von Erlebnissen weiterhin effektiv sind.
1. Inhalt **Journey**: Darüber hinaus können Sie in Kombination mit allen anderen in Experience Platform verfügbaren Daten zusätzliche Einblicke in Ihre Inhalts-Journey erhalten. So können Sie beispielsweise prüfen, ob bestimmte Inhalte zusätzlich zur Interaktion zu Konversionen führen. Zum Beispiel, ob bestimmte Inhalte zusätzlich zur Interaktion zu Konversionen führen. Und mit diesem Wissen können Sie den ROI für verschiedene Content-Typen bestimmen.
1. **Inhaltspersonalisierung**: Mit der Content Analytics können Sie letztendlich anhand Ihrer Erkenntnisse handeln und diese Erkenntnisse verwenden, um zu bestimmen, wie Sie Geld für Inhalte ausgeben. Sollte ich beispielsweise bestimmte Content-Typen an bestimmte Zielgruppen senden? Welcher Content bietet mir Möglichkeiten zur gezielten Personalisierung?

## Terminologie

Content Analytics verwendet die folgenden Schlüsselbegriffe:

![Assets und Erlebnisse](/help/content-analytics/assets/content-analytics-experience-asset.png)

* **Erlebnis**: Bei einem Erlebnis handelt es sich um sämtlichen Text auf einer Web-Seite, der anhand der URL reproduzierbar ist, die der ursprüngliche Benutzer für den Besuch der Web-Seite verwendet hat. Oder die Kombination aus Text, Assets und Klick auf Aktionen in einer Mobile App. Jedes Erlebnis erhält eine eindeutige Kennung.
* **Asset**: Ein Asset ist ein individuelles und einzigartiges Inhaltselement, z. B. ein Bild. Jedes Asset erhält außerdem eine eindeutige Kennung und eine Wahrnehmungs-ID. Eine Wahrnehmungs-ID ist eine Kennung, die für visuell identische Assets freigegeben wird. Perzeptive IDs helfen, Assets zu deduplizieren, die eine andere Asset-URL und daher eine andere Asset-ID haben können, aber wahrnehmbar identisch sind.
* **Attribut**: Ein Attribut ist ein beschreibendes Metadatenelement, das mit einem Erlebnis oder Asset verknüpft ist. Beispiele für ein Attribut sind: Stil der Fotografie, Lesbarkeit, Überzeugungsstrategie, Objektfarbe und Hintergrundfarbe.

## Funktionsweise

Content Analytics verwendet Web- und mobile Bildansichtsdaten sowie Paid-Media-Daten aus Experience Platform-Ereignisdatensätzen, um [Inhaltsereignisdaten zu erfassen](config/datacollection.md). Für diese Inhaltserlebnisereignisse müssen die Daten mit Experience Platform Edge Network (Web SDK, Mobile SDK, Server API) oder über Experience Platform-Quell-Connectoren erfasst werden.

* Verhaltensdaten können mit dem Web SDK, Mobile SDK oder dem Analytics Source Connector erfasst werden.
* Für bezahlte Medien werden Erlebnisdaten aus den Paid-Media-Ereignisdatenquellen rekonstruiert, die in Experience Platform über verfügbare Paid-Media-Quell-Connectoren erfasst werden.

![Content Analytics – Funktionsweise](assets/aca-overview-new-paid-media.gif)


1. Wenn ein(e) Benutzende(r) eine Website oder App besucht ([konfiguriert für Content Analytics](config/configuration.md)), zeichnet der Experience Platform Web- oder mobile SDK Impressionen und Interaktionen mit dem Inhalt auf.
Paid-Media-Daten werden täglich in Datensätzen von Quell-Connectoren erfasst (z. B. in Google und Meta). Content Analytics überwacht die [konfigurierten Paid-Media-Datensätze](config/configuration.md) auf neue, nicht vorgestellte Assets und Erlebnisse und verwendet Anzeigendatensatz-Metadaten, um Experience HTML zu erstellen. Dieses HTML-Erlebnis wird mit den Asset-Details als Paid-Media-Erlebnis kombiniert.

1. Der Identity and Feature Service verarbeitet diese Interaktionen (aus dem Web und über Mobilgeräte) und Erlebnisse (aus bezahlten Medien). Dieser Prozess besteht aus einem Abrufdienst, der die öffentlich zugänglichen Versionen der konfigurierten URLs, die die Interaktionen definieren, und die HTML, die das Erlebnis definiert, erneut aufruft. Für alle abgerufenen URLs und HTML identifiziert der Identity Service die Erlebnisse und Assets eindeutig. Der Feature Service wendet KI-/ML-Services an, um Erlebnis- und Asset-Metadaten und -Attribute zu ermitteln.

1. Die Ergebnisse der Identitäts- und Feature-Services ([Komponenten, Attribute und Identitäten](/help/content-analytics/report/components.md)) werden verwendet, um die relevanten spezifischen Content Analytics-Datensätze in Experience Platform zu aktualisieren.

1. Sie können die Content Analytics-Daten zusammen mit Verhaltensdaten und anderen Suchdaten in einer Customer Journey Analytics-Einrichtung ([Verbindung](/help/connections/overview.md), [Datenansicht](/help/data-views/data-views.md) und [Workspace](/help/analysis-workspace/home.md)) verwenden. Dieses Setup bildet die Grundlage für die einzigartigen Einblicke auf Makroebene in Ihren Inhalt. <br/>Mit der [Content Analytics-Vorlage](/help/content-analytics/report/report.md#template) können Sie Ihre Content Analytics-Berichte und -Analysen schnell beginnen.


>[!NOTE]
>
>Content Analytics nutzt KI/ML-Services, die zu ungenauen oder irreführenden Ergebnissen führen können. Daher sollten Sie auf Ihr eigenes Urteilsvermögen vertrauen, um KI/ML-generierte Ausgaben zu überprüfen und zu validieren.
>
>Sie können die Registerkarte **[!UICONTROL Feedback]** verwenden, die in der Hauptbenutzeroberfläche unter ![InfoOutline](/help/assets/icons/InfoOutline.svg) verfügbar ist, um Feedback zu den KI/ML-generierten Ausgaben zu geben.
>

>[!NOTE]
>
>Wenn Sie das Privacy and Security Shield-Add-on lizenziert haben, beachten Sie, dass Datennutzungskennzeichnungen oder kundenverwaltete Schlüssel keine Erlebnisse und Assets abdecken, die Content Analytics unterliegen. Außerdem ist Content Analytics kein HIPAA-fähiger Dienst.
>

>[!IMPORTANT]
>
>Content Analytics unterstützt nur Funktionen auf Englisch.
>


>[!MORELIKETHIS]
>
>[Content Analytics-Berichte](report/report.md)
>[Konfigurieren von Content Analytics](config/configuration.md)
>[Berechnen von Bounces und Bounce-Raten in Customer Journey Analytics](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/calculating-bounces-bounce-rate-in-adobe-customer-journey-analytics-options-and-implications-12722?lang=de)
>

