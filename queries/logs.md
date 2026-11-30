# Consultas del índice de logs

Índice: `opensearch_dashboards_sample_data_logs`. Para crearlo en Dashboards, abrir **Add sample data** y agregar **Sample web logs**. Cada bloque de esta sección se ejecuta por separado desde **Dev Tools**.

## Conteo y un documento JSON

```http
GET opensearch_dashboards_sample_data_logs/_count
```

```http
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 1
}
```

## Mapping y settings

```http
GET opensearch_dashboards_sample_data_logs/_mapping
```

```http
GET opensearch_dashboards_sample_data_logs/_settings
```

El mapping permite comprobar los campos `host.keyword`, `response.keyword` y `geo.src` antes de usarlos en filtros o agregaciones.

## Filtrar por host

Se usa un host presente en el dataset. `web-server-01` no está en la muestra original y solo funcionaría si se carga un registro con ese valor.

```http
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 1,
  "query": {
    "term": {
      "host.keyword": "artifacts.opensearch.org"
    }
  }
}
```

## Facetas por host y respuesta HTTP

```http
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "aggs": {
    "por_host": {
      "terms": { "field": "host.keyword", "size": 20 }
    },
    "por_response": {
      "terms": { "field": "response.keyword", "size": 20 }
    }
  }
}
```

## Filtro más agregación

Filtra respuestas `404` y agrupa los resultados por país de origen:

```http
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "query": {
    "bool": {
      "filter": [
        { "term": { "response.keyword": "404" } }
      ]
    }
  },
  "aggs": {
    "paises_404": {
      "terms": { "field": "geo.src", "size": 20 }
    }
  }
}
```

## Las mismas peticiones desde la terminal

Con el despliegue de este repositorio se usa **HTTPS** y la contraseña de `.env`. El parámetro `-k` acepta el certificado autofirmado del entorno local:

```bash
set -a; source .env; set +a
INDEX=opensearch_dashboards_sample_data_logs
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" "https://localhost:9200/${INDEX}/_count?pretty"
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" "https://localhost:9200/${INDEX}/_search?size=1&pretty"
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" "https://localhost:9200/${INDEX}/_mapping?pretty"
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" "https://localhost:9200/${INDEX}/_settings?pretty"
```

Un filtro por host enviado como JSON:

```bash
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" \
  -X GET "https://localhost:9200/${INDEX}/_search?pretty" \
  -H "Content-Type: application/json" \
  -d '{"size":1,"query":{"term":{"host.keyword":"artifacts.opensearch.org"}}}'
```

Agregaciones por host y respuesta HTTP desde `curl`:

```bash
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" \
  -X GET "https://localhost:9200/${INDEX}/_search?pretty" \
  -H "Content-Type: application/json" \
  -d '{"size":0,"aggs":{"por_host":{"terms":{"field":"host.keyword","size":20}},"por_response":{"terms":{"field":"response.keyword","size":20}}}}'
```

Filtro `404` más agregación por país desde `curl`:

```bash
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" \
  -X GET "https://localhost:9200/${INDEX}/_search?pretty" \
  -H "Content-Type: application/json" \
  -d '{"size":0,"query":{"bool":{"filter":[{"term":{"response.keyword":"404"}}]}},"aggs":{"paises_404":{"terms":{"field":"geo.src","size":20}}}}'
```

## Respuestas JSON completas

### Conteo de logs

`GET .../_count` devolvió 14.074 registros.

```json
{
  "count": 14074,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  }
}
```

### Un log

`GET .../_search` con `size: 1` devolvió un log completo. `hits.total.relation` es `gte`: el valor 10.000 es un límite, no el total exacto.

