---
title: Experience Platform Query Service-Daten (Distiller) und Datensätze exportieren
description: Beschreibt die Verwendung des Abfrage-Service (Data Distiller) und des Datensatzexports zum Exportieren von Daten.
solution: Customer Journey Analytics
feature: Use Cases
role: Admin
exl-id: 14a90758-91eb-4610-8802-1edfdb8b9689
TQID: 'https://experienceleague.adobe.com/J-5oxLDw4sLVFcXYQhN5cpTkH76C5wAfWFECrIydb-s'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
  - id: bf2b169f-d8b2-488a-97b9-f3bc9532e35c
    internal-label: Use cases
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: ff8dd2ce69882beaf23249929b0a3803dbec3550
workflow-type: tm+mt
source-wordcount: '3306'
ht-degree: 10%
---
# Abfrage-Service-Daten (Distiller) und Datensätze exportieren

In diesem Artikel wird beschrieben, wie die Kombination aus Experience Platform Query Service (Data Distiller) und Datensatzexport verwendet werden kann, um die folgenden [Anwendungsfälle für den Datenexport](overview.md) zu implementieren:

- Datenvalidierung
- Data Lake, Data Warehouse für BI-Tools
- Bereitschaft für künstliche Intelligenz und maschinelles Lernen.


Adobe Analytics kann diese Anwendungsfälle mithilfe seiner [Daten-Feeds](https://experienceleague.adobe.com/de/docs/analytics/export/analytics-data-feed/data-feed-overview)-Funktion implementieren. Daten-Feeds sind eine effektive Möglichkeit, Rohdaten aus Adobe Analytics zu exportieren. In diesem Artikel wird beschrieben, wie Sie einen ähnlichen Rohdatentyp aus Experience Platform exportieren können, damit Sie die oben genannten Anwendungsfälle implementieren können. Gegebenenfalls werden die in diesem Artikel beschriebenen Funktionen mit den Daten-Feeds von Adobe Analytics verglichen, um Unterschiede bei Daten und Prozessen zu verdeutlichen.

## Einführung

Der Datenexport mithilfe von Query Service (Data Distiller) und der Datensatzexport besteht aus:

- Definieren einer **geplanten Abfrage**, die die Daten für Ihren Daten-Feed als Ausgabedatensatz generiert ![Ausgabedatensatz](../assets/output-dataset.svg), mithilfe von **Abfrage-Service**.
- Definieren eines **geplanten Datensatzexports**, der den Ausgabedatensatz mithilfe eines **Datensatzexports** in ein Cloud-Speicher-Ziel exportiert.

![Daten-Feed](../assets/queryservice-export-datasets.png)


## Voraussetzungen

Stellen Sie sicher, dass Sie alle folgenden Anforderungen erfüllen, bevor Sie die in diesem Anwendungsfall beschriebenen Funktionen verwenden:

- Eine funktionierende Implementierung, die Daten im Data Lake von Experience Platform erfasst.
- Zugriff auf das Data Distiller-Add-on, um sicherzustellen, dass Sie berechtigt sind, Batch-Abfragen auszuführen. Die Begrenzung der Abfragezeile und die Ausführungszeitlimits hängen von Ihrer Berechtigung ab. Weitere Informationen finden Sie unter [Query Service Packaging](https://experienceleague.adobe.com/de/docs/experience-platform/query/packaging).
- Zugriff auf die Funktion zum Exportieren von Datensätzen, verfügbar, wenn Sie das Real-Time CDP Prime- oder Ultimate-Paket, Adobe Journey Optimizer oder Customer Journey Analytics erworben haben. Weitere Informationen finden Sie unter [Exportieren von Datensätzen an Cloud-Speicher-Ziele](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/ui/activate/export-datasets).
- Ein oder mehrere konfigurierte Ziele (z. B. Amazon S3, Google Cloud Storage), an die Sie die Rohdaten Ihres Daten-Feeds exportieren können.


## Abfrage-Service

Mit Experience Platform Query Service können Sie einen beliebigen Datensatz im Data Lake von Experience Platform abfragen und verbinden, als ob es sich um eine Datenbanktabelle handelt. Anschließend können Sie die Ergebnisse als neuen Datensatz erfassen, der beim Reporting oder für den Export weiter verwendet werden kann.

Sie können die Benutzeroberfläche des Abfrage-Services [&#128279;](https://experienceleague.adobe.com/de/docs/experience-platform/query/ui/overview), einen [Client, der über das PostgresQL-Protokoll verbunden ist](https://experienceleague.adobe.com/de/docs/experience-platform/query/clients/overview), oder [RESTful-APIs](https://experienceleague.adobe.com/de/docs/experience-platform/query/api/getting-started) verwenden, um Abfragen zu erstellen und zu planen, die die Daten für Ihren Daten-Feed erfassen.

### Abfrage erstellen

Sie können alle Funktionen von ANSI SQL für SELECT-Standardanweisungen und anderen eingeschränkten Befehlen verwenden, um Abfragen zu erstellen und auszuführen, die die Daten für Ihren Daten-Feed generieren. Weitere Informationen finden Sie unter [SQL-Syntax](https://experienceleague.adobe.com/de/docs/experience-platform/query/sql/syntax). Über diese SQL-Syntax hinaus unterstützt Adobe Folgendes:

- vordefinierte [Adobe-definierte Funktionen (ADF)](https://experienceleague.adobe.com/de/docs/experience-platform/query/sql/adobe-defined-functions), die Sie bei der Durchführung gängiger geschäftsbezogener Aufgaben im Zusammenhang mit im Experience Platform Data Lake gespeicherten Ereignisdaten unterstützen, einschließlich Funktionen für die [Sitzungserstellung](https://experienceleague.adobe.com/de/docs/analytics/components/virtual-report-suites/vrs-mobile-visit-processing) und [Zuordnung](https://experienceleague.adobe.com/de/docs/analytics/analyze/analysis-workspace/attribution/overview),
- mehrere integrierte [Spark SQL-Funktionen](https://experienceleague.adobe.com/de/docs/experience-platform/query/sql/spark-sql-functions),
- [Metadaten-PostgreSQL-Befehle](https://experienceleague.adobe.com/de/docs/experience-platform/query/sql/metadata),
- [Vorbereitete Anweisungen](https://experienceleague.adobe.com/de/docs/experience-platform/query/sql/prepared-statements).

#### Daten-Feed-Spalten

Die in Ihrer Abfrage verfügbaren XDM-Felder hängen vom Datensatzschema ab. Stellen Sie sicher, dass Sie das dem Datensatz zugrunde liegende Schema verstehen. Weitere Informationen finden Sie im Handbuch zur Benutzeroberfläche von [Datensätzen](https://experienceleague.adobe.com/de/docs/experience-platform/catalog/datasets/user-guide).

Informationen zum Definieren der Zuordnung zwischen den Daten-Feed-Spalten und XDM-Feldern finden Sie unter [Analytics-Feldzuordnung](https://experienceleague.adobe.com/de/docs/experience-platform/sources/connectors/adobe-applications/mapping/analytics). Informationen zum Verwalten von XDM-Ressourcen finden Sie auch in der Übersicht über die Benutzeroberfläche der [Schemata](https://experienceleague.adobe.com/de/docs/experience-platform/xdm/ui/overview#defining-xdm-fields).

Beispiel: Sie möchten *Seitenname* als Teil Ihres Daten-Feeds verwenden:

- Wählen Sie in der Adobe Analytics-Daten-Feed-Benutzeroberfläche **[!UICONTROL pagename]** als Spalte aus, die Sie Ihrer Daten-Feed-Definition hinzufügen möchten.
- Im Abfrage-Service schließen Sie `web.webPageDetails.name` aus dem Datensatz `sample_event_dataset_for_website_global_v1_1` (basierend auf dem Erlebnisereignis-Schema **für die Website (Global v1.1)**) in Ihre Abfrage ein. Weitere Informationen finden Sie in der Schemafeldgruppe [Web-Details](https://experienceleague.adobe.com/de/docs/experience-platform/xdm/field-groups/event/web-details).


#### Identitäten

In Experience Platform sind verschiedene Identitäten verfügbar. Stellen Sie beim Erstellen Ihrer Abfragen sicher, dass Sie Identitäten korrekt abfragen.


Häufig finden Sie Identitäten in einer separaten Feldergruppe. In einer Implementierung kann ECID (`ecid`) als Teil einer Feldergruppe mit einem `core`-Objekt definiert werden, das selbst Teil eines `identification`-Objekts ist (Beispiel: `_sampleorg.identification.core.ecid`). ECIDs sind in Ihren Schemata unterschiedlich organisiert.

Alternativ können Sie `identityMap` verwenden, um Identitäten abzufragen. `identityMap` ist vom Typ `Map` und verwendet eine [verschachtelte Datenstruktur](#nested-data-structure).

Weitere Informationen zum Definieren von Identitätsfeldern in Experience Platform finden Sie unter [Definieren von Identitätsfeldern in der Benutzeroberfläche](https://experienceleague.adobe.com/de/docs/experience-platform/xdm/ui/fields/identity).

Unter [Primäre Identifikatoren in Analytics-Daten](https://experienceleague.adobe.com/de/docs/experience-platform/sources/connectors/adobe-applications/analytics#primary-identifiers-in-analytics-data) erfahren Sie, wie Adobe Analytics-Identitäten bei Verwendung des Analytics-Quell-Connectors Experience Platform-Identitäten zugeordnet werden. Diese Zuordnung dient als Anleitung zum Einrichten Ihrer Identitäten, auch wenn Sie den Analytics-Quell-Connector nicht verwenden.


#### Daten und Identifizierung auf Trefferebene

Basierend auf der Implementierung werden Trefferdaten, die traditionell in Adobe Analytics erfasst werden, jetzt als Ereignisdaten mit Zeitstempel in Experience Platform gespeichert. Die folgende Tabelle wird aus der [Analytics-Feldzuordnung](https://experienceleague.adobe.com/de/docs/experience-platform/sources/connectors/adobe-applications/mapping/analytics#generated-mapping-fields) extrahiert und zeigt Beispiele für die Zuordnung trefferebenenspezifischer Adobe Analytics-Daten-Feed-Spalten zu den entsprechenden XDM-Feldern in Ihren Abfragen. Die Tabelle zeigt auch Beispiele dafür, wie Treffer, Besuche und Besucher mithilfe von XDM-Feldern identifiziert werden.

| Daten-Feed-Spalte | XDM-Feld | Typ | Beschreibung |
|---|---|---|---|
| `hitid_high` + `hitid_low` | `_id` | string | Eindeutige Kennung zur Identifizierung eines Treffers. |
| `hitid_low` | `_id` | string | Wird mit `hitid_high` verwendet, um einen Treffer eindeutig zu identifizieren. |
| `hitid_high` | `_id` | string | Wird mit `hitid_high` verwendet, um einen Treffer eindeutig zu identifizieren. |
| `hit_time_gmt` | `receivedTimestamp` | string | Der Zeitstempel des Treffers, basierend auf der UNIX®-Zeit. |
| `cust_hit_time_gmt` | `timestamp` | string | Dieser Zeitstempel wird nur in zeitstempelaktivierten Datensätzen verwendet. Dieser Zeitstempel wird mit dem Treffer gesendet, basierend auf der UNIX®-Zeit. |
| `visid_high` + `visid_low` | `identityMap` | Objekt | Eindeutige Kennung für einen Besuch. |
| `visid_high` + `visid_low` | `endUserIDs._experience.aaid.id` | string | Eindeutige Kennung für einen Besuch. |
| `visid_high` | `endUserIDs._experience.aaid.primary` | boolean | Wird mit `visid_low` verwendet, um einen Besuch eindeutig zu identifizieren. |
| `visid_high` | `endUserIDs._experience.aaid.namespace.code` | string | Wird mit `visid_low` verwendet, um einen Besuch eindeutig zu identifizieren. |
| `visid_low` | `identityMap` | Objekt | Wird mit `visid_high` verwendet, um einen Besuch eindeutig zu identifizieren. |
| `cust_visid` | `identityMap` | Objekt | Die Besucher-ID des Kunden. |
| `cust_visid` | `endUserIDs._experience.aacustomid.id` | Objekt | Die Besucher-ID des Kunden. |
| `cust_visid` | `endUserIDs._experience.aacustomid.primary` | boolean | Der Namespace-Code der Besucher-ID des Kunden. |
| `cust_visid` | `endUserIDs._experience.aacustomid.namespace.code` | string | Wird mit `visid_low` verwendet, um die Besucher-ID des Kunden eindeutig zu identifizieren. |
| `geo\_*` | `placeContext.geo.* ` | Zeichenfolge, Zahl | Geolokalisierungsdaten wie Land, Region, Stadt und andere |
| `event_list` | `commerce.purchases`, `commerce.productViews`, `commerce.productListOpens`, `commerce.checkouts`, `commerce.productListAdds`, `commerce.productListRemovals`, `commerce.productListViews`, `_experience.analytics.event101to200.*`, ..., `_experience.analytics.event901_1000.*` | string | Beim Treffer ausgelöste Standard-Commerce- und benutzerdefinierte Ereignisse. |
| `page_event` | `web.webInteraction.type` | string | Die Art des in der Bildanforderung gesendeten Treffers (Standardtreffer, angeklickter Download-Link, Exitlink oder benutzerspezifischer Link). |
| `page_event` | `web.webInteraction.linkClicks.value` | number | Die Art des in der Bildanforderung gesendeten Treffers (Standardtreffer, angeklickter Downloadlink, Exitlink oder benutzerspezifischer Link). |
| `page_event_var_1` | `web.webInteraction.URL` | string | Variable, die nur in Bildanforderungen zum Linktracking verwendet wird. Die Variable enthält die URL des angeklickten Downloadlinks, Exitlinks oder benutzerspezifischen Links. |
| `page_event_var_2` | `web.webInteraction.name` | string | Variable, die nur in Bildanforderungen zum Linktracking verwendet wird. Damit wird der benutzerdefinierte Name des Links aufgeführt, sofern angegeben. |
| `paid_search` | `search.isPaid` | boolean | Markierung, die gesetzt wird, wenn der Treffer mit der Paid Search-Erkennung übereinstimmt. |
| `ref_type` | `web.webReferrertype` | string | Eine numerische ID, die den Typ der Referenz für den Treffer darstellt. |

#### Spalten posten

Adobe Analytics-Daten-Feeds verwenden das Konzept der Spalten mit dem Präfix `post_`, bei denen es sich um Spalten handelt, die Daten nach der Verarbeitung enthalten. Weitere Informationen finden Sie in den [häufig gestellten Fragen zu Daten-Feeds](https://experienceleague.adobe.com/de/docs/analytics/export/analytics-data-feed/df-faq#post).

Daten, die über Experience Platform Edge Network (Web SDK, Mobile SDK, Server-API) in Datensätzen erfasst werden, verstehen sich nicht als `post_` Felder. Daher werden `post_` Daten-Feed-Spalten mit Präfixen und *nicht*-`post_` mit Präfixen denselben XDM-Feldern zugeordnet. Beispielsweise werden sowohl `page_url` als auch `post_page_url` Daten-Feed-Spalten demselben `web.webPageDetails.URL`-XDM-Feld zugeordnet.

Einen Überblick über die Unterschiede bei der Datenverarbeitung finden Sie unter [Vergleich der Datenverarbeitung zwischen Adobe Analytics und Customer Journey Analytics](https://experienceleague.adobe.com/de/docs/analytics-platform/using/compare-aa-cja/cja-aa-comparison/data-processing-comparisons).

Der Datentyp mit der Präfixspalte `post_` erfordert bei der Erfassung im Data Lake von Experience Platform jedoch erweiterte Umwandlungen, bevor er in einem Daten-Feed-Anwendungsfall erfolgreich verwendet werden kann. Die Durchführung dieser erweiterten Transformationen in Ihren Abfragen umfasst die Verwendung von [Adobe-definierten Funktionen](https://experienceleague.adobe.com/de/docs/experience-platform/query/sql/adobe-defined-functions) für die Sitzungserstellung, Attribution und Deduplizierung. Siehe [Beispiele](#examples) für die Verwendung dieser Funktionen.

#### Lookups

Zum Nachschlagen von Daten aus anderen Datensätzen verwenden Sie standardmäßige SQL-Funktionen (`WHERE`-Klausel, `INNER JOIN`, `OUTER JOIN` und andere).

#### Berechnungen

Um Berechnungen für Felder (Spalten) durchzuführen, verwenden Sie die standardmäßigen SQL-Funktionen (z. B. `COUNT(*)`) oder die [mathematischen und statistischen Operatoren und Funktionen](https://experienceleague.adobe.com/de/docs/experience-platform/query/sql/spark-sql-functions#math) von Spark SQL. Außerdem bieten [Fensterfunktionen](https://experienceleague.adobe.com/de/docs/experience-platform/query/sql/adobe-defined-functions#window-functions) Unterstützung beim Aktualisieren von Aggregationen und beim Zurückgeben einzelner Elemente für jede Zeile in einer sortierten Teilmenge. Siehe [Beispiele](#examples) für die Verwendung dieser Funktionen.

#### Verschachtelte Datenstruktur

Die Schemata, auf denen die Datensätze basieren, enthalten oft komplexe Datentypen, einschließlich verschachtelter Datenstrukturen. `identityMap` ist ein Beispiel für eine verschachtelte Datenstruktur. Unten finden Sie ein Beispiel für `identityMap`-Daten.

```json
{
   "identityMap":{
      "FPID":[
         {
            "id":"55613368189701342632255821452918751312",
            "authenticatedState":"ambiguous"
         }
      ],
      "CRM":[
         {
            "id":"2394509340-30453470347",
            "authenticatedState":"authenticated"
         }
      ]
   }
}
```

Sie können [`explode()` oder andere Array-Funktionen](https://experienceleague.adobe.com/de/docs/experience-platform/query/sql/spark-sql-functions#arrays) von Spark SQL verwenden, um zu den Daten in einer verschachtelten Datenstruktur zu gelangen, z. B.:

```sql
select explode(identityMap) from demosys_cja_ee_v1_website_global_v1_1 limit 15;
```

Alternativ können Sie mithilfe der Punktnotation auf einzelne Elemente verweisen. Zum Beispiel:

```sql
select identityMap.ecid from demosys_cja_ee_v1_website_global_v1_1 limit 15;
```

Weitere Informationen finden Sie unter [Arbeiten mit verschachtelten Datenstrukturen im Abfrage-Service](https://experienceleague.adobe.com/de/docs/experience-platform/query/key-concepts/nested-data-structures).


#### Beispiele

Für Abfragen:

- die Daten aus Datensätzen im Data Lake von Experience Platform verwenden,
- die zusätzlichen Funktionen von Adobe Defined Functions und/oder Spark SQL nutzen und
- die ähnliche Ergebnisse wie ein gleichwertiger Adobe Analytics-Daten-Feed liefert,

Siehe:

- [Abgebrochenes Durchsuchen](https://experienceleague.adobe.com/de/docs/experience-platform/query/use-cases/abandoned-browse)
- [Attributionsanalyse](https://experienceleague.adobe.com/de/docs/experience-platform/query/use-cases/attribution-analysis)
- [Bot-Filterung](https://experienceleague.adobe.com/de/docs/experience-platform/query/use-cases/bot-filtering)
- und andere [unterstützte Anwendungsfälle im Handbuch zu Query Service](https://experienceleague.adobe.com/de/docs/experience-platform/query/use-cases/overview).

Im Folgenden finden Sie ein Beispiel für die ordnungsgemäße Anwendung der Attribution auf Sitzungen. Es wird gezeigt, wie

- Verwenden Sie die letzten 90 Tage als Lookback,
- Fensterfunktionen wie Sitzungserstellung und/oder Attribution anwenden und
- schränken Sie die Ausgabe basierend auf `ingest_time` ein.

  +++ Details

  Um dies zu tun, müssen Sie…

  - Verwenden Sie eine Verarbeitungsstatustabelle, `checkpoint_log`, um den aktuellen Zeitpunkt im Vergleich zur letzten Aufnahme zu verfolgen. Weitere Informationen finden Sie in [diesem Handbuch](https://experienceleague.adobe.com/de/docs/experience-platform/query/key-concepts/incremental-load).
  - Deaktivieren Sie das Ablegen von Systemspalten, damit Sie `_acp_system_metadata.ingestTime` verwenden können.
  - Verwenden Sie eine innerste `SELECT`, um die Felder zu erfassen, die Sie verwenden möchten, und beschränken Sie die Ereignisse auf Ihren Lookback-Zeitraum für Sitzungs- und/oder Attributionsberechnungen. Beispiel: 90 Tage.
  - Verwenden Sie eine `SELECT` der nächsten Ebene, um Ihre Sitzungs- und/oder Attributionsfensterfunktionen und andere Berechnungen anzuwenden.
  - Um den Lookback auf die Ereignisse zu beschränken, die seit der letzten Verarbeitungszeit eingegangen sind, verwenden Sie `INSERT INTO` in Ihrer Ausgabetabelle. Hierfür filtern Sie nach `_acp_system_metadata.ingestTime ` im Vergleich zur letzten in Ihrer Verarbeitungsstatustabelle gespeicherten Zeit.

  Beispiel für **Funktionen des Sitzungsfensters**

  ```sql
  $$ BEGIN
     -- Disable dropping system columns
     set drop_system_columns=false; 
  
     -- Initialize variables
     SET @last_updated_timestamp = SELECT CURRENT_TIMESTAMP;
  
     -- Get the last processed batch ingestion time
     SET @from_batch_ingestion_time = SELECT coalesce(last_batch_ingestion_time, 'HEAD') 
        FROM checkpoint_log a 
        JOIN (
              SELECT MAX(process_timestamp) AS process_timestamp 
              FROM checkpoint_log
              WHERE process_name = 'data_feed' 
              AND process_status = 'SUCCESSFUL'
        ) b
        ON a.process_timestamp = b.process_timestamp;
  
     -- Get the last batch ingestion time
     SET @to_batch_ingestion_time = SELECT MAX(_acp_system_metadata.ingestTime) 
        FROM events_dataset;
  
     -- Sessionize the data and insert into data_feed.
     INSERT INTO data_feed
     SELECT *
     FROM (
        SELECT
              userIdentity,
              timestamp,
              SESS_TIMEOUT(timestamp, 60 * 30) OVER (
                 PARTITION BY userIdentity
                 ORDER BY timestamp
                 ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
              ) AS session_data,
              page_name,
              ingest_time
        FROM (
              SELECT
                 userIdentity,
                 timestamp,
                 web.webPageDetails.name AS page_name,
                 _acp_system_metadata.ingestTime AS ingest_time
              FROM events_dataset
              WHERE timestamp >= current_date - 90
        ) AS a
        ORDER BY userIdentity, timestamp ASC
     ) AS b
     WHERE b.ingest_time >= @from_batch_ingestion_time;
  
     -- Update the checkpoint_log table
     INSERT INTO checkpoint_log
     SELECT
        'data_feed' process_name,
        'SUCCESSFUL' process_status,
        cast(@to_batch_ingestion_time AS string) last_batch_ingestion_time,
        cast(@last_updated_timestamp AS TIMESTAMP) process_timestamp
  END
  $$;
  ```

  Beispiel für **Funktionen des Attributionsfensters**

  ```sql
  $$ BEGIN
   SET drop_system_columns=false;
  
  -- Initialize variables
   SET @last_updated_timestamp = SELECT CURRENT_TIMESTAMP;
  
  -- Get the last processed batch ingestion time 1718755872325
   SET @from_batch_ingestion_time =
       SELECT coalesce(last_snapshot_id, 'HEAD')
       FROM checkpoint_log a
       JOIN (
           SELECT MAX(process_timestamp) AS process_timestamp
           FROM checkpoint_log
           WHERE process_name = 'data_feed'
           AND process_status = 'SUCCESSFUL'
       ) b
       ON a.process_timestamp = b.process_timestamp;
  
   -- Get the last batch ingestion time 1718758687865
   SET @to_batch_ingestion_time =
       SELECT MAX(_acp_system_metadata.ingestTime)
       FROM demo_data_trey_mcintyre_midvalues;
  
   -- Sessionize the data and insert into new_sessionized_data
   INSERT INTO new_sessionized_data
   SELECT *
   FROM (
       SELECT
           _id,
           timestamp,
           struct(User_Identity,
           cast(SESS_TIMEOUT(timestamp, 60 * 30) OVER (
               PARTITION BY User_Identity
               ORDER BY timestamp
               ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
           ) as string) AS SessionData,
           to_timestamp(from_unixtime(ingest_time/1000, 'yyyy-MM-dd HH:mm:ss')) AS IngestTime,      
           PageName,
           first_url,
           first_channel_type
             ) as _demosystem5
       FROM (
           SELECT
               _id,
               ENDUSERIDS._EXPERIENCE.MCID.ID as User_Identity,
               timestamp,
               web.webPageDetails.name AS PageName,
              attribution_first_touch(timestamp, '', web.webReferrer.url) OVER (PARTITION BY ENDUSERIDS._EXPERIENCE.MCID.ID ORDER BY timestamp ASC ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING).value AS first_url,
              attribution_first_touch(timestamp, '',channel.typeAtSource) OVER (PARTITION BY ENDUSERIDS._EXPERIENCE.MCID.ID ORDER BY timestamp ASC ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING).value AS first_channel_type,
               _acp_system_metadata.ingestTime AS ingest_time
           FROM demo_data_trey_mcintyre_midvalues
           WHERE timestamp >= current_date - 90
       )
       ORDER BY User_Identity, timestamp ASC    
   )
   WHERE _demosystem5.IngestTime >= to_timestamp(from_unixtime(@from_batch_ingestion_time/1000, 'yyyy-MM-dd HH:mm:ss'));
  
  -- Update the checkpoint_log table
  INSERT INTO checkpoint_log
  SELECT
     'data_feed' as process_name,
     'SUCCESSFUL' as process_status,
     cast(@to_batch_ingestion_time AS string) as last_snapshot_id,
     cast(@last_updated_timestamp AS timestamp) as process_timestamp;
  
  END
  $$;
  ```

  +++


### Abfrage planen

Um sicherzustellen, dass die Abfrage ausgeführt wird und die Ergebnisse in Ihrem bevorzugten Intervall generiert werden, planen Sie die Abfrage.

#### Verwenden des Abfrage-Editors

Sie können eine Abfrage mit dem Abfrage-Editor planen. Beim Planen der Abfrage definieren Sie einen Ausgabedatensatz. Weitere Informationen finden Sie unter [Abfragezeitpläne](https://experienceleague.adobe.com/de/docs/experience-platform/query/ui/query-schedules).


#### Verwenden der Abfrage-Service-API

Alternativ können Sie die RESTful-APIs verwenden, um eine Abfrage zu definieren und einen Zeitplan für die Abfrage festzulegen. Weitere Informationen finden Sie im [Handbuch zur Abfrage-Service-API](https://experienceleague.adobe.com/de/docs/experience-platform/query/api/getting-started).
Stellen Sie sicher, dass Sie den Ausgabedatensatz als Teil der optionalen Eigenschaft `ctasParameters` definieren, wenn Sie die Abfrage erstellen ([Abfrage erstellen](https://developer.adobe.com/experience-platform-apis/references/query-service#operation/createQuery)) oder den Zeitplan für eine Abfrage erstellen [Geplante Abfrage erstellen](https://developer.adobe.com/experience-platform-apis/references/query-service#operation/createSchedule).



## Exportieren von Datensätzen

Erstellen und planen Sie Ihre Abfrage und überprüfen Sie die Ergebnisse, um die Rohdatensätze in Cloud-Speicher-Ziele zu exportieren. Dieser Export wird in der Terminologie von Experience Platform-Zielen als Datensatzexportziele bezeichnet. Einen Überblick finden Sie unter [Exportieren von Datensätzen an Cloud-Speicher-Ziele](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/ui/activate/export-datasets).

Die folgenden Cloud-Speicherziele werden unterstützt:

- [Azure Data Lake Storage Gen2](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/catalog/cloud-storage/adls-gen2)
- [Data Landing Zone](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/catalog/cloud-storage/data-landing-zone)
- [Google Cloud Storage](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/catalog/cloud-storage/google-cloud-storage)
- [Amazon S3](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/catalog/cloud-storage/amazon-s3)
- [Azure Blob](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/catalog/cloud-storage/azure-blob)
- [SFTP](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/catalog/cloud-storage/sftp)


### Experience Platform-Benutzeroberfläche

Sie können den Export Ihrer Ausgabedatensätze über die Experience Platform-Benutzeroberfläche exportieren und planen. In diesem Abschnitt werden die beteiligten Schritte beschrieben.

#### Select-Ziel

Bestimmen Sie, an welches Cloud-Speicher-Ziel Sie den Ausgabedatensatz exportieren möchten. Wählen Sie dann [das Ziel aus](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/ui/activate/export-datasets#select-destination). Wenn Sie noch kein Ziel für Ihren bevorzugten Cloud-Speicher konfiguriert haben, müssen Sie [eine neue Zielverbindung erstellen](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/ui/connect-destination).

Beim Konfigurieren eines Ziels haben Sie folgende Möglichkeiten

- den Dateityp definieren (JSON oder Parquet),
- ob die resultierende Datei komprimiert werden soll oder nicht, und
- Ob eine Manifestdatei eingeschlossen werden soll oder nicht.


#### Datensatz auswählen

Wenn Sie das Ziel ausgewählt haben, müssen Sie im nächsten Schritt **[!UICONTROL Select-Datensätze]** Ihren Ausgabedatensatz aus der Liste der Datensätze auswählen. Wenn Sie mehrere geplante Abfragen erstellt haben und die Ausgabedatensätze an dasselbe Cloud-Speicher-Ziel gesendet werden sollen, können Sie die entsprechenden Ausgabedatensätze auswählen. Weitere Informationen finden Sie unter [Datensätze in Select](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/ui/activate/export-datasets#select-datasets).

#### Planen des Datensatzexports

Schließlich möchten Sie den Datensatzexport im Rahmen des Schritts **[!UICONTROL Planung]** planen. Definieren Sie in diesem Schritt den Zeitplan und ob der Ausgabedatensatz-Export inkrementell ist. Weitere Informationen finden Sie unter [Planen des Datensatzexports](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/ui/activate/export-datasets#scheduling).


#### Letzte Schritte

[Überprüfen](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/ui/activate/export-datasets#review) Sie Ihre Auswahl und beginnen Sie, Ihren Ausgabedatensatz nach Bedarf an das Cloud-Speicher-Ziel zu exportieren.

[Überprüfen](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/ui/activate/export-datasets#verify) eines erfolgreichen Datenexports. Beim Exportieren von Datensätzen erstellt Experience Platform eine oder mehrere `.json` oder `.parquet` Dateien am Speicherort Ihres Ziels. Neue Dateien werden voraussichtlich entsprechend dem von Ihnen eingerichteten Exportzeitplan an Ihrem Speicherort abgelegt. Experience Platform erstellt eine Ordnerstruktur an dem Speicherort, den Sie als Teil des ausgewählten Ziels angegeben haben, und legt dort die exportierten Dateien ab. Für jeden Exportzeitpunkt wird ein neuer Ordner nach dem Muster erstellt: `folder-name-you-provided/datasetID/exportTime=YYYYMMDDHHMM`. Der standardmäßige Dateiname wird nach dem Zufallsprinzip generiert, was sicherstellt, dass die Namen von exportierten Dateien eindeutig sind.

### Flow Service-API

Alternativ können Sie den Export von Ausgabedatensätzen mithilfe von APIs exportieren und planen. Die beteiligten Schritte werden in [Exportieren von Datensätzen mithilfe der Flow Service-API](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/api/export-datasets) dokumentiert.

#### Erste Schritte

Um Datensätze zu exportieren, stellen Sie sicher, dass Sie über die [erforderlichen Berechtigungen](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/api/export-datasets#permissions) verfügen. Überprüfen Sie außerdem, ob das Ziel, an das Sie Ihren Ausgabedatensatz senden möchten, das Exportieren von Datensätzen unterstützt. Anschließend müssen Sie [&#x200B; die Werte für die erforderlichen und optionalen Kopfzeilen](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/api/export-datasets#gather-values-headers) erfassen, die Sie in den API-Aufrufen verwenden. Außerdem müssen Sie [&#x200B; die Verbindungsspezifikations- und Flussspezifikations-IDs des Ziels &#x200B;](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/api/export-datasets#gather-connection-spec-flow-spec) identifizieren, an das Sie Datensätze exportieren möchten.

#### Abrufen zulässiger Datensätze

Mit der API [`GET /connectionSpecs/{id}/configs`](https://developer.adobe.com/experience-platform-apis/references/destinations#operation/getDatasets) können Sie [eine Liste der für den Export geeigneten Datensätze abrufen](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/api/export-datasets#retrieve-list-of-available-datasets) und überprüfen, ob Ihr Ausgabedatensatz Teil dieser Liste ist.


#### Quellverbindung erstellen

Als Nächstes müssen Sie [eine Quellverbindung](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/api/export-datasets#create-source-connection) für den Ausgabedatensatz unter Verwendung seiner eindeutigen ID erstellen, die Sie an das Cloud-Speicher-Ziel exportieren möchten. Sie verwenden die API [`POST /sourceConnections`](https://developer.adobe.com/experience-platform-apis/references/destinations#operation/postSourceConnection).

#### Beim Ziel authentifizieren (Basisverbindung erstellen)

Um sich zu authentifizieren und die Anmeldeinformationen sicher in Ihrem Cloud-Speicher-Ziel zu speichern, [erstellen Sie eine Basisverbindung](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/api/export-datasets#create-base-connection) mithilfe der [`POST /targetConnection`](https://developer.adobe.com/experience-platform-apis/references/destinations#operation/postTargetConnection)-API.


#### Exportparameter angeben

Als Nächstes müssen Sie [eine zusätzliche Zielverbindung erstellen, die die Exportparameter](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/api/export-datasets#create-target-connection) für Ihren Ausgabedatensatz speichert, und dabei erneut die API [`POST /targetConnection`](https://developer.adobe.com/experience-platform-apis/references/destinations#operation/postTargetConnection) verwenden. Zu diesen Exportparametern gehören Speicherort, Dateiformat, Komprimierung und mehr.

#### Einrichten eines Datenflusses

Um sicherzustellen, dass Ihr Ausgabedatensatz in Ihr Cloud-Speicher-Ziel exportiert wird, [richten Sie den Datenfluss](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/api/export-datasets#create-dataflow) mithilfe der [`POST /flows`](https://developer.adobe.com/experience-platform-apis/references/destinations#operation/postFlow)-API ein. In diesem Schritt können Sie den Zeitplan für den Export mithilfe des Parameters `scheduleParams` definieren.

#### Validieren eines Datenflusses

Um [erfolgreiche Ausführungen Ihres Datenflusses zu überprüfen](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/api/export-datasets#get-dataflow-runs), verwenden Sie die [`GET /runs`](https://developer.adobe.com/experience-platform-apis/references/destinations#operation/getFlowRuns)-API und geben Sie die Datenfluss-ID als Abfrageparameter an. Diese Datenfluss-ID ist eine Kennung, die beim Einrichten des Datenflusses zurückgegeben wird.

[Überprüfen](https://experienceleague.adobe.com/de/docs/experience-platform/destinations/ui/activate/export-datasets#verify) eines erfolgreichen Datenexports. Beim Exportieren von Datensätzen erstellt Experience Platform eine oder mehrere `.json` oder `.parquet` Dateien am Speicherort Ihres Ziels. Neue Dateien werden voraussichtlich entsprechend dem von Ihnen eingerichteten Exportzeitplan an Ihrem Speicherort abgelegt. Experience Platform erstellt eine Ordnerstruktur an dem Speicherort, den Sie als Teil des ausgewählten Ziels angegeben haben, und legt dort die exportierten Dateien ab. Für jeden Exportzeitpunkt wird ein neuer Ordner nach dem Muster erstellt: `folder-name-you-provided/datasetID/exportTime=YYYYMMDDHHMM`. Der Standard-Dateiname wird zufällig generiert und stellt sicher, dass die Namen exportierter Dateien eindeutig sind.

## Zusammenfassung

Das Emulieren der Adobe Analytics-Daten-Feed-Funktion bedeutet, dass geplante Abfragen mithilfe des Abfrage-Service eingerichtet und die Ergebnisse dieser Abfragen in geplanten Datensatzexporten verwendet werden.

>[!IMPORTANT]
>
>In diesem Anwendungsfall sind zwei Planer involviert. Um das ordnungsgemäße Funktionieren der emulierten Daten-Feed-Funktionen zu gewährleisten, stellen Sie sicher, dass die im Abfrage-Service konfigurierten Zeitpläne und Datenexporte nicht stören.
