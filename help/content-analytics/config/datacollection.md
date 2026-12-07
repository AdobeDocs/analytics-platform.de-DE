---
title: Datenerfassung in Content Analytics
description: Erfahren Sie, wie Daten in Content Analytics erfasst werden.
solution: Customer Journey Analytics
feature: Content Analytics
role: Admin
exl-id: 584587e6-45fd-4fc3-a7a6-6685481ddee7
TQID: https://experienceleague.adobe.com/B2j6BrXAHMu-3LKI61LbK01i-UdpMlELsqYSfAWYDCo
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
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: d46b652e5cc3179fe9d76e67a7abe8e38bbe008d
workflow-type: tm+mt
source-wordcount: '1297'
ht-degree: 36%
---

# Datenerfassung in Content Analytics

In diesem Artikel wird ausführlich erläutert, wie Content Analytics Daten erfasst.

>[!IMPORTANT]
>
>Wenn Sie Adobe Content Analytics konfigurieren und implementieren und effektiv mit der Erfassung von Inhaltsanalysedaten beginnen, stellen Sie sicher, dass Ihre Konfiguration keine personenbezogenen Daten an Content Analytics sendet.
>Sie sollten auch sicherstellen, dass sensible personenbezogene Daten nicht über Content Analytics erfasst, verarbeitet oder gespeichert werden.
>Um sicherzustellen, dass die erfassten Informationen für Content Analytics geeignet sind und den Datenschutzanforderungen Ihres Unternehmens entsprechen, überprüfen Sie Ihre Konfiguration, bevor Sie die Datenerfassung aktivieren.
>


## Definitionen

Die folgenden Definitionen werden in diesem Artikel verwendet:

* **Erfahrung**:
  * Für den **Web**-Kanal wird ein Erlebnis als Textinhalt auf einer gesamten Web-Seite definiert. Für die Datenerfassung zeichnet Content Analytics die Erlebnis-ID auf, die auf der Seiten-URL basiert. Später wird der Text auf der Seite über den Abrufdienst erfasst.
  * Für den **Mobile**-Kanal wird ein Erlebnis in der Mobile App mithilfe der Content Analytics-Erweiterung für Adobe Experience Platform Mobile SDK definiert und verfolgt.
* **Erlebnis-ID**:
  * Für den Webkanal ist die Erlebnis-ID eine eindeutige Kombination aus relevanter URL (Basis-URL plus alle Parameter, die den Inhalt auf der Seite steuern) und [Erlebnisversion](manual.md#versioning).
    * Sie geben im Rahmen der [Konfiguration](configuration.md) an, welche Parameter für eine bestimmte vollständige URL relevant sind.
    * Sie definieren eine [Versionskennung](manual.md#versioning), damit Sie Änderungen an Ihren Erlebnissen ordnungsgemäß erfassen können.
  * Für den **mobilen**-Kanal ist die Erlebnis-ID der Rückgabewert von unter Verwendung des `registerExperience`-API-Aufrufs.
* **Asset**: Ein Bild. Content Analytics zeichnet die Asset-URL auf.
* **Asset-ID**: Die URL des Assets.
* **Relevante URL**: Die Basis-URL plus alle Parameter, die den Inhalt auf der Seite steuern.


## Funktionalität

Content Analytics benötigt die Experience Platform Edge Network Web SDK (für den Webkanal) und die Experience Platform Edge Network Mobile SDK (für den mobilen Kanal), um Inhaltsereignisdaten zu erfassen. Diese Ereignisdaten werden mithilfe von Experience Platform Edge Network (Web SDK, Mobile SDK oder Server-API) oder einem Analytics-Quell-Connector wie Adobe AppMeasurement mit vorhandenen Verhaltensdaten kombiniert.

Die Content Analytics-Bibliothek erfasst Daten in folgenden Fällen:

* Content Analytics ist in der Tag-Bibliothek enthalten, die auf der Seite geladen oder in der Mobile App verwendet wird.
* Die Seiten-URL und die Asset-URL werden in der [Content Analytics-Web-Erweiterung](https://experienceleague.adobe.com/de/docs/experience-platform/tags/extensions/client/content-analytics/overview){target="_blank"} konfiguriert, die Teil der enthaltenen Tag-Bibliothek ist.
* Die Asset-URL, der Asset-Speicherort oder der Erlebnisspeicherort sind in der [Content Analytics Mobile-Erweiterung](https://developer.adobe.com/client-sdks/solution/adobe-content-analytics/) nicht ausgeschlossen.

### Erlebnisse

Content Analytics stellt die öffentliche Version einer Seite bereit, die aus ihrer URL resultiert.

Wenn Personalisierung oder dynamische Inhalte durch Parameter in relevanten URL-Einstellungen implementiert werden (z. B. Abfrageparameter), werden die verschiedenen Erlebnisse erfasst, die aus dieser Personalisierung oder dynamischen Inhalten resultieren.

Erlebnisse, die aus Personalisierung oder dynamischen Inhalten resultieren, die auf Profilen, Cookies oder DOM-Änderungen basieren, werden nicht erfasst.


### Assets

Assets werden basierend auf den Asset-URLs dargestellt, die sich in der HTML befinden, wenn eine Seite aufgerufen wird.

Assets, deren URL im HTML einer Seite angezeigt wird, werden bei jedem Besuch gesucht und gezählt. Bilder, die aufgrund von Personalisierung oder dynamischen Inhalten auf einer Version einer Seite, aber nicht auf einer anderen Seite angezeigt werden, werden also weiterhin angezeigt, dargestellt und gezählt.




## Content Analytics-Ereignis

In diesem Abschnitt werden die Besonderheiten für Web-Content Analytics-Ereignisse beschrieben. Siehe [Erlebnis-Tracking](https://developer.adobe.com/client-sdks/solution/adobe-content-analytics/experience-tracking) für Details zu mobilen Content Analytics-Ereignissen.
Ein Content Analytics-Ereignis besteht aus:

* Standardfeldern
  * Zeitstempel
  * Identität
* Erlebnisansichten (sofern vorhanden und konfiguriert)
* Erlebnisklicks (sofern vorhanden und konfiguriert)
* Asset-Ansichten (sofern vorhanden und konfiguriert)
* Asset-Klicks (sofern vorhanden und konfiguriert)

Content Analytics-Ereignisse werden erfasst als eine Abfolge:

1. Eine [aufgezeichnete Ansicht oder ein aufgezeichneter Klick](#recorded-view-or-click).
1. Ein [Trigger zum Senden eines Content Analytics-Ereignisses](#trigger-to-send-a-content-analytics-event).

Content Analytics erfasst Daten in dieser Sequenz, anstatt eine Ansicht zu erfassen oder separat von der Erfassung des Ereignisses zu klicken, das unmittelbar auf diese Ansicht oder diesen Klick folgt. Diese Methode zur Erfassung von Content Analytics-Daten reduziert auch die Menge der erfassten Daten.

### Aufgezeichnete Ansicht oder Klick

Eine Asset-Ansicht wird in folgenden Fällen aufgezeichnet:

* Das Asset wurde gemäß der Konfiguration der Content Analytics Erweiterung nicht ausgeschlossen.
* Das Asset wird zu 75 % angezeigt.
* Dieses Asset wurde für diese Seite noch nicht aufgezeichnet.

Ein Asset-Klick wird in folgenden Fällen aufgezeichnet:

* Das Asset wurde angezeigt.
* Das Asset wurde gemäß der Konfiguration der Content Analytics-Erweiterung nicht ausgeschlossen.
* Das Asset wird angeklickt. Um auch die Ziel-URL für das Asset aufzuzeichnen, ist ein Link zum Asset erforderlich, und auf diesen Link wird geklickt.

Eine Erlebnisansicht wird in folgenden Fällen aufgezeichnet:

* Erlebnisse sind in der Content Analytics-Konfiguration aktiviert.

Ein Erlebnisklick wird in folgendem Fall aufgezeichnet:

* Mit jedem Klick auf einen aktivierten Link wird ein Erlebnis Trigger.


### Trigger zum Senden eines Content Analytics-Ereignisses

Um die Anzahl der von der Seite gesendeten Netzwerkanfragen zu reduzieren, sammelt Content Analytics Informationen, sendet diese jedoch nicht sofort. Informationen zu Inhaltsinteraktionen werden erfasst und ein Ereignis, das diese Informationen enthält, wird nur gesendet, wenn einer der folgenden Trigger auftritt:

* Web SDK oder Adobe AppMeasurement senden ein Ereignis.
* Die Sichtbarkeit ändert sich auf ausgeblendet, zum Beispiel:
  * Die Seite wird entladen.
  * Die Registerkarte wird gewechselt.
  * Der Browser wird minimiert.
  * Der Browser wird geschlossen.
  * Der Bildschirm wird gesperrt.
* Die URL ändert sich, was zu einer Änderung der relevanten URL führt.
* Aufgezeichnete und versandbereite Asset-Ansichten überschreiten 32.

>[!NOTE]
>
>Die zusätzlichen Content Analytics-Ereignisse wirken sich auf jede Absprungratendefinition aus, die auf der Anzahl der Ereignisse in einer Sitzung oder einer Seite basiert.
>

## Identitäten

In diesem Abschnitt wird erläutert, wie Content Analytics mit Identitäten umgeht.

### Web

Content Analytics verarbeitet Identitäten für den Webkanal wie folgt:

* ECID wird im Abschnitt „`identityMap`“ des Content Analytics-Schemas automatisch gefüllt.
* Wenn Sie andere Identitätswerte in der `identityMap` benötigen, müssen Sie diese Werte im `onBeforeEventSend`-Rückruf innerhalb der Web SDK-Erweiterung festlegen.
* Feldbasiertes Stitching wird nicht unterstützt, da das Schema vom System verwaltet wird. Um das feldbasierte Stitching zu unterstützen, können Sie dem Schema kein weiteres Feld hinzufügen.


Um sicherzustellen, dass Content Analytics-Identitätsdaten und Web-SDK-Identitätsdaten auf Feldebene korrekt zugeordnet sind, ändern Sie die Web-SDK [ein , bevor Sie einen Callback für den Ereignisversand](https://experienceleague.adobe.com/en/docs/experience-platform/collection/js/commands/configure/onbeforeeventsend){target="_blank"} senden.

1. Navigieren Sie zu Ihrer **[!UICONTROL Tags]**-Eigenschaft, die die Adobe Experience Platform Web SDK-Erweiterung und die Adobe Content Analytics-Erweiterung enthält.
1. Wählen Sie ![Stecker](/help/assets/icons/Plug.svg) **[!UICONTROL Erweiterungen]** aus.
1. Wählen Sie die Erweiterung **[!UICONTROL Adobe Experience Platform Web SDK]** aus.
1. Wählen Sie **[!UICONTROL Konfigurieren]** aus.
1. Scrollen Sie im Abschnitt **[!UICONTROL SDK-Instanzen]** nach unten zu **[!UICONTROL Datenerfassung]** - **[!UICONTROL On before event send callback]**.

   ![On before event send callback](/help/content-analytics/assets/onbeforeeventsendcallback.png)

1. Wählen Sie **[!UICONTROL &lt;/> Provide on before event send callback code]** aus.
1. Fügen Sie folgenden Code hinzu:

   ```JavaScript
   window.adobeContentAnalytics?.forwardEvent(content);
   
   content.xdm.identityMap = _satellite.getVar('identityMap');
   if ((content.xdm.eventType === "content.contentEngagement") && (_satellite.getVar('identityMap') != null)) {
      return true;
   }
   ```

   ![On before event send callback](/help/content-analytics/assets/onbeforeeventsendcallbackcode.png)

1. Klicken Sie auf **[!UICONTROL Speichern]**, um den Code zu speichern.
1. Klicken Sie auf **[!UICONTROL Speichern]**, um die Erweiterung zu speichern.
1. [Veröffentlichen](https://experienceleague.adobe.com/de/docs/experience-platform/tags/publish/overview) Sie die Änderungen an Ihrer Tags-Eigenschaft.


### Mobile

Weitere Informationen zum Arbeiten mit Identitäten in Ihrer Mobile App finden Sie unter der [Identity for Experience Cloud ID Service-Erweiterung](https://developer.adobe.com/client-sdks/home/base/mobile-core/identity/) und der [Identity for Edge Network Mobile-Erweiterung](https://developer.adobe.com/client-sdks/edge/identity-for-edge-network/).

Sobald sich die Identität in der Mobile App ändert, wird der aktuelle [Batch](https://developer.adobe.com/client-sdks/solution/adobe-content-analytics/#batching-settings) von Content Analytics-Daten zurückgesetzt, um eine neue Erfassung von Content Analytics-Daten für die neue Identität zu starten.

## Schemata

Experience Platform erfasst Content Analytics-Daten in Datensätzen basierend auf bestimmten Content Analytics-Schemata. Referenzschemata sind öffentlich verfügbar:

* [Schema digitaler Assets](https://github.com/adobe/xdm/blob/master/components/classes/digital-asset.schema.json)
* [Schema der digitalen Erlebnisse](https://github.com/adobe/xdm/blob/master/components/classes/digital-experience.schema.json)
* [Inhaltsschema für Erlebnisereignisse](https://github.com/adobe/xdm/blob/master/components/fieldgroups/experience-event/experienceevent-content.schema.json)
