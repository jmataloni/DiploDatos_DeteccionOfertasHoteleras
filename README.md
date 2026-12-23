# Proyecto final de la Diplomatura en Ciencia de Datos · Mentoría ID90Travel 2026

**Autores: Jeremías Taran, Martín Gabriel Gómez, Jael Mataloni, Francisco Cisneros**

## El problema
 
ID90Travel es una plataforma de viajes con tarifas preferenciales para empleados de aerolíneas y sus beneficiarios. El precio de un hotel cambia mucho según el destino, la época y la duración de la estadía, y el usuario no tiene una referencia para saber si lo que ve es una buena oportunidad.
 
**Pregunta:** dado el precio de una búsqueda hotelera y la historia de su mercado, ¿es una oferta?
 
Responderla implica resolver dos cosas: **contra qué comparar** (qué búsquedas forman un mismo mercado) y **cómo detectar** un precio inusualmente bajo sin datos que indiquen cuáles fueron ofertas reales.
 
## Los datos
 
Búsquedas hoteleras de 2024 y 2025, unos 5 millones de registros. Cada fila resume los precios de todos los hoteles mostrados en una búsqueda, no el de un hotel en particular.
 
| Grupo | Variables principales |
|---|---|
| Destino | `city`, `state`, `country` |
| Estadía | `date_start`, `date_end`, `nights` |
| Viajeros | `number_of_adults`, `number_of_kids`, `number_of_rooms` |
| Mercado | `avg_price_average` (precio), `count_repeated` (demanda), `avg_hotel_count` (oferta) |
 
Los cerca de 26.000 nombres de ciudad se agrupan en destinos canónicos por cercanía geográfica.


## Recorrido

```mermaid
flowchart LR
  A[TP1<br>Exploración del mercado] --> B[TP2<br>Curación y definición de mercado] --> C[TP3<br>Detector de ofertas y API]
```

| Etapa | Contenido |
|---|---|
| [TP1: Exploración](TP1/) | Calidad de datos, mapeo geográfico de destinos y homogeneidad de precios |
| [TP2: Curación](TP2/) | Limpieza, precio comparable, definición de mercado y comparación de detectores |
| [TP3: Detección de ofertas](TP3/) | Detector híbrido con cascada de fallback, evaluación temporal, API con FastAPI y Docker |

## Resultado

Un precio se marca como oferta si es anómalo para su mercado (`z_log < -0,875`) **y** está al menos 20% debajo de la mediana histórica.

Entrenando con 2024 y evaluando sobre 2025:

| Precision | Recall | F1 | FPR |
|---:|---:|---:|---:|
| 0,745 | 0,853 | 0,795 | 0,053 |

En el benchmark de 450 casos del mentor: F1 0,785, recall 0,689, FPR 0,044. Detalle en el [reporte final](TP3/reporte_final.md).

## Una corrección importante

En TP1 y TP2 el precio `avg_price_average` se trató como el total de la estadía. Es una tarifa **por noche y por habitación**, así que se dividía de más y las estadías largas parecían más baratas. En el TP3 se unificó la unidad, se recalibró el umbral y se regeneraron los resultados ([detalle](TP3/correccion_unidad_precio.md)).

## Cómo ejecutar el detector

```bash
cd TP3
pip install -r requirements.txt
python -m pytest -q tests
docker build -t hotel-deals . && docker run -p 8000:8000 hotel-deals
# Documentación de la API: http://localhost:8000/docs
```

Los CSV históricos completos no se incluyen en el repositorio. Las instrucciones para reproducir los resultados están en el [README del TP3](TP3/README.md).

## Origen del proyecto
 
La consigna y el análisis exploratorio de referencia son del [repositorio de la mentoría](https://github.com/martinid90/id90-hotel-deals-analysis). Este repositorio contiene la solución desarrollada por el Grupo 2.