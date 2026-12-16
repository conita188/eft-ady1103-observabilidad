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
