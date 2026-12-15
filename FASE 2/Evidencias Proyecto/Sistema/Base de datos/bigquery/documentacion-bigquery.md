# BigQuery: histórico y análisis

AgroSense usa dos bases de datos con responsabilidades distintas:

| | PostgreSQL | BigQuery |
|---|---|---|
| Tipo | Transaccional (OLTP) | Analítica (OLAP) |
| Uso | La aplicación: usuarios, configuración, riego, dashboard | Histórico completo, análisis SQL, machine learning |
| Lecturas crudas | Últimos 30 días (`Retention:RawReadingDays`) | Todas |
| Resúmenes por minuto | Siempre | — (se calculan con SQL cuando se necesitan) |

```
ESP32 → Firebase → API .NET → PostgreSQL ──(cada 5 min)──► BigQuery
```

El backend exporta cada 5 minutos las lecturas y los riegos terminados (`DataExport/BigQueryExporter.cs`).
Usa *load jobs*, que son gratuitos y funcionan también en el modo sandbox (sin facturación).
Las lecturas crudas solo se borran de PostgreSQL **después** de haberse exportado.

## 1. Dar permisos a la cuenta de servicio (una sola vez)

El backend usa la misma cuenta de servicio de Firebase:
`firebase-adminsdk-fbsvc@agrosense-a1b2c.iam.gserviceaccount.com`

1. Abre https://console.cloud.google.com/iam-admin/iam?project=agrosense-a1b2c
   (es el mismo proyecto de Firebase; entra con la misma cuenta de Google).
2. Busca la fila de `firebase-adminsdk-fbsvc@...` → ícono de lápiz (**Editar principal**).
3. **Agregar otro rol** → `BigQuery Data Editor` (Editor de datos de BigQuery).
4. **Agregar otro rol** → `BigQuery Job User` (Usuario de trabajos de BigQuery).
5. **Guardar**. El backend lo detecta solo en el siguiente ciclo (máximo 5 minutos) y crea el dataset
   `agrosense` con las tablas `readings` e `irrigation_events`.

Si aparece un aviso de que la **API de BigQuery** no está habilitada:
https://console.cloud.google.com/apis/library/bigquery.googleapis.com?project=agrosense-a1b2c → **Habilitar**.

> **Sandbox:** sin cuenta de facturación, BigQuery funciona en modo sandbox: 10 GB de almacenamiento y
> 1 TB de consultas gratis al mes, pero **las particiones vencen a los 60 días**. Para conservar el
> histórico indefinidamente hay que vincular una cuenta de facturación (con este volumen el costo es ~0).

El estado de la exportación se ve en el panel: **Configuración → Flujo de datos**.

## 2. Tablas

**`agrosense.readings`** (particionada por día en `ts`, agrupada por `station_code`)
`reading_id, station_code, ts, received_at, temperature, air_humidity, soil_moisture, soil_raw,
light_total, spectral_violet … spectral_red, air_quality_raw, air_quality_voltage,
air_quality_saturated, pump_on, pump_mode, source_key, air_quality_ppm`

`air_quality_ppm` solo tiene valor desde que el MQ135 se calibró (las filas anteriores quedan en NULL). Si la
tabla ya existía, el backend agrega las columnas nuevas solo al iniciar.

**`agrosense.irrigation_events`** (particionada por día en `started_at`)
`event_id, station_code, started_at, ended_at, duration_seconds, mode, start_moisture, end_moisture, water_liters`

## 3. Consultas de ejemplo

Abre la consola: https://console.cloud.google.com/bigquery?project=agrosense-a1b2c

### Resumen diario
```sql
SELECT
  DATE(ts, 'America/Santiago') AS dia,
  COUNT(*) AS lecturas,
  ROUND(AVG(temperature), 1) AS temp_prom,
  ROUND(MIN(temperature), 1) AS temp_min,
  ROUND(MAX(temperature), 1) AS temp_max,
  ROUND(AVG(air_humidity), 1) AS humedad_aire_prom,
  ROUND(AVG(soil_moisture), 1) AS humedad_suelo_prom,
  ROUND(AVG(light_total), 0) AS luz_prom
FROM `agrosense-a1b2c.agrosense.readings`
WHERE station_code = 'agrosense-01'
GROUP BY dia
ORDER BY dia DESC;
```

### Perfil horario (ciclo diario promedio)
```sql
SELECT
  EXTRACT(HOUR FROM ts AT TIME ZONE 'America/Santiago') AS hora,
  ROUND(AVG(temperature), 2) AS temperatura,
  ROUND(AVG(air_humidity), 2) AS humedad_aire,
  ROUND(AVG(light_total), 0) AS luz
FROM `agrosense-a1b2c.agrosense.readings`
WHERE ts > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 14 DAY)
GROUP BY hora
ORDER BY hora;
```

### Riegos y agua por semana
```sql
SELECT
  DATE_TRUNC(DATE(started_at, 'America/Santiago'), WEEK(MONDAY)) AS semana,
  COUNT(*) AS riegos,
  ROUND(SUM(duration_seconds) / 60, 1) AS minutos,
  ROUND(SUM(water_liters), 1) AS litros,
  ROUND(AVG(end_moisture - start_moisture), 1) AS aumento_humedad_prom
FROM `agrosense-a1b2c.agrosense.irrigation_events`
GROUP BY semana
ORDER BY semana DESC;
```

### Velocidad de secado del suelo (puntos de % por hora, entre riegos)
```sql
WITH horas AS (
  SELECT TIMESTAMP_TRUNC(ts, HOUR) AS hora, AVG(soil_moisture) AS suelo, LOGICAL_OR(pump_on) AS hubo_riego
  FROM `agrosense-a1b2c.agrosense.readings`
  WHERE ts > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  GROUP BY hora
)
SELECT hora, suelo, suelo - LAG(suelo) OVER (ORDER BY hora) AS cambio_por_hora
FROM horas
WHERE NOT hubo_riego
ORDER BY hora DESC;
```

## 4. Pronóstico con BigQuery ML (ARIMA_PLUS)

**Automático:** `DataExport/BigQueryMlService.cs` entrena cada 12 horas (`BigQuery:MlRetrainHours`) un modelo
`forecast_<variable>` por variable (temperatura, humedad ambiental, humedad del suelo, luz y calidad del aire en ppm),
con el histórico por hora de los últimos 30 días y cada estación como serie separada. Guarda el pronóstico
de 48 h con intervalo de confianza del 90 % en PostgreSQL (`ml_forecasts`), y el panel lo muestra en
**Historial** (24 h y 7 días). Si una variable tiene menos de 48 horas con datos, queda en "Faltan datos" y
el Historial usa el pronóstico simple. El estado de cada modelo se ve en **Análisis → Modelos de pronóstico**.

Las consultas siguientes sirven para explorar o mostrar el modelo a mano en la consola:

Requiere al menos 2–3 días de datos continuos (idealmente una semana o más).

### Entrenar el modelo de temperatura
```sql
CREATE OR REPLACE MODEL `agrosense-a1b2c.agrosense.temperatura_arima`
OPTIONS (
  model_type = 'ARIMA_PLUS',
  time_series_timestamp_col = 'hora',
  time_series_data_col = 'temperatura',
  data_frequency = 'HOURLY',
  holiday_region = 'CL'
) AS
SELECT TIMESTAMP_TRUNC(ts, HOUR) AS hora, AVG(temperature) AS temperatura
FROM `agrosense-a1b2c.agrosense.readings`
WHERE station_code = 'agrosense-01' AND temperature IS NOT NULL
GROUP BY hora;
```

### Pronóstico de las próximas 24 horas (con intervalo de confianza del 90 %)
```sql
SELECT
  DATETIME(forecast_timestamp, 'America/Santiago') AS hora_local,
  ROUND(forecast_value, 1) AS temperatura_estimada,
  ROUND(prediction_interval_lower_bound, 1) AS minimo_probable,
  ROUND(prediction_interval_upper_bound, 1) AS maximo_probable
FROM ML.FORECAST(MODEL `agrosense-a1b2c.agrosense.temperatura_arima`,
                 STRUCT(24 AS horizon, 0.9 AS confidence_level));
```

### Evaluar el modelo
```sql
SELECT * FROM ML.ARIMA_EVALUATE(MODEL `agrosense-a1b2c.agrosense.temperatura_arima`);
```

El mismo patrón sirve para `soil_moisture`, `air_humidity` o `light_total` (cambiando la columna y el
nombre del modelo). Para la humedad del suelo conviene excluir las horas con riego, porque el riego es
una intervención externa que el modelo no puede anticipar.

## 5. Pronóstico del terreno (regresión lineal)

`DataExport/TerrainModelTrainer.cs` entrena, después de los ARIMA, un modelo `terrain_<estación>` (`LINEAR_REG`)
por estación con los últimos 60 días:

- **Target (`drying`):** puntos de humedad que pierde el suelo en una hora, calculado como la humedad de una hora
  menos la de la hora siguiente. Solo se usan horas seguidas, sin riego en ninguna de las dos y sin saltos del
  sensor (más de 20 puntos).
- **Variables de entrada:** humedad del suelo, temperatura, humedad del aire, luz y la hora del día
  (`hour_sin`, `hour_cos`, para que las 23:00 y las 0:00 queden cerca).
- **Mínimo:** 24 horas de secado. Si no se alcanza, el panel muestra "Faltan datos".

Los pesos (`ML.WEIGHTS`, en escala original y estandarizados) y la evaluación (`ML.EVALUATE`: R² y error
absoluto medio) se guardan en PostgreSQL (`terrain_models`). También se guarda una **línea base**: el error de no
usar modelo y suponer siempre el secado promedio (`BaselineMae`). El panel dice cuánto menos se equivoca el modelo.

