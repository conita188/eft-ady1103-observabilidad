# 🚀 Evaluación Final Transversal (EFT)
## Consultoría en Monitoreo y Observabilidad Integral

---

## 📖 Descripción

En esta Evaluación Final Transversal el estudiante asumirá el rol de Ingeniero de Observabilidad e Infraestructura frente a un incidente crítico
de Nivel 1. Deberá dar continuidad al caso de estudio de la empresa ficticia desarrollada en las evaluaciones parciales.
A partir de las conclusiones de un documento Post-Mortem y un script de simulación de errores provistos por el docente, diseñará,
implementará y defenderá un plan de mejora integral basado en tres dashboards específicos: Infraestructura, Negocio, y Costos y Pérdidas.
Además, deberá realizar una presentación donde justifique la arquitectura y sus costos.

Como punto de partida, se entregará un informe **Post-Mortem**  (Documentos PostMortem.pdf) junto con un simulador capaz de reproducir el comportamiento del sistema afectado.

El simulador integra en un único entorno:

- API transaccional instrumentada.
- Generador de carga concurrente.
- Métricas técnicas y de negocio.
- Logs estructurados.
- Observabilidad financiera (FinOps).
- Simulación controlada de incidentes.
- Estados dinámicos de salud del sistema.

A partir de estos insumos, deberás diseñar, implementar y fundamentar una plataforma integral de observabilidad que permita detectar oportunamente incidentes, reducir los tiempos de diagnóstico (MTTD/MTTR) y minimizar el impacto económico sobre el negocio.

---

# 🎯 Objetivos de la Evaluación

Al finalizar esta actividad serás capaz de:

- Diseñar una arquitectura completa de observabilidad.
- Implementar monitoreo mediante Prometheus y Grafana.
- Analizar métricas técnicas, de negocio y financieras.
- Correlacionar métricas con logs estructurados.
- Configurar observabilidad híbrida utilizando herramientas Open Source y AWS.
- Construir dashboards orientados a operaciones, negocio y FinOps.
- Configurar mecanismos de alertamiento.
- Fundamentar técnicamente una propuesta de mejora basada en principios SRE.

---

## 📑 Contenido

- [Prerrequisitos](#-prerrequisitos)
- [Configuración del Entorno](#️-configuración-del-entorno)
- [Arquitectura del simulador](#arquitectura-del-simulador)
- [Ejecución del Laboratorio](#ejecución-del-laboratorio)
- [Flujo Recomendado del Laboratorio](#-flujo-recomendado-del-laboratorio)
- [Telemetría Disponible](#-telemetría-disponible)
- [Estructura Esperada del Repositorio](#-estructura-esperada-del-repositorio)
- [Limpieza del Entorno AWS](#-limpieza-del-entorno-aws)

---
# 📋 Prerrequisitos

Antes de comenzar, verifica que dispones de:

| Requisito | Versión |
|-----------|----------|
| Sistema Operativo | Linux (Ubuntu o Debian recomendado) |
| Python | 3.10 o superior |
| AWS CLI | Última versión estable |
| Git | Última versión estable |
| Cuenta AWS Academy Learner Lab | Activa |

> 💡 **Instancia recomendada:** Para ejecutar cómodamente todo el laboratorio (API, Prometheus, Grafana y demás componentes) se recomienda utilizar una instancia **EC2 t2.small**.

> ⚠️ **Importante:** Configura previamente las reglas del **Security Group (Firewall)** necesarias para acceder a los servicios que desplegarás durante el laboratorio (por ejemplo SSH, Grafana, Prometheus o cualquier otro puerto requerido).

---

## ☁️ Requisitos AWS

La instancia EC2 debe contar con un **IAM Role (LabRole)** con permisos para publicar métricas en CloudWatch.

> ⚠️ Sin este rol, las métricas no serán visibles en AWS.

---

## 🔐 Verificación de credenciales

```bash
aws sts get-caller-identity
```

---

# ⚙️ Configuración del Entorno

## 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/Fco-Quiroga/ADY1103-Monitoreo-Observabilidad.git

cd ADY1103-Monitoreo-Observabilidad/09_EFT-Consultoria_Integral
```

---

## 2️⃣ Crear entorno virtual

```bash
python3 -m venv venv

source venv/bin/activate
```

---

## 3️⃣ Instalar dependencias

```bash
pip install --upgrade pip

pip install -r requirements.txt
```

---

# Arquitectura del Simulador

La siguiente arquitectura representa la solución de observabilidad que deberás implementar durante el laboratorio.

[![](https://mermaid.ink/img/pako:eNqVV91u4jgUfhUro9G0ElB-S5uZrUQhnbIqBZV0Ku2wipzYAauOnY0dBmY60r7K7t1e7NU-Qt9kn2SPEwil0NGWG4h9zufjc77vnPDNCiShlm1NExzPkNubCASft2-RozTjUqEplz7mVOUbAcdK9WiIcMxQyDi339Ba2AppSelE3lP7TbVx6tPW6rH8hRE9s-vxohRILhPYrlafIUlfrZFOwhY9LZCaDVxttl-BRLCY0mQFFobUp5uwaKtx2nhNWFxiUkCFDVotoEL_JKhWXwGFv6hNUIHf2CCFfuNVSExomgjM13AN2gpbBdwJrTcx_jFcDqhSPy_4RypogolMujiZYvR5YhUriFCUrx6YXHjTbEPLpBIvDyfWrzmS-Xy6Bb9bleKEAWE-sUSnGWMm4uAy41BXiiBNEgrRK-Nq27aBzBGoIDthgQNcgo84FtQE5QgSS7i8yoLKN7dCGDufamB3LvXjPwKMOBo9_iFYIE0QbsKmhhhgVK6tzs-5sgG46F8PR2Pv3L0GmL5Y0iBgBuqCiWGsnqL0IAfrW4AKXr5EL42iZWfUNxe4gAreI_NwK1jIAkwgrTiOd3JJWEIDzaRA7vlmdfMLlNnFMTZ52CTlwJUE0gy8iJiKJBJsTvnhxqlz615CEEcQ7hFO9exZ8OYzuhl2nfF4bRUnMqBK7THsDq8v-jeDtWEgRciSaI9hb3h37fYHjrFULEo51tQj8ovQLKJ77MeO08tsKSVeyISM9x2_NxOjLFocMWCYRP1MJHJjORi6wxuAHkhgL3ITLBSG8koQUn7CWlY7dHAvb5yOicrwGJ3j4H6ayFSQDS1yhUSPf-kEqqqACKhzN34JdrskqFw-y4PbqcO-rVXm921tZcXhho4ZNVAkSUY3xDGagz6xzyn6LaWIU4pAJVGWkpx0ODIC3S0gKlfKZw8dYOUcQ8of_wbuZlJ6eDkMU8ws0K1EvqyVAV3lz5SpSGZeSawyQSuazBlUbUsunasrb-C4N_2uoe4HwuZI6SWnP73TdKHLmLOpsOGyoX6PYkwIE1MbteLFe1CKWLVIVG9VYeXd2b-__4lmWsdeQiFFSitPS435Bz852tnzSArNEDjkKQoaIKqw8lPFBGjH0znRjNFzpMJmLnkaUS9V5JkF8T2AFXkv8GIpuWeg5rSwuMfhPTZGChASzxAz9jieFgagm5WPp2cJxU9iNFtqqTSNPKVBl1sbRXCAbbL44QjSeraP0vsqOfRNobDPOCMwQaEqw1THKXSpJepB4kDYaquEV8OP3kX_yvl8NLE6STBjc2k0fSWnNujraRIrXE6hQZg44KVhSzMDzxkdHGwGBbp03ZHxP4oyZsGRh4fP_bp3HmjVuMEX6nKZkjusgxm4ncN8Ba6svGCA71wYhHZDOTZthCrkLFZMPTAzK7vAak6IfEKCGBC0EYgKjYZjd2Jl6jBd4McWq37wY6NVZ_jfoa0m6Co4Mzv34647QG63GZH7rY3m94dQ6HgGKxgVAs9tsyZSNBl4dWBf8cNTZT8BdRaxVCwfzXCRbbLlVk8cc1DjI-jDmia51c7RwDeFfh4Pr5FeeEA0GPUPBTe3EpD3sjwHPvTPRgXo7eU88wjWeF2VjF5WCd6tGbFsnaS0ZIFUI2werW8GdGLpGTXj0IafhIY45XpiTcR3cIux-EXKaO0J-p7OLDvEXMFTGsNJtMcwqC4qVuEVi9CkCyNKW3ar1jrOUCz7m7Ww7FqjWTlutU_ap7Vm87jVbLdL1tKy2_UKvBket2r1-gns1OvfS9bX7Nxqpd1q1xsnp412-_i02q6XLEoYDIxB_p8h--vw_T-8qesv?type=png)](https://mermaid.live/edit#pako:eNqVV11u4zYQvgqhxWITwHb8pzjRbgM4trNxEcdG7GyArguBEimbCEWqIuW1d7NAr9K-9aFPPUJu0pN0KMlyHDuLRi-xyJmPw5nvm1G-Wb4k1HKsWYyjOZp0pwLB8_Yt6inNuFRoxqWHOVXZhs-xUl0aIBwxFDDOnTe0FtgBLSkdy3vqvKk2Tj1q56_lL4zouVOPliVfchnDdrX6DEl6ao10Etj0tEBqNnC12XoFEsFiRuMcLAioRzdhUbtx2nhNWFxiUkAFDVotoALvxK9WXwGFv6hNUL7X2CAFXuNVSExoGgvM13ANagd2AXdC602MfwyXAarEywr-kQoaYyLjDo5nGH2eWsUKIhRlqwcmF-4s3dAyrkSrw6n1a4Zknk-34HerEhwzIMwnFuskZcxUHFymHOpI4SdxTCF6ZVwdxzGQGQIVZCcscIBL8BHHgpqgeoJEEi6v0qCyza0Qxr1PNbA7l_rxHwFGHI0e_xDMlyaIScxmhhhgVK7l52dc2QBc9K-Ho7F7PrkGmL5YUd9nBuqCiWGknqJ0IQfrW4AKXr5ENwnDVXvUNxe4gAreI_NyK1jAfEwgrTiKdnJJWEx9zaRAk_PN6uYXKLODI2zysEnKwUQSSDPwImQqlEiwBeWHG6f27eQSgjiCcI9woufPgjfP6GbY6Y3Ha6solj5Vao9hZ3h90b8ZrA19KQIWh3sMu8O760l_0DOWioUJx5q6RH4RmoV0j_241-umtpQSN2BCRvuO35uJURotDhkwTKJ-KhK5sRwMJ8MbgB5IYC-axFgoDOWVIKTshLWsdugwubzptU1UhsfoHPv3s1gmgmxokSkkfPxLx1BVBURA7bvxS7DbJUHl8lkW3E4d9m3lmd-3tZWVHjd0TKmBQklSuiGO0QL0iT1O0W8JRZxSBCoJ05RkpMOhEehuAVG5Uj57aAMrFxhS_vg3cDeV0sPLYZhipoFuJfJlrQxonj9TpiKZWSWxSgWtaLxgULUtubSvrtxBb3LT7xjqfiBsgZRecfrTO02Xuow5mwkHLhvo9yjChDAxc5AdLd-DUkTeIlHdrsLKu7N_f_8TzbWO3JhCipRWrpYa8w9efLSz55IEmiFwyFUUNEBUYeUlignQjqszohmj50iFzULyJKRuosgzC-K5ACuyXuBGUnLXQC1oYXGPg3tsjBQgxK4hZuRyPCsMQDe5j6vnMcVPYjRbaqU0DV2lQZdbG0VwgG2y-OEI0nq2j9L7Kjn0TKGwxzgjMEGhKsNERwl0qRXqQuJA2GqrhFfDj-5F_6r3-WhqtWN_zhbSaPpKzhzQ19MkVricQYMwccBHw5ZmBm5vdHCwGRTocjIZGf-jMGUWHHl4-Nyvc-eCVo0b_EEdLhNyh7U_B7dzmK_AldwLBvjOhUFoN5Rj00aoQr1lztQDM7PSC-RzQmQTEsSAoI1AVGg0HE-mVqoO0wV-bJH3gx8b5Z3hf4eWT9A8ODM79-OuO0BmtxmR-62N5veHUOh4DisYFQLPbNMmUjQZ-HRgX_HDU2U_Ae0tI6lYNprhIttky6yeOGagxkfQhzVNMqudo4FvCv08Hl4jvXSBaDDqHwpubiUg62VZDjzon40K0NvNeOYSrPG6Kim9rBJ8WzNiOTpOaMkCqYbYvFrfDOjU0nNqxqEDPwkNcML11JqK7-AWYfGLlOHaE_Q9m1tOgLmCtySCk2iXYVBdWKzCJxahcQdGlLYcu2bbKYrlfLOWllNrNCvHduukdVprNo_tZqtVslaW06pX4Mvw2K7V6yewU69_L1lf03OrlZbdqjdOThut1vFptVUvWZQwGBiD7H-GdPbPrO__AZSb7Ak)

---

# Ejecución del Laboratorio

## Iniciar la API

```bash
python3 app.py
```

---

## 💰 Ingesta de métricas de FinOps

Para simular el historial de facturación en AWS CloudWatch, ejecuta el siguiente comando.

```bash
curl -X POST -H "Content-Type: application/json" -d '{"sector": "3"}' http://localhost:5000/seed_finops
```

⚠️ **Parámetro "sector" (Opciones de Rubro)**

El payload JSON requiere que definas el modelo de negocio de la empresa simulada. Cada rubro utiliza una arquitectura distinta, lo que genera diferentes servicios en AWS.

Puedes cambiar el valor del 1 al 5 según el escenario que quieras evaluar:

| Sector | Rubro        | Servicios simulados                 |
| ------ | ------------ | ----------------------------------- |
| 1      | Banco        | Amazon RDS, AWS KMS, CloudWatch     |
| 2      | Clínica      | Amazon S3, Amazon EC2, CloudWatch   |
| 3      | Fintech      | Amazon EC2, ElastiCache, CloudWatch |
| 4      | Ecommerce    | CloudFront, DynamoDB, CloudWatch    |
| 5      | Contabilidad | Lambda, Amazon RDS, CloudWatch      |

> ⚠️ El proceso dura aproximadamente 1–2 minutos. Al finalizar verás:  
> `[✓] Carga completada`

---

## Iniciar el Generador de Carga

```bash
python3 load_generator.py
```

## Verificar funcionamiento

La API expone todas las métricas Prometheus mediante:
```bash
curl http://localhost:5000/metrics
```

---

## 🔥 Simulación del Incidente

El endpoint:

```bash
curl -X POST http://localhost:5000/simulate_downtime
```

Funciona como un interruptor (**toggle**). Cada vez que es ejecutado alterna entre:

- Sistema operativo normal.
- Incidente crítico SEV-1.

---

# 🚦 Flujo Recomendado del Laboratorio

Se recomienda seguir el siguiente orden de trabajo:

1. Levantar la API.
2. Gatillar el envío de métricas de FinOps.
3. Levantar el Generador de Carga.
4. Simular el incidente SEV-1.

> ℹ️ Se recomienda tener un terminal para cada código a ejecutar.

---

## ⏳ Acumulación de Métricas para las Evidencias

> ⚠️ Importante: Una vez iniciado el simulador, debes dejarlo ejecutándose durante un período suficiente para que Prometheus pueda recopilar datos históricos y Grafana disponga de información representativa para visualizar.

# 📊 Telemetría Disponible

| Categoría       | Métricas                                                                |
| --------------- | ----------------------------------------------------------------------- |
| HTTP            | http_requests_total, http_request_duration_seconds                      |
| Negocio         | business_transactions_total, business_volume_usd_total                  |
| Infraestructura | db_connection_pool_active, kafka_consumer_group_lag, api_active_threads |
| Estado          | api_system_state                                                        |
| Contexto        | api_business_context                                                    |


---

## 📝 Logs

El simulador genera el archivo:

```text
transactions.log
```

---

# 📂 Estructura Esperada del Repositorio

```text
📁 tu-repo-observabilidad-eft/
│
├── 📄 README.md
│
├── 📁 app/
│   ├── 📄 app.py
│   └── 📄 requirements.txt
│
├── 📁 infraestructura/
│   └── 📄 docker-compose.yml
│
├── 📁 prometheus/
│   ├── 📄 prometheus.yml
│   └── 📄 consultas_promql.txt
│
├── 📁 cloudwatch/
│   └── 📄 amazon-cloudwatch-agent.json
│
└── 📁 evidencias/
    │
    ├── 📁 dashboards_dinamicos/
    │   ├── 🎥 infraestructura.gif
    │   ├── 🎥 negocio.gif
    │   └── 🎥 costos_finops.gif
    │
    └── 📁 alarmas_sns/
        └── 🖼️ alerta_correo.png
```

---

# 🧹 Limpieza del Entorno AWS

> ⚠️ Importante: elimina los recursos al finalizar para evitar consumo de créditos.

## 1️⃣ Detener ejecución

Detén la API y el Generador de Carga utilizando CTRL + C en cada terminal donde se encuentren ejecutándose.

## 2️⃣ Terminar instancia EC2

- EC2 → Instance → Terminate

## 3️⃣ Finalizar Learner Lab

- AWS Academy → End Lab

> ✅ Con esto se asegura el cierre correcto del laboratorio.


---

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
### Evidencias Dinámicas (Dashboards y Alarma CloudWatch)

> *Nota:* Los GIFs corresponden a una segunda corrida de demostración iniciada a las **23:54 hora local (02:54 UTC)** con `scrape_interval: 5s` (`$87.5 USD` por muestra), complementando el resumen cuantitativo de la primera corrida (`23:09`–`23:14`, pico de `23` errores `503` y pérdida acumulada de `$5.60K`).

- **Dashboard 1 — Infraestructura (inicio: Pool BD `12% → 85%`):**
  ![D1 Infraestructura inicio](evidencias/dashboards_dinamicos/d1_infra_inicio.gif)
- **Dashboard 1 — Infraestructura (caída `76% → 0%`, Pool BD `85% → 100%`, Kafka Lag `> 2.5K`):**
  ![D1 Infraestructura SEV-1](evidencias/dashboards_dinamicos/d1_infra_sev1.gif)
- **Dashboard 1 — Latencia p95 (`~8.88 s` en `/api/process` — ajusta a `9.08 s` en `/api/auth` si tu PNG muestra ese tooltip):**
  ![D1 Latencia p95](evidencias/dashboards_dinamicos/d1_latencia_p95.png)
- **Dashboard 2 — Negocio (`ACTIVO` → `CAÍDA SEV-1`):**
  ![D2 Negocio SEV-1](evidencias/dashboards_dinamicos/d2_negocio_sev1.gif)
- **Dashboard 3 — FinOps (`Last 13 days`, escalada en vivo `$263 → $700`):**
  ![D3 FinOps 13d](evidencias/dashboards_dinamicos/d3_finops_13d.gif)
- **AWS CloudWatch — `Alarma-SEV1-Errores-Fintech` (`In alarm`):**
  ![Alarma CloudWatch In alarm](evidencias/alarmas_sns/cloudwatch_alarma_in_alarm.png)