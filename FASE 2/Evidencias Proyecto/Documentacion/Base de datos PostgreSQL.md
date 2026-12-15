# Base de datos PostgreSQL

El esquema lo definen las migraciones de EF Core (`backend/src/AgroSense.Api/Data/Migrations`). La API las
aplica sola al arrancar, así que hay dos formas de tener la base en local:

## Opción A: con Docker (recomendada)

```bash
docker compose up -d --build
```

Crea PostgreSQL en el puerto **5434** (base `agrosense`, usuario `agrosense`, contraseña `agrosense_dev`),
aplica todas las migraciones y carga datos de prueba (usuario `demo@agrosense.cl`).

## Opción B: crearla a mano con el script SQL

Requiere PostgreSQL 14 o superior instalado.

```bash
createdb -U postgres agrosense
psql -U postgres -d agrosense -f docs/base-de-datos/esquema-postgres.sql
```

Para que la API use esa base, ajusta `ConnectionStrings:Postgres` en
`backend/src/AgroSense.Api/appsettings.Development.json`, por ejemplo:
`Host=localhost;Port=5432;Database=agrosense;Username=postgres;Password=<tu clave>`.

El script incluye el registro de migraciones (`__EFMigrationsHistory`): la API no intentará crear de nuevo
las tablas y solo aplicará las migraciones que se agreguen después.

Para regenerar el script después de una migración nueva (con la base de Docker al día):

```bash
docker exec agrosense-postgres pg_dump -U agrosense -d agrosense --schema-only --no-owner --no-privileges
docker exec agrosense-postgres pg_dump -U agrosense -d agrosense --data-only --inserts -t '"__EFMigrationsHistory"'
```

## Tablas

| Tabla | Qué guarda |
|---|---|
| `users` | Usuarios del panel (contraseña con hash). |
| `stations` | Estaciones (un ESP32 cada una): configuración de riego, estado del dispositivo, notificaciones, cultivo y coordenadas para el clima. |
| `station_members` | Qué usuarios ven cada estación y con qué rol (`admin` o `viewer`). |
| `readings` | Lecturas crudas de los sensores. En producción se conservan todas (`RAW_RETENTION_DAYS=0`): BigQuery gratuito borra a los 60 días. |
| `reading_minutes` | Resumen por minuto de las lecturas (promedio, mínimo y máximo); lo usan los gráficos. |
| `irrigation_events` | Cada riego: inicio, fin, modo y humedad del suelo antes y después. |
| `ingestion_cursors` | Última lectura de Firebase procesada por estación. |
| `export_states` | Avance de la exportación a BigQuery y última vez que se envió el respaldo semanal y el resumen diario por Telegram. |
| `ml_forecasts` | Pronósticos de 48 h de BigQuery ML (ARIMA_PLUS) por estación y variable. |
| `ml_model_runs` | Estado del último entrenamiento de cada modelo de pronóstico. |
| `terrain_models` | Modelo del terreno por estación (regresión de BigQuery ML): pesos, R² y error. |
| `ml_studies` | Estudios de BigQuery ML por estación (riego, calidad del aire, luz, tipos de día y anomalías), ya interpretados en JSON. |
| `forecast_checks` | Predicciones del modelo del terreno (a 1, 3, 6, 12 y 24 h) y la humedad medida después, para validar el modelo. |
| `field_notes` | Bitácora del terreno: riegos a mano, lluvia, abono, cambios de sensor (desde el panel o con `/nota` en Telegram). |
| `weather_hours` | Clima exterior por hora de Open-Meteo en la ubicación de la estación (medido y pronóstico). |
| `ai_interactions` | Preguntas al asistente con IA e informes semanales, con los tokens usados (para controlar el gasto). |
| `audit_entries` | Registro de acciones: quién cambió qué y cuándo. |
| `alert_states` | Alertas activas por estación, para avisar solo al activarse y al resolverse. |
| `__EFMigrationsHistory` | Migraciones ya aplicadas (lo maneja EF Core). |
