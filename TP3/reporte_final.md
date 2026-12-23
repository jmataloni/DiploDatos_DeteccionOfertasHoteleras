**Grupo 2** · Jeremías Taran, Martín Gabriel Gómez, Jael Mataloni, Francisco Cisneros

---

# TP3 — Reporte final: algoritmo de detección de ofertas

## Pregunta

Dado el precio de una búsqueda hotelera y la historia de su mercado, ¿es una oferta? ¿Qué algoritmo lo detecta mejor, con qué cobertura, y cómo se evalúa sin una etiqueta externa?

## Conclusión ejecutiva

1. **Algoritmo elegido: detector híbrido con cascada de fallback.**
   - Marca oferta si $z_{\log} < -0{,}875$ y el descuento sobre la mediana histórica del contexto es ≥ 20%.
   - El contexto es `destino × mes × semana × estadía`. Si no hay 30 búsquedas independientes, la cascada baja hasta nivel país.
   - **Resultado en 2025, con baselines de 2024:** F1 0,795, precision 0,745, recall 0,853, FPR 5,3%, cobertura operativa 98,9%.
2. **Algoritmo ML** Un HistGradientBoosting con features exógenas (sin bucket, sin mediana, sin z) logra F1 0,783, menos que la regla (aunque la supera al ponderar por demanda: 0,763 contra 0,748). Se prefiere la regla porque es explicable, solo necesita los campos de la query y se mantiene recalculando medianas.
3. **La evaluación in-period es engañosa.** En un split aleatorio dentro de 2024 el mismo detector da F1 0,946. La caída a 0,795 en 2025 la explica la **deriva de precios entre años**, que es la principal fuente de error.
4. **Un −30% es un caso límite en este mercado.** Con la dispersión real (los mercados mezclan categorías de hotel), a −30% la regla marca el 44% de los casos y recién con un descuento del 50% o más marca más del 90%. Es un hallazgo relevante para discutir con negocio.
5. **Cerramos los pendientes del TP2:**
   - `price_bucket` queda fuera del modelo. Además, el análisis muestra que reproduce casi la etiqueta (0,07% de ofertas en `high`).
   - Soporte = 30 `n_records`.
   - El corte de outliers p99.9 queda cerrado: no mueve las métricas.
   - Hay fallback explícito en todos los casos.
6. **Riesgo principal cerrado tras la devolución: la unidad del precio.** La evidencia mostró que `avg_price_average` es tarifa por noche y por habitación, mientras que la API recibe el total de la estadía (`price_total`). En la entrega original ambos lados dividían por `noches × habitaciones × personas`, lo que desinflaba los baselines de entrenamiento y hacía caer el recall cuando un cliente enviaba el total real. Tras la devolución del mentor se unificó la convención (`price_std = avg_price_average / personas` en train y `price_total / (noches × hab × personas)` en la API), se regeneraron los artefactos, se recalibró el umbral ($z_{\log} < -0{,}875$, descuento ≥ 20%) y en el benchmark robusto del mentor el recall de `deal` pasó de `0,389 → 0,622` y el F1 de `0,528 → 0,734` (FPR 4,8%). Ver [`correccion_unidad_precio.md`](correccion_unidad_precio.md).

## Diseño de la evaluación

| Componente | Decisión |
|---|---|
| Datos | 5.157.428 búsquedas válidas, el 99,99% de las crudas. Se agregó un piso de 1 USD por habitación-noche-persona para filtrar errores. |
| Split | **Temporal:** train = check-in 2024 (2,52 M), test = check-in 2025 (2,64 M). Control: aleatorio 80/20 dentro de 2024. |
| Etiqueta | Regla híbrida sobre la **distribución realizada de 2025**, que los detectores no ven. Tiene etiqueta el 99,1% del test; la prevalencia es 15,4%. |
| Anti-leakage | Outliers, baselines, encoders y umbral del ML se ajustan solo en 2024. `price_bucket` no es feature ni dimensión. |
| Test set compartido | 3.600 búsquedas reales estratificadas (destino × estadía × etiqueta), 2.400 sintéticas (8 factores de precio) y 11 casos borde. Va en formato de query de la API. |
| Métricas | Precision y FPR como prioridad (un falso positivo daña la confianza), F1 para seleccionar, cobertura como restricción y accuracy como referencia. |

## Comparación de algoritmos (test temporal 2025)

| Algoritmo | Precision | Recall | F1 | FPR | Cobertura | F1 ponderado por demanda |
|---|---:|---:|---:|---:|---:|---:|
| A Naive aleatorio | 0,153 | 0,154 | 0,154 | 0,155 | 100% | 0,090 |
| B Naive mediana −20% | 0,507 | 0,960 | 0,663 | 0,170 | 99,8% | 0,547 |
| C Z-score gaussiano | 0,867 | 0,419 | 0,565 | 0,012 | 99,8% | 0,532 |
| D Percentil 10 | 0,800 | 0,691 | 0,741 | 0,031 | 99,8% | 0,704 |
| **E Híbrido + cascada** | **0,745** | **0,853** | **0,795** | **0,053** | **99,8%** | **0,748** |
| F HistGradientBoosting | 0,768 | 0,798 | 0,783 | 0,044 | 100% | 0,763 |
| G Random Forest | 0,688 | 0,740 | 0,713 | 0,061 | 100% | 0,683 |

## Casos controlados (sintéticos)

Porcentaje de búsquedas marcadas como oferta cuando el precio se fija en *factor × mediana del mercado 2025*:

| Factor | 0,3 | 0,4 | 0,5 | 0,7 | 0,85 | 1,0 | 1,3 | 1,5 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Verdad (definición) | 100% | 100% | 97% | 36% | 0% | 0% | 0% | 0% |
| E Híbrido | 100% | 99% | 93% | 44% | 8% | 1% | 0% | 0% |
| F HistGB | 98% | 94% | 83% | 33% | 8% | 4% | 2% | 1% |
| B Mediana −20% | 100% | 100% | 99% | 89% | 34% | **9%** | 1% | 1% |

- E y F siguen la forma de la curva de la definición; E queda más cerca. Ver en carpeta Figuras
- B marca el 9% de los precios **iguales** a la mediana 2025: el mercado se movió respecto de la historia.

A través de la API, el test set compartido da:
- **Bloque real:** F1 0,902, precision 0,947, FPR 4,8%. Está balanceado 50/50, así que estos números no se comparan con los poblacionales.
- **Bloque sintético:** F1 0,921.
- **Casos borde:** se resuelven todos con la decisión esperada (fallback a país, `insufficient_data`, `invalid_price`, `invalid_input`).

## Análisis de errores

| Hallazgo | Evidencia |
|---|---|
| Los errores vienen de la **deriva del mercado**, no de casos cerca del umbral | En los falsos positivos el mercado 2025 se abarató un 15% (mediana); en los falsos negativos se encareció un 15% |
| Mejor en destinos principales | F1 0,836 en el top 50, contra 0,771 en la cola y 0,780 en las ciudades sin mapeo |
| Los fallbacks no disparan los FP | FPR entre 4,6% y 6,2% en L1 a L6; el más alto es L4 (destino × estadía) |
| Fin de año más difícil | En diciembre el recall es 0,82 y la precision 0,69, los valores más bajos del año |
| `price_bucket` ≈ etiqueta | Ofertas: 0,07% en `high` contra 52% en `low`. Usarlo como feature sería leakage. |

## Sensibilidad

| Variante | F1 | Precision | Cobertura | Lectura |
|---|---:|---:|---:|---|
| Soporte ≥ 10 / 30 / 50 / 100 | 0,770 / **0,795** / 0,798 / 0,795 | 0,714 / 0,745 / 0,751 / 0,749 | 100 / 99,8 / 99,6 / 98,9% | De 30 en adelante casi no cambia; 30 da más cobertura que 50 |
| `demand_weight ≥ 30` | 0,776 | 0,718 | 100% | Contar repeticiones infla el soporte |
| Sin fallback (solo L1) | 0,817 | 0,759 | 44,7% | Preciso pero pierde mucha cobertura |
| Sin semana del mes | **0,805** | **0,761** | 99,8% | La semana sobre-segmenta |
| Solo destino | 0,774 | 0,740 | 94,3% | Mes y estadía aportan, además de cobertura |
| $z_{\log}$ < −1,25 | 0,721 | 0,909 | 99,8% | Modo conservador: FPR 1,1% |
| Descuento 10% / 20% / 30% | 0,793 / 0,795 / 0,802 | 0,739 / 0,745 / 0,778 | 99,8% | Efecto chico; 30% baja el FPR a 4,3% |
| p99 vs sin corte | 0,799 … 0,794 | 0,752 … 0,743 | 99,8% | Diferencia chica; se mantiene p99.9 |

## Decisiones descartadas

- **Z-score gaussiano:** detecta menos de la mitad de las ofertas.
- **Percentil 10:** impone una cuota fija
- **Mediana −20%:** FPR del 28%.
- **Random Forest:** peor que el boosting y poco sensible al precio.
- **HistGradientBoosting en producción:** rinde parecido, pero no es explicable y necesita `avg_hotel_count`, que no viene en la query. Queda como alternativa

## Corrección post-devolución (unidad del precio y recalibración)

La evidencia sobre el dataset indica que `avg_price_average` es una tarifa por noche y por habitación, no el total de la estadía. En búsquedas de 2 adultos y 1 habitación:

| Noches | 1 | 2 | 3 | 5 | 7 |
|---|---:|---:|---:|---:|---:|
| Mediana de `avg_price_average` (USD) | 138 | 153 | 177 | 193 | 208 |

La fórmula heredada (`precio / (noches × hab × personas)`) dividía además por noches y habitaciones en entrenamiento, lo que desinflaba los baselines (~3×) y provocaba caída de recall frente a un cliente que enviara el total real de la estadía (`price_total`).

Siguiendo los 6 pasos de la devolución del mentor ([`correccion_unidad_precio.md`](correccion_unidad_precio.md)):
- **Convención única:** `price_std = avg_price_average / (adults + kids)` en entrenamiento y `price_std = price_total / (nights × rooms × (adults + kids))` en la API.
- **Umbral recalibrado:** $z_{\log} < -0{,}875$ y descuento ≥ 20% (máximo F1 con FPR ≤ 5% sobre validación ciega estratificada).
- **Benchmark robusto del mentor (450 casos):** recall `0,389 → 0,622`, F1 `0,528 → 0,734`, precision `0,824 → 0,896`, FPR `0,056 → 0,048` (artefactos de la muestra). Con el dataset completo: recall `0,689`, F1 `0,785`, precision `0,912`, FPR `0,044`.

**Limitaciones que siguen abiertas:**

1. **Sin categoría de hotel.** La dispersión de cada mercado mezcla hoteles económicos y de lujo.
2. **Deriva interanual.** Hace falta una ventana móvil para los baselines y monitorear la tasa de marcado.
3. **La API sirve baselines de 2024.** Así el test set es reevaluable sin fuga.

## Trabajo futuro

1. Baselines con ventana móvil de 12 meses y monitoreo de deriva.
2. Incorporar la categoría real del hotel (estrellas / tier de proveedor).
3. Explorar la cascada sin semana del mes ($L1 = \text{destino} \times \text{mes} \times \text{estadía}$) en datos futuros.