```json
{
  "took": 5,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 10000,
      "relation": "gte"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "opensearch_dashboards_sample_data_logs",
        "_id": "Ab7PKqIBIAaPBCheH8dj",
        "_score": 1.0,
        "_source": {
          "agent": "Mozilla/5.0 (X11; Linux x86_64; rv:6.0a1) Gecko/20110421 Firefox/6.0a1",
          "bytes": 6219,
          "clientip": "223.87.60.27",
          "extension": "deb",
          "geo": {
            "srcdest": "IN:US",
            "src": "IN",
            "dest": "US",
            "coordinates": {
              "lat": 39.41042861,
              "lon": -88.8454325
            }
          },
          "host": "artifacts.opensearch.org",
          "index": "opensearch_dashboards_sample_data_logs",
          "ip": "223.87.60.27",
          "machine": {
            "ram": 8589934592,
            "os": "win 8"
          },
          "memory": null,
          "message": "223.87.60.27 - - [2018-07-22T00:39:02.912Z] \"GET /opensearch/opensearch-1.0.0.deb_1 HTTP/1.1\" 200 6219 \"-\" \"Mozilla/5.0 (X11; Linux x86_64; rv:6.0a1) Gecko/20110421 Firefox/6.0a1\"",
          "phpmemory": null,
          "referer": "http://twitter.com/success/wendy-lawrence",
          "request": "/opensearch/opensearch-1.0.0.deb",
          "response": 200,
          "tags": [
            "success",
            "info"
          ],
          "timestamp": "2026-11-22T00:39:02.912Z",
          "url": "https://artifacts.opensearch.org/downloads/opensearch/opensearch-1.0.0.deb_1",
          "utc_time": "2026-11-22T00:39:02.912Z",
          "event": {
            "dataset": "sample_web_logs"
          }
        }
      }
    ]
  }
}
```

### Mapping

El mapping confirma `host.keyword`, `response.keyword` y `geo.src`, los campos usados para filtrar y agrupar.

```json
{
  "opensearch_dashboards_sample_data_logs": {
    "mappings": {
      "properties": {
        "@timestamp": {
          "type": "alias",
          "path": "timestamp"
        },
        "agent": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 256
            }
          }
        },
        "bytes": {
          "type": "long"
        },
        "clientip": {
          "type": "ip"
        },
        "event": {
          "properties": {
            "dataset": {
              "type": "keyword"
            }
          }
        },
        "extension": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 256
            }
          }
        },
        "geo": {
          "properties": {
            "coordinates": {
              "type": "geo_point"
            },
            "dest": {
              "type": "keyword"
            },
            "src": {
              "type": "keyword"
            },
            "srcdest": {
              "type": "keyword"
            }
          }
        },
        "host": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 256
            }
          }
        },
        "index": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 256
            }
          }
        },
        "ip": {
          "type": "ip"
        },
        "machine": {
          "properties": {
            "os": {
              "type": "text",
              "fields": {
                "keyword": {
                  "type": "keyword",
                  "ignore_above": 256
                }
              }
            },
            "ram": {
              "type": "long"
            }
          }
        },
        "memory": {
          "type": "double"
        },
        "message": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 256
            }
          }
        },
        "phpmemory": {
          "type": "long"
        },
        "referer": {
          "type": "keyword"
        },
        "request": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 256
            }
          }
        },
        "response": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 256
            }
          }
        },
        "tags": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 256
            }
          }
        },
        "timestamp": {
          "type": "date"
        },
        "url": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 256
            }
          }
        },
        "utc_time": {
          "type": "date"
        }
      }
    }
  }
}
```

### Settings

El índice tiene 1 shard y 1 réplica.

```json
{
  "opensearch_dashboards_sample_data_logs": {
    "settings": {
      "index": {
        "replication": {
          "type": "DOCUMENT"
        },
        "number_of_shards": "1",
        "auto_expand_replicas": "0-1",
        "provided_name": "opensearch_dashboards_sample_data_logs",
        "creation_date": "1796014546531",
        "number_of_replicas": "1",
        "uuid": "aRvJ1_DUQcOMge4r8YNAFQ",
        "version": {
          "created": "137317927"
        }
      }
    }
  }
}
```

### Filtro por host

El host `artifacts.opensearch.org` tiene 6.488 registros. La consulta pide `size: 1`, por lo que se muestra solo uno.

```json
{
  "took": 4,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 6488,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "opensearch_dashboards_sample_data_logs",
        "_id": "Ab7PKqIBIAaPBCheH8dj",
        "_score": 1.0,
        "_source": {
          "agent": "Mozilla/5.0 (X11; Linux x86_64; rv:6.0a1) Gecko/20110421 Firefox/6.0a1",
          "bytes": 6219,
          "clientip": "223.87.60.27",
          "extension": "deb",
          "geo": {
            "srcdest": "IN:US",
            "src": "IN",
            "dest": "US",
            "coordinates": {
              "lat": 39.41042861,
              "lon": -88.8454325
            }
          },
          "host": "artifacts.opensearch.org",
          "index": "opensearch_dashboards_sample_data_logs",
          "ip": "223.87.60.27",
          "machine": {
            "ram": 8589934592,
            "os": "win 8"
          },
          "memory": null,
          "message": "223.87.60.27 - - [2018-07-22T00:39:02.912Z] \"GET /opensearch/opensearch-1.0.0.deb_1 HTTP/1.1\" 200 6219 \"-\" \"Mozilla/5.0 (X11; Linux x86_64; rv:6.0a1) Gecko/20110421 Firefox/6.0a1\"",
          "phpmemory": null,
          "referer": "http://twitter.com/success/wendy-lawrence",
          "request": "/opensearch/opensearch-1.0.0.deb",
          "response": 200,
          "tags": [
            "success",
            "info"
          ],
          "timestamp": "2026-11-22T00:39:02.912Z",
          "url": "https://artifacts.opensearch.org/downloads/opensearch/opensearch-1.0.0.deb_1",
          "utc_time": "2026-11-22T00:39:02.912Z",
          "event": {
            "dataset": "sample_web_logs"
          }
        }
      }
    ]
  }
}
```

### Agregaciones por host y respuesta

Los buckets de respuesta son `200`: 12.832, `404`: 801 y `503`: 441. Su suma coincide con `_count`: 14.074.

```json
{
  "took": 14,
  "timed_out": false,
  "terminated_early": true,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 10000,
      "relation": "gte"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "por_host": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": [
        {
          "key": "artifacts.opensearch.org",
          "doc_count": 6488
        },
        {
          "key": "www.opensearch.org",
          "doc_count": 4779
        },
        {
          "key": "cdn.opensearch-opensearch-opensearch.org",
          "doc_count": 2255
        },
        {
          "key": "opensearch-opensearch-opensearch.org",
          "doc_count": 552
        }
      ]
    },
    "por_response": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": [
        {
          "key": "200",
          "doc_count": 12832
        },
        {
          "key": "404",
          "doc_count": 801
        },
        {
          "key": "503",
          "doc_count": 441
        }
      ]
    }
  }
}
```

### Respuestas 404 por país

El filtro encontró 801 registros `404`; `paises_404` los agrupa por país de origen. `terms` muestra 20 países y deja otros en `sum_other_doc_count`.

```json
{
  "took": 10,
  "timed_out": false,
  "terminated_early": true,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 801,
      "relation": "eq"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "paises_404": {
      "doc_count_error_upper_bound": 4,
      "sum_other_doc_count": 205,
      "buckets": [
        {
          "key": "IN",
          "doc_count": 215
        },
        {
          "key": "CN",
          "doc_count": 138
        },
        {
          "key": "US",
          "doc_count": 57
        },
        {
          "key": "ID",
          "doc_count": 20
        },
        {
          "key": "PK",
          "doc_count": 17
        },
        {
          "key": "BR",
          "doc_count": 16
        },
        {
          "key": "MX",
          "doc_count": 13
        },
        {
          "key": "BD",
          "doc_count": 12
        },
        {
          "key": "PH",
          "doc_count": 12
        },
        {
          "key": "NG",
          "doc_count": 11
        },
        {
          "key": "ET",
          "doc_count": 10
        },
        {
          "key": "JP",
          "doc_count": 10
        },
        {
          "key": "IT",
          "doc_count": 9
        },
        {
          "key": "TR",
          "doc_count": 9
        },
        {
          "key": "VN",
          "doc_count": 9
        },
        {
          "key": "CD",
          "doc_count": 8
        },
        {
          "key": "CO",
          "doc_count": 8
        },
        {
          "key": "RU",
          "doc_count": 8
        },
        {
          "key": "DE",
          "doc_count": 7
        },
        {
          "key": "EG",
          "doc_count": 7
        }
      ]
    }
  }
}
```

Para el total exacto de logs se usa `_count`: una búsqueda sin `track_total_hits` puede informar `{"value":10000,"relation":"gte"}`.
