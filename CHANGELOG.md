# CHANGELOG

Registro de los cambios entre la **propuesta original** del pipeline (v1.0.0, presentada en la semana 1) y la **propuesta reestructurada** (v2.0.0, el [README](README.md) de este repositorio).

* La propuesta original se conserva sin modificaciones en [`propuesta-original/`](propuesta-original/pipeline_mlops.md).
* El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y la versión sigue el versionamiento semántico: el número mayor cambia porque la arquitectura se reestructuró.
* Cada entrada dice **qué cambió**, *por qué* y **dónde** está en el README (§ = sección).

---

## [2.0.0] - 2026-12-02 · Reestructuración

### Resumen

La v1 describía bien **qué** hace un pipeline de MLOps para este problema, pero dejaba abiertas muchas decisiones: listaba varias tecnologías posibles por etapa, no hacía explícitas las suposiciones y no resolvía cómo el médico usaría la solución en su propio computador.

La v2 toma esas decisiones y las justifica:

* hace explícitas las suposiciones;
* concreta la CI/CD y el monitoreo con lo aprendido en las unidades y sesiones del curso;
* simplifica lo que no aporta en una primera versión.

### Antes y después

| v1.0.0 · Propuesta original | v2.0.0 · Propuesta reestructurada |
|---|---|
| ![Diagrama v1](propuesta-original/diagrama_pipeline.png) | ![Diagrama v2](diagramas/pipeline-v2.png) |
| Tres etapas generales (diseño, desarrollo, producción) y tecnologías como lista opcional aparte | Cuatro planos más gobierno, 12 etapas numeradas que coinciden con las secciones del README, tecnología concreta en cada caja y los tres modos de despliegue |

### Agregado

* **Suposiciones explícitas (S-01 a S-16):** cada una con su implicación, su plan B y las etapas que afecta. *Por qué:* el problema es abierto y la v1 dejaba las suposiciones implícitas o repartidas en el texto. (§3)
* **Contrato de entrada y salida** con ejemplos JSON, y **requisitos no funcionales con metas medibles:** sensibilidad, recall@5, ECE, latencia por modo, huella del modo local, equidad y tiempos de liberación. *Por qué:* así el equipo sabe cuándo una etapa cumple. La v1 tenía pocos KPIs y no tenía contrato. (§2.4, §2.5)
* **Plantilla uniforme por etapa:** objetivo, entradas y salidas, cómo funciona, tecnologías, decisiones, suposiciones, criterio de salida y responsable. *Por qué:* que no quede nada a interpretación del lector. (§5)
* **Etapa 0 · código y colaboración:** monorepo, GitHub flow con `main` protegida, `CODEOWNERS`, *Conventional Commits*, SemVer y pre-commit con detección de secretos. *Por qué:* lo practicado en la unidad 2. (§5.0)
* **23 decisiones de diseño numeradas (D-01 a D-23),** cada una con su justificación. *Por qué:* la rúbrica pide argumentar cada decisión. (§5)
* **Modo local en el computador del médico,** que predice sin internet, se actualiza por un canal `estable` con verificación de firma y define sus requisitos mínimos. *Por qué:* es una restricción explícita del enunciado y la v1 solo contemplaba un servicio en línea u *on-premise*. (§5.8)
* **Modelos como código:** `modelos.lock.json` fija las versiones exactas que van en la imagen, y promover un modelo es un PR con dos aprobaciones. (§5.6)
* **Cuatro workflows concretos de CI/CD** (`ci`, `cd`, `release`, `infra`), con escaneo de vulnerabilidades (Trivy), firma de imágenes (cosign), OIDC hacia Azure sin secretos de larga duración e infraestructura como código (Terraform). *Por qué:* parte del pipeline que implementamos en la unidad 2. (§5.7)
* **Pruebas de comportamiento del modelo** automatizadas en la CI: viñetas clínicas, invariancia y pruebas direccionales. (§5.5)
* **Monitoreo en siete capas** con herramienta, umbral inicial y acción por capa; *runbooks*; definición formal de *covariate shift* y *concept shift*; y monitoreo de los equipos locales con resúmenes agregados sin datos individuales. *Por qué:* sesión 5. (§5.9)
* **Re-entrenamiento con PR automático:** el DAG de re-entrenamiento hace *retro-scoring* de 90 días y abre el PR de promoción; además se usa Label Studio para el *active learning*. (§5.10)
* ***Kill switch*** para desactivar una ruta del modelo, y comité clínico y de ética con esa facultad. (§5.11)
* **Comparación DevOps, MLOps, LLMOps, AIOps y AgentOps** aplicada a esta propuesta. *Por qué:* sesión 6. (§7)
* **Módulo opcional de LLMOps** para extraer síntomas de texto libre: prompts versionados, conjunto de evaluación, *guardrails* y monitoreo de costo. (§7)
* **Matriz RACI por etapa** (§8), **hoja de ruta por fases con niveles de madurez** (§9), **riesgos y mitigaciones** (§10) y **relación con las entregas anteriores** (§11).
* **Categoría ENFERMEDAD TERMINAL:** el estado del paciente pasa de 4 a 5 categorías. *Por qué:* requerimiento de la unidad 2. (§1, §5.4)
* **Rutas nuevas del servicio:** `POST /api/v1/retroalimentacion` (el médico confirma o corrige) y `GET /metrics` (monitoreo). (§5.8)
* **Marco legal ampliado:** Decreto 1377 de 2013, Resolución 1995 de 1999, Ley 2015 de 2020, Decreto 4725 de 2005 (INVIMA) y Resolución 839 de 2017. (§5.11)

### Cambiado

* **De lista de opciones a stack definido.** La v1 ofrecía alternativas por etapa sin elegir: Airflow o Kubeflow; DVC o lakeFS; Great Expectations o Pandera; Azure ACR o AWS ECR; Azure Web App o Kubernetes; Evidently o Prometheus + Grafana. La v2 elige **Airflow, DVC, Pandera, ACR, App Service y Evidently + Application Insights + Grafana**, y explica por qué y qué alternativas descartó. (§6)
* **Ruta B (enfermedades huérfanas):** de una lista de técnicas posibles (*transfer learning*, *few-shot*, redes siamesas, similitud HPO, *priors* bayesianos, reglas, SMOTE, federado) a un diseño concreto:
    * **B1:** *ranking* por similitud de fenotipos HPO, que no necesita casos;
    * **B2:** detector de sospecha entrenado con los casos raros agrupados;
    * **B3:** ajuste supervisado cuando hay 10 casos o más.

    Los datos sintéticos se usan solo para entrenar, nunca para evaluar. (§5.4, D-08)
* **Ruta A:** de cuatro familias de modelos posibles a LightGBM con línea base logística, búsqueda con Optuna y calibración explícita. *Por qué:* modelos livianos que caben en el modo local (D-09). (§5.4)
* **Estado del paciente:** la regla fija del prototipo se reemplaza por un modelo entrenado con las etiquetas que define el comité clínico. (§5.4)
* **Validación de datos:** el mismo esquema de Pandera valida el entrenamiento y las solicitudes de la API, y las reglas tienen severidad (crítica o advertencia). (§5.2, D-05)
* **Preparación de datos:** el *feature store* se reemplaza por un `Pipeline` de scikit-learn serializado con el modelo. Se agregan los *holdouts* temporal y externo y el perfil de referencia para el drift. (§5.3, D-06)
* **Registro de modelos:** de los estados *candidato → staging → producción → archivado* a los **alias de MLflow** `challenger` y `champion` (las *stages* están en desuso desde MLflow 2.9), más el *lockfile* en Git. (§5.6)
* **CI/CD:** de seis pasos generales a cuatro workflows concretos. El registro de imágenes pasa a ser **ACR privado**: la unidad 2 publicó en GHCR pública porque el modelo era simulado, y una imagen con modelos clínicos no puede ser pública. (§5.7, D-17)
* **Despliegue:** de tres tipos (*as-a-service*, *batch*, *on-premise*) a tres modos con **la misma imagen** (servicio central, PC del médico y servidor de la IPS). El *batch* pasa a la fase 3. El escalamiento se hace con autoescalado de App Service en lugar de réplicas en Kubernetes. *Shadow* y *canary* se concretan con los *slots* de App Service. (§5.8)
* **Monitoreo:** de una tabla de qué monitorear sin umbrales a siete capas con pruebas estadísticas (KS, χ², PSI, Jensen-Shannon, Wasserstein), ventanas, umbrales iniciales, alertas y *runbooks*. (§5.9)
* **Re-entrenamiento:** los mismos disparadores, pero ahora con un DAG concreto, *retro-scoring* y PR automático de promoción. (§5.10)
* **Diagrama general:** de etapas generales a planos y etapas numeradas que coinciden con el README, con las tecnologías en cada caja y una leyenda que explica los ciclos. (§4.1)
* **Estructura del documento:** de *diseño / desarrollo / producción* a planos y etapas numeradas del 0 al 11.
* **Roles:** de una lista de responsabilidades a una matriz RACI por etapa. (§8)
* **Formato de entrega:** de un PDF y un Markdown dentro de la entrega de la unidad 1 a un repositorio de GitHub con README, diagrama y CHANGELOG.

### Eliminado o pospuesto

| Elemento de la v1 | Qué pasa en la v2 | Por qué |
|---|---|---|
| *Feature store* (Feast) | Eliminado | Las variables salen del encuentro actual; el `Pipeline` serializado evita el *skew* (D-06) |
| Kubernetes y Kubeflow | Pospuesto | Equipo pequeño (S-09); App Service y Docker Compose cubren la escala inicial |
| Redes neuronales tabulares y redes siamesas | Eliminado | Datos tabulares, pocos casos y necesidad de explicar cada predicción (D-10) |
| lakeFS, Great Expectations y AWS ECR | Descartados | Se eligió una sola herramienta por necesidad (§6) |
| Tamizaje *batch* | Pospuesto a la fase 3 | Primero el uso en consulta |
| Aprendizaje federado | Pospuesto a la fase 3 | Requiere convenios entre IPS (S-13) |
| LLM como "posible apoyo" | Módulo opcional de la fase 3 con LLMOps | El texto libre no es necesario en la v2 (S-05) y tiene riesgos de privacidad (S-14) |

### Se mantiene de la v1

* El enfoque *human-in-the-loop*: el sistema sugiere y el médico decide.
* Las dos rutas de modelado (comunes y huérfanas) sobre una capa de datos común.
* La sensibilidad como métrica prioritaria, junto con PR-AUC y calibración.
* *Champion vs. challenger* con aprobación humana: un modelo nunca se reemplaza de forma automática.
* La partición por paciente y la validación externa.
* La seudonimización y el cumplimiento de la Ley 1581 de 2012.

### Comparación etapa por etapa

| Etapa en la v2 | Dónde estaba en la v1 | Cambio principal |
|---|---|---|
| 0 · Código y colaboración | No existía | Etapa nueva (unidad 2) |
| 1 · Ingesta | 4.1 Fuentes y manejo de los datos | Seudonimización en el origen, carga incremental, contratos de datos, ADLS |
| 2 · Validación de datos | 4.2 Validación y preparación | Pandera compartido con la API y severidad de las reglas |
| 3 · Preparación y features | 4.2 Validación y preparación | `Pipeline` serializado sin *feature store*, *holdouts* temporal y externo, perfil de referencia |
| 4 · Entrenamiento | 4.3 Modelos de ML | Modelos concretos; ruta B con B1, B2 y B3 |
| 5 · Evaluación | 4.4 Validación y pruebas | Metas, intervalos de confianza, viñetas automatizadas y criterios de *champion vs. challenger* |
| 6 · Registro | 4.5 Registro y versionamiento | Alias de MLflow, *lockfile* y promoción por PR |
| 7 · CI/CD | 5.1 Despliegue (pasos de CI/CD) | Cuatro workflows con seguridad de la cadena de suministro |
| 8 · Despliegue | 5.1 Despliegue | Tres modos con la misma imagen, incluido el PC del médico sin conexión |
| 9 · Monitoreo | 5.2 Monitoreo | Siete capas con umbrales, alertas, *runbooks* y monitoreo sin conexión |
| 10 · Re-entrenamiento | 5.3 Re-entrenamiento y retroalimentación | DAG concreto, PR automático y Label Studio |
| 11 · Gobierno | 5.4 Gobierno y 3.3 Restricciones | Marco legal ampliado, cadena de suministro, *kill switch* |

### Qué aprendizaje motivó cada cambio

| Aprendizaje del curso | Cambios que originó |
|---|---|
| Unidad 1, parte 2: imagen de Docker | El prototipo Flask es la base del servicio; modelos livianos y modo local (§5.8) |
| Unidad 2: GitHub y GitHub Actions | Etapa 0; CI/CD concreto; categoría ENFERMEDAD TERMINAL; el reporte de estadísticas como monitoreo local (§5.0, §5.7, §5.9) |
| Sesión 4: proyecto *hands-on* (ACR y *Web App*) | ACR y Azure App Service como destino del despliegue (§5.7, §5.8) |
| Sesión 5: monitoreo de modelos | Capas de monitoreo, tipos de drift y sus pruebas, monitoreo propio en lugar de un proveedor (§5.9, D-21) |
| Sesión 6: LLMOps y comparación de Ops | Sección 7, módulo opcional de LLMOps y Terraform (§7, §5.7) |
| Repositorio de ejemplo del curso | Airflow con Docker Compose y la evaluación explícita de Spark (§5.1, §6) |

---

## [1.0.0] - 2026-11-07 · Propuesta original (semana 1)

Primera versión, entregada como parte 1 de la unidad 1. Está en [`propuesta-original/pipeline_mlops.md`](propuesta-original/pipeline_mlops.md), con su diagrama en [SVG](propuesta-original/diagrama_pipeline.svg) y [PNG](propuesta-original/diagrama_pipeline.png).

### Contenido

* Sistema de apoyo a la decisión clínica con *human-in-the-loop* y estado del paciente en 4 categorías.
* Ciclo de diseño, desarrollo y producción, con dos rutas de modelado: comunes y huérfanas.
* Etapas de ingesta, validación y preparación, modelos, validación y pruebas, registro, despliegue, monitoreo, re-entrenamiento y gobierno.
* Roles involucrados y una tabla opcional de tecnologías de referencia.
