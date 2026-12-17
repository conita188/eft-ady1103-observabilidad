# Diseño, Implementación y Validación de Arquitectura de Observabilidad Integral y Gobernanza FinOps

**Consultoría SRE sobre un incidente crítico Nivel 1 (SEV-1) — FastPay Latam (Sector 3: Fintech)**

| Parámetro Institucional | Detalle |
| :--- | :--- |
| **Asignatura / Código** | Monitoreo y Observabilidad (`ADY1103`) |
| **Evaluación** | Evaluación Final Transversal (EFT) — Encargo Técnico (`30%` de la EFT; la EFT equivale al `40%` de la asignatura) |
| **Rol Desempeñado** | Consultor SRE / Ingeniero de Observabilidad e Infraestructura |
| **Estudiante** | Constanza Catalina Retamal Muñoz |
| **Docente** | Carlos Maureira |
| **Entorno Cloud** | AWS Academy Learner Lab — Región `us-east-1` (N. Virginia), EC2 `t2.small` (`fintech-server-conny`, EBS `gp3` `8 GiB`), IAM Role `LabRole` |
| **Repositorio Público** | `https://github.com/conita188/eft-ady1103-observabilidad` (rama `main`) |
| **Fecha de Entrega** | 17 de diciembre de 2026 |

---

## Declaración de Uso de Inteligencia Artificial

Para la elaboración documental, revisión técnica y verificación aritmética de la Evaluación Final Transversal (EFT) de **ADY1103 — Monitoreo y Observabilidad**, se utilizaron **Gemini (Google)** y **ChatGPT (OpenAI)** como herramientas de apoyo académico en concordancia con las buenas prácticas de transparencia tecnológica.

- **Propósito específico:** organización de la estructura del informe técnico ejecutivo y del `README.md` conforme a la pauta; auditoría aritmética de consultas PromQL y cálculos FinOps (detección del multiplicador `scrape_interval: 5s` frente a `15s`, corrección de `rate()` a `deriv()` y `and on()` en Q3, y estimación referencial del costo mensual del stack); diagnóstico guiado al reiniciar el laboratorio EC2 (`venv`); diseño del JSON del dashboard unificado en CloudWatch; validación de privacidad en capturas; comandos locales en Windows PowerShell (`ffmpeg` y `git`); y apoyo en la estructuración de la defensa oral.
- **Ejemplos de prompts empleados:**
  - *«Revisa los dashboards de Grafana y la alarma de CloudWatch durante la caída SEV-1 y dime qué ajustes debo corregir antes de entregar.»*
  - *«Ayúdame a redactar el análisis de causa raíz, el impacto financiero ($5.60K) y el resumen de evidencias para el README y la presentación de la EFT ADY1103.»*
  - *«Dame los comandos en PowerShell para extraer los GIFs dinámicos limpios de privacidad desde mi grabación local y subirlos a GitHub.»*
  - *«Revisa la consistencia entre el informe Word v3, consultas_promql.txt, el dashboard unificado de CloudWatch y el README.md.»*
- **Autoría y verificación técnica:** el despliegue en AWS Academy Learner Lab, la configuración y ejecución de Docker Compose, la reactivación del entorno virtual (`venv`), la ingesta FinOps hacia CloudWatch, las simulaciones controladas SEV-1, la creación de `Fintech-Observability-Unified`, el filtro métrico, la alarma CloudWatch, el tópico SNS, el etiquetado FinOps en los recursos AWS, la toma y redacción de evidencias y la publicación en GitHub fueron ejecutados y verificados directamente por la estudiante en el entorno real de laboratorio.

---

## Índice

