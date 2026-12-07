# 🛒 Análisis de Ventas y Clientes de un E-commerce (Olist)
 
> Proyecto de análisis de datos de punta a punta con **SQL, Python y Power BI** sobre más de 96 mil pedidos reales de un marketplace brasileño: desde la carga y el control de calidad de los datos hasta un dashboard interactivo y recomendaciones de negocio.
 
**Estado del proyecto:** ✅ Completado
 
<p align="center">
  <img src="docs/images/dashboard_resumen.png" alt="Dashboard de Power BI: resumen de ventas" width="900">
</p>
 
---
 
## 🔎 Hallazgos clave
 
- 💰 **R$ 13.2 millones** en ventas, **96,211 pedidos** y **93,104 clientes** entre enero de 2017 y agosto de 2018, con un ticket promedio de **R$ 137**.
- 📈 Las ventas crecieron con fuerza durante 2017 y tuvieron su **pico en noviembre de 2017** (R$ 988 mil, temporada de Black Friday); en 2018 se estabilizaron en una meseta alta.
- 🧺 Los ingresos están **diversificados**: ninguna categoría supera el 10 % y las 10 principales suman cerca del 62 %.
- 🔁 **El 97 % de los clientes compró una sola vez**: la retención es la principal oportunidad de crecimiento.
- 🎯 Los segmentos de mayor valor (Campeones y Alto valor con una compra, 39 % de los clientes) generan el **73.6 %** de las ventas.
- 🚚 Los retrasos en la entrega **hunden la satisfacción**: la calificación pasa de 4.30 (entrega a tiempo) a 1.73 (más de 7 días de retraso).
 
---
 
## 📑 Tabla de contenidos
 
1. [Descripción general](#1-descripción-general)
2. [Problema de negocio](#2-problema-de-negocio)
3. [Objetivos](#3-objetivos)
4. [Preguntas de negocio](#4-preguntas-de-negocio)
5. [Conjunto de datos](#5-conjunto-de-datos)
6. [Stack tecnológico](#6-stack-tecnológico)
7. [Arquitectura y flujo de trabajo](#7-arquitectura-y-flujo-de-trabajo)
8. [Estructura del repositorio](#8-estructura-del-repositorio)
9. [Calidad de los datos y metodología](#9-calidad-de-los-datos-y-metodología)
10. [Resultados y hallazgos](#10-resultados-y-hallazgos)
11. [Dashboard](#11-dashboard)
12. [Conclusiones y recomendaciones](#12-conclusiones-y-recomendaciones)
13. [Limitaciones y próximos pasos](#13-limitaciones-y-próximos-pasos)
14. [Cómo reproducir el proyecto](#14-cómo-reproducir-el-proyecto)
15. [Autor y créditos](#15-autor-y-créditos)
 
---
 
## 1. Descripción general
 
Este proyecto analiza las ventas y el comportamiento de los clientes de **Olist**, un marketplace de Brasil, a partir de un conjunto de datos público con pedidos realizados entre 2016 y 2018. El trabajo cubre el ciclo completo de un análisis de datos:
 
1. **Carga y organización** de los datos en una base SQLite.
2. **Exploración y control de calidad** con SQL.
3. **Análisis** con SQL y Python (ventas, categorías, ticket promedio, recompra, segmentación RFM y logística).
4. **Visualización** en un dashboard interactivo de Power BI de tres páginas.
5. **Conclusiones y recomendaciones** de negocio.
 
## 2. Problema de negocio
 
Un e-commerce necesita entender **cómo evolucionan sus ventas, qué productos generan más ingresos y cómo se comportan sus clientes** para tomar mejores decisiones comerciales (inventario, campañas, retención y logística). Este proyecto simula el rol de un analista de datos que debe responder esas preguntas con evidencia.
 
## 3. Objetivos
 
- Evaluar la **calidad de los datos** y definir criterios claros para el análisis.
- Medir la **evolución de las ventas** y detectar tendencias, picos y estacionalidad.
- Identificar las **categorías de productos** que más aportan a los ingresos.
- Analizar el **comportamiento de los clientes**: recompra y segmentación (RFM).
- Evaluar el **desempeño logístico** y su relación con la satisfacción del cliente.
- Comunicar los hallazgos en un **dashboard** y en recomendaciones accionables.
 
## 4. Preguntas de negocio
 
- [x] ¿Cómo evolucionan las ventas y los pedidos mes a mes?
- [x] ¿Qué categorías de productos generan más ingresos?
- [x] ¿Cuál es el ticket promedio y cómo ha cambiado?
- [x] ¿Cuál es la tasa de recompra y quiénes son los mejores clientes (RFM)?
- [x] ¿Cuánto tardan las entregas y cómo afectan la calificación del cliente?
 
## 5. Conjunto de datos
 
**Fuente:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle). Consulta la licencia de uso en la página del dataset. Los archivos originales **no se incluyen** en este repositorio.
 
| Tabla | Descripción |
|---|---|
| `orders` | Un registro por pedido: estado y fechas de compra, aprobación y entrega |
| `customers` | Datos del cliente y su ubicación (`customer_unique_id` identifica a la persona real) |
| `order_items` | Productos de cada pedido, con precio y flete |
| `order_payments` | Forma y monto de pago |
| `order_reviews` | Calificaciones y comentarios de los clientes |
| `products` | Características y categoría de cada producto |
| `product_category_name_translation` | Traducción de las categorías de portugués a inglés |
| `sellers` | Vendedores |
| `geolocation` | Coordenadas por código postal |
 
**Volumen:** 99,441 pedidos entre el 04/09/2016 y el 17/10/2018. El análisis se centra en los **96,211 pedidos entregados** entre enero de 2017 y agosto de 2018.
 
## 6. Stack tecnológico
 
| Herramienta | Uso en el proyecto |
|---|---|
| **Python** (pandas, matplotlib, seaborn) | Carga de datos, análisis, visualización y exportación |
| **SQLite** | Base de datos local para las consultas |
| **SQL** | Exploración, calidad de datos y análisis |
| **DB Browser for SQLite** | Ejecución y prueba de consultas |
| **Power BI Desktop** (DAX) | Modelo de datos y dashboard interactivo |
| **Jupyter + VS Code** | Entorno de desarrollo |
| **Git y GitHub** | Control de versiones y publicación |
 
**Técnicas aplicadas**
 
- **SQL:** JOINs múltiples, `LEFT JOIN` para detectar registros sin coincidencia, CTEs, funciones de ventana (`LAG`, `NTILE`), `CASE` y `COALESCE`.
- **Python:** consultas SQL desde pandas, gráficos con matplotlib y seaborn, scripts de carga y exportación de datos (ETL ligero).
- **Modelado y BI:** modelo en estrella, tabla de calendario, medidas DAX, formato condicional y diseño de un dashboard de tres páginas.
- **Buenas prácticas:** entorno virtual, commits descriptivos y documentación reproducible.
 
## 7. Arquitectura y flujo de trabajo
 
```mermaid
flowchart LR
    A[CSV de Olist - Kaggle] --> B[Script de carga en Python]
    B --> C[(Base de datos SQLite)]
    C --> D[Consultas SQL]
    C --> E[Notebooks de Python]
    C --> H[Script de exportación a CSV]
    H --> F[Dashboard en Power BI]
    D --> G[Hallazgos y recomendaciones]
    E --> G
    F --> G
```
 
## 8. Estructura del repositorio
 
```
olist-ecommerce-analysis/
├── data/                        # CSV originales (no versionados)
├── scripts/
│   ├── load_data.py             # Carga los CSV a SQLite
│   └── export_for_powerbi.py    # Exporta tablas limpias para Power BI
├── sql/
│   ├── 01_exploracion.sql
│   ├── 02_ventas.sql
│   ├── 03_variacion_mensual.sql
│   ├── 04_categorias.sql
│   ├── 05_ticket_promedio.sql
│   ├── 06_recompra.sql
│   ├── 07_rfm.sql
│   └── 08_logistica.sql
├── notebooks/
│   └── 01_analisis_ventas.ipynb # Análisis y gráficos en Python
├── dashboard/
│   ├── olist_dashboard.pbix     # Dashboard de Power BI
│   └── data/                    # CSV para Power BI (no versionados)
├── docs/images/                 # Gráficos y capturas de este README
├── requirements.txt
├── .gitignore
└── README.md
```
 
## 9. Calidad de los datos y metodología
 
### Calidad de los datos
 
Antes de analizar, se revisó la consistencia de los datos con consultas SQL ([`sql/01_exploracion.sql`](sql/01_exploracion.sql)).
 
| Aspecto | Hallazgo | Decisión |
|---|---|---|
| Estado de los pedidos | De 99,441 pedidos, cerca de 96 mil están `delivered` y unos 1,000 `shipped`; el resto son cancelados, no disponibles u otros estados | Las ventas reales se miden solo con pedidos `delivered` |
| Periodo | 04/09/2016 al 17/10/2018 | — |
| Meses incompletos | No hay pedidos en noviembre de 2016; septiembre y diciembre de 2016 y septiembre y octubre de 2018 tienen muy poca actividad | Ventana de análisis: **enero 2017 a agosto 2018** |
| Valores nulos | 160 pedidos sin fecha de aprobación y 2,965 sin fecha de entrega (no entregados o aún en curso). Además, 8 pedidos `delivered` no tienen fecha de entrega | Los 8 pedidos se excluyen del análisis logístico |
| Identificación de clientes | 99,441 `customer_id` frente a 96,096 `customer_unique_id`: cada pedido genera un `customer_id` nuevo | Usar `customer_unique_id` para recompra y RFM |
| Pedidos sin productos | 775 pedidos (menos del 1 %): 603 `unavailable`, 164 `canceled`, 5 `created`, 2 `invoiced` y 1 `shipped` (inconsistencia) | No generan ingresos; se excluyen al unir con `order_items` y filtrar por `delivered` |
 
### Metodología y supuestos
 
- **Periodo:** enero de 2017 a agosto de 2018.
- **Pedidos considerados:** solo los de estado `delivered`.
- **Definición de venta:** suma del precio de los productos (`price`), sin incluir el flete.
- **Moneda:** reales brasileños (R$).
- **Recompra:** un cliente es recurrente si tiene más de un pedido entregado dentro del periodo, identificado con `customer_unique_id`.
- **RFM adaptado:** recencia (días hasta el 01/09/2018) y monto se puntúan del 1 al 5 con `NTILE(5)`. Como el 97 % de los clientes compró una sola vez, la frecuencia no los diferencia y solo se usa para identificar a los recurrentes.
- **Puntualidad:** compara la fecha real de entrega con la estimada. Se agrupa en a tiempo, retraso de 1 a 7 días y retraso de más de 7 días.
 
## 10. Resultados y hallazgos
 
Todos los montos están en **reales brasileños (R$)**.
 
### 10.1 Evolución de las ventas
 
<p align="center">
  <img src="docs/images/ventas_mensuales.png" alt="Ventas mensuales de enero de 2017 a agosto de 2018" width="800">
</p>
 
- Crecimiento sostenido durante 2017: de **~112 mil** en enero a **~988 mil** en noviembre.
- **Noviembre de 2017 es el pico del periodo** (+52.4 % frente a octubre), en línea con la temporada de Black Friday. Es también el mayor aumento en monto (unos 340 mil más que octubre).
- **Diciembre de 2017 baja 26.5 %**, una caída estacional posterior al pico: aun así supera las ventas de octubre.
- En **2018 las ventas se estabilizan en una meseta alta** (entre ~826 mil y ~978 mil mensuales). Mayo de 2018 es el segundo mes con más ventas del periodo.
- El primer descenso claro de 2018 aparece en **junio (−12.4 %)**.
- Comparando enero a agosto de ambos años, las ventas de 2018 son más del doble que las de 2017 (**+141 %**).
 
Consultas: [`sql/02_ventas.sql`](sql/02_ventas.sql) y [`sql/03_variacion_mensual.sql`](sql/03_variacion_mensual.sql)
 
### 10.2 Categorías más vendidas
 
<p align="center">
  <img src="docs/images/top_categorias.png" alt="Top 10 categorías por ventas" width="800">
</p>
 
| Categoría | Unidades | Ventas (R$) | % del total | Precio prom. (R$) |
|---|---|---|---|---|
| health_beauty | 9,422 | 1,229,558 | 9.3 % | ~131 |
| watches_gifts | 5,855 | 1,163,466 | 8.8 % | ~199 |
| bed_bath_table | 10,945 | 1,022,956 | 7.8 % | ~93 |
| sports_leisure | 8,414 | 952,840 | 7.2 % | ~113 |
| computers_accessories | 7,632 | 888,056 | 6.7 % | ~116 |
| furniture_decor | 8,095 | 706,237 | 5.4 % | ~87 |
| housewares | 6,783 | 614,342 | 4.7 % | ~91 |
| cool_stuff | 3,711 | 609,158 | 4.6 % | ~164 |
| auto | 4,132 | 577,838 | 4.4 % | ~140 |
| garden_tools | 4,263 | 469,135 | 3.6 % | ~110 |
 
- **Ingresos diversificados:** ninguna categoría supera el 10 %; las 5 primeras concentran ~39.8 % de las ventas y las 10 primeras ~62.5 %.
- **Volumen frente a valor:** `bed_bath_table` lidera en unidades pero es 3.ª en ventas por su precio promedio bajo, mientras que `watches_gifts` es 2.ª en ventas con menos unidades gracias a su precio alto.
- **Categorías de bajo ticket:** `furniture_decor` y `telephony` (~R$ 70) aportan menos ingresos de lo que sugiere su volumen.
 
Consulta: [`sql/04_categorias.sql`](sql/04_categorias.sql)
 
### 10.3 Ticket promedio
 
El **ticket promedio** es el gasto por pedido (ventas ÷ pedidos entregados).
 
- Se mueve entre ~R$ 124 (julio de 2017) y ~R$ 149 (enero de 2017), sin una tendencia clara. En el periodo completo es de **R$ 137**.
- Cada pedido contiene en promedio apenas **~1.1 productos**: la gran mayoría de los pedidos son de un solo producto.
- El crecimiento de las ventas se explica por **más pedidos, no por pedidos más grandes**: en noviembre de 2017 los pedidos subieron ~63 % frente a octubre, mientras el ticket bajó ~6 % (de R$ 144.8 a R$ 135.5).
- **Oportunidad (hipótesis a evaluar):** al ser pedidos casi siempre de un solo producto, hay espacio para estrategias de venta cruzada o paquetes de productos.
 
Consulta: [`sql/05_ticket_promedio.sql`](sql/05_ticket_promedio.sql)
 
### 10.4 Clientes y recompra
 
| Pedidos por cliente | Clientes | % |
|---|---|---|
| 1 | 90,315 | 97.0 % |
| 2 | 2,562 | 2.8 % |
| 3 | 180 | 0.2 % |
| 4 o más | 47 | < 0.1 % |
 
- De **93,104 clientes**, solo **2,789 (3.0 %)** compraron más de una vez.
- Entre los clientes recurrentes, el 92 % compró exactamente dos veces.
- Un cliente llegó a 15 pedidos y otro a 9; podrían ser revendedores o compradores empresariales (hipótesis a validar).
- **Implicación:** el crecimiento depende de captar clientes nuevos; la retención es la principal oportunidad de mejora.
- **Limitación:** los clientes que compraron cerca del final del periodo tuvieron menos tiempo para volver, por lo que la tasa podría estar levemente subestimada.
 
Consulta: [`sql/06_recompra.sql`](sql/06_recompra.sql)
 
### 10.5 Segmentación de clientes (RFM adaptado)
 
<p align="center">
  <img src="docs/images/segmentos_rfm.png" alt="Peso de cada segmento RFM en clientes y ventas" width="800">
</p>
 
Las reglas se evalúan en este orden: **Campeones** (R ≥ 4 y M ≥ 4), **Recurrentes** (2 o más pedidos), **Alto valor con una compra** (M ≥ 4), **Nuevos recientes** (R ≥ 4), **Inactivos de bajo valor** (R ≤ 2 y M ≤ 2) y **Ocasionales** (el resto).
 
| Segmento | Clientes | % ventas | Gasto promedio | Recencia promedio |
|---|---|---|---|---|
| Alto valor, una compra | 20,677 | 42.0 % | R$ 267 | 335 días |
| Campeones | 15,365 | 31.6 % | R$ 271 | 93 días |
| Ocasionales | 18,391 | 9.6 % | R$ 69 | 289 días |
| Nuevos recientes | 21,606 | 9.1 % | R$ 56 | 91 días |
| Inactivos de bajo valor | 15,202 | 4.6 % | R$ 40 | 395 días |
| Recurrentes | 1,863 | 3.2 % | R$ 226 | 286 días |
 
- Alto valor y Campeones (39 % de los clientes) generan el **73.6 % de las ventas**.
- **Alto valor, una compra** es el segmento de mayor oportunidad: gastó mucho pero lleva casi un año sin volver.
- **Nuevos recientes** es el grupo más numeroso pero de bajo gasto: el objetivo sería impulsar una segunda compra.
- "Recurrentes" excluye a 926 clientes recurrentes clasificados como Campeones, porque esa regla se evalúa primero.
- Las acciones propuestas son hipótesis a validar, no resultados.
 
Consulta: [`sql/07_rfm.sql`](sql/07_rfm.sql)
 
### 10.6 Logística y satisfacción
 
<p align="center">
  <img src="docs/images/puntualidad_calificacion.png" alt="Calificación promedio según la puntualidad de la entrega" width="800">
</p>
 
| Puntualidad | Pedidos | % | Días de entrega (prom.) | Calificación (prom.) |
|---|---|---|---|---|
| A tiempo o antes | 87,902 | 92.0 % | 10.9 | 4.30 |
| Retraso de 1 a 7 días | 4,408 | 4.6 % | 23.3 | 3.18 |
| Retraso de más de 7 días | 3,250 | 3.4 % | 42.3 | 1.73 |
 
- El **92 %** de los pedidos llega en la fecha estimada o antes.
- La calificación baja de **4.30** (a tiempo) a **3.18** con retrasos leves y a **1.73** con retrasos de más de una semana, una caída cercana al 60 %.
- Aunque solo el 3.4 % de los pedidos tiene un retraso grave, es el grupo con la peor experiencia: reducir esos casos extremos es la principal palanca para mejorar la satisfacción.
- **Limitaciones:** es una asociación, no una relación causal. Se excluyen los pedidos sin reseña y 8 pedidos `delivered` sin fecha de entrega. Si un pedido tiene varias reseñas, se usa el promedio.
- **Nota sobre las bases de cálculo:** esta tabla usa los 95,560 pedidos entregados con reseña; el dashboard usa los 96,211 pedidos entregados, por lo que sus conteos son ligeramente mayores.
 
Consulta: [`sql/08_logistica.sql`](sql/08_logistica.sql)
 
## 11. Dashboard
 
Dashboard interactivo en **Power BI Desktop** ([`dashboard/olist_dashboard.pbix`](dashboard/olist_dashboard.pbix)), construido sobre un **modelo en estrella**: tablas de hechos `ventas` y `pedidos`, y dimensiones `calendario` y `clientes` (con su segmento RFM). Las medidas están escritas en DAX.
 
| Página | Contenido | Estado |
|---|---|---|
| 1. Resumen de ventas | Indicadores clave, ventas mensuales y top 10 de categorías | ✅ Lista |
| 2. Clientes y segmentos RFM | Segmentos, recompra y detalle por segmento | ✅ Lista |
| 3. Logística y satisfacción | Puntualidad de entrega y calificación | ✅ Lista |
 
### Página 1: Resumen de ventas
 
<p align="center">
  <img src="docs/images/dashboard_resumen.png" alt="Dashboard: resumen de ventas" width="900">
</p>
 
- Indicadores clave: ventas totales, pedidos, ticket promedio y clientes únicos.
- Gráfico mensual donde el **mes pico se resalta automáticamente en naranja** mediante una medida DAX.
- Top 10 de categorías, con filtros por año, categoría de producto y estado del cliente.
 
### Página 2: Clientes y segmentos RFM
 
<p align="center">
  <img src="docs/images/dashboard_clientes.png" alt="Dashboard: clientes y segmentos RFM" width="900">
</p>
 
- Solo el **3.0 %** de los clientes compró más de una vez; el gasto promedio por cliente es de R$ 141.57 y la recencia promedio, de 238 días.
- Comparación entre el peso de cada segmento en clientes y en ventas.
- Al hacer clic en un segmento, la tabla, los indicadores y el gráfico de clientes recurrentes se filtran para analizarlo en detalle.
 
### Página 3: Logística y satisfacción
 
<p align="center">
  <img src="docs/images/dashboard_logistica.png" alt="Dashboard: logística y satisfacción" width="900">
</p>
 
- El **91.9 %** de los pedidos llega a tiempo, el 4.7 % con retraso de 1 a 7 días y el 3.5 % con más de 7 días.
- La calificación promedio baja de **4.30** (a tiempo) a **3.18** y a **1.73** con retrasos mayores.
- La puntualidad es alta la mayor parte del periodo (promedio mensual de 93.0 %), con tres caídas marcadas: **noviembre de 2017 (85.7 %)**, **febrero de 2018 (84.0 %)** y **marzo de 2018 (78.6 %, el mínimo)**.
- En esos mismos tres meses la **calificación promedio también cae** (3.99, 3.88 y 3.81, frente al promedio general de 4.16), lo que refuerza la relación entre puntualidad y satisfacción.
- Noviembre de 2017 coincide con el pico de ventas de Black Friday (hipótesis: la demanda superó la capacidad logística). Los datos no permiten explicar con certeza las caídas de febrero y marzo de 2018.
 
## 12. Conclusiones y recomendaciones
 
### Conclusiones
 
1. El negocio **creció con fuerza en 2017** y se estabilizó en 2018, con un pico estacional en noviembre.
2. Las ventas están **repartidas entre muchas categorías**, sin dependencia de una sola.
3. El crecimiento vino de **más pedidos, no de pedidos más grandes**: el ticket promedio se mantuvo estable y cada pedido lleva en promedio ~1.1 productos.
4. **El 97 % de los clientes compra una sola vez**, y los segmentos de mayor valor concentran casi tres cuartas partes de las ventas.
5. **Cumplir la fecha de entrega es clave** para la satisfacción: los retrasos graves reducen la calificación en cerca de un 60 %.
 
### Recomendaciones
 
Son hipótesis de acción derivadas de los datos, que convendría validar con pruebas o experimentos.
 
| Acción | Evidencia |
|---|---|
| **Reactivar** a los clientes de *Alto valor, una compra* con campañas personalizadas | 20,677 clientes, 42 % de las ventas, gasto promedio de R$ 267 y casi un año sin comprar |
| **Impulsar la segunda compra** de los *Nuevos recientes* (por ejemplo, con ofertas posteriores a la primera compra) | 21,606 clientes con un gasto promedio de R$ 56 y solo un 3 % de recompra |
| **Reducir los retrasos graves** y reforzar la capacidad logística en temporadas de alta demanda | 3.5 % de pedidos con más de 7 días de retraso y calificación de 1.73; puntualidad más baja en noviembre de 2017 y febrero-marzo de 2018 |
| **Probar ventas cruzadas y paquetes** de productos | Los pedidos llevan en promedio ~1.1 productos |
| **Aprovechar categorías de ticket alto** (como `watches_gifts` o `cool_stuff`) en campañas de captación | Alto precio promedio (R$ 164 a R$ 199) con buen aporte a las ventas |
 
## 13. Limitaciones y próximos pasos
 
### Limitaciones
 
- Los datos son **históricos** (2016 a 2018) y de un solo marketplace, por lo que los resultados no se extrapolan directamente a la actualidad.
- No hay información de **costos, márgenes ni descuentos**: el análisis mide ingresos, no rentabilidad.
- La tasa de recompra se mide solo **dentro del periodo analizado**.
- Las reglas del **RFM adaptado** las definió el autor y otras reglas darían segmentos distintos.
- La relación entre **retrasos y calificación es una asociación**, no una prueba de causalidad.
 
### Próximos pasos
 
- [ ] Análisis geográfico por estado y desempeño de vendedores
- [ ] Pronóstico de ventas mensuales
- [ ] Automatizar el pipeline de datos con un orquestador (por ejemplo, Airflow) y migrar a una base como PostgreSQL o BigQuery
- [ ] Publicar el dashboard en Power BI Service
 
## 14. Cómo reproducir el proyecto
 
1. Clona el repositorio:
```bash
git clone https://github.com/TU_USUARIO/olist-ecommerce-analysis.git
cd olist-ecommerce-analysis
```
2. Crea y activa un entorno virtual e instala las dependencias (PowerShell):
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
3. Descarga los CSV desde Kaggle y colócalos en la carpeta `data/`.
4. Crea la base de datos:
```powershell
python scripts/load_data.py
```
5. Abre `olist.db` con DB Browser for SQLite y ejecuta las consultas de la carpeta `sql/`.
6. (Opcional) Abre `notebooks/01_analisis_ventas.ipynb` en VS Code para ver el análisis con gráficos.
7. Exporta las tablas para el dashboard:
```powershell
python scripts/export_for_powerbi.py
```
   Luego abre `dashboard/olist_dashboard.pbix` en Power BI Desktop. El archivo ya incluye los datos importados; para actualizarlos, apunta los orígenes a `dashboard/data/` (**Transformar datos → Configuración del origen de datos**).

## 15. Autor y créditos

**[Juan Alexis Leiva Leiva]** · Aspirante a Analista de Datos e Ingeniero de Datos
[LinkedIn](https://www.linkedin.com/in/leiva-leiva-juan-alexis/) · [GitHub](https://github.com/JuanALeivaLeiva) · [Correo](leivaleivaja26@gmail.com)

**Créditos de los datos:** conjunto de datos público de Olist publicado en Kaggle. Este proyecto tiene fines educativos y de portafolio.
