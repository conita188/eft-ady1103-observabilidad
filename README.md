## Análisis de Incidente SEV-1, Impacto Financiero y Evidencias (EFT ADY1103)

### 1.1 Resumen Ejecutivo y Cronología del Incidente

Se ejecutó una prueba controlada de interrupción crítica **SEV-1** sobre el Motor de Trading Fintech (`app.py`, sector 3) con tráfico sintético continuo (`load_generator.py`), monitoreada de extremo a extremo mediante **Prometheus**, **Grafana**, **AWS CloudWatch** (`us-east-1`) y **AWS SNS**.

| Hora Local (UTC-3) | Hora UTC | Evento / Hito | Fuente |
| :--- | :--- | :--- | :--- |
| ~23:09 | 02:09:00 | Activación de caída SEV-1 (`POST /simulate_downtime` → `ACTIVO (SEV-1 SIMULATED)`) y primer cruce de umbral (`11.0` errores HTTP `503` ≥ `2.0`). | SSH / CloudWatch |
| 23:10 | 02:10:59 | Transición de alarma `Alarma-SEV1-Errores-Fintech` de `OK` → `ALARM` y entrega de correo vía tópico SNS `fintech-sre-alerts`. | CloudWatch Alarms / SNS |
| 23:11 | 02:11:00 | Pico máximo registrado en `CriticalErrors503`: **23 errores HTTP 503** en 1 minuto (11.5× el umbral). | CloudWatch Metrics |
| ~23:14 | ~02:14:00 | Desactivación del incidente (`POST /simulate_downtime` → `INACTIVO (RECUPERADO)`). Duración total estimada: **~5 min 20 s** (`64` muestras a `5 s`). | SSH / Prometheus |
| ~23:15+ | ~02:15:00+ | Retorno progresivo a línea base: Pool BD `96%` → `7%`, estado `CAÍDA SEV-1` → `DEGRADADO`, caída gradual de errores `503` y lag de Kafka. | Grafana (Dashboards 1 y 2) |

* **MTTD aproximado (detección y alerta):** ~1 a 2 minutos desde el inicio del cruce (`02:09:00 UTC`) hasta la notificación por correo SNS (`02:10:59 UTC`).
* **MTTR de la prueba (restauración):** ~5 min 20 s (`320 s` de indisponibilidad efectiva medida en Prometheus).

---

### 1.2 Análisis de Causa Raíz (RCA)

* **Causa raíz directa:** Activación controlada del estado de falla SEV-1 (`IS_DOWNTIME_ACTIVE = True`) mediante el endpoint `POST /simulate_downtime` en `app.py`, el cual simula el agotamiento de dependencias críticas en el flujo transaccional (`/api/auth`, `/api/process`, `/api/confirm`).
* **Diagnóstico técnico diferencial (¿por qué NO fue falta de cómputo?):** Durante toda la caída, el uso de **CPU del host EC2** (`node-exporter:9100`) se mantuvo plano alrededor de **~2%**, mientras que la **saturación del pool de conexiones a BD** escaló de `6%–11%` a **`96%`**, la **latencia p95** saltó de `~620–680 ms` a **`~8 s`** y el **Kafka Consumer Lag** superó los **`800` mensajes** (desde una línea base de `0–5`). Esto confirma un **cuello de botella de I/O, contención de base de datos y encolamiento**, no saturación de CPU.
* **Factor de línea base detectado:** En operación normal, la disponibilidad HTTP ronda **`~78%–79%`** (por debajo del SLA objetivo de **`99.9%`**) debido a errores base `500`/`501` emitidos por el simulador, y el estado de salud alterna entre `ACTIVO` y `DEGRADADO`.
* **Hallazgo metodológico de observabilidad:** Al auditar el cálculo de pérdida en Prometheus se detectó que `prometheus.yml` opera con `scrape_interval: 5s` (no `15s`). Corregir el multiplicador de `* 15` a `* 5` evitó reportar una pérdida artificialmente triplicada (`$16.8K` erróneos frente a los **`$5.60K` reales**).

#### Plan de Remediación y Prevención

1. **Corto plazo (resiliencia de aplicación):** Limitar timeouts en llamadas a BD, aplicar *circuit breakers* con *fallbacks* controlados, ajustar tamaño del pool de conexiones y revisar el origen de los errores base `500`/`501` que mantienen la disponibilidad por debajo de `99.9%`.
2. **Mediano plazo (observabilidad y alertas):** Agregar alertas preventivas tempranas en Grafana/CloudWatch cuando `db_connection_pool_active` supere `80%` o `kafka_consumer_group_lag` supere `30` (antes de llegar a errores `503`), y configurar `TreatMissingData: notBreaching` junto con emisión periódica de ceros si se desea evitar transiciones a `Insufficient data`.
3. **Gobernanza FinOps:** Evaluar políticas de retención en CloudWatch Logs, reducir logs verbosos en `Development`, habilitar AWS Budgets y mantener el dashboard de costos en ventana relativa **`Last 13 days`** para preservar la visibilidad de anomalías históricas sin perder consultas en tiempo real.

---

### 1.3 Impacto Financiero y Gobernanza FinOps

#### A. Costo Directo de la Indisponibilidad SEV-1

Tomando como referencia un impacto de negocio de **`$43,050 USD` por 41 minutos de caída**, la tasa de pérdida es:

* **Tasa por minuto:** `$43,050 ÷ 41 min = $1,050 USD/min`
* **Tasa por segundo:** `$1,050 ÷ 60 s = $17.5 USD/s`
* **Consulta PromQL corregida (`scrape_interval: 5s`, modo `Instant`):**

```promql
sum_over_time(api_system_state{api_system_state="down"}[15m]) * 5 * 17.5
```

* **Pérdida total de la prueba:** `64 muestras × 5 s = 320 s (~5 min 20 s)` → **`$5,600 USD` (`$5.60K`)**. *(Nota: debido a la ventana móvil `[15m]`, el panel desciende gradualmente al ir saliendo las muestras iniciales —por ejemplo `$4.81K` con `55` muestras— hasta regresar a `$0` tras 15 minutos sin caída).*

#### B. Análisis de Costos Cloud (`EFT/FinOpsLab/Billing` — `Last 13 days`)

Se consultó la métrica histórica `HourlyEstimatedCharge` en AWS CloudWatch mediante *Metrics Insights* SQL (`GROUP BY Environment` y `GROUP BY Service, Environment`, `Period: 3600` / `86400`), evitando duplicación entre regiones (`us-east-1` y `sa-east-1`) y cubriendo el periodo con datos (`12/04`–`12/16`):

| Ambiente | Gasto Acumulado Estimado | Participación | Observación FinOps |
| :--- | :--- | :--- | :--- |
| **Production** | `~$28.4K USD` | **74%** | Consumo relativamente estable en el periodo analizado (`AmazonEC2` como mayor driver). |
| **Development** | `~$9.86K USD` | **26%** | Incluye **anomalía de costo** en `AmazonCloudWatch` entre **12/12 y 12/14**. |
| **Total Analizado** | **`~$38.26K USD`** | **100%** | Ventana relativa `Last 13 days` (mantiene trazabilidad histórica y consulta `now`). |

* **Anomalía FinOps identificada:** Entre el **12 y el 14 de diciembre de 2026**, **`AmazonCloudWatch` en `Development`** mostró un pico atípico elevado (~`$25–$28/h` agregados entre `us-east-1` y `sa-east-1`, frente a su línea base habitual de `~$2–$4/h`), candidato prioritario para optimización mediante filtros de ingestión, reducción de retención de logs y alertas de presupuesto por etiqueta (`CostCenter`, `Environment`).

---

### 1.4 Resumen de Evidencias y Métricas Comparadas

| Plataforma / Dashboard | Panel / Métrica | Línea Base | Durante Caída SEV-1 | Post-Recuperación |
| :--- | :--- | :--- | :--- | :--- |
| **Grafana — D1 Infraestructura** | Disponibilidad HTTP vs SLA (`99.9%`) | `~78%–79%` (rojo) | `69%` (pico transitorio `9%` en `[1m]`) | Recuperando hacia línea base |
| **Grafana — D1 Infraestructura** | Latencia p95 por endpoint | `~620–680 ms` | **`~8 s`** (`/api/auth`, `/process`, `/confirm`) | Descenso a niveles base |
| **Grafana — D1 Infraestructura** | Saturación Pool Conexiones BD | `6%–11%` (verde) | **`96%`** (rojo) | **`7%`** (verde) |
| **Grafana — D1 Infraestructura** | Kafka Consumer Lag | `0–5` mensajes | **`> 800` mensajes** | Descenso a niveles base |
| **Grafana — D1 Infraestructura** | Uso de CPU Host EC2 | `~2%` | `~2%` (sin saturación CPU) | `~2%` |
| **Grafana — D2 Negocio** | Estado de Salud (`api_system_state`) | `ACTIVO` / `DEGRADADO` | **`CAÍDA SEV-1`** (rojo) | `DEGRADADO` (amarillo) |
| **Grafana — D2 Negocio** | Tasa Órdenes Cripto (`trade_cripto`) | `~2.3–2.7` success / `~0.9–1.3` failed | `success` cae bajo `2 ops/s` (`failed` > `success`) | Tendencia de normalización |
| **Grafana — D2 Negocio** | `SettlementTimeMs` / `TradeVolume` | `~100–500 ms` / `~0.2–5` | Monitoreados en vivo | Operativos |
| **Grafana — D3 FinOps (`Last 13d`)** | Pérdida Financiera SEV-1 | `$0` (verde) | **`$5.60K`** (rojo; `$4.81K` en salida `[15m]`) | Retorna a `$0` tras 15 min |
| **Grafana — D3 FinOps (`Last 13d`)** | Gasto Prod vs Dev / Costo Horario | `74%` Prod (`$28.4K`) / `26%` Dev (`$9.86K`) | Pico histórico `AmazonCloudWatch` Dev (12/12–12/14) | Sin advertencias de ventana |
| **AWS CloudWatch — Alarma** | `Alarma-SEV1-Errores-Fintech` (`CriticalErrors503`) | `OK` (`0` errores) | `In alarm` (`11.0` a `02:09 UTC`, pico **`23`** a `02:11 UTC`) | Recuperación tras cese de `503` |
| **AWS SNS** | Tópico `fintech-sre-alerts` (etiquetas `FIN-003` / `Production`) | Suscripción confirmada | Correo `OK -> ALARM` recibido (`02:10:59 UTC`) | Datos personales y URL omitidos |

**Nota de seguridad:** Las capturas, el video demostrativo y los registros de SNS publicados en el repositorio tienen redactados/omitidos el correo electrónico de destino, el ID de cuenta AWS y el enlace de desuscripción del tópico `fintech-sre-alerts`.