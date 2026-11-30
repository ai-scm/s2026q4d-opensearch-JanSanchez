# OpenSearch: análisis de ventas y consultas REST

El proyecto usa los pedidos de ejemplo de OpenSearch para mostrar ventas por país y categoría. Incluye un dashboard con filtros y consultas al API REST desde Dev Tools y `curl`.

## Contenido del repositorio

| Archivo | Propósito |
| --- | --- |
| `docker-compose.yml` | Clúster local de dos nodos OpenSearch y OpenSearch Dashboards. |
| `.env.example` | Plantilla de la contraseña local; el archivo `.env` real no se publica. |
| `data/orden-taller-001.json` | Pedido manual completo para reproducir la ingesta. |
| `queries/ecommerce.md` | Consultas y respuestas JSON del índice de pedidos. |
| `queries/logs.md` | Consultas y respuestas JSON del índice de logs, con ejemplos de `curl`. |
| `evidences/indice-ecommerce.png` | Índice antes de cargar el pedido manual. |
| `evidences/dashboard-general.png` | Dashboard sin filtros de país o categoría. |
| `evidences/dashboard-filtrado.png` | Dashboard con filtros de país y categoría. |

Las imágenes son capturas; el dashboard no está exportado como archivo.

## 1. Iniciar OpenSearch

Con Docker Compose instalado, copiar `.env.example` a `.env`, cambiar la contraseña de `OPENSEARCH_INITIAL_ADMIN_PASSWORD` e iniciar los servicios:

```bash
cp .env.example .env
docker compose up -d
```

El archivo `docker-compose.yml` inicia dos nodos de OpenSearch y Dashboards. La interfaz queda en `http://localhost:5601` y el API en `https://localhost:9200`. Si el clúster no inicia en Linux por `vm.max_map_count`, ejecutar `sudo sysctl -w vm.max_map_count=262144`.

El API pide la contraseña de `.env`. En los comandos se usa `-k` por el certificado local autofirmado. Comprobar la conexión:

```bash
set -a; source .env; set +a
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" \
  "https://localhost:9200/_cluster/health?pretty"
```

## 2. Dataset y documento agregado

1. Abrir `http://localhost:5601` e iniciar sesión como `admin` con la contraseña de `.env`.
2. Desde la página de inicio, entrar en **Add sample data** y agregar **Sample eCommerce orders**.
3. Se crea el índice `opensearch_dashboards_sample_data_ecommerce`, con 4.675 pedidos antes de agregar el documento manual:

![Índice de pedidos con 4.675 documentos](evidences/indice-ecommerce.png)

Se agregó el pedido `orden-taller-001` con dos productos de la categoría `Electronics`, para probar la carga y el filtro por país y categoría:

```json
{
  "order_id": "999999",
  "order_date": "2026-11-29T22:00:00Z",
  "geoip": { "country_iso_code": "CO" },
  "category": ["Electronics"],
  "total_quantity": 2,
  "products": [
    { "product_name": "Mechanical Keyboard", "category": "Electronics", "quantity": 1 },
    { "product_name": "Wireless Mouse", "category": "Electronics", "quantity": 1 }
  ]
}
```

El pedido completo está en [`data/orden-taller-001.json`](data/orden-taller-001.json). Para cargarlo después de agregar el dataset:

```bash
set -a; source .env; set +a
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" \
  -X PUT "https://localhost:9200/opensearch_dashboards_sample_data_ecommerce/_doc/orden-taller-001?refresh=true" \
  -H "Content-Type: application/json" \
  --data-binary @data/orden-taller-001.json
```

Al usar el mismo `_id`, `PUT` actualiza el pedido sin duplicarlo. Para consultarlo desde Dev Tools: `GET opensearch_dashboards_sample_data_ecommerce/_doc/orden-taller-001`. Desde la terminal:

```bash
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" \
  "https://localhost:9200/opensearch_dashboards_sample_data_ecommerce/_doc/orden-taller-001?pretty"
```

Después de cargarlo, `_count` pasó de **4.675 a 4.676**. El filtro por `CO` y `Electronics` devuelve ese pedido.

## 3. Dashboard y búsqueda facetada

En Dashboards se selecciona el patrón del índice ecommerce y se agregan estas visualizaciones:

| Visualización | Configuración | Qué muestra |
| --- | --- | --- |
| Métrica «Productos vendidos» | Suma de `total_quantity` | Unidades incluidas en los pedidos del período y filtros activos. |
| Barras «Mostrar compras por países» | `Terms` de `geoip.country_iso_code`; suma de `total_quantity` | Unidades asociadas a cada país (no solo cantidad de pedidos). |
| Circular «Categoría de producto» | `Terms` de `category.keyword` | Pedidos agrupados por categoría. |
| Controles «País» y «Categoría» | Listas de opciones de `geoip.country_iso_code` y `category.keyword` | Filtran las visualizaciones. |

Vista sin filtros de país ni categoría:

![Visualizaciones del dashboard](evidences/dashboard-general.png)

Vista con `CO` y `US` en el filtro de país, y `Women's Accessories` y `Men's Clothing` en el de categoría:

![Dashboard filtrado por país y categoría](evidences/dashboard-filtrado.png)

Seleccionar dos países muestra pedidos de uno **u** otro; al agregar categorías, los pedidos también deben coincidir con alguna de ellas. Las capturas usan **Last 1 week**, pero las consultas REST no tienen filtro de fechas. Por eso los números son distintos. El dashboard aparece en modo de edición en las capturas; se guarda desde **Save**.

Un pedido puede incluir varias categorías. Si se suma `total_quantity` dentro de cada categoría, se cuentan todas las unidades del pedido en cada una de ellas. Esas cifras no deben sumarse para obtener el total de unidades. Para contar unidades por categoría con exactitud habría que guardar los productos por separado o usar `nested`.

## 4. Exploración del API REST

Las consultas de ecommerce están en [`queries/ecommerce.md`](queries/ecommerce.md). Desde **Dashboards → Dev Tools**, copiar y ejecutar cada bloque `GET` por separado. Desde la terminal se pueden hacer las mismas peticiones con `curl`:

```bash
INDEX=opensearch_dashboards_sample_data_ecommerce
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" \
  "https://localhost:9200/${INDEX}/_count?pretty"
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" \
  "https://localhost:9200/${INDEX}/_search?size=1&pretty"
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" \
  "https://localhost:9200/${INDEX}/_mapping?pretty"
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" \
  "https://localhost:9200/${INDEX}/_settings?pretty"
```

Para filtrar pedidos de `CO` en la categoría `Electronics`:

```bash
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" \
  -X GET "https://localhost:9200/${INDEX}/_search?pretty" \
  -H "Content-Type: application/json" \
  -d '{"size":1,"query":{"bool":{"filter":[{"term":{"geoip.country_iso_code":"CO"}},{"term":{"category.keyword":"Electronics"}}]}}}'
```

Para agrupar por país los pedidos que cumplen ese filtro:

```bash
curl -k -u "admin:${OPENSEARCH_INITIAL_ADMIN_PASSWORD}" \
  -X GET "https://localhost:9200/${INDEX}/_search?pretty" \
  -H "Content-Type: application/json" \
  -d '{"size":0,"query":{"bool":{"filter":[{"term":{"geoip.country_iso_code":"CO"}},{"term":{"category.keyword":"Electronics"}}]}},"aggs":{"unidades_vendidas":{"sum":{"field":"total_quantity"}},"por_pais":{"terms":{"field":"geoip.country_iso_code"},"aggs":{"unidades":{"sum":{"field":"total_quantity"}}}}}}'
```

El archivo de ecommerce incluye búsquedas sin filtros y con varios países y categorías. `size: 1` trae un pedido; `size: 0` devuelve solo las agregaciones. En `_mapping` se pueden comprobar los tipos de `geoip.country_iso_code`, `category.keyword` y `total_quantity`; `_settings` muestra la configuración del índice. Los filtros `term` buscan valores exactos: `CO` y `co` no son iguales.

Para practicar con otro tipo de datos, se cargó **Sample web logs** desde **Add sample data**. El índice creado fue `opensearch_dashboards_sample_data_logs`. Sus consultas están en [`queries/logs.md`](queries/logs.md): `_count`, `_search` con `size: 1`, `_mapping`, `_settings`, filtro por host, agrupación por host y código HTTP, y filtro `404` con agregación por país. Ese archivo también incluye los comandos equivalentes con `curl`.

### Cómo leer la respuesta JSON

- `_count.count`: cantidad de pedidos; no de artículos.
- `hits.hits[0]._source`: pedido encontrado. `hits.total.value`: pedidos que coinciden con la búsqueda.
- `aggregations.unidades_vendidas.value`: suma de `total_quantity`.
- En `por_pais` y `por_categoria`, `key` es el país o la categoría, `doc_count` cuenta pedidos y `unidades.value` suma unidades de esos pedidos.
- `query.bool.filter` aplica los filtros antes de calcular las agregaciones.

Las respuestas JSON completas están en [`queries/ecommerce.md`](queries/ecommerce.md) y [`queries/logs.md`](queries/logs.md). Para comparar ecommerce con el dashboard se necesita filtrar `order_date` por el mismo período.

## 5. Detener el entorno

```bash
docker compose down
```

Los datos quedan guardados en los volúmenes de Docker.