1. [Introducción y Contexto de Negocio](#1-introducción-y-contexto-de-negocio)
2. [Planteamiento del Problema, Post-Mortem y SLA/SLO Afectados](#2-planteamiento-del-problema-post-mortem-y-slaslo-afectados)
3. [Objetivos de la Observabilidad](#3-objetivos-de-la-observabilidad)
4. [Desarrollo de la Solución y Arquitectura Híbrida](#4-desarrollo-de-la-solución-y-arquitectura-híbrida)
5. [Ejecución y Reproducibilidad del Laboratorio](#5-ejecución-y-reproducibilidad-del-laboratorio)
6. [Dashboards, Evidencias Dinámicas y Trazabilidad AWS](#6-dashboards-evidencias-dinámicas-y-trazabilidad-aws)
7. [Análisis de Causa Raíz (RCA) y Matriz Comparativa](#7-análisis-de-causa-raíz-rca-y-matriz-comparativa)
8. [Impacto Financiero, Costos Simulados y Estrategia FinOps](#8-impacto-financiero-costos-simulados-y-estrategia-finops)
9. [Plan de Mejora Integral (SRE, Seguridad y FinOps)](#9-plan-de-mejora-integral-sre-seguridad-y-finops)
10. [Conclusiones](#10-conclusiones)
11. [Limpieza del Entorno AWS](#11-limpieza-del-entorno-aws)

---

## 1. Introducción y Contexto de Negocio

**FastPay Latam** opera un motor transaccional financiero modelado sobre el **Sector 3 (Fintech: Motor de Trading Cripto)** del simulador de laboratorio. Cada usuario virtual ejecuta continuamente un flujo crítico de tres solicitudes `HTTP POST` encadenadas:

1. **`/api/auth`:** autenticación y validación del cliente (`CUST-1001` a `CUST-1015`).
2. **`/api/process`:** ejecución de órdenes `trade_cripto` (`BUY`/`SELL` sobre `BTC`, `ETH`, `AAPL` y `TSLA`), actualizando los KPIs `TradeVolume` (`0.1–5.0`) y `SettlementTimeMs` (`100–500 ms`).
3. **`/api/confirm`:** confirmación final, persistencia simulada y escritura del evento transaccional estructurado en JSON (`app/transactions.log`).

En plataformas de alta concurrencia financiera, vigilar solo si una máquina virtual responde `ping` o cuánta CPU consume resulta insuficiente para proteger el negocio. Esta consultoría implementa una arquitectura de **observabilidad integral híbrida** que integra métricas de alta resolución (`5 s`), logs estructurados en JSON, alertamiento automatizado y análisis económico **FinOps**.

---

## 2. Planteamiento del Problema, Post-Mortem y SLA/SLO Afectados

El documento **Post-Mortem** base registra un incidente crítico **Nivel 1 (SEV-1)** sin detección temprana automatizada:

- **Duración registrada:** `41 minutos` (`2,460 segundos`) de indisponibilidad transaccional.
- **Pérdida financiera documentada:** **`$43,050 USD`** en ingresos perdidos.
- **Tasa unitaria derivada:** `$43,050 ÷ 41 min = $1,050.00 USD/min` → **`$17.50 USD/segundo`**.
- **SLA/SLO e Indicadores SRE afectados:**

| Concepto SRE | Definición Operativa | Impacto en FastPay Latam (`ADY1103`) |
| :--- | :--- | :--- |
| **SLI** | Indicador cuantitativo del nivel de servicio | Disponibilidad HTTP no-5xx (`%`), latencia `p95` (`s`) y éxito transaccional `trade_cripto` (`HTTP 200`) |
| **SLO / SLA** | Objetivo interno / compromiso contractual | **SLA `99.9%`** de disponibilidad; umbral de degradación **`p95 > 0.8 s`** |
| **Error Budget** | Margen máximo tolerado (`1 − SLA`) | `0.1%` mensual ≈ `43.8 min/mes`; **una caída de `41 min` consume `~93.6%`** del presupuesto mensual |
| **MTTD** | Tiempo medio de detección y aviso | Sin alertas previas; reducido a **`~1–2 min`** con CloudWatch Alarms + AWS SNS |
| **MTTR** | Tiempo medio de restauración | De `41 min` reactivos a **`~5 min 20 s` (`320 s`)** medidos en la corrida controlada |

> **Comportamiento anómalo simulado (`POST /simulate_downtime`):** activa `IS_DOWNTIME_ACTIVE = True` en `app/app.py`, emulando pérdida de conectividad con la base de datos maestra: fija `db_connection_pool_active` entre `95%–100%`, incrementa `kafka_consumer_group_lag` en `+10` a `+50` mensajes por petición, introduce esperas bloqueantes de `3.0–8.0 s` y responde HTTP `500` (*Deadlock detected*) o `503` (*Database connection timeout*) con *stacktrace* JSON.

---

## 3. Objetivos de la Observabilidad

**Objetivo general:** diseñar, implementar y validar una plataforma de observabilidad híbrida (Prometheus, Grafana, AWS CloudWatch y SNS) capaz de detectar oportunamente incidentes SEV-1, aislar su causa raíz y cuantificar el impacto económico por indisponibilidad y el gasto cloud simulado bajo principios SRE y FinOps.

- **OE1 — Despliegue reproducible:** orquestar el stack Open Source con Docker Compose (`scrape_interval: 5s`, retención `15d`).
- **OE2 — Centralización en AWS:** enviar logs JSON y métricas históricas simuladas de costos hacia CloudWatch usando `LabRole`.
- **OE3 — Visualización ejecutiva:** implementar tres tableros semaforizados en Grafana (Infraestructura, Negocio y FinOps) y un dashboard unificado en AWS CloudWatch (`Fintech-Observability-Unified`).
- **OE4 — Alertamiento proactivo:** enlazar el filtro métrico `Filtro-Errores-503-Fintech` con `Alarma-SEV1-Errores-Fintech` y notificaciones automáticas vía SNS (`fintech-sre-alerts`).
- **OE5 — Validación, trazabilidad y FinOps:** auditar fórmulas PromQL, etiquetar recursos AWS, documentar evidencias estáticas/dinámicas limpias de privacidad y proponer una hoja de ruta priorizada.

---

## 4. Desarrollo de la Solución y Arquitectura Híbrida

### 4.1 Arquitectura General

```mermaid
flowchart LR
    subgraph EC2["AWS EC2 Ubuntu t2.small (us-east-1) · IAM LabRole"]
        LG["load_generator.py<br/>(5 VUs Keep-Alive)"] -->|HTTP POST| API["app.py (Flask :5000)<br/>Sector 3: Fintech"]
        API -->|JSON tail| LOGS["transactions.log"]
        PROM["Prometheus v2.54.1 (:9090)<br/>scrape_interval: 5s · ret. 15d"] -->|scrape 5s| API
        PROM -->|scrape 5s| NE["Node Exporter v1.8.2 (:9100)<br/>CPU · RAM · I/O"]
        GRAF["Grafana 11.2.0 (:3000)<br/>D1 Infra · D2 Negocio · D3 FinOps"] -->|PromQL| PROM
        CWAGENT["CloudWatch Agent (60s)"] -->|read| LOGS
    end

    subgraph AWS["AWS Cloud Gestionado (us-east-1)"]
        CWLG["Log Group<br/>/eft/fintech/transactions"] --> MF["Metric Filter<br/>Filtro-Errores-503-Fintech<br/>{ $.status_code = 503 }"]
        MF --> CWM["CloudWatch Metrics<br/>EFT/Fintech/Observability<br/>CriticalErrors503"]
        API -->|boto3 /seed_finops| FINOPS["EFT/FinOpsLab/Billing<br/>HourlyEstimatedCharge (simulado)"]
        CWM --> ALM["Alarma-SEV1-Errores-Fintech<br/>Sum >= 2 en 1 min"]
        ALM -->|OK -> ALARM| SNS["AWS SNS<br/>fintech-sre-alerts"]
        CWDB["Dashboard Unificado<br/>Fintech-Observability-Unified"]
        CWLG --> CWDB
        CWM --> CWDB
        ALM --> CWDB
        FINOPS --> CWDB
    end

    CWAGENT -->|logs 60s| CWLG
    GRAF -->|Metrics Insights| FINOPS
```

**Justificación del enfoque híbrido:**

| Criterio | Prometheus + Grafana (Open Source) | Amazon CloudWatch + SNS (Gestionado) |
| :--- | :--- | :--- |
| **Granularidad** | Alta resolución (`5 s`) para detectar micro-cortes SEV-1 | Estándar (`60 s`), ideal para logs y alarmas durables |
| **Modelo de costos** | Sin licencias; solo cómputo EC2 y disco EBS | Pago por uso (ingestión, métricas custom, alarmas) |
| **Carga operativa** | Gestión propia de contenedores, retención (`15d`) y seguridad | Servicio gestionado con IAM/SNS integrado |

### 4.2 Stack de Contenedores Open Source (`infraestructura/docker-compose.yml`)

| Contenedor | Imagen y Versión | Puerto | Rol |
| :--- | :--- | :---: | :--- |
| `fintech-node-exporter` | `prom/node-exporter:v1.8.2` | `9100` | Métricas de SO del host EC2 (`/proc`, `/sys`, `/` en `:ro`) |
| `fintech-prometheus` | `prom/prometheus:v2.54.1` | `9090` | Scraping cada `5 s`, TSDB (`15d`) y motor PromQL |
| `fintech-grafana` | `grafana/grafana:11.2.0` | `3000` | Visualización unificada (`MIN_REFRESH_INTERVAL=5s`) |

> **Observación de seguridad:** en el manifiesto de laboratorio las credenciales iniciales de Grafana se declaran como variables en texto plano; en producción deben externalizarse hacia `.env` (excluido en `.gitignore`) o AWS Secrets Manager, restringiendo además los puertos `3000` y `9090` por IP.

### 4.3 Configuración de Recolección (`prometheus/prometheus.yml`)

`scrape_interval: 5s`, `evaluation_interval: 5s`, etiquetas externas `environment: 'production'` y `sector: 'fintech'`:

| Job Name | Target | Frecuencia / Timeout | Etiquetas Adicionales |
| :--- | :--- | :--- | :--- |
| `prometheus-server` | `localhost:9090/metrics` | `5 s` | `component: observability-core` |
| `ec2-infrastructure` | `node-exporter:9100/metrics` | `5 s` | `instance_role: trading-engine-host` |
| `fintech-trading-api` | `host.docker.internal:5000/metrics` | `5 s` (timeout `4 s`) | `service: order-execution-api`, `rubro: fintech` |

### 4.4 Instrumentación y Telemetría Real (`app/app.py`)

| Categoría | Métrica Prometheus | Tipo | Etiquetas / Comportamiento |
| :--- | :--- | :--- | :--- |
| HTTP | `http_requests_total` | Counter | `method`, `endpoint`, `status_code` (base: `200`, `460`, `500`, `501`; SEV-1: `500`, `503`) |
| HTTP | `http_request_duration_seconds` | Histogram | `endpoint`; buckets: `0.1, 0.3, 0.5, 0.7, 1.0, 2.0, 5.0, 10.0 s` |
| Negocio | `business_transactions_total` | Counter | `tx_type` (`trade_cripto`), `state` (`success` / `failed`) |
| Negocio | `business_kpi_value` | Gauge | `kpi_name`: `TradeVolume` (`0.1–5.0`) y `SettlementTimeMs` (`100–500`) |
| Infraestructura | `db_connection_pool_active` | Gauge | Normal: `5%–20%`; SEV-1: `95%–100%` |
| Infraestructura | `kafka_consumer_group_lag` | Gauge | Normal: `0–5` msgs; SEV-1: `+10` a `+50` msgs por petición |
| Infraestructura | `api_active_threads` | Gauge | Hilos concurrentes atendiendo solicitudes |
| Estado | `api_system_state` | Enum (cliente) / series numéricas tipo gauge (Prometheus) | `healthy`, `degraded`, `down` (ventana móvil de 20 peticiones) |
| Contexto | `api_business_context` | Info | `rubro` (`Fintech` tras `/seed_finops`), `v2.4.1-stable`, `production` |

> **Nota técnica sobre `api_system_state`:** aunque se declara con la clase `Enum` de `prometheus_client` en Python, Prometheus no tiene un tipo nativo `Enum`; internamente lo expone y almacena como series numéricas tipo gauge (`1` activo / `0` inactivo) diferenciadas mediante la etiqueta `api_system_state`.

### 4.5 Consultas PromQL Clave (`prometheus/consultas_promql.txt`)

Las cuatro consultas almacenadas y comentadas en `prometheus/consultas_promql.txt` son:

**1. Tasa de disponibilidad HTTP frente al SLA `99.9%` (ventana móvil `[1m]`):**
```promql
(
  sum(rate(http_requests_total{status_code!~"5.."}[1m]))
  /
  sum(rate(http_requests_total[1m]))
) * 100
```

**2. Latencia percentil 95 (`p95`) por endpoint (umbral de degradación `> 0.8 s`):**
```promql
histogram_quantile(
  0.95,
  sum by (le, endpoint) (rate(http_request_duration_seconds_bucket[1m]))
)
```

**3. Correlación entre saturación del Pool BD y crecimiento de cola Kafka (Gauge + `on()`):**
```promql
max(db_connection_pool_active)
and on()
(max(deriv(kafka_consumer_group_lag[1m])) > 0)
```
*Ajuste técnico aplicado:* se utiliza `deriv()` en lugar de `rate()` porque `kafka_consumer_group_lag` es un **Gauge** (sube y baja entre `0` y `5` mensajes en operación normal), evitando que Prometheus interprete descensos como reinicios de contador, y se emplea `and on()` con `max()` en ambos lados para corregir el emparejamiento de etiquetas.

**4. Pérdida financiera estimada SEV-1 (modo `Instant` en Grafana, calibrada a `scrape_interval: 5s`):**
```promql
sum_over_time(api_system_state{api_system_state="down"}[15m]) * 5 * 17.5
```

### 4.6 Logs Estructurados, Filtro Métrico, Alarma y SNS (AWS)

- **CloudWatch Agent (`cloudwatch/amazon-cloudwatch-agent.json`):** recolecta `app/transactions.log` (JSON puro) cada `60 s` (`run_as_user: root`) hacia el Log Group **`/eft/fintech/transactions`** (`Stream: {instance_id}-trading-api`).
- **Filtro métrico (`Filtro-Errores-503-Fintech`):** patrón `{ $.status_code = 503 }` → namespace `EFT/Fintech/Observability`, métrica **`CriticalErrors503`** (valor `1`, default `0`).
- **Alarma (`Alarma-SEV1-Errores-Fintech`):** condición `Sum >= 2` para `1` datapoint dentro de `1 minuto` (`60 s`). Con una pérdida de `$1,050 USD/min`, dos o más errores `503` sostenidos descartan fallos aislados y activan el aviso antes de acumular pérdidas mayores.
- **Notificación (`fintech-sre-alerts`):** transición `OK -> ALARM` disparada a las `02:10:59 UTC` (`11.0` en el primer datapoint de las `02:09:00 UTC`), llegando a un pico de `23` errores `503` a las `02:11:00 UTC`. La alarma tiene propagación habilitada (`Tags in actions and events: Enabled / All tags`).

---

## 5. Ejecución y Reproducibilidad del Laboratorio

```bash
# 1. Levantar stack Open Source (Prometheus, Node Exporter y Grafana)
docker compose -f infraestructura/docker-compose.yml up -d

# 2. Preparar entorno Python y levantar API + generador de carga (5 VUs)
cd app
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
nohup python app.py > app.log 2>&1 &
nohup python load_generator.py > load.log 2>&1 &

# 3. Cargar métricas históricas FinOps SIMULADAS y activar Sector 3 (Fintech)
#    (Ejecutar una sola vez para evitar acumulación aditiva en CloudWatch)
curl -X POST -H "Content-Type: application/json" -d '{"sector": "3"}' http://localhost:5000/seed_finops

# 4. Verificar exposición de métricas y alternar simulación SEV-1 (toggle)
curl -s http://localhost:5000/metrics | head -n 10
curl -X POST http://localhost:5000/simulate_downtime
```

> **Nota sobre reinicios en AWS Academy:** si la instancia EC2 se detiene y reinicia, cambia su IP pública dinámica y los procesos Python deben reactivarse usando `source venv/bin/activate` (no el `python3` global del sistema) y verificando `sudo systemctl status amazon-cloudwatch-agent`.

### Estructura del Repositorio

```text
eft-ady1103-observabilidad/
├── README.md
├── app/
│   ├── app.py
│   ├── load_generator.py
│   └── requirements.txt
├── infraestructura/
│   └── docker-compose.yml
├── prometheus/
│   ├── prometheus.yml
│   └── consultas_promql.txt
├── cloudwatch/
│   └── amazon-cloudwatch-agent.json
└── evidencias/
    ├── dashboards_dinamicos/
    │   ├── d1_infra_inicio.gif
    │   ├── d1_infra_sev1.gif
    │   ├── d1_latencia_p95.png
    │   ├── d2_negocio_sev1.gif
    │   └── d3_finops_13d.gif
    ├── promql/
    │   ├── promql_q3_correlacion.png
    │   └── promql_q4_perdida_sev1.png
    ├── cloudwatch/
    │   ├── cloudwatch_dashboard_unificado_top.png
    │   ├── cloudwatch_dashboard_unificado_bottom.png
    │   └── cloudwatch_metric_filter.png
    ├── alarmas_sns/
    │   ├── cloudwatch_alarma_in_alarm.png
    │   ├── sns_notificacion_cloudwatch.png
    │   └── sns_confirmacion_correo.png
    └── finops_tags/
        ├── tags_instancia.png
        ├── tags_ebs.png
        ├── tags_grupo_De_logs.png
        └── tags_sns.png
```

---

## 6. Dashboards, Evidencias Dinámicas y Trazabilidad AWS

> **Control de privacidad:** las capturas, GIFs y registros publicados omiten o redactan el correo personal de destino, la dirección IP pública de EC2, credenciales de sesión, el identificador de cuenta AWS (`12 dígitos`), el usuario `voclabs`, el enlace de desuscripción SNS y los marcadores del navegador.

### 6.1 Dashboards Dinámicos en Grafana (Segunda Corrida Demostrativa — `02:54 UTC`)

- **Dashboard 1 — Infraestructura (inicio: disponibilidad `78%`, Pool BD `12% → 85%`):**
  ![D1 Infraestructura inicio](evidencias/dashboards_dinamicos/d1_infra_inicio.gif)
- **Dashboard 1 — Infraestructura (caída SEV-1: `76% → 0%`, Pool BD `85% → 100%`, Kafka Lag `> 2,300`):**
  ![D1 Infraestructura SEV-1](evidencias/dashboards_dinamicos/d1_infra_sev1.gif)
- **Dashboard 1 — Latencia `p95` (`9.08 s` en `/api/auth` y Pool BD `100%`):**
  ![D1 Latencia p95](evidencias/dashboards_dinamicos/d1_latencia_p95.png)
- **Dashboard 2 — Negocio (transición `ACTIVO` verde → `CAÍDA SEV-1` rojo):**
  ![D2 Negocio SEV-1](evidencias/dashboards_dinamicos/d2_negocio_sev1.gif)
- **Dashboard 3 — FinOps (`Last 13 days`, costos simulados y pérdida SEV-1 `$263 → $700` en vivo):**
  ![D3 FinOps 13d](evidencias/dashboards_dinamicos/d3_finops_13d.gif)

### 6.2 Validación Gráfica de Consultas PromQL (`Q3` y `Q4`)

- **Q3 — Correlación Pool BD + tendencia positiva Kafka Lag (`deriv()` + `and on()`):** muestra tramos entre `5%` y `20%` únicamente cuando la pendiente del lag en `[1m]` es positiva; el vacío inicial (`06:24–06:26 UTC`) precede al tráfico tras reiniciar el laboratorio.
  ![PromQL Q3 correlación](evidencias/promql/promql_q3_correlacion.png)
- **Q4 — Pérdida SEV-1 (`[15m] * 5 * 17.5` en vista `1h`):** las mesetas en `$87.50` equivalen a `1` sola muestra esporádica en estado `down` (`1 × 5 × 17.5`) retenida durante `15 min` por la variabilidad del `20%` de errores base `500/501` en `app.py`; el hueco `06:19–06:27 UTC` corresponde al reinicio previo a activar el `venv`.
  ![PromQL Q4 pérdida SEV-1](evidencias/promql/promql_q4_perdida_sev1.png)

### 6.3 Dashboard Unificado y Trazabilidad Completa en AWS CloudWatch

- **Dashboard `Fintech-Observability-Unified` (parte superior — estado de alarma, `CriticalErrors503` y distribución por `status_code`):** en ventana `Custom (13d)`, CloudWatch re-agrupa automáticamente la suma de errores `503` de todas las pruebas en un bloque (`333` el `12/17`), a diferencia de la resolución por minuto de la alarma (`23` / `~24.9`). En el gráfico circular figuran `200`, `460`, `500`, `501` y `503`.
  ![CloudWatch Dashboard unificado top](evidencias/cloudwatch/cloudwatch_dashboard_unificado_top.png)
- **Dashboard `Fintech-Observability-Unified` (parte inferior — logs `5xx` en vivo y gasto horario SIMULADO por ambiente):** `Production` (`~$80–$102/h`) y `Development` (`~$25–$35/h` base con anomalía `~$57/h` entre `12/12` y `12/14–12/15`), cayendo cerca de la mitad el `12/17` (`~$45–$50/h` y `~$12–$14/h`), lo que respalda la hipótesis de dos cargas aditivas de `/seed_finops`.
  ![CloudWatch Dashboard unificado bottom](evidencias/cloudwatch/cloudwatch_dashboard_unificado_bottom.png)
- **Filtro métrico `Filtro-Errores-503-Fintech` (origen del log → métrica → alarma):**
  ![Metric Filter CloudWatch](evidencias/cloudwatch/cloudwatch_metric_filter.png)

### 6.4 Alarma Operativa, Notificación SNS y Etiquetado de Recursos AWS

- **Alarma `Alarma-SEV1-Errores-Fintech` en estado `In alarm` (`~83 KB`):**
  ![Alarma CloudWatch In alarm](evidencias/alarmas_sns/cloudwatch_alarma_in_alarm.png)
- **Notificación directa AWS SNS recibida por soporte (`OK -> ALARM`, `02:10:59 UTC`, ID redactado):**
  ![Notificación SNS soporte limpia](evidencias/alarmas_sns/sns_notificacion_cloudwatch.png)
- **Tags (`4`) y propagación a SNS habilitada en `Alarma-SEV1-Errores-Fintech`:**
  ![Tags en Alarma CloudWatch](evidencias/alarmas_sns/sns_confirmacion_correo.png)
- **Etiquetado FinOps en EC2 (`fintech-server-conny`), EBS (`vol-03eddd66e5d21ed8d`, `8 GiB gp3`), Log Group (`/eft/fintech/transactions`) y SNS (`fintech-sre-alerts`):**
  ![Tags EC2](evidencias/finops_tags/tags_instancia.png)
  ![Tags EBS](evidencias/finops_tags/tags_ebs.png)
  ![Tags Log Group](evidencias/finops_tags/tags_grupo_De_logs.png)
  ![Tags SNS](evidencias/finops_tags/tags_sns.png)

---

## 7. Análisis de Causa Raíz (RCA) y Matriz Comparativa

### 7.1 Cronología de la Corrida Principal (16–17 de diciembre de 2026)

| Hora Local (UTC-3) | Hora UTC | Evento / Hito | Fuente |
| :--- | :--- | :--- | :--- |
| `16-12 ~23:09` | `17-12 02:09:00` | Activación SEV-1 (`POST /simulate_downtime`) y primer cruce (`11.0` errores `503` ≥ `2.0`). | SSH / CloudWatch |
| `16-12 23:10` | `17-12 02:10:59` | Transición `OK -> ALARM` y correo vía SNS `fintech-sre-alerts`. | CloudWatch / SNS |
| `16-12 23:11` | `17-12 02:11:00` | Pico máximo `CriticalErrors503`: **`23` errores HTTP `503`** en `1 min` (`11.5×` el umbral). | CloudWatch Metrics |
| `16-12 ~23:14` | `17-12 ~02:14:00` | Desactivación (`INACTIVO`). Duración efectiva: **`~5 min 20 s`** (`64` muestras × `5 s`). | SSH / Prometheus |
| `16-12 ~23:15+` | `17-12 ~02:15:00+` | Recuperación: Pool BD `96%` → `7%`; estado `CAÍDA SEV-1` → `DEGRADADO`. | Grafana D1 y D2 |

### 7.2 Diagnóstico Diferencial y Hallazgo de Línea Base

- **¿Por qué NO fue saturación de CPU?** Durante la caída, la CPU del host EC2 (`node-exporter:9100`) permaneció plana en **`~2%`**, mientras el **Pool de BD** saltó a **`96%`** (`100%` en corrida 2), la **latencia `p95`** escaló de `~650 ms` a **`9.08 s`** (`/api/auth`) y **Kafka Lag** superó **`800`** mensajes (**`> 2,300`** en corrida 2). Escalar vCPU no habría mitigado el problema: el cuello de botella fue **contención de I/O, agotamiento de conexiones BD y encolamiento**.
- **Disponibilidad HTTP vs. éxito transaccional de negocio (línea base en `app/app.py`):**

| Rango `rand_val` | HTTP | Proporción | PromQL (`!~"5.."`) | Efecto en Negocio |
| :--- | :---: | :---: | :--- | :--- |
| `< 0.70` | `200` | `70%` | Disponible | Transacción exitosa (`state = success`) |
| `0.70 a < 0.80` | `460` | `10%` | Disponible *(no-5xx)* | **Error de negocio controlado** (`state = failed`) |
| `0.80 a < 0.90` | `500` | `10%` | No disponible (`5xx`) | `KeyError` + *stacktrace* JSON |
| `0.90 a 1.00` | `501` | `10%` | No disponible (`5xx`) | `NotImplementedError` + *stacktrace* JSON |

> *Distinción clave:* el filtro `status_code!~"5.."` entrega una **disponibilidad HTTP teórica de `80%`** (`~78%–79%` medida en Grafana D1) porque incluye respuestas **`HTTP 460` (`10%`)**; sin embargo, la **tasa de éxito transaccional real** (`trade_cripto` en `HTTP 200`) es **`70%`**.

### 7.3 Matriz Comparativa de Métricas

| Plataforma / Dashboard | Métrica | Línea Base | SEV-1 (Corrida 1 / Corrida 2) | Post-Recuperación |
| :--- | :--- | :--- | :--- | :--- |
| **Grafana D1 — Infra** | Disponibilidad HTTP vs SLA (`99.9%`) | `~78%–79%` (rojo) | `69%` (mín. `9%`) / `0%` | Recuperando a `~78%–79%` |
| **Grafana D1 — Infra** | Latencia `p95` por endpoint | `~620–680 ms` | `~8 s` / **`9.08 s`** (`/api/auth`) | Retorno a línea base |
| **Grafana D1 — Infra** | Pool Conexiones BD (`%`) | `6%–12%` (verde) | **`96%`** (rojo) / **`100%`** | `7%` (verde) |
| **Grafana D1 — Infra** | Kafka Consumer Lag | `0–5` msgs | `> 800` / **`> 2,300`** msgs | Retorno a línea base |
| **Grafana D1 — Infra** | Uso de CPU Host EC2 | `~2%` | `~2%` (sin saturación CPU) | `~2%` |
| **Grafana D2 — Negocio** | Estado (`api_system_state`) | `ACTIVO` / `DEGRADADO` | **`CAÍDA SEV-1`** (rojo) | `DEGRADADO` (amarillo) |
| **Grafana D2 — Negocio** | Órdenes `trade_cripto` | `~2.3–2.7` ok / `~0.9–1.3` fail | `success` converge y cae hacia `failed` (`< 2 ops/s`) | Normalización gradual |
| **Grafana D3 — FinOps** | Pérdida SEV-1 (`* 5 * 17.5`) | `$0` (verde) | **`$5.60K`** (móvil `$4.81K`) / `$263→$700` | `$0` tras `15 min` |
| **CloudWatch Alarms** | `CriticalErrors503` | `OK` (`0` errores) | `In alarm` (`11 → 23`) / `~24.9` (`333` agreg. `13d`) | `OK` tras cese de `503` |

---

## 8. Impacto Financiero, Costos Simulados y Estrategia FinOps

### 8.1 Auditoría del Multiplicador `scrape_interval` en PromQL

| Escenario | Expresión PromQL | Muestras | Duración Equiv. | Monto Reportado |
| :--- | :--- | :---: | :---: | :--- |
| Inicial errónea (`* 15`) | `sum_over_time(...[15m]) * 15 * 17.5` | `64` | `960 s` *(incorrecto)* | `$16,800 USD` *(descartado)* |
| **Corregida real (`* 5`)** | **`sum_over_time(...[15m]) * 5 * 17.5`** | **`64`** | **`320 s` (`5m 20s`)** | **`$5,600 USD` (`$5.60K`)** |
| Salida ventana móvil `[15m]` | `sum_over_time(...[15m]) * 5 * 17.5` | `55` | `275 s` | `$4,812.50 USD` (`$4.81K`) |

### 8.2 Costos Cloud Simulados (`EFT/FinOpsLab/Billing` — `Last 13 days`)

> **Aclaración importante:** los **`~$38.26K USD`** presentados a continuación son **costos simulados estimados por `/seed_finops`** (`HourlyEstimatedCharge` en CloudWatch) y **NO corresponden a una factura real de AWS Academy**. Además, reflejan la acumulación aditiva en `SUM` de aproximadamente dos cargas sobre el mismo periodo (`Production` promedia `~$45.42/h` por carga y `Development` `~$13.63/h` base).

| Ambiente | Gasto Acumulado Simulado | Participación | Driver / Observación FinOps |
| :--- | :---: | :---: | :--- |
| **Production** | `~$28.40K USD` *(simulado)* | **74%** | Consumo estable; `AmazonEC2` concentra la mayor parte |
| **Development** | `~$9.86K USD` *(simulado)* | **26%** | Incluye **anomalía simulada** en `AmazonCloudWatch` (`12–14 dic 2026`, pico `~$25–$28/h` agregados frente a `~$2–$4/h` base, factor `8×–15×`) |
| **Total Analizado** | **`~$38.26K USD` *(simulado)*** | **100%** | Ventana relativa `Last 13 days` (preserva historial y evaluación `now`) |

### 8.3 Proyección de Pérdidas Evitadas y Costo Referencial del Stack

**A. Proyección de pérdidas evitadas y reducción del impacto financiero por incidente SEV-1:**

| Escenario de Respuesta | MTTR | Pérdida Directa (`$1,050/min`) | Pérdida Evitada Estimada vs. Post-Mortem | Reducción |
| :--- | :---: | :---: | :---: | :---: |
| Post-Mortem base (reactivo) | `41 min` | `$43,050 USD` | — *(línea base)* | `0%` |
| Meta conservadora con runbook | `10 min` | `$10,500 USD` | **`$32,550 USD`** | `75.6%` |
| Corrida SEV-1 controlada | `5 min 20 s` | `$5,600 USD` | **`$37,450 USD`** | `87.0%` |

*Nota metodológica:* los **`$37,450 USD`** (`$43,050 − $5,600`) representan una **pérdida evitada estimada** entre escenarios operativos, no un ROI financiero completo, ya que no descuenta horas-hombre de ingeniería SRE ni mantenimiento.

**B. Proyección referencial del costo mensual de infraestructura del entorno de observabilidad (`us-east-1`, tarifas On-Demand aproximadas):**

| Componente | Dimensionamiento de Referencia | Costo Mensual Est. (USD) |
| :--- | :--- | :---: |
| EC2 `t2.small` (Linux) | `730 h/mes` (`~$0.023/h`, API + stack Docker) | `~$16.80` |
| Disco EBS `gp3` | **`8 GiB`** reales del lab (`~$0.08/GB-mes`) | `~$0.64` |
| CloudWatch Logs | `~1 GB/mes` (`~$0.50` ingestión + `~$0.03` retención) | `~$0.53` |
| CloudWatch Métricas Custom | `13` series (`CriticalErrors503` + `12` FinOps × `~$0.30`) | `~$3.90` |
| CloudWatch Alarmas | `3` estándar (`1` SEV-1 + `2` preventivas × `~$0.10`) | `~$0.30` |
| Amazon SNS (`fintech-sre-alerts`) | `< 1,000` correos/mes (capa gratuita) | `~$0.00` |
| CloudWatch Dashboard | `1` tablero (`Fintech-Observability-Unified`, dentro de los `3` gratis) | `~$0.00` |
| Prometheus + Grafana + Node Exporter | Open Source (cómputo incluido en EC2) | `$0.00` |
| **Total referencial MVP (1 nodo)** | **Infraestructura cloud mensual / anual** | **`~$22.17/mes` (`~$266/año`)** |

*Relación costo-beneficio de infraestructura:* descontando el costo anual estimado del MVP (`~$266/año`) de un único incidente SEV-1 mitigado (`$37,450`), el beneficio neto estimado de infraestructura asciende a **`~$37,184 USD`** (`~15 segundos` de indisponibilidad a `$17.50/s` cubren el año completo del stack MVP). Valores referenciales sujetos a validación en AWS Pricing Calculator; no incluyen costos de ingeniería.

### 8.4 Taxonomía FinOps Aplicada

Todos los recursos AWS principales quedaron etiquetados bajo el esquema estándar `CostCenter: FIN-003`, `Environment: Production`, `Project: EFT-Observabilidad` y `Sector: Fintech` (EC2 suma además `Name: fintech-server-conny` y `Owner: Consultoria-SRE`), con propagación habilitada desde la alarma hacia SNS.

---

## 9. Plan de Mejora Integral (SRE, Seguridad y FinOps)

| Horizonte | Eje | Acción Técnica Concreta | Indicador de Éxito |
| :--- | :--- | :--- | :--- |
| **0–30 días** | Resiliencia | Acotar timeouts de BD, incorporar *circuit breakers* y dimensionar el pool de conexiones | Caídas de BD no elevan `p95` sobre `8 s` |
| **0–30 días** | Calidad / SLA | Corregir el `20%` de errores base `500/501` (`missing_key` / pasarela) en `app.py` | Disponibilidad base sube hacia `>= 99.9%` |
| **0–30 días** | Seguridad | Externalizar credenciales de Grafana (`docker-compose.yml`) a `.env`/Secrets Manager y restringir Security Groups por IP | Cero credenciales en texto plano en Git |
| **30–60 días** | Observabilidad | Alertas preventivas previas al `503`: Pool BD `> 80%` y Kafka Lag `> 30` (`deriv > 0.5`); `TreatMissingData: notBreaching` | MTTD `< 60 s` y sin falsos `Insufficient data` |
| **30–60 días** | FinOps | Cambiar retención actual **`Never expire`** de `/eft/fintech/transactions` (`1.02 MB` en `12 h`) a `7–14 días` en Dev/lab y habilitar AWS Budgets | Eliminación de picos `8×–15×` y retención controlada |
| **60–90+ días** | Evolución SRE | Incorporar trazas distribuidas (OpenTelemetry / AWS X-Ray), idempotencia en `/seed_finops` y apagado programado en `Development` | Correlación nativa métricas–logs–traces |

---

## 10. Conclusiones

1. **Observabilidad híbrida operativa de extremo a extremo:** la combinación de Prometheus/Grafana (`5 s`) con AWS CloudWatch (`Fintech-Observability-Unified`, Logs Insights, `Filtro-Errores-503-Fintech`, `Alarma-SEV1-Errores-Fintech`) y SNS cubrió la cadena completa desde el origen del log hasta la notificación automática al soporte (`~1–2 min`).
2. **Diagnóstico diferencial basado en evidencia:** correlacionar CPU plana (`~2%`) con saturación del Pool BD (`96%–100%`), latencia `p95` (`9.08 s`) y Kafka Lag (`> 2,300`) descartó problemas de cómputo y evitó escalar vCPU erróneamente; además, auditar `app.py` aclaró la brecha entre disponibilidad HTTP (`~78%–79%`, incluye `460`) y éxito transaccional (`70%`).
3. **Rigor en PromQL y FinOps:** corregir `scrape_interval` (`* 15` → `* 5`), migrar Q3 a `deriv()` + `and on()` y usar la ventana `Last 13 days` eliminó sesgos aritméticos y permitió aislar tanto la anomalía simulada de `AmazonCloudWatch` en `Development` como la duplicación de cargas en `/seed_finops`.
4. **Justificación económica clara:** reducir el MTTR de `41 min` (`$43,050 USD`) a `5 min 20 s` (`$5,600 USD`) equivale a una pérdida evitada estimada de **`$37,450 USD`** (`$32,550 USD` bajo una meta de `10 min`), frente a un costo referencial de infraestructura MVP de **`~$22.17/mes` (`~$266/año`)**.

---

## 11. Limpieza del Entorno AWS

1. Detener `app.py`, `load_generator.py` y contenedores (`docker compose -f infraestructura/docker-compose.yml down`).
2. En AWS Console, terminar la instancia EC2 (`fintech-server-conny`) y revisar volúmenes/alarmas/tópicos residuales.
3. Finalizar sesión en AWS Academy (**End Lab**).