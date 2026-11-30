# Consultas del índice ecommerce

Índice: `opensearch_dashboards_sample_data_ecommerce`. Cada bloque se puede copiar por separado en **Dashboards → Dev Tools**. Para usar `curl`, los ejemplos de conexión están en el [README](../README.md). Las respuestas JSON completas están al final de este archivo.

## Conteo, documento y estructura

```http
GET opensearch_dashboards_sample_data_ecommerce/_count
```

```http
GET opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 1
}
```

```http
GET opensearch_dashboards_sample_data_ecommerce/_mapping
```

```http
GET opensearch_dashboards_sample_data_ecommerce/_settings
```

El pedido agregado manualmente también se puede consultar por su identificador:

```http
GET opensearch_dashboards_sample_data_ecommerce/_doc/orden-taller-001
```

## País y categoría

Busca un pedido de Colombia en la categoría `Electronics`:

```http
GET opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 1,
  "query": {
    "bool": {
      "filter": [
        { "term": { "geoip.country_iso_code": "CO" } },
        { "term": { "category.keyword": "Electronics" } }
      ]
    }
  }
}
```

## Ventas por país y categoría

`size: 0` deja en la respuesta solo las agregaciones. `doc_count` cuenta pedidos; `unidades.value` suma `total_quantity`.

```http
GET opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "unidades_vendidas": { "sum": { "field": "total_quantity" } },
    "por_pais": {
      "terms": { "field": "geoip.country_iso_code", "size": 50 },
      "aggs": { "unidades": { "sum": { "field": "total_quantity" } } }
    },
    "por_categoria": {
      "terms": { "field": "category.keyword", "size": 50 },
      "aggs": { "unidades": { "sum": { "field": "total_quantity" } } }
    }
  }
}
```

## Facetas con filtros

Pedidos de `CO` o `US` que pertenecen a `Women's Accessories` o `Men's Clothing`. Los valores de cada lista funcionan como **OR**; los dos filtros juntos funcionan como **AND**.

```http
GET opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 0,
  "query": {
    "bool": {
      "filter": [
        { "terms": { "geoip.country_iso_code": ["CO", "US"] } },
        { "terms": { "category.keyword": ["Women's Accessories", "Men's Clothing"] } }
      ]
    }
  },
  "aggs": {
    "unidades_vendidas": { "sum": { "field": "total_quantity" } },
    "por_pais": {
      "terms": { "field": "geoip.country_iso_code", "size": 50 },
      "aggs": { "unidades": { "sum": { "field": "total_quantity" } } }
    },
    "por_categoria": {
      "terms": { "field": "category.keyword", "size": 50 },
      "aggs": { "unidades": { "sum": { "field": "total_quantity" } } }
    }
  }
}
```

No se aplica un rango de fechas en estos ejemplos; el dashboard de las capturas sí tiene seleccionado **Last 1 week**.

## Respuestas JSON completas

### Conteo de pedidos

`GET .../_count` devolvió 4.676 documentos. La muestra tenía 4.675 antes de cargar `orden-taller-001`.

```json
{
  "count": 4676,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  }
}
```

### Un pedido

`GET .../_search` con `size: 1` devolvió un pedido completo en `hits.hits[0]._source`. Sin `sort`, el documento mostrado puede cambiar.

```json
{
  "took": 3,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 4676,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "opensearch_dashboards_sample_data_ecommerce",
        "_id": "-DV0KqIBy4ixe-XzGirr",
        "_score": 1.0,
        "_source": {
          "category": [
            "Men's Clothing"
          ],
          "currency": "EUR",
          "customer_first_name": "Eddie",
          "customer_full_name": "Eddie Underwood",
          "customer_gender": "MALE",
          "customer_id": 38,
          "customer_last_name": "Underwood",
          "customer_phone": "",
          "day_of_week": "Monday",
          "day_of_week_i": 0,
          "email": "eddie@underwood-family.zzz",
          "manufacturer": [
            "Elitelligence",
            "Oceanavigations"
          ],
          "order_date": "2026-12-14T09:28:48+00:00",
          "order_id": 584677,
          "products": [
            {
              "base_price": 11.99,
              "discount_percentage": 0,
              "quantity": 1,
              "manufacturer": "Elitelligence",
              "tax_amount": 0,
              "product_id": 6283,
              "category": "Men's Clothing",
              "sku": "ZO0549605496",
              "taxless_price": 11.99,
              "unit_discount_amount": 0,
              "min_price": 6.35,
              "_id": "sold_product_584677_6283",
              "discount_amount": 0,
              "created_on": "2016-12-26T09:28:48+00:00",
              "product_name": "Basic T-shirt - dark blue/white",
              "price": 11.99,
              "taxful_price": 11.99,
              "base_unit_price": 11.99
            },
            {
              "base_price": 24.99,
              "discount_percentage": 0,
              "quantity": 1,
              "manufacturer": "Oceanavigations",
              "tax_amount": 0,
              "product_id": 19400,
              "category": "Men's Clothing",
              "sku": "ZO0299602996",
              "taxless_price": 24.99,
              "unit_discount_amount": 0,
              "min_price": 11.75,
              "_id": "sold_product_584677_19400",
              "discount_amount": 0,
              "created_on": "2016-12-26T09:28:48+00:00",
              "product_name": "Sweatshirt - grey multicolor",
              "price": 24.99,
              "taxful_price": 24.99,
              "base_unit_price": 24.99
            }
          ],
          "sku": [
            "ZO0549605496",
            "ZO0299602996"
          ],
          "taxful_total_price": 36.98,
          "taxless_total_price": 36.98,
          "total_quantity": 2,
          "total_unique_products": 2,
          "type": "order",
          "user": "eddie",
          "geoip": {
            "country_iso_code": "EG",
            "location": {
              "lon": 31.3,
              "lat": 30.1
            },
            "region_name": "Cairo Governorate",
            "continent_name": "Africa",
            "city_name": "Cairo"
          },
          "event": {
            "dataset": "sample_ecommerce"
          }
        }
      }
    ]
  }
}
```

### Mapping

`geoip.country_iso_code` y `category.keyword` se usan para filtrar valores exactos. `total_quantity` es un entero que se puede sumar.

```json
{
  "opensearch_dashboards_sample_data_ecommerce": {
    "mappings": {
      "properties": {
        "category": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword"
            }
          }
        },
        "currency": {
          "type": "keyword"
        },
        "customer_birth_date": {
          "type": "date"
        },
        "customer_first_name": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 256
            }
          }
        },
        "customer_full_name": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 256
            }
          }
        },
        "customer_gender": {
          "type": "keyword"
        },
        "customer_id": {
          "type": "keyword"
        },
        "customer_last_name": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 256
            }
          }
        },
        "customer_phone": {
          "type": "keyword"
        },
        "day_of_week": {
          "type": "keyword"
        },
        "day_of_week_i": {
          "type": "integer"
        },
        "email": {
          "type": "keyword"
        },
        "event": {
          "properties": {
            "dataset": {
              "type": "keyword"
            }
          }
        },
        "geoip": {
          "properties": {
            "city_name": {
              "type": "keyword"
            },
            "continent_name": {
              "type": "keyword"
            },
            "country_iso_code": {
              "type": "keyword"
            },
            "location": {
              "type": "geo_point"
            },
            "region_name": {
              "type": "keyword"
            }
          }
        },
        "manufacturer": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword"
            }
          }
        },
        "order_date": {
          "type": "date"
        },
        "order_id": {
          "type": "keyword"
        },
        "products": {
          "properties": {
            "_id": {
              "type": "text",
              "fields": {
                "keyword": {
                  "type": "keyword",
                  "ignore_above": 256
                }
              }
            },
            "base_price": {
              "type": "half_float"
            },
            "base_unit_price": {
              "type": "half_float"
            },
            "category": {
              "type": "text",
              "fields": {
                "keyword": {
                  "type": "keyword"
                }
              }
            },
            "created_on": {
              "type": "date"
            },
            "discount_amount": {
              "type": "half_float"
            },
            "discount_percentage": {
              "type": "half_float"
            },
            "manufacturer": {
              "type": "text",
              "fields": {
                "keyword": {
                  "type": "keyword"
                }
              }
            },
            "min_price": {
              "type": "half_float"
            },
            "price": {
              "type": "half_float"
            },
            "product_id": {
              "type": "long"
            },
            "product_name": {
              "type": "text",
              "fields": {
                "keyword": {
                  "type": "keyword"
                }
              },
              "analyzer": "english"
            },
            "quantity": {
              "type": "integer"
            },
            "sku": {
              "type": "keyword"
            },
            "tax_amount": {
              "type": "half_float"
            },
            "taxful_price": {
              "type": "half_float"
            },
            "taxless_price": {
              "type": "half_float"
            },
            "unit_discount_amount": {
              "type": "half_float"
            }
          }
        },
        "sku": {
          "type": "keyword"
        },
        "taxful_total_price": {
          "type": "half_float"
        },
        "taxless_total_price": {
          "type": "half_float"
        },
        "total_quantity": {
          "type": "integer"
        },
        "total_unique_products": {
          "type": "integer"
        },
        "type": {
          "type": "keyword"
        },
        "user": {
          "type": "keyword"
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
  "opensearch_dashboards_sample_data_ecommerce": {
    "settings": {
      "index": {
        "replication": {
          "type": "DOCUMENT"
        },
        "number_of_shards": "1",
        "auto_expand_replicas": "0-1",
        "provided_name": "opensearch_dashboards_sample_data_ecommerce",
        "creation_date": "1796008581652",
        "number_of_replicas": "1",
        "uuid": "7TjBlRllT7Km2zkH8TGriw",
        "version": {
          "created": "137317927"
        }
      }
    }
  }
}
```

### Pedido agregado

`GET .../_doc/orden-taller-001` encontró el pedido de Colombia con 2 unidades de `Electronics`.

```json
{
  "_index": "opensearch_dashboards_sample_data_ecommerce",
  "_id": "orden-taller-001",
  "_version": 1,
  "_seq_no": 4675,
  "_primary_term": 1,
  "found": true,
  "_source": {
    "category": [
      "Electronics"
    ],
    "currency": "USD",
    "customer_birth_date": "2000-05-15",
    "customer_first_name": "Carlos",
    "customer_last_name": "Martinez",
    "customer_full_name": "Carlos Martinez",
    "customer_gender": "MALE",
    "customer_id": "999999",
    "customer_phone": "3000000000",
    "day_of_week": "Sunday",
    "day_of_week_i": 6,
    "email": "carlos@example.com",
    "event": {
      "dataset": "sample_ecommerce"
    },
    "geoip": {
      "city_name": "Bogota",
      "continent_name": "South America",
      "country_iso_code": "CO",
      "region_name": "Bogota D.C.",
      "location": {
        "lat": 4.711,
        "lon": -74.0721
      }
    },
    "manufacturer": [
      "Logitech"
    ],
    "order_date": "2026-11-29T22:00:00Z",
    "order_id": "999999",
    "products": [
      {
        "_id": "producto-taller-001",
        "base_price": 60.0,
        "base_unit_price": 60.0,
        "category": "Electronics",
        "created_on": "2026-11-20T10:00:00Z",
        "discount_amount": 0,
        "discount_percentage": 0,
        "manufacturer": "Logitech",
        "min_price": 60.0,
        "price": 60.0,
        "product_id": 90001,
        "product_name": "Mechanical Keyboard",
        "quantity": 1,
        "sku": "TEC-001",
        "tax_amount": 11.4,
        "taxful_price": 71.4,
        "taxless_price": 60.0,
        "unit_discount_amount": 0
      },
      {
        "_id": "producto-taller-002",
        "base_price": 40.0,
        "base_unit_price": 40.0,
        "category": "Electronics",
        "created_on": "2026-11-20T10:00:00Z",
        "discount_amount": 0,
        "discount_percentage": 0,
        "manufacturer": "Logitech",
        "min_price": 40.0,
        "price": 40.0,
        "product_id": 90002,
        "product_name": "Wireless Mouse",
        "quantity": 1,
        "sku": "MOU-001",
        "tax_amount": 7.6,
        "taxful_price": 47.6,
        "taxless_price": 40.0,
        "unit_discount_amount": 0
      }
    ],
    "sku": [
      "TEC-001",
      "MOU-001"
    ],
    "taxful_total_price": 119.0,
    "taxless_total_price": 100.0,
    "total_quantity": 2,
    "total_unique_products": 2,
    "type": "order",
    "user": "carlos.martinez"
  }
}
```

### Filtro por país y categoría

El filtro `CO` + `Electronics` devolvió un pedido: `orden-taller-001`.

```json
{
  "took": 2,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 0.0,
    "hits": [
      {
        "_index": "opensearch_dashboards_sample_data_ecommerce",
        "_id": "orden-taller-001",
        "_score": 0.0,
        "_source": {
          "category": [
            "Electronics"
          ],
          "currency": "USD",
          "customer_birth_date": "2000-05-15",
          "customer_first_name": "Carlos",
          "customer_last_name": "Martinez",
          "customer_full_name": "Carlos Martinez",
          "customer_gender": "MALE",
          "customer_id": "999999",
          "customer_phone": "3000000000",
          "day_of_week": "Sunday",
          "day_of_week_i": 6,
          "email": "carlos@example.com",
          "event": {
            "dataset": "sample_ecommerce"
          },
          "geoip": {
            "city_name": "Bogota",
            "continent_name": "South America",
            "country_iso_code": "CO",
            "region_name": "Bogota D.C.",
            "location": {
              "lat": 4.711,
              "lon": -74.0721
            }
          },
          "manufacturer": [
            "Logitech"
          ],
          "order_date": "2026-11-29T22:00:00Z",
          "order_id": "999999",
          "products": [
            {
              "_id": "producto-taller-001",
              "base_price": 60.0,
              "base_unit_price": 60.0,
              "category": "Electronics",
              "created_on": "2026-11-20T10:00:00Z",
              "discount_amount": 0,
              "discount_percentage": 0,
              "manufacturer": "Logitech",
              "min_price": 60.0,
              "price": 60.0,
              "product_id": 90001,
              "product_name": "Mechanical Keyboard",
              "quantity": 1,
              "sku": "TEC-001",
              "tax_amount": 11.4,
              "taxful_price": 71.4,
              "taxless_price": 60.0,
              "unit_discount_amount": 0
            },
            {
              "_id": "producto-taller-002",
              "base_price": 40.0,
              "base_unit_price": 40.0,
              "category": "Electronics",
              "created_on": "2026-11-20T10:00:00Z",
              "discount_amount": 0,
              "discount_percentage": 0,
              "manufacturer": "Logitech",
              "min_price": 40.0,
              "price": 40.0,
              "product_id": 90002,
              "product_name": "Wireless Mouse",
              "quantity": 1,
              "sku": "MOU-001",
              "tax_amount": 7.6,
              "taxful_price": 47.6,
              "taxless_price": 40.0,
              "unit_discount_amount": 0
            }
          ],
          "sku": [
            "TEC-001",
            "MOU-001"
          ],
          "taxful_total_price": 119.0,
          "taxless_total_price": 100.0,
          "total_quantity": 2,
          "total_unique_products": 2,
          "type": "order",
          "user": "carlos.martinez"
        }
      }
    ]
  }
}
```

### Agregaciones sin filtros

La suma de `total_quantity` fue 10.093 unidades. `por_pais` y `por_categoria` agrupan los 4.676 pedidos.

```json
{
  "took": 4,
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
      "value": 4676,
      "relation": "eq"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "por_categoria": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": [
        {
          "key": "Men's Clothing",
          "doc_count": 2024,
          "unidades": {
            "value": 4471.0
          }
        },
        {
          "key": "Women's Clothing",
          "doc_count": 1903,
          "unidades": {
            "value": 4105.0
          }
        },
        {
          "key": "Women's Shoes",
          "doc_count": 1136,
          "unidades": {
            "value": 2540.0
          }
        },
        {
          "key": "Men's Shoes",
          "doc_count": 944,
          "unidades": {
            "value": 2161.0
          }
        },
        {
          "key": "Women's Accessories",
          "doc_count": 830,
          "unidades": {
            "value": 1916.0
          }
        },
        {
          "key": "Men's Accessories",
          "doc_count": 572,
          "unidades": {
            "value": 1316.0
          }
        },
        {
          "key": "Electronics",
          "doc_count": 1,
          "unidades": {
            "value": 2.0
          }
        }
      ]
    },
    "por_pais": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": [
        {
          "key": "US",
          "doc_count": 1206,
          "unidades": {
            "value": 2657.0
          }
        },
        {
          "key": "AE",
          "doc_count": 712,
          "unidades": {
            "value": 1580.0
          }
        },
        {
          "key": "GB",
          "doc_count": 628,
          "unidades": {
            "value": 1241.0
          }
        },
        {
          "key": "EG",
          "doc_count": 491,
          "unidades": {
            "value": 1184.0
          }
        },
        {
          "key": "MA",
          "doc_count": 408,
          "unidades": {
            "value": 808.0
          }
        },
        {
          "key": "FR",
          "doc_count": 374,
          "unidades": {
            "value": 741.0
          }
        },
        {
          "key": "SA",
          "doc_count": 279,
          "unidades": {
            "value": 561.0
          }
        },
        {
          "key": "TR",
          "doc_count": 229,
          "unidades": {
            "value": 532.0
          }
        },
        {
          "key": "CO",
          "doc_count": 179,
          "unidades": {
            "value": 356.0
          }
        },
        {
          "key": "MC",
          "doc_count": 170,
          "unidades": {
            "value": 433.0
          }
        }
      ]
    },
    "unidades_vendidas": {
      "value": 10093.0
    }
  }
}
```

### Agregaciones con filtros

Con `CO` o `US` y `Women's Accessories` o `Men's Clothing`, coincidieron 747 pedidos y 1.672 unidades. `Men's Shoes` también aparece porque algunos pedidos tienen más de una categoría.

```json
{
  "took": 22,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 747,
      "relation": "eq"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "por_categoria": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": [
        {
          "key": "Men's Clothing",
          "doc_count": 474,
          "unidades": {
            "value": 1026.0
          }
        },
        {
          "key": "Women's Accessories",
          "doc_count": 288,
          "unidades": {
            "value": 680.0
          }
        },
        {
          "key": "Men's Shoes",
          "doc_count": 175,
          "unidades": {
            "value": 398.0
          }
        },
        {
          "key": "Women's Clothing",
          "doc_count": 170,
          "unidades": {
            "value": 436.0
          }
        },
        {
          "key": "Men's Accessories",
          "doc_count": 99,
          "unidades": {
            "value": 234.0
          }
        },
        {
          "key": "Women's Shoes",
          "doc_count": 99,
          "unidades": {
            "value": 252.0
          }
        }
      ]
    },
    "por_pais": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": [
        {
          "key": "US",
          "doc_count": 652,
          "unidades": {
            "value": 1482.0
          }
        },
        {
          "key": "CO",
          "doc_count": 95,
          "unidades": {
            "value": 190.0
          }
        }
      ]
    },
    "unidades_vendidas": {
      "value": 1672.0
    }
  }
}
```

En los buckets, `doc_count` cuenta documentos. En ecommerce, `unidades.value` suma `total_quantity` de los pedidos del bucket; una orden puede estar en varias categorías, así que no se deben sumar los buckets de categoría.