Con ellos, `Stations/TerrainService.cs` proyecta la humedad del suelo hora a hora durante 48 h. Para la
temperatura, la humedad del aire y la luz de cada hora usa los pronósticos ARIMA, o el perfil horario de la
última semana si no los hay. Así la pestaña **Análisis** muestra:

- la humedad en 1, 3 y 6 h;
- cuándo llegará al umbral de riego;
- los riegos y el agua estimados para las próximas 24 h;
- el riesgo de estrés hídrico;
- qué factores pesan más en el secado, con una interpretación en palabras.

Para explorarlo a mano:
```sql
SELECT * FROM ML.EVALUATE(MODEL `agrosense-a1b2c.agrosense.terrain_agrosense_01`);
SELECT * FROM ML.WEIGHTS(MODEL `agrosense-a1b2c.agrosense.terrain_agrosense_01`, STRUCT(TRUE AS standardize));
```

## 6. Estudios de los sensores

`DataExport/MlStudyTrainer.cs` calcula, después del modelo del terreno, cinco estudios por estación con los
últimos 60 días. Cada uno responde una pregunta, se guarda ya interpretado en PostgreSQL (`ml_studies`, en JSON) y
se muestra en **Análisis → Estudios de los sensores**.

| Estudio | Pregunta | Modelo (`<estudio>_<estación>`) | Datos | Mínimo |
|---|---|---|---|---|
| Eficiencia del riego | ¿Cuánto sube el suelo con cada riego y cuánto debería durar la bomba? | `LINEAR_REG`, target `gain` (humedad final − inicial) con `minutes` y `start_moisture` | `irrigation_events` | 10 riegos |
| Calidad del aire | ¿Qué hace subir o bajar el CO₂ equivalente? | `LINEAR_REG`, target `ppm` con temperatura, humedad, luz y hora | Horas con MQ135 calibrado | 48 horas |
| Espectro de luz | ¿Qué tipos de luz recibe el cultivo y cuántas horas útiles al día? | `KMEANS` (3 grupos) con intensidad (log) y proporción azul, verde y roja | Horas con luz (sobre el 5 % del percentil 95) y las 6 bandas del AS7262 | 24 horas |
| Tipos de día | ¿Qué clases de día hay y cuánta agua gasta cada una? | `KMEANS` (3 grupos) con temperatura media, variación diaria, humedad del aire y luz | Días con 18 horas o más | 9 días |
| Sensores fuera de lo normal | ¿Qué lecturas no calzan con lo aprendido y qué sensor dejó de enviar? | `ML.DETECT_ANOMALIES` sobre los `forecast_*` (probabilidad ≥ 99 %) | Últimos 7 días | — |

Qué entrega cada uno:

- **Riego:** agua y puntos ganados por riego, litros por punto de humedad, minutos de bomba recomendados para ir
  del umbral de encendido al de apagado (comparados con el máximo configurado) y % de riegos que se cortan antes.
- **Calidad del aire:** perfil por hora, % de horas con aire bueno, comparación día/noche y qué factor pesa más.
- **Luz:** horas de luz útil al día (sobre el 20 % del percentil 95), composición del espectro, relación
  rojo/azul y los tipos de luz con sus horas típicas.
- **Tipos de día:** nombre de cada grupo según sus rasgos ("Días calurosos y soleados"), cuánta agua gasta cada
  tipo y de qué tipo fue el último día completo. La calidad de los grupos se mide con el índice Davies-Bouldin.
- **Anomalías:** lecturas fuera del rango esperado y sensores que dejaron de enviar datos mientras la estación sí
  envía (por ejemplo, un SHT3x desconectado).

Si una variable casi no cambia (los minutos varían menos de 3 s o la humedad inicial menos de 1 punto), no se usa como entrada: el modelo no
puede aprender de algo constante.

Para explorarlos a mano:
```sql
SELECT * FROM ML.WEIGHTS(MODEL `agrosense-a1b2c.agrosense.irrigation_simulador_01`, STRUCT(TRUE AS standardize));
SELECT * FROM ML.CENTROIDS(MODEL `agrosense-a1b2c.agrosense.day_types_simulador_01`);
SELECT * FROM ML.DETECT_ANOMALIES(MODEL `agrosense-a1b2c.agrosense.forecast_temperature`,
  STRUCT(0.99 AS anomaly_prob_threshold)) WHERE is_anomaly;
```

## 7. Análisis histórico en el portal

La página **Análisis** del panel consulta BigQuery (con 10 minutos de caché) y muestra totales, resumen
mensual, tendencia diaria de 90 días y hallazgos calculados automáticamente: velocidad de secado del suelo,
efecto de la temperatura en el secado (regresión y correlación), ciclo diario, relación luz-temperatura y riego
promedio. Usa las vistas `daily_summary` y `hourly_summary`, que el backend crea en el dataset.
