# Pipeline de MLOps v2: predicción de enfermedades comunes y huérfanas

Reestructuración de la propuesta de pipeline end-to-end presentada en la semana 1 del curso, rehecha con todo lo aprendido sobre MLOps.

* **Curso:** MLOps · Maestría en Inteligencia Artificial Aplicada · Universidad Icesi
* **Estudiantes:** Edgar Mauricio Sanchez Duran y Juan Camilo Cortes Jaramillo
* **Versión de la propuesta:** 2.0.0 (diciembre de 2026). La versión original (1.0.0) se conserva sin cambios en [`propuesta-original/`](propuesta-original/pipeline_mlops.md).
* **Cambios frente a la versión original:** [CHANGELOG.md](CHANGELOG.md)
* **Prototipo del servicio de predicción (unidades 1 y 2):** [sanchez-y-cortes-prediccion-de-enfermedades-mlops-U2](https://github.com/emauro80sd/sanchez-y-cortes-prediccion-de-enfermedades-mlops-U2)

> ⚠️ Es la propuesta de un sistema de **apoyo** a la decisión clínica: el sistema sugiere y el médico decide. No reemplaza el diagnóstico médico.

## Contenido

1. [Resumen](#1-resumen)
2. [Problema, alcance y requisitos](#2-problema-alcance-y-requisitos)
3. [Suposiciones](#3-suposiciones)
4. [Diagrama general y arquitectura](#4-diagrama-general-y-arquitectura)
5. [Etapas del pipeline](#5-etapas-del-pipeline)
6. [Stack tecnológico y justificación](#6-stack-tecnológico-y-justificación)
7. [DevOps, MLOps y LLMOps en la propuesta](#7-devops-mlops-y-llmops-en-la-propuesta)
8. [Roles y responsabilidades](#8-roles-y-responsabilidades)
9. [Hoja de ruta por fases](#9-hoja-de-ruta-por-fases)
10. [Riesgos y mitigaciones](#10-riesgos-y-mitigaciones)
11. [Relación con las entregas anteriores](#11-relación-con-las-entregas-anteriores)
12. [Estructura del repositorio](#12-estructura-del-repositorio)
13. [Control de cambios](#13-control-de-cambios)
14. [Referencias](#referencias)

---

## 1. Resumen

Se propone un sistema de apoyo a la decisión clínica que, a partir de los síntomas, los signos vitales y los datos básicos de un paciente, estima:

* el **estado del paciente** (*no enfermo, enfermedad leve, aguda, crónica o terminal*);
* las **enfermedades comunes más probables**, con probabilidades calibradas;
* una **alerta de sospecha de enfermedad huérfana**, con la lista corta de enfermedades raras candidatas para que un especialista la revise.

El pipeline tiene **12 etapas numeradas (0 a 11)** organizadas en cuatro planos (datos, modelado, entrega y operación) y un plano transversal de gobierno. La capa de datos, la entrega y la operación son comunes, pero el modelado tiene **dos rutas**: la ruta A para enfermedades comunes (muchos datos, modelos supervisados) y la ruta B para enfermedades huérfanas (pocos datos, conocimiento médico estructurado más un detector entrenado con todos los casos raros agrupados).

Todos los modelos se empaquetan en **una sola imagen Docker** que se despliega en tres modos, según los recursos y la conectividad del médico:

| Modo | Dónde corre | Cuándo se usa |
|---|---|---|
| **A · Servicio central** | Azure App Service | La IPS tiene internet y quiere integrar el sistema con su historia clínica. |
| **B · Local** | El computador del médico (Docker) | Consultorios con pocos recursos o sin internet estable. Predice sin conexión. |
| **C · Servidor de la IPS** | Servidor propio de la institución | Los datos no pueden salir de la institución. |

> *IPS: Institución Prestadora de Servicios de Salud (clínica, hospital o consultorio).*

**Qué cambia frente a la propuesta original (v1.0.0):**

1. **Suposiciones explícitas** (S-01 a S-16), cada una con su implicación y su plan B, enlazadas a las etapas que afectan.
2. **Un stack definido y justificado:** una tecnología elegida por necesidad, con el porqué y las alternativas descartadas, en lugar de una lista de opciones.
3. **Los dos modos de uso que exige el enunciado:** el médico puede correr la solución en su computador o hacer peticiones a un servicio central, siempre con la misma imagen.
4. **CI/CD concreto,** construido sobre lo que implementamos en la unidad 2 (PR con pruebas, `main` protegida, publicación de la imagen) y ampliado con escaneo de seguridad, firma de imágenes, despliegue con *slots* y aprobación humana.
5. **Monitoreo detallado** según lo visto en la sesión 5: siete capas con pruebas estadísticas, umbrales, alertas y *runbooks*, incluido el monitoreo de los equipos locales que trabajan sin conexión.
6. **Simplificaciones justificadas:** salen del alcance inicial el *feature store*, Kubernetes y Spark; el uso de un LLM pasa a ser un módulo opcional con prácticas de LLMOps.
7. **Hoja de ruta por fases** con niveles de madurez de MLOps, roles (RACI) y riesgos.

---

## 2. Problema, alcance y requisitos

### 2.1 Problema

> “Dados los avances tecnológicos, en el campo de la medicina la cantidad de información que existe de los pacientes es muy abundante. Sin embargo, para algunas enfermedades no tan comunes, llamadas huérfanas, los datos que existen escasean. Se requiere construir un modelo que sea capaz de predecir, dados los datos de síntomas de un paciente, si es posible o no que este sufra de alguna enfermedad. Esto se requiere tanto para enfermedades comunes (muchos datos) como para enfermedades huérfanas (pocos datos).”

El reto de MLOps no es solo entrenar un modelo, sino **mantenerlo confiable en producción**: con datos clínicos sensibles, etiquetas que llegan tarde, enfermedades con muy pocos casos y médicos que trabajan en entornos muy distintos (desde un hospital conectado hasta un consultorio sin internet estable).

### 2.2 Alcance

| Dentro del alcance | Fuera del alcance |
|---|---|
| Predicción en tiempo real durante la consulta (modos A, B y C). | Diagnóstico autónomo o prescripción de tratamientos. |
| Enfermedades comunes priorizadas y un catálogo de enfermedades huérfanas (S-02). | Imágenes diagnósticas (radiografías, tomografías). |
| Entrada estructurada: síntomas, signos vitales, edad, sexo y duración. | Lectura de texto libre en la versión inicial (pasa a la fase 3, sección 7). |
| Retroalimentación del médico y re-entrenamiento con aprobación humana. | Modificar la historia clínica: el sistema solo la lee. |
| Tamizaje *batch* de poblaciones (fase 3). | Integración con facturación o autorizaciones. |

### 2.3 Escenarios de uso

| ID | Escenario | Modo |
|---|---|---|
| U-1 | Médico de una IPS con internet, con el sistema integrado a la historia clínica electrónica. | A |
| U-2 | Médico en un consultorio con conectividad intermitente o un computador modesto. | B |
| U-3 | Hospital cuyo comité no permite que los datos salgan de la institución. | C |
| U-4 | Búsqueda periódica de pacientes con posible enfermedad huérfana no diagnosticada (fase 3). | *Batch* |

### 2.4 Contrato de entrada y salida

El contrato es el mismo en los tres modos. Ejemplo de solicitud (`POST /api/v1/predicciones`):

```json
{
  "id_encuentro": "8c1f2e9a7b",
  "edad": 34,
  "sexo": "F",
  "dias_sintomas": 5,
  "signos_vitales": {
    "temperatura_c": 38.6,
    "frecuencia_cardiaca": 112,
    "presion_sistolica": 118,
    "saturacion_o2": 95
  },
  "sintomas_hpo": ["HP:0001945", "HP:0002315", "HP:0012378"]
}
```

`id_encuentro` es un seudónimo y los síntomas usan la ontología HPO (*Human Phenotype Ontology*): fiebre, cefalea y fatiga en el ejemplo. Ejemplo de respuesta (valores ilustrativos):

```json
{
  "id_prediccion": "f3b9c2d4-41e7-4a38-9d0e-2c7b5a1e6f10",
  "estado": "ENFERMEDAD AGUDA",
  "confianza": 0.81,
  "enfermedades_comunes": [
    {"cie10": "A90", "nombre": "Fiebre del dengue", "probabilidad": 0.46},
    {"cie10": "J11", "nombre": "Influenza, virus no identificado", "probabilidad": 0.21}
  ],
  "sospecha_huerfana": {"alerta": false, "puntaje": 0.07, "candidatas": []},
  "explicacion": ["temperatura alta (38,6 °C)", "fiebre (HP:0001945)", "frecuencia cardiaca alta"],
  "recomendacion": "Manejo según guía clínica; reevaluar en 48 horas.",
  "versiones": {"servicio": "2.0.0", "ruta_a": "7", "ruta_b": "4", "estado": "5"}
}
```

Si la confianza es baja o hay alerta de enfermedad huérfana, la recomendación es **remitir al especialista**.

### 2.5 Requisitos no funcionales y metas

Las metas son iniciales: el comité clínico las ajusta en el piloto (S-11).

| Requisito | Meta inicial | Dónde se verifica |
|---|---|---|
| Sensibilidad en enfermedades graves (ruta A) | ≥ 0,90 | Evaluación (5.5) y monitoreo (5.9) |
| Sospecha de huérfana | Sensibilidad ≥ 0,70 con especificidad 0,95; recall@5 ≥ 0,60 | 5.5 |
| Calibración (ECE) | ≤ 0,05 | 5.5 |
| Latencia p95 por predicción | ≤ 300 ms local; ≤ 800 ms en el servicio central | Pruebas de carga en *staging* y 5.9 |
| Disponibilidad del servicio central | ≥ 99,5 % mensual | 5.9 |
| Huella del modo local | Imagen ≤ 800 MB, servicio ≤ 1 GB de RAM, sin GPU | CI (5.7) |
| Trazabilidad | 100 % de las predicciones con id, versiones y fecha | Auditoría (5.11) |
| Privacidad | Ningún identificador directo sale de la IPS | Ingesta (5.1) y auditoría |
| Equidad | Brecha de sensibilidad entre subgrupos ≤ 5 puntos porcentuales | 5.5 y 5.9 |
| Liberación | ≤ 1 día desde la aprobación; *rollback* ≤ 5 min en el servicio central | 5.7 y 5.8 |

---

## 3. Suposiciones

El enunciado es abierto, así que estas suposiciones fijan el marco de diseño. Cada una indica qué implica para el pipeline y qué pasa si resulta falsa. **La fase 0 de la hoja de ruta (sección 9) valida las suposiciones críticas antes de construir.**

| ID | Suposición | Implicación en el pipeline | Si no se cumple | Etapas |
|---|---|---|---|---|
| S-01 | Al menos 3 IPS aliadas comparten datos mediante convenios aprobados por un comité de ética, y exportan en HL7 FHIR R4. | Un conector FHIR estándar sirve para todas las fuentes. | Se escribe un adaptador por fuente (CSV con contrato de datos). | 5.1, 5.2 |
| S-02 | Hay 50 a 100 enfermedades comunes priorizadas con ≥ 1.000 casos confirmados cada una, y 100 a 300 enfermedades huérfanas con entre 0 y 50 casos cada una. En total, menos de 2 millones de encuentros. | Los datos caben en una máquina: pandas y LightGBM en CPU, sin Spark. | Con más de 50 millones de filas o tamizaje poblacional se incorpora Spark (sección 6). | 5.1, 5.3, 5.4 |
| S-03 | El diagnóstico confirmado llega entre 2 y 12 semanas después de la consulta. | El desempeño real se mide con retraso; mientras tanto se monitorean indicadores *proxy*. | Si nunca llega, se depende de la confirmación del médico (S-16). | 5.5, 5.9, 5.10 |
| S-04 | Los síntomas se pueden mapear a HPO, y los diagnósticos a CIE-10 y ORPHAcode (con el mapeo de Orphanet). | La ruta B puede usar el conocimiento de Orphanet/HPO y todas las fuentes hablan el mismo idioma. | Se construye una tabla de equivalencias revisada por médicos. | 5.1–5.4 |
| S-05 | En la consulta, el médico registra los síntomas en una lista HPO con buscador en español, más los signos vitales. El texto libre no es necesario en la v2. | No se necesita un LLM en el núcleo del sistema. | Se activa el módulo opcional de extracción con LLM (sección 7). | 5.3, 5.8 |
| S-06 | El computador del médico (modo local) tiene sistema de 64 bits, ≥ 8 GB de RAM, 2 núcleos, 10 GB libres y permiso para instalar Docker Desktop o Rancher Desktop. | El modo local es viable porque los modelos son livianos (5.4). | El médico usa el modo A o C desde el navegador. | 5.8 |
| S-07 | El modo local no necesita internet para predecir, pero se conecta al menos una vez por semana. | Las actualizaciones y las métricas agregadas viajan en esa conexión. | Se actualiza con un archivo de imagen entregado por TI y el reporte se exporta a mano cada mes. | 5.8, 5.9 |
| S-08 | La institución tiene una suscripción de Azure y el área legal aprueba la región de almacenamiento (transferencia internacional según la Ley 1581 de 2012). | Los servicios administrados del modo A y la plataforma corren en Azure. | Toda la plataforma se instala en servidores de la IPS (modo C); el diseño es portable (sección 6). | 5.1, 5.7, 5.8 |
| S-09 | El equipo es pequeño: 1 data engineer, 2 data scientists, 1 MLOps engineer, 1 desarrollador y médicos especialistas a tiempo parcial. | Se prefieren servicios administrados y Docker Compose en lugar de Kubernetes. | Con un equipo de plataforma dedicado se puede migrar a Kubernetes. | 5.0, 5.8 |
| S-10 | El sistema es de apoyo, no de diagnóstico autónomo. Antes del uso masivo se consulta al INVIMA si debe registrarse como software dispositivo médico. | El despliegue inicial es un piloto supervisado. | Si requiere registro, se agrega el expediente técnico y el uso masivo se pospone. | 5.5, 5.11 |
| S-11 | Un comité clínico define las 5 categorías de estado, los umbrales, los rangos fisiológicos y los casos de prueba. La regla del prototipo es solo un marcador de posición. | Las reglas clínicas viven en el repositorio y su cambio requiere aprobación clínica. | Sin comité no se pasa de la fase 1. | 5.2, 5.5 |
| S-12 | La población cambia por sede y por temporada (por ejemplo, dengue en temporada de lluvias). | El drift se mide por sede y contra ventanas de referencia comparables. | Se usa una sola referencia global, con más falsas alarmas. | 5.3, 5.9 |
| S-13 | Algunas IPS no compartirán datos crudos de enfermedades huérfanas, pero sí participarán en aprendizaje federado. | La fase 3 incluye aprendizaje federado con Flower. | La ruta B se apoya más en el conocimiento de Orphanet/HPO. | 5.4 |
| S-14 | Las notas clínicas contienen datos identificables. Un LLM solo se usa tras desidentificar y con un proveedor que no retenga ni entrene con los datos, o con un modelo propio. | El módulo de LLM es opcional y no está disponible en el modo local. | El módulo no se activa. | 7 |
| S-15 | El presupuesto es moderado. | Se prefiere código abierto y servicios administrados pequeños que escalan según las métricas. | Se reducen réplicas y retención, nunca los controles de seguridad. | 6 |
| S-16 | En el piloto, los médicos confirman o corrigen al menos el 30 % de las predicciones. | Hay etiquetas tempranas para medir desempeño y re-entrenar. | Se depende de los diagnósticos de la historia clínica (S-03) y del *active learning*. | 5.9, 5.10 |

---

## 4. Diagrama general y arquitectura

### 4.1 Diagrama general

![Diagrama general del pipeline de MLOps v2](diagramas/pipeline-v2.png)

*Figura 1. Pipeline de MLOps v2. También en formato vectorial: [`diagramas/pipeline-v2.svg`](diagramas/pipeline-v2.svg).*

**Cómo leerlo:**

* Cada caja tiene el **número de su etapa**, el mismo de la sección 5 (por ejemplo, la caja **4** es la sección [5.4](#54-etapa-4-entrenamiento-y-experimentación)).
* Las franjas son los **planos**: A (datos), B (modelado), C (entrega y servicio) y D (operación y mejora continua). La franja inferior es el **gobierno**, que aplica a todas las etapas.
* El flujo principal (flechas sólidas) recorre las franjas en zigzag: los datos llegan al *data lake*, se entrenan y evalúan los modelos, el modelo aprobado se registra, la CI/CD lo empaqueta y se despliega en los tres modos, y el servicio se monitorea.
* Las **líneas punteadas** son los ciclos de mejora continua: en **rojo**, los disparadores de re-entrenamiento; en **morado**, la retroalimentación del médico, que se convierte en nuevos datos etiquetados.

### 4.2 Planos de la arquitectura

| Plano | Etapas | Qué resuelve | Componentes principales |
|---|---|---|---|
| A · Datos | 1, 2, 3 | Traer, validar y preparar los datos de forma reproducible. | Airflow, ADLS Gen2, Pandera, DVC |
| B · Modelado | 4, 5, 6 | Entrenar, evaluar y aprobar modelos. | LightGBM, PyHPO, MLflow, Optuna, Fairlearn, SHAP |
| C · Entrega y servicio | 0, 7, 8 | Llevar el modelo aprobado al médico de forma segura. | GitHub, GitHub Actions, ACR, App Service, Docker |
| D · Operación | 9, 10 | Detectar problemas y mejorar el modelo con datos nuevos. | Application Insights, Evidently, Grafana, Label Studio |
| Gobierno | 11 | Cumplimiento, seguridad, auditoría y ética. | Entra ID, Key Vault, Terraform, comité clínico |

La orquestación de los planos A, B y D (ingesta, entrenamiento, monitoreo y re-entrenamiento) se hace con **DAGs de Apache Airflow**. La entrega (plano C) se hace con **GitHub Actions**.

### 4.3 Ambientes

| Ambiente | Para qué | Datos | Infraestructura |
|---|---|---|---|
| Desarrollo | Exploración y desarrollo en ramas | Muestra seudonimizada o sintética | Equipos del equipo o VM de desarrollo |
| *Staging* | Integración, pruebas de humo y de carga, ensayo de despliegue | Seudonimizados | *Slot* `staging` de App Service y plataforma de pruebas |
| Producción | Uso clínico | Reales (seudonimizados fuera de la IPS) | *Slot* de producción, PCs locales y servidores de las IPS |

---

## 5. Etapas del pipeline

Todas las etapas siguen la misma plantilla: **objetivo**, **entradas y salidas**, **cómo funciona**, **tecnologías**, **decisiones** (con un identificador D-xx), **suposiciones** relacionadas, **criterio de salida** (la condición para pasar a la siguiente etapa) y **responsable**.

### 5.0 Etapa 0: código, colaboración y versionamiento

**Objetivo.** Que todo cambio (código, reglas clínicas, modelos aprobados e infraestructura) quede versionado, revisado y trazable.

**Entradas → salidas.** Cambios de los equipos → *pull requests* revisados y fusionados en `main`.

**Cómo funciona.**

1. Un **monorepo** en GitHub con esta estructura:

    ```text
    pipelines/          # DAGs de Airflow: ingesta, entrenamiento, monitoreo, re-entrenamiento
    src/enfermedades/   # Paquete de Python: esquemas, features, entrenamiento, evaluación
    servicio/           # API Flask + interfaz web + Dockerfile
    infra/              # Terraform (recursos de Azure)
    monitoreo/          # Configuración de Evidently, tableros y alertas
    docs/               # Model cards, runbooks, contratos de datos
    tests/              # Unitarias, de datos, de comportamiento del modelo y de la API
    modelos.lock.json   # Versiones exactas de los modelos que van en la imagen
    ```

2. **GitHub flow** con `main` protegida, como en la unidad 2: solo se cambia por PR, sin *push* directo ni *force-push* y con los checks de la CI obligatorios. Además, cada PR necesita al menos una aprobación. Si toca reglas clínicas o `modelos.lock.json`, el archivo `CODEOWNERS` exige también la del líder clínico.
3. **Ramas cortas** por cambio (`feat/…`, `fix/…`, `modelo/…`), mensajes con *Conventional Commits* y una plantilla de PR con lista de chequeo: ¿cambia datos?, ¿cambia el modelo?, ¿actualiza la *model card*?
4. **Versionamiento semántico** del servicio (`MAYOR.MENOR.PARCHE`). Cada etiqueta `vX.Y.Z` genera una *release* con sus notas.
5. Ganchos de **pre-commit**: `ruff` (estilo y errores), `gitleaks` (secretos) y `nbstripout` (borra las salidas de los notebooks, que podrían contener datos de pacientes).

**Tecnologías.** Git y GitHub (PRs, protección de ramas, `CODEOWNERS`, *Environments*), pre-commit, ruff, gitleaks y nbstripout.

**Decisiones.**

* **D-01 · Monorepo.** Con un equipo pequeño (S-09), un cambio que toca el pipeline y el servicio a la vez se revisa en un solo PR y hay una sola CI. Varios repositorios exigirían coordinar versiones entre ellos.
* **D-02 · Revisión obligatoria.** En la unidad 2 el PR no exigía aprobaciones porque así lo pedía el ejercicio. En un producto clínico, la segunda revisión es un control de calidad y seguridad.

**Suposiciones.** S-09.

**Criterio de salida.** PR con checks en verde y las aprobaciones requeridas.

**Responsable.** MLOps engineer (configuración); todo el equipo (uso).

### 5.1 Etapa 1: ingesta de datos

**Objetivo.** Traer de forma automática, incremental y segura los datos de todas las fuentes al *data lake*, sin datos que identifiquen al paciente.

**Entradas → salidas.** Fuentes de datos → zona `raw/` del *data lake* en Parquet, particionada por fuente y fecha, más el registro de cada corrida (conteos y marca de agua).

| Fuente | Contenido | Formato y acceso | Frecuencia |
|---|---|---|---|
| Historias clínicas de las IPS aliadas | Pacientes, encuentros, diagnósticos (`Condition`), signos vitales y laboratorios (`Observation`) | HL7 FHIR R4, exportación masiva (`$export`) | Diaria, incremental |
| Laboratorio clínico | Resultados de laboratorio | FHIR `Observation` o CSV con contrato | Diaria |
| Orphanet (Orphadata) | Catálogo de enfermedades raras (ORPHAcode), mapeo a CIE-10, prevalencia y fenotipos con frecuencia | Archivos XML/JSON públicos | Mensual |
| Ontología HPO | Términos de fenotipo y anotaciones enfermedad–fenotipo | `hp.obo`, `phenotype.hpoa` | Con cada versión publicada |
| Registro de enfermedades huérfanas (Ley 1392 de 2010) | Casos confirmados | Según el convenio | Trimestral |
| Producción | Eventos de predicción, confirmaciones y correcciones del médico | API central y telemetría agregada del modo local | Continua |

**Cómo funciona.**

1. Un DAG de Airflow (`ingesta_diaria`) por fuente extrae solo lo nuevo desde la última **marca de agua**, con reintentos y tiempos máximos.
2. **Seudonimización en el origen:** el conector corre como contenedor **dentro de la red de la IPS**. Reemplaza los identificadores por un HMAC-SHA256 cuya llave guarda la IPS, elimina nombre, documento, dirección y teléfono, y convierte las fechas en edad (años) y días relativos al encuentro.
3. Carga a `raw/fuente=…/fecha=…/` en **Parquet**: columnar, tipado y comprimido.
4. Registro de la corrida: filas por fuente, duplicados y tiempos. Si el conteo cae más de 50 % frente al promedio de 7 días, se alerta, porque probablemente falló la integración.
5. Cada dataset tiene en el repositorio un **contrato de datos** (YAML) con dueño, campos, unidades, códigos y frecuencia.

**Tecnologías.**

* **Apache Airflow** para orquestar: los DAGs son código Python versionado, con reintentos, programación, *backfill* e interfaz de seguimiento. Corre con Docker Compose, como en el repositorio de ejemplo del curso.
* **Azure Data Lake Storage Gen2 (ADLS)** como *data lake*: es económico y tiene control de acceso por carpeta, cifrado y *private endpoints*. Además, pandas lo lee directamente y sirve como remoto de DVC.
* **Parquet** con pyarrow, y el cliente FHIR `fhir.resources`.

**Decisiones.**

* **D-03 · Seudonimizar en el origen.** La plataforma central nunca recibe identidades (principio de minimización de la Ley 1581). Solo la IPS, que tiene la llave, puede re-identificar a un paciente si hace falta un seguimiento clínico.
* **D-04 · pandas, no Spark.** Con menos de 2 millones de encuentros (S-02), los datos ocupan pocos GB y caben en memoria. Spark agregaría un clúster sin beneficio; se reevalúa con el tamizaje poblacional.

**Suposiciones.** S-01, S-02, S-04, S-08.

**Criterio de salida.** La corrida termina bien, los conteos están en el rango esperado y los archivos quedan en `raw/` con su metadata.

**Responsable.** Data engineer.

### 5.2 Etapa 2: validación de datos

**Objetivo.** No entrenar ni predecir con datos corruptos: detener a tiempo y avisar.

**Entradas → salidas.** Datos de `raw/` → datos válidos en `curated/`, reporte de validación (JSON y HTML) y métricas de calidad para el monitoreo.

**Cómo funciona.**

1. Hay **esquemas de Pandera** versionados en `src/enfermedades/esquemas.py`: uno por tabla y uno para la solicitud de la API.
2. Las reglas son:

    | Tipo de regla | Ejemplo | Severidad |
    |---|---|---|
    | Esquema y tipos | Columnas obligatorias y sus tipos | Crítica |
    | Rangos fisiológicos | 30 ≤ temperatura ≤ 45 °C; 20 ≤ FC ≤ 250; 50 ≤ SpO₂ ≤ 100; 0 ≤ edad ≤ 120 | Crítica si afecta a más del 1 % de las filas; si no, advertencia y se descartan esas filas |
    | Códigos válidos | Términos HPO de la versión vigente de la ontología; CIE-10 y ORPHAcode válidos | Crítica |
    | Completitud | Faltantes por columna dentro del umbral del contrato (p. ej. ≤ 20 % en laboratorios) | Advertencia |
    | Unicidad y consistencia | Un registro por encuentro; fecha de diagnóstico ≥ fecha del encuentro | Crítica |
    | Frescura y volumen | Llegaron los datos del día; conteo dentro de ±50 % del promedio | Advertencia |
    | Unidades | Temperatura en °C (si llega en °F se convierte con una regla explícita) | Corrección automática registrada |

3. Si falla una regla crítica, la tarea falla, **el DAG se detiene** (los pasos siguientes no corren) y se alerta al canal del equipo. Las advertencias no detienen el DAG, pero quedan en el reporte.
4. **El mismo esquema valida las solicitudes de la API** (5.8). Una solicitud inválida recibe un error 422 con el detalle, no se predice con ella y se cuenta como falla de calidad en el monitoreo.

**Tecnologías.** **Pandera**: los esquemas son código Python tipado, se prueban con pytest y se pueden importar en el servicio.

**Decisiones.**

* **D-05 · Un solo esquema para entrenamiento y servicio.** Así se evita el *training-serving skew*: el modelo nunca ve en producción datos que no pasarían la validación del entrenamiento.
* **Pandera en lugar de Great Expectations:** la v1 proponía cualquiera de los dos. Great Expectations es más potente para muchos equipos de datos, pero requiere más configuración (*checkpoints*, *data docs*); para un equipo pequeño, Pandera es más simple y se reutiliza en la API.

**Suposiciones.** S-01, S-04, S-11 (los rangos los fija el comité clínico).

**Criterio de salida.** Cero fallas críticas.

**Responsable.** Data engineer (reglas técnicas) y médicos (rangos clínicos).

### 5.3 Etapa 3: preparación de datos y features

**Objetivo.** Convertir los datos válidos en datasets de entrenamiento reproducibles, con exactamente las mismas transformaciones que se usarán al predecir.

**Entradas → salidas.** `curated/` → particiones de entrenamiento, validación y prueba por ruta, versionadas con DVC, más el transformador serializado y el **perfil de referencia** para el monitoreo de drift (5.9).

**Cómo funciona.**

1. **Normalización:** unidades, sinónimos de síntomas a términos HPO y diagnósticos a CIE-10/ORPHAcode.
2. **Variables:**

    | Grupo | Variables |
    |---|---|
    | Demográficas | Edad, grupo etario, sexo |
    | Signos vitales | Valor, puntaje z por grupo etario e indicador de anormalidad |
    | Síntomas | Vector *multi-hot* de términos HPO y conteo por sistema (ramas altas de HPO, como neurológico o cardiovascular) |
    | Temporales | Días con síntomas e indicador de cronicidad (≥ 90 días, como en el prototipo) |
    | Laboratorios | Último valor e indicador de anormalidad, si existen |
    | Faltantes | Un indicador de faltante por grupo de variables |

3. **Imputación:** mediana por grupo etario para las numéricas, con su indicador de faltante, y categoría "desconocido" para las categóricas.
4. Todo se implementa como un `Pipeline` / `ColumnTransformer` de **scikit-learn** que se serializa junto con el modelo. El servicio carga ese mismo objeto, así que la transformación es idéntica en entrenamiento y en producción.
5. **Particiones:**
    * **Por paciente:** ningún paciente aparece en dos particiones, para evitar fuga de información.
    * **Estratificadas** por diagnóstico.
    * **Holdout temporal:** los últimos 3 meses, para medir cómo envejece el modelo.
    * **Holdout externo:** una IPS que no participa en el entrenamiento, para medir la generalización.
6. Un archivo `dvc.yaml` define las etapas `preparar → entrenar → evaluar`. `dvc repro` reproduce cualquier versión y `dvc push` guarda los datos en el remoto de ADLS.

**Tecnologías.** pandas, pyarrow, scikit-learn y **DVC** (versiona los datos como Git versiona el código y amarra cada dataset al *commit* que lo produjo).

**Decisiones.**

* **D-06 · Sin *feature store* en la v2.** Las variables salen del encuentro actual, hay un solo consumidor y poco volumen, y el `Pipeline` serializado ya evita el *training-serving skew*. Un *feature store* (Feast) agregaría una base de datos en línea sin beneficio. Se reevalúa si se necesitan variables históricas del paciente en tiempo real.
* **D-07 · Partición por paciente, temporal y externa.** Una partición aleatoria por fila sobreestimaría el desempeño.

**Suposiciones.** S-02, S-04, S-05, S-12.

**Criterio de salida.** Datasets versionados (hash de DVC) y perfil de referencia guardado.

**Responsable.** Data scientist y data engineer.

### 5.4 Etapa 4: entrenamiento y experimentación

**Objetivo.** Entrenar los modelos de las dos rutas de forma reproducible y comparable.

**Entradas → salidas.** Datasets versionados → modelos candidatos con sus métricas y artefactos registrados en MLflow.

| Aspecto | Ruta A · Enfermedades comunes | Ruta B · Enfermedades huérfanas |
|---|---|---|
| Datos | Miles de casos por enfermedad | Entre 0 y 50 casos por enfermedad |
| Formulación | Clasificación multietiqueta sobre las enfermedades priorizadas, más un modelo multiclase del **estado del paciente** (5 categorías) | Detección de sospecha (¿huérfana o no?) y *ranking* de enfermedades raras candidatas |
| Modelos | Regresión logística regularizada (línea base interpretable) y **LightGBM** | **B1:** *ranking* por similitud de fenotipos. **B2:** detector de sospecha. **B3:** ajuste supervisado cuando hay casos |
| Desbalance | Pesos de clase y umbral de decisión por enfermedad (5.5) | Casos agrupados, datos sintéticos solo para entrenar y aprendizaje federado (fase 3) |
| Salida | Probabilidad calibrada por enfermedad y estado del paciente | Puntaje de sospecha y las 5 candidatas más probables |

**Cómo funciona.**

* **Ruta A.**
    1. Se entrena la **línea base** y luego LightGBM, con búsqueda de hiperparámetros con **Optuna** (búsqueda bayesiana de 50 a 100 pruebas con poda, objetivo PR-AUC macro).
    2. Las probabilidades se **calibran** (isotónica o Platt, con `CalibratedClassifierCV`), para que un 0,8 signifique de verdad 80 % de probabilidad.
    3. El **modelo de estado** (LightGBM multiclase) reemplaza a la regla del prototipo, con las etiquetas que define el comité clínico (S-11).
* **Ruta B.**
    1. **B1 · *Ranking* por similitud de fenotipos.** Compara los términos HPO del paciente con el perfil HPO de cada enfermedad rara (anotaciones de Orphanet y HPO). Usa similitud semántica basada en el contenido de información de los términos (Resnik, *best-match average*), implementada con **PyHPO**. **No necesita casos de entrenamiento:** cubre incluso enfermedades sin un solo caso en los datos.
    2. **B2 · Detector de sospecha.** Clasificador binario (LightGBM fuertemente regularizado) entrenado con **todos los casos de huérfanas agrupados** frente al resto. Agrupar da cientos de ejemplos en lugar de decenas, y el puntaje máximo de B1 entra como variable.
    3. **B3 · Ajuste supervisado.** Cuando una enfermedad acumula 10 o más casos confirmados, una regresión logística aprende a reordenar sus puntajes de B1 con variables clínicas.
    4. **Datos sintéticos:** se simulan pacientes a partir de las frecuencias de fenotipos de Orphanet (por ejemplo, un síntoma "muy frecuente" aparece en 80–99 % de los casos). Sirven para pre-entrenar y probar el *ranking*, los revisan especialistas y **nunca se usan para evaluar**: la evaluación se hace solo con casos reales.
    5. **Aprendizaje federado (fase 3):** con **Flower**, las IPS que no comparten datos (S-13) entrenan localmente y solo envían los parámetros.
* **Seguimiento de experimentos:** cada corrida queda en **MLflow Tracking** con sus parámetros, métricas, *commit* de Git, versión de datos de DVC, semilla, dependencias bloqueadas y artefactos (modelo con transformador, curvas, SHAP y reporte).
* **Cómputo:** el entrenamiento corre como contenedor lanzado por Airflow en una VM de 8 vCPU y 32 GB. LightGBM con menos de 2 millones de filas entrena en minutos en CPU, así que no se necesita GPU (S-02).
* **Reproducibilidad:** imagen de entrenamiento fija, dependencias bloqueadas (`requirements.lock`) y semillas fijas.

**Tecnologías.** scikit-learn, LightGBM, Optuna, PyHPO, Flower (fase 3) y **MLflow**, alojado en la plataforma con PostgreSQL como base de datos y ADLS para los artefactos.

**Decisiones.**

* **D-08 · Ruta B basada en conocimiento más un detector agrupado.** Por enfermedad hay tan pocos casos que un clasificador por enfermedad no generaliza. El conocimiento de Orphanet y HPO aporta lo que falta en los datos, y agrupar los casos raros da suficientes ejemplos para detectar la sospecha.
* **D-09 · Modelos livianos.** LightGBM, regresión logística y similitud HPO corren en CPU con poca memoria. Esto hace posible el **modo local** que exige el enunciado.
* **D-10 · Sin *deep learning* en la v2.** Con datos tabulares, pocos casos y la necesidad de explicar cada predicción, los árboles con *boosting* son la mejor relación desempeño/complejidad. Se reevalúa si se incorporan *embeddings* de texto o imágenes.

**Suposiciones.** S-02, S-03, S-04, S-11, S-13.

**Criterio de salida.** Corridas completas en MLflow y un candidato marcado para evaluación.

**Responsable.** Data scientist.

### 5.5 Etapa 5: evaluación y validación del modelo

**Objetivo.** Decidir con evidencia si un modelo candidato es mejor y más seguro que el que está en producción.

**Entradas → salidas.** Modelo candidato → reporte de evaluación y decisión: pasa o no pasa.

**Cómo funciona.**

1. **Estrategia de validación.**
    * **Ruta A:** validación cruzada estratificada por paciente (`GroupKFold`, k = 5), más los *holdouts* temporal y externo.
    * **Ruta B:** validación cruzada repetida o *leave-one-out* por caso, con *bootstrap* de 1.000 remuestreos para dar intervalos de confianza del 95 %. Con tan pocos datos, la varianza es alta y un solo número engaña.
2. **Métricas.**

    | Métrica | Por qué | Meta inicial |
    |---|---|---|
    | Sensibilidad (*recall*) por enfermedad grave | Un falso negativo es el error más costoso | ≥ 0,90 |
    | Especificidad | Evitar remisiones innecesarias | ≥ 0,80 |
    | PR-AUC macro | Más informativa que ROC-AUC cuando hay desbalance | Mayor que la del modelo vigente |
    | F2 | Da más peso a la sensibilidad; se usa para elegir el umbral | — |
    | Brier y ECE | La probabilidad mostrada al médico debe ser confiable | ECE ≤ 0,05 |
    | Estado: F1 macro y kappa ponderado | Las 5 categorías tienen orden | Kappa ≥ 0,75 y sensibilidad ≥ 0,90 en AGUDA y TERMINAL |
    | Ruta B: recall@5 y MRR | El especialista revisa una lista corta | recall@5 ≥ 0,60 |
    | Sospecha de huérfana: sensibilidad con especificidad 0,95 | Pocas falsas alarmas | ≥ 0,70 |
    | Latencia de inferencia (p95, CPU) | Modo local | ≤ 100 ms solo el modelo |

3. **Umbrales:** se eligen en validación con una matriz de costos acordada con los médicos. Por ejemplo, en enfermedades graves un falso negativo cuesta 5 veces más que un falso positivo.
4. **Equidad:** con **Fairlearn** (`MetricFrame`) se comparan las métricas por sexo, grupo etario e IPS. La brecha máxima de sensibilidad aceptada es de 5 puntos porcentuales.
5. **Explicabilidad:** **SHAP** (`TreeExplainer`) da las explicaciones globales y por predicción. Los médicos revisan que los factores tengan sentido clínico; por ejemplo, si la IPS aparece como factor importante, puede haber fuga de información.
6. **Pruebas de comportamiento,** automatizadas con pytest:
    * **Casos clínicos de referencia** (viñetas), definidos por los médicos con su resultado esperado.
    * **Invariancia:** cambiar el seudónimo del paciente no cambia la salida.
    * **Direccionales:** agregar un signo de alarma nunca baja la severidad, una idea que ya probaba el prototipo.
7. ***Champion vs. challenger.*** El retador pasa solo si cumple todo esto:
    * mejora la métrica principal en al menos 2 puntos, o con intervalos de confianza que no se solapan;
    * no empeora ningún subgrupo más allá de la tolerancia;
    * cumple la latencia y el tamaño;
    * pasa el 100 % de las viñetas críticas.
8. **Reporte:** un HTML generado automáticamente, con métricas, curvas, calibración, equidad, SHAP y la comparación con el modelo vigente. Se adjunta a la corrida de MLflow y al PR de promoción (5.6).
9. **Validación clínica escalonada:**
    1. Estudio retrospectivo.
    2. **Modo silencioso** (*shadow*) durante 4 a 8 semanas en 2 IPS: el modelo predice pero el médico no ve la sugerencia.
    3. Piloto supervisado.

**Tecnologías.** Métricas de scikit-learn, Fairlearn, SHAP y pytest.

**Decisiones.**

* **D-11 · La sensibilidad manda.** En salud, no detectar una enfermedad grave cuesta más que una remisión de más.
* **D-12 · Intervalos de confianza en la ruta B.** Con decenas de casos, comparar modelos sin intervalos llevaría a decisiones al azar.
* **D-13 · Viñetas clínicas como pruebas automatizadas.** El conocimiento médico queda como prueba que corre en cada PR (5.7).

**Suposiciones.** S-03, S-10, S-11.

**Criterio de salida.** Todos los criterios cumplidos → el candidato se registra como `challenger`.

**Responsable.** Data scientist y médicos especialistas.

### 5.6 Etapa 6: registro y versionamiento de modelos

**Objetivo.** Tener un único lugar con cada modelo, su linaje y su aprobación, y que pasar un modelo a producción sea un cambio revisado en Git.

**Entradas → salidas.** Modelo que pasó la evaluación → versión registrada, *model card* y PR de promoción.

**Cómo funciona.**

1. En el **MLflow Model Registry** hay tres modelos registrados: `ruta-a-comunes`, `ruta-b-huerfanas` y `estado-paciente`.
2. Cada versión tiene un **alias**: `challenger` cuando aprueba la evaluación y `champion` cuando está en producción. Los alias reemplazan a las *stages* clásicas, que están en desuso desde MLflow 2.9.
3. Cada versión lleva etiquetas con el *commit*, la versión de datos de DVC, el reporte de evaluación, quién la aprobó y cuándo.
4. Se genera una ***model card*** desde una plantilla: uso previsto y no previsto, población de entrenamiento, métricas por subgrupo, limitaciones y consideraciones éticas.
5. **Promover es un PR** que edita `modelos.lock.json`. `CODEOWNERS` exige la aprobación del líder clínico y del MLOps engineer (regla de dos personas). Al fusionar, la CI/CD (5.7) construye la imagen con esas versiones exactas:

    ```json
    {
      "ruta-a-comunes":   {"version": 7, "sha256": "4be1…"},
      "ruta-b-huerfanas": {"version": 4, "sha256": "91c0…"},
      "estado-paciente":  {"version": 5, "sha256": "d27a…"}
    }
    ```

6. **Rollback:** se revierte el PR o se vuelve a desplegar la imagen anterior, que sigue en el registro de contenedores.

**Tecnologías.** MLflow Model Registry, GitHub (PR y `CODEOWNERS`).

**Decisiones.**

* **D-14 · Modelos como código (GitOps).** Git es la fuente de verdad de qué modelos corren en producción. Así, el historial de despliegues queda auditable y cualquier cambio se puede revisar y revertir.

**Suposiciones.** S-10, S-11.

**Criterio de salida.** Modelo con alias `champion` y PR del *lockfile* fusionado.

**Responsable.** MLOps engineer y líder clínico.

### 5.7 Etapa 7: integración y entrega continua (CI/CD)

**Objetivo.** Automatizar pruebas, construcción, publicación y despliegue, con controles de calidad y de seguridad. Parte del pipeline que implementamos en la unidad 2 y lo completa.

**Entradas → salidas.** PR o *merge* en `main` → imagen probada, firmada y desplegada.

| Workflow | Evento | Pasos | Resultado |
|---|---|---|---|
| `ci.yaml` | PR hacia `main` | Comentario «CI/CD en acción…», ruff, pytest (unitarias, de datos con Pandera, de comportamiento del modelo con el *lockfile* y de la API), `docker build`, escaneo con Trivy, medición de tamaño y memoria, comentario final | Checks obligatorios para fusionar |
| `cd.yaml` | *Push* a `main` | Pruebas, construcción de la imagen con los modelos del *lockfile*, etiquetas `X.Y.Z` y `sha-…`, Trivy, firma con cosign, publicación en ACR, despliegue al *slot* `staging`, pruebas de humo, aprobación manual, *canary* y paso a producción | Nueva versión en producción |
| `release.yaml` | Etiqueta `vX.Y.Z` | Notas de versión, mueve la etiqueta `estable` en ACR y publica el paquete de instalación (Compose y scripts) | Versión disponible para PCs locales y servidores de IPS |
| `infra.yaml` | Cambios en `infra/` | `terraform fmt`, `validate` y `plan` en el PR (el plan va como comentario); `apply` en `main` con aprobación | Infraestructura versionada |

```mermaid
flowchart TB
    subgraph CI["ci.yaml (cada PR)"]
        direction LR
        PR["PR hacia main"] --> C1["Comentario:<br/>CI/CD en acción"] --> T["Lint y pruebas<br/>(unitarias, datos,<br/>modelo y API)"] --> B["Build<br/>+ Trivy"] --> C2["Comentario:<br/>CI/CD terminado"]
    end
    subgraph CD["cd.yaml (cada merge)"]
        direction LR
        I["Imagen con los<br/>modelos del lockfile"] --> R["Firma cosign<br/>y push a ACR"] --> S["Slot staging<br/>+ humo"] --> A{"Aprobación<br/>humana"} --> K["Canary<br/>10 %"] --> P["Producción<br/>100 %"]
    end
    subgraph REL["release.yaml (tag vX.Y.Z)"]
        direction LR
        E["Etiqueta estable<br/>en ACR"] --> L["PCs locales y<br/>servidores de IPS"]
    end
    CI -->|"revisión, aprobaciones y merge"| CD
    CD -->|"versión probada en producción"| REL
```

**Seguridad de la cadena:**

* GitHub se autentica en Azure con **OIDC federado**, sin secretos de larga duración.
* Los permisos de cada job son mínimos, como en la unidad 2.
* Dependabot actualiza las dependencias.
* El *environment* `production` de GitHub exige un revisor.

**Tecnologías.**

* **GitHub Actions:** visto en el curso e implementado en la unidad 2, integrado al repositorio, con *environments* que exigen aprobación y OIDC hacia Azure.
* **Docker Buildx,** para imágenes `linux/amd64` y `linux/arm64`; así el modo local funciona también en Mac con procesador Apple.
* **Trivy** para el escaneo de vulnerabilidades, **cosign** (Sigstore) para la firma y **Terraform** para la infraestructura como código.
* **Azure Container Registry (ACR) privado.**

**Decisiones.**

* **D-15 · Modelos dentro de la imagen.** Cada imagen es inmutable y trae sus modelos. Funciona sin conexión en el modo local y es el mismo artefacto en los tres modos. El costo es construir una imagen por cada cambio de modelo, aceptable porque los modelos son pequeños.
* **D-16 · Nunca a producción sin aprobación humana.** Es un dominio clínico: la automatización llega hasta *staging* y el último paso lo decide una persona.
* **D-17 · ACR privado en lugar de GitHub Packages público.** En la unidad 2 publicamos la imagen en GHCR pública porque el modelo era simulado. Con modelos entrenados con datos clínicos, la imagen no puede ser pública. ACR queda en la misma cuenta de Azure, con identidades de Entra ID, *private endpoint* y *tokens* de solo lectura para los PCs locales.

**Suposiciones.** S-08, S-09.

**Criterio de salida.** Imagen firmada, sin vulnerabilidades altas ni críticas, desplegada después de las pruebas de humo y la aprobación.

**Responsable.** MLOps engineer.

### 5.8 Etapa 8: despliegue y servicio de predicción

**Objetivo.** Que el médico obtenga la predicción donde trabaja: en su propio computador sin depender de internet, o haciendo peticiones a un servicio central o a un servidor de su IPS.

**El servicio** evoluciona del prototipo de las unidades 1 y 2: Flask, gunicorn y flasgger, con usuario no root y *health check*.

| Ruta | Uso |
|---|---|
| `POST /api/v1/predicciones` | Predicción (contrato de la sección 2.4) |
| `POST /api/v1/retroalimentacion` | El médico confirma o corrige la sugerencia (nuevo) |
| `GET /` | Formulario web para el médico |
| `GET /reporte` y `GET /api/v1/estadisticas` | Reporte de predicciones (unidad 2) |
| `GET /salud` | *Health check* |
| `GET /metrics` | Métricas técnicas para el monitoreo (nuevo) |
| `GET /apidocs` | Documentación OpenAPI (Swagger) |

**Modos de despliegue:**

| | **A · Servicio central (nube)** | **B · Local (PC del médico)** | **C · Servidor de la IPS** |
|---|---|---|---|
| **Cuándo** | La IPS tiene internet y quiere integrarlo con su historia clínica | Consultorio sin internet estable o con pocos recursos | Los datos no pueden salir de la institución |
| **Infraestructura** | Azure App Service para contenedores (Linux, plan P1v3, mínimo 2 instancias, autoescalado por CPU), en una red virtual con *private endpoint* | Docker Desktop o Rancher Desktop con `docker compose`; escucha solo en `127.0.0.1` | Servidor Linux con Docker Compose: 2 réplicas detrás de nginx con TLS |
| **Acceso** | Médicos con Entra ID (Easy Auth); la historia clínica con OAuth2 *client credentials* | Navegador en `http://localhost:5000` | Red interna, integrado a la historia clínica de la IPS |
| **Actualización** | *Slots* `staging`/producción con *canary* | Tarea programada fuera del horario de consulta que descarga la etiqueta `estable` (token de solo lectura), verifica la firma y reinicia. Conserva la versión anterior para el *rollback*. Sin internet: `docker load` de un archivo entregado por TI | Igual que el modo B, administrado por TI de la IPS |
| **Datos de las predicciones** | ADLS (seudonimizados) | Archivo local en disco cifrado (BitLocker o FileVault) | Base de datos de la IPS |
| **Monitoreo** | Application Insights y Evidently central | `/reporte` local y métricas agregadas semanales si hay conexión y consentimiento | Métricas agregadas al central o Grafana propio |

```mermaid
flowchart TD
    Q1{"¿Internet estable<br/>y datos a la nube?"} -->|Sí| A["Modo A · Servicio central"]
    Q1 -->|No| Q2{"¿La IPS tiene<br/>servidor propio?"}
    Q2 -->|Sí| C["Modo C · Servidor de la IPS"]
    Q2 -->|No| Q3{"¿El PC cumple<br/>S-06?"}
    Q3 -->|Sí| B["Modo B · Local en el PC"]
    Q3 -->|No| A2["Modo A desde otro equipo<br/>cuando haya conexión"]
```

**Requisitos del modo local.** El servicio usa menos de 1 GB de RAM y la imagen pesa menos de 800 MB: Python *slim*, LightGBM, scikit-learn, la ontología HPO y los modelos. No necesita GPU ni internet para predecir. Docker Desktop requiere suscripción paga en organizaciones grandes; por eso se ofrece Rancher Desktop o Podman Desktop como alternativa sin costo, que corren la misma imagen.

**Estrategia de liberación (modo A).**

1. Despliegue al *slot* `staging` y pruebas de humo.
2. **Modo silencioso (*shadow*)** cuando cambia la familia de modelos: el servicio carga el `champion` y el `challenger`, responde con el primero y solo registra la predicción del segundo para compararlas.
3. ***Canary*:** el enrutamiento de App Service manda el 10 % del tráfico al *slot* nuevo durante 24 a 72 horas, mientras se vigila el monitoreo (5.9).
4. ***Swap* a producción** (100 %). Para el *rollback* basta el *swap* inverso, en menos de 5 minutos.

En los modos B y C, la etiqueta `estable` solo se mueve cuando la versión ya pasó por el modo A, así que los equipos locales reciben versiones probadas en producción.

**Tecnologías.**

* **Flask** con gunicorn y flasgger, el prototipo probado de las unidades 1 y 2.
* **Docker** y **Docker Compose.**
* **Azure App Service,** el mismo despliegue como *Web App* de la sesión 4. Ofrece *slots* para *staging* y *canary*, TLS administrado y autenticación con Entra ID.
* **nginx** como proxy inverso en el modo C.

**Decisiones.**

* **D-18 · Una sola imagen para los tres modos.** El comportamiento cambia con variables de entorno (modo, telemetría, autenticación), no con builds distintos. Se prueba una vez y se despliega igual en todas partes.
* **D-19 · El modo local no depende de la nube para predecir.** La conexión solo se usa para actualizar y para enviar métricas agregadas.
* **D-20 · *Shadow* y *canary* antes del 100 %.** Un modelo nuevo se compara con tráfico real antes de que el médico lo vea.
* **Flask en lugar de FastAPI:** FastAPI aporta asincronía y validación con Pydantic, pero el prototipo de Flask ya cumple la latencia objetivo y el equipo lo conoce. Se migraría si la concurrencia lo exige.
* **App Service en lugar de Kubernetes (AKS):** AKS exige experiencia en Kubernetes que el equipo no tiene (S-09). Azure Container Apps sería una alternativa equivalente.

**Suposiciones.** S-06, S-07, S-08, S-09, S-10.

**Criterio de salida.** *Health checks* en verde, pruebas de humo exitosas y aprobación.

**Responsable.** MLOps engineer, desarrolladores (integración con la historia clínica) y TI de la IPS (modo C).

### 5.9 Etapa 9: monitoreo

**Objetivo.** Detectar a tiempo los problemas del servicio, de los datos y del modelo, y convertirlos en acciones concretas.

**Qué se registra.** Cada predicción genera un evento con:

* identificador, fecha, modo y sede;
* versiones del servicio y de los modelos;
* variables seudonimizadas, salidas y latencia;
* resultado de la validación de la entrada.

En el modo A, los eventos van a Application Insights (parte técnica) y a ADLS (`predicciones/`, Parquet diario) para el monitoreo del modelo. En los modos B y C quedan en un archivo local, como el registro JSONL del prototipo de la unidad 2, y cada semana se envía un **resumen agregado**: histogramas por variable con intervalos fijos, conteos por estado, fallas de validación, latencias y versión. **Ningún dato individual sale del equipo.** Con esos histogramas se puede calcular el drift (PSI, χ²) sin ver pacientes.

**Capas de monitoreo** (sesión 5: problemas de infraestructura y problemas del modelo):

| Capa | Qué se mide | Cómo y con qué | Umbral inicial de alerta | Acción |
|---|---|---|---|---|
| 1. Servicio e infraestructura | Latencia p95, errores 5xx, disponibilidad, CPU, memoria y reinicios | Application Insights (OpenTelemetry) | p95 > 800 ms durante 10 min; 5xx > 1 % durante 5 min; disponibilidad < 99,5 % en el mes | Escalar, hacer *rollback* o revisar el despliegue |
| 2. Calidad de la entrada | Solicitudes rechazadas por esquema, faltantes y valores fuera de rango, por sede | Contadores del servicio y Evidently (calidad de datos) | > 2 % de solicitudes rechazadas en un día en una sede | Revisar la integración con la historia clínica de esa sede |
| 3. Drift de covariables, P(X) | Distribución de cada variable frente al perfil de referencia (5.3) | Kolmogorov-Smirnov (numéricas), χ² (categóricas), PSI, Jensen-Shannon y Wasserstein, con Evidently. Diario por sede, ventana de 7 días y mínimo 200 predicciones | PSI > 0,2 en una variable importante, o más del 30 % de las variables con drift | Análisis de causa raíz; si persiste 2 semanas, re-entrenar |
| 4. Drift de predicciones, P(ŷ) | Proporción de cada estado y tasa de alertas de huérfana | χ² y PSI frente a la referencia | PSI > 0,2, o la tasa de alertas se duplica | Alerta temprana, antes de tener etiquetas |
| 5. Desempeño y *concept shift*, P(Y\|X) | Sensibilidad, PR-AUC y ECE con diagnósticos confirmados; tasa de desacuerdo del médico | Cruce de predicciones con etiquetas tardías (S-03), ventanas de 30 días | Sensibilidad más de 5 puntos bajo la meta; ECE > 0,08; desacuerdo > 25 % | Re-entrenar o rediseñar; informar al comité clínico |
| 6. Equidad | Sensibilidad y tasa de alertas por sexo, grupo etario y sede | Fairlearn, ventanas mensuales | Brecha > 5 puntos porcentuales | Comité clínico y de ética |
| 7. Uso y valor clínico | % de consultas que usan el sistema, remisiones generadas y tiempo hasta el diagnóstico de huérfanas | Tablero de producto | Tendencia | Priorizar la hoja de ruta |

**Tipos de drift** (sesión 5). Como P(X, Y) = P(Y|X) · P(X):

* **Covariate shift:** cambia P(X) pero no P(Y|X). Por ejemplo, entra una sede con población mayor, o un laboratorio cambia de equipo y sus valores se desplazan. Se detecta comparando las distribuciones (capa 3), sin esperar etiquetas.
* **Concept shift:** cambia P(Y|X). Por ejemplo, cambian los criterios diagnósticos, o una nueva variante de un virus hace que los mismos síntomas correspondan a otra enfermedad. Las distribuciones de entrada pueden no cambiar, así que se detecta con el desempeño cuando llegan las etiquetas (capa 5). Mientras tanto, el **desacuerdo del médico** funciona como indicador inmediato.

```mermaid
flowchart TD
    L["Eventos de predicción<br/>y resúmenes locales"] --> D["DAG monitoreo_diario<br/>(Evidently)"]
    E["Diagnósticos confirmados<br/>(etiquetas tardías)"] --> D
    D --> DB[("PostgreSQL:<br/>métricas")]
    AI["Application Insights"] --> G["Grafana:<br/>tableros"]
    DB --> G
    G --> U{"¿Supera el<br/>umbral?"}
    U -->|Sí| N["Alerta a Teams<br/>y correo"]
    N --> RB["Runbook:<br/>causa raíz"]
    RB --> X1["Rollback"]
    RB --> X2["Corregir la integración"]
    RB --> X3["Re-entrenar (5.10)"]
    RB --> X4["Comité clínico"]
```

**Runbooks** (resumen; el detalle vive en `docs/runbooks/`):

| Alerta | Primeros pasos | Acción típica |
|---|---|---|
| Latencia o errores altos | Revisar el último despliegue, la carga y los registros | *Rollback* con *swap* o escalar |
| Rechazos de entrada en una sede | Revisar el cambio reciente en su historia clínica o en el mapeo de códigos | Corregir el conector o el mapeo |
| Drift de covariables | Ver qué variables y qué sedes; ¿cambio real o error de datos? | Si es real y persiste: re-entrenar |
| Caída de sensibilidad o mucho desacuerdo | Revisar casos, subgrupos y la estacionalidad | Re-entrenar o escalar al comité |
| Brecha de equidad | Ver el subgrupo afectado y sus datos | Comité; si es grave, desactivar la ruta afectada con el *kill switch* (5.11) |

**Tecnologías.**

* **Application Insights / Azure Monitor:** administrado, con OpenTelemetry y alertas.
* **Evidently:** código abierto, con *presets* de drift, calidad de datos y clasificación; corre como Python dentro de un DAG de Airflow.
* **PostgreSQL** como almacén de métricas.
* **Azure Managed Grafana:** reúne en un mismo tablero las métricas técnicas y las del modelo, y envía las alertas.

**Decisiones.**

* **D-21 · Monitoreo propio con código abierto, no un proveedor externo.** La sesión 5 mostró los problemas de un proveedor: no permitió *on-premise*, las métricas personalizadas fueron un cuello de botella y las alertas eran difíciles de manejar desde Python. Aquí los datos de salud no deben salir y necesitamos métricas propias (sensibilidad por subgrupo, recall@5). Por eso seguimos el patrón del flujo simple de la sesión 5: Airflow, una base de datos y tableros.
* **D-22 · Resúmenes agregados en el modo local.** Permiten monitorear el drift de equipos desconectados sin mover datos de pacientes.

**Suposiciones.** S-03, S-07, S-12, S-16.

**Criterio de salida.** Tableros activos, alertas probadas en un simulacro y *runbooks* publicados.

**Responsable.** MLOps engineer (técnico), data scientist (drift y desempeño) y comité clínico (equidad).

### 5.10 Etapa 10: retroalimentación y re-entrenamiento continuo

**Objetivo.** Cerrar el ciclo: aprender de los casos nuevos, sobre todo de las enfermedades huérfanas, sin perder el control humano.

**Entradas → salidas.** Confirmaciones, diagnósticos y alertas del monitoreo → nuevo modelo `challenger` y PR de promoción.

**Cómo funciona.**

1. **Captura de etiquetas:**
    * En la interfaz, después de la predicción, el médico marca si está de acuerdo y, cuando lo tiene, registra el diagnóstico final (CIE-10 u ORPHAcode).
    * Los diagnósticos confirmados que llegan por la ingesta (5.1) se cruzan con la predicción usando el seudónimo del encuentro.
2. ***Active learning*:** cada semana se seleccionan los casos más inciertos (entropía alta o sospecha de huérfana sin confirmar) para que los revisen especialistas en **Label Studio**. Cada caso de huérfana confirmado vale mucho.
3. **Disparadores del re-entrenamiento:**

    | Disparador | Regla |
    |---|---|
    | Programado | Mensual para la ruta A; trimestral o cada 10 casos nuevos de huérfanas confirmados para la ruta B |
    | Drift | Drift de covariables persistente durante 2 semanas (5.9, capa 3) |
    | Desempeño | Sensibilidad o calibración por debajo del umbral (capa 5) |
    | Cambio clínico | Nueva enfermedad priorizada, nuevos criterios diagnósticos o nueva versión de CIE/HPO |
    | Nueva fuente | Se suma una IPS o un laboratorio |

4. El DAG `reentrenamiento` ejecuta **exactamente las etapas 1 a 5** con las mismas validaciones:
    * registra el retador en MLflow;
    * hace *retro-scoring* de los últimos 90 días para compararlo con el modelo vigente sobre los mismos casos;
    * **abre automáticamente un PR** que actualiza `modelos.lock.json` con el reporte comparativo.
5. Las personas aprueban o rechazan el PR (5.6). **Nunca hay promoción automática.**
6. **Nueva enfermedad huérfana:** basta con agregar sus anotaciones HPO para que B1 pueda sugerirla, aunque todavía no haya casos.

**Tecnologías.** Airflow (DAG de re-entrenamiento), Label Studio (código abierto, se instala en la plataforma y los datos no salen), API de GitHub (PR automático) y MLflow.

**Decisiones.**

* **D-23 · Re-entrenamiento automático, promoción manual.** Corresponde al nivel 1 de madurez de MLOps (entrenamiento continuo). El riesgo clínico justifica que una persona apruebe cada cambio de modelo.

**Suposiciones.** S-03, S-11, S-16.

**Criterio de salida.** PR de promoción con el reporte, aprobado o rechazado con su justificación.

**Responsable.** Data scientist, MLOps engineer y médicos especialistas.

### 5.11 Etapa 11: gobierno, seguridad y cumplimiento (transversal)

**Objetivo.** Cumplir la ley y mantener la confianza clínica en todas las etapas.

| Tema | Medidas | Etapas |
|---|---|---|
| Datos personales de salud (Ley 1581 de 2012 y Decreto 1377 de 2013) | Son datos sensibles: autorización o excepción legal, minimización, seudonimización en el origen, acuerdos con cada IPS y transferencia internacional validada por el área legal | 5.1, 5.8 |
| Historia clínica (Resolución 1995 de 1999, Ley 2015 de 2020) | Integración por FHIR; el sistema no modifica la historia clínica; la sugerencia y la decisión del médico quedan registradas | 5.1, 5.8 |
| Enfermedades huérfanas (Ley 1392 de 2010) | Uso del registro según el convenio | 5.1 |
| Software como dispositivo médico (Decreto 4725 de 2005, INVIMA) | Consulta temprana sobre si requiere registro; uso como apoyo y piloto supervisado | 5.5, 5.8 |
| Identidad y acceso | Entra ID, roles con el mínimo privilegio, MFA y *tokens* de solo lectura para los PCs | Todas |
| Secretos | Key Vault, OIDC de GitHub hacia Azure y gitleaks | 5.0, 5.7 |
| Cifrado | TLS 1.2 o superior en tránsito; cifrado en reposo en ADLS, ACR y PostgreSQL; disco cifrado en los PCs | Todas |
| Cadena de suministro | Dependabot, Trivy, firma con cosign, imagen base mínima y usuario no root (como el prototipo) | 5.7 |
| Auditoría | Registro inmutable de quién entrenó, aprobó y desplegó, y de cada predicción (versiones, entrada seudonimizada, salida y fecha). La retención sigue la política de la institución; la historia clínica se conserva 15 años (Resolución 839 de 2017) | 5.6, 5.9 |
| Ética y equidad | Comité clínico y de ética trimestral: revisa equidad, incidentes y *model cards*. Puede ordenar desactivar una ruta del modelo con un ***kill switch*** (una variable de configuración del servicio) | 5.5, 5.9 |
| Transparencia con el médico | La interfaz muestra versión, confianza, explicación y la advertencia de que es un apoyo, no un diagnóstico | 5.8 |

**Tecnologías.** Microsoft Entra ID, Azure Key Vault, almacenamiento inmutable de ADLS para la auditoría y Terraform (toda la infraestructura declarada y revisada por PR).

**Responsable.** Seguridad y legal, comité clínico y de ética, y MLOps engineer.

---

## 6. Stack tecnológico y justificación

| Necesidad | Tecnología elegida | Por qué | Alternativas consideradas |
|---|---|---|---|
| Código y colaboración | Git + GitHub | Visto en el curso y usado en la unidad 2; PRs, protección de ramas, `CODEOWNERS` | GitLab (equivalente, pero el equipo ya trabaja en GitHub) |
| CI/CD | GitHub Actions | Implementado en la unidad 2; *environments* con aprobación; OIDC hacia Azure | Jenkins (requiere servidor propio), Azure DevOps |
| Orquestación de pipelines | Apache Airflow (Docker Compose) | DAGs en Python, reintentos, *backfill*; es el que usa el repositorio de ejemplo del curso | Prefect o Dagster (buenos, menos vistos en el curso); Kubeflow (requiere Kubernetes) |
| *Data lake* | Azure Data Lake Storage Gen2 + Parquet | Económico, control de acceso por carpeta, cifrado, se integra con pandas y DVC | Amazon S3 (equivalente, otra nube); base de datos relacional (no escala a archivos y versiones) |
| Versionado de datos | DVC | Amarra cada dataset a un *commit*; remoto en ADLS | lakeFS (más infraestructura) |
| Validación de datos | Pandera | Esquemas en Python que se reutilizan en la API | Great Expectations (más configuración) |
| Procesamiento de datos | pandas + pyarrow + scikit-learn | El volumen cabe en una máquina (S-02); `Pipeline` serializable | Spark (se reevalúa en la fase 3) |
| Modelos | LightGBM, regresión logística, PyHPO | Livianos, en CPU, explicables y aptos para el modo local | XGBoost (similar, más pesado); redes neuronales (D-10) |
| Optimización de hiperparámetros | Optuna | Búsqueda bayesiana con poda, se integra con MLflow | *Grid search* (costoso) |
| Experimentos y registro de modelos | MLflow (Tracking + Model Registry) | Código abierto, se aloja en la plataforma; alias `champion`/`challenger`; es la plataforma de ejemplo de la sesión 6 | Weights & Biases (SaaS: los metadatos salen); Azure ML (más costo y dependencia) |
| Equidad y explicabilidad | Fairlearn, SHAP | Métricas por subgrupo y explicación por predicción | LIME (menos estable en árboles) |
| Aprendizaje federado (fase 3) | Flower | Código abierto, agnóstico del framework | TensorFlow Federated (atado a TensorFlow) |
| Servicio de predicción | Flask + gunicorn + flasgger | Prototipo probado en las unidades 1 y 2 | FastAPI (se migraría si la concurrencia lo exige) |
| Contenedores | Docker (Buildx multi-arquitectura) | La misma imagen corre en la nube, en el PC y en el servidor | Podman (compatible, alternativa en el PC) |
| Registro de imágenes | Azure Container Registry (privado) | Imagen con modelos clínicos: no puede ser pública (D-17) | GHCR (usado en la unidad 2 con un modelo simulado); AWS ECR |
| Despliegue central | Azure App Service para contenedores | *Web App* de la sesión 4; *slots*, *canary*, TLS, Entra ID | AKS (complejo para el equipo); Azure Container Apps (equivalente) |
| Despliegue local y en la IPS | Docker Compose (+ nginx en el modo C) | Simple, sin orquestador, funciona sin conexión | Kubernetes ligero (k3s: innecesario para 1 a 2 réplicas) |
| Seguridad de la imagen | Trivy + cosign | Escaneo de vulnerabilidades y firma verificable al actualizar | Escáner del registro (útil, pero no bloquea el PR) |
| Infraestructura como código | Terraform | Visto en la sesión 6 (DevOps); plan revisable en el PR; portable entre nubes | Bicep (solo Azure); configuración manual (no reproducible) |
| Monitoreo técnico | Application Insights / Azure Monitor | Administrado, OpenTelemetry, alertas | Prometheus autoalojado (más operación) |
| Monitoreo del modelo | Evidently + PostgreSQL | Pruebas estadísticas de drift listas y métricas propias; código abierto | Proveedor externo (lecciones de la sesión 5, D-21); WhyLabs |
| Tableros y alertas | Azure Managed Grafana | Une métricas técnicas y del modelo; alertas a Teams y correo | Power BI (sin alertas operativas); Streamlit (para análisis, no para operación) |
| Etiquetado | Label Studio | Código abierto, se instala en la plataforma, los datos no salen | Herramientas SaaS (los datos salen) |
| Secretos e identidad | Azure Key Vault + Entra ID | Integrados con App Service, ACR y OIDC de GitHub | Secretos en variables de GitHub (solo para la CI) |
| Desidentificación de texto (fase 3) | Microsoft Presidio | Código abierto, configurable para español | Reglas manuales (frágiles) |

**Plataforma de cómputo.** Una VM de Azure de 8 vCPU y 32 GB corre Airflow, MLflow y Label Studio con Docker Compose, y los entrenamientos como contenedores. Azure Database for PostgreSQL es la base de datos de Airflow, MLflow y las métricas. Todo el diseño usa contenedores y herramientas de código abierto, así que se puede trasladar a servidores propios (modo C) o a otra nube si cambia S-08.

**Tecnologías evaluadas que no entran en la v2:**

| Tecnología | Por qué no ahora | Cuándo se reconsidera |
|---|---|---|
| Apache Spark | Con menos de 2 millones de encuentros, pandas es suficiente (S-02) | Tamizaje poblacional o más de 50 millones de filas |
| Kubernetes / Kubeflow | Exige un equipo de plataforma (S-09); App Service y Compose cubren la escala inicial | Muchas IPS en el modo A o muchos modelos simultáneos |
| Feast (*feature store*) | Las variables salen del encuentro actual (D-06) | Si se necesitan variables históricas del paciente en tiempo real |
| Amazon SageMaker | El stack es de Azure; SageMaker ataría el diseño a AWS | Si la institución estandariza en AWS |
| LLM en el núcleo | El texto libre no es necesario en la v2 (S-05) y tiene riesgos de privacidad (S-14) | Fase 3, como módulo opcional (sección 7) |

---

## 7. DevOps, MLOps y LLMOps en la propuesta

La sesión 6 presenta los distintos "Ops" como **capas que se combinan**, no como opciones excluyentes. Esta propuesta toma de cada una lo que el problema necesita:

| Enfoque | ¿Se usa? | Qué toma la propuesta |
|---|---|---|
| **DevOps** | Sí, es la base | Git, CI/CD con GitHub Actions, infraestructura como código con Terraform, contenedores y monitoreo técnico (etapas 0, 7, 8 y 11) |
| **MLOps** | Sí, es el núcleo | Versionado de datos y modelos, validación, entrenamiento reproducible, registro, monitoreo de drift y re-entrenamiento continuo (etapas 1 a 6, 9 y 10) |
| **LLMOps** | Opcional, en la fase 3 | Módulo de extracción de síntomas desde texto libre, descrito abajo |
| **AIOps** | No por ahora | El volumen de telemetría es pequeño; las alertas por umbral y la detección automática de Application Insights bastan |
| **AgentOps** | No aplica | El sistema no actúa de forma autónoma: sugiere y el médico decide. Es una decisión de diseño |

**Módulo opcional de LLMOps: síntomas desde texto libre (fase 3).** Muchos médicos describen los síntomas en la nota clínica. Un LLM puede extraer de ella los términos HPO para que el médico no los seleccione uno por uno.

1. **Flujo:**
    1. La nota se **desidentifica** con Presidio.
    2. Un LLM extrae los síntomas como JSON. Puede ser Azure OpenAI en la región aprobada, sin uso de los datos para entrenamiento, o un modelo abierto servido con vLLM en un servidor de la IPS (S-14).
    3. La salida se **valida contra el esquema**: solo se aceptan IDs HPO que existen.
    4. **El médico confirma** los síntomas extraídos antes de predecir.
    5. Los síntomas confirmados entran al mismo pipeline de predicción.
2. **Prácticas de LLMOps** (sesión 6):
    * **Prompts versionados** en Git y registrados en MLflow junto con el modelo usado.
    * **Conjunto de evaluación:** 300 notas anotadas por médicos. Se mide precisión, *recall* y F1 de los términos HPO extraídos. BLEU y ROUGE no aplican, porque es una tarea de extracción y no de generación libre.
    * **Pruebas de regresión** en la CI cada vez que cambia el prompt o el modelo.
    * ***Guardrails*:**
        * esquema JSON obligatorio;
        * rechazo de términos inexistentes, que suelen ser alucinaciones;
        * protección contra instrucciones incrustadas en la nota (*prompt injection*).
    * **Monitoreo** de costo por consulta, latencia, tasa de salidas inválidas y tasa de corrección del médico.
3. **Restricción:** no está disponible en el **modo local**, porque un LLM requiere GPU o conexión. Ese modo sigue con la entrada estructurada.

---

## 8. Roles y responsabilidades

R = responsable (lo hace), A = aprueba, C = consultado, I = informado.

| Etapa | Data engineer | Data scientist | MLOps engineer | Desarrollador | Médicos / comité clínico | Seguridad y legal |
|---|---|---|---|---|---|---|
| 0. Código y colaboración | R | R | A | R | I | C |
| 1. Ingesta | R | I | C | C | I | A |
| 2. Validación de datos | R | C | C | I | A (rangos clínicos) | I |
| 3. Preparación y features | R | R | C | I | C | I |
| 4. Entrenamiento | C | R | C | I | C | I |
| 5. Evaluación | I | R | C | I | A | I |
| 6. Registro | I | R | A | I | A | I |
| 7. CI/CD | I | C | R | C | I | C |
| 8. Despliegue | I | I | R | R | C | A |
| 9. Monitoreo | C | R | R | C | I | I |
| 10. Re-entrenamiento | C | R | R | I | A | I |
| 11. Gobierno | C | C | R | I | C | A |

---

## 9. Hoja de ruta por fases

Los niveles de madurez son los de la guía de Google Cloud citada en la sesión 1. Nivel 0: proceso manual. Nivel 1: entrenamiento continuo con el pipeline automatizado. Nivel 2: CI/CD del propio pipeline.

| Fase | Meses | Entregables | Madurez |
|---|---|---|---|
| **0 · Fundaciones** | 1 | Repositorio, Terraform, CI/CD (parte de la unidad 2), contratos de datos, datos sintéticos y **validación de las suposiciones críticas** (S-01, S-02, S-06, S-08, S-11) | Nivel 0 con CI/CD |
| **1 · MVP de enfermedades comunes** | 2–4 | Ingesta de 2 IPS, ruta A y modelo de estado, modos A y B en *staging*, monitoreo de las capas 1 a 3 y validación retrospectiva | Nivel 0 → 1 |
| **2 · Huérfanas y piloto** | 5–8 | Ruta B (B1 y B2), modo silencioso en 2 IPS, piloto supervisado, retroalimentación con Label Studio, monitoreo completo y re-entrenamiento con aprobación | Nivel 1 |
| **3 · Escala** | 9–12 | Más IPS y modo C, aprendizaje federado, tamizaje *batch*, módulo opcional de LLM y disparadores automáticos de re-entrenamiento | Nivel 1 → 2 |

---

## 10. Riesgos y mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Pocas IPS comparten datos (S-01) | Media | Alto | Convenios tempranos, aprendizaje federado y apoyo en el conocimiento de Orphanet/HPO |
| Etiquetas escasas o muy tardías (S-03, S-16) | Alta | Medio | Indicadores *proxy*, desacuerdo del médico y *active learning* |
| Baja adopción por parte de los médicos | Media | Alto | Integración en el flujo de la consulta, explicaciones y piloto con médicos líderes |
| Sesgo contra un subgrupo | Media | Alto | Equidad en la evaluación y en el monitoreo; comité; *kill switch* |
| Fuga de datos de salud | Baja | Muy alto | Seudonimización en el origen, mínimo privilegio, cifrado, auditoría e imagen privada |
| Drift por epidemias o estacionalidad (S-12) | Alta | Medio | Monitoreo por sede y temporada; re-entrenamiento por disparador |
| PCs locales desactualizados | Media | Medio | Canal `estable`, aviso en la interfaz y versión mínima soportada |
| Dependencia de un proveedor de nube | Baja | Medio | Contenedores, Terraform y herramientas de código abierto (sección 6) |
| Exigencia de registro ante el INVIMA (S-10) | Media | Alto | Posicionamiento como apoyo, asesoría temprana y documentación desde la fase 0 |

---

## 11. Relación con las entregas anteriores

| Entrega | Qué aporta a esta propuesta |
|---|---|
| Semana 1: propuesta original (v1.0.0) | La base del diseño que aquí se reestructura ([`propuesta-original/`](propuesta-original/pipeline_mlops.md)) |
| Unidad 1, parte 2: imagen de Docker | El prototipo del servicio (Flask, Swagger, *health check*, pruebas, usuario no root), que es la semilla de la etapa 8 |
| Unidad 2: repositorio con CI/CD | GitHub flow con `main` protegida, GitHub Actions con comentarios en el PR, pruebas y publicación de la imagen (etapas 0 y 7); la categoría ENFERMEDAD TERMINAL y el reporte de estadísticas a partir del registro de predicciones (etapas 8 y 9) |
| Sesión 5: monitoreo de modelos | Las capas de monitoreo, los tipos de drift y sus pruebas estadísticas, y las lecciones sobre proveedores externos (etapa 9) |
| Sesión 6: LLMOps y comparación de Ops | La sección 7 y el módulo opcional de LLMOps |
| Repositorio de ejemplo del curso (`avila196/mlops-sample`) | Airflow con Docker Compose para la orquestación, y la evaluación explícita de Spark |

---

## 12. Estructura del repositorio

```text
.
├── README.md                      # Esta propuesta (v2.0.0)
├── CHANGELOG.md                   # Cambios entre la v1.0.0 y la v2.0.0
├── diagramas/
│   ├── pipeline-v2.svg            # Diagrama general (vectorial)
│   └── pipeline-v2.png            # Diagrama general (imagen)
└── propuesta-original/            # Propuesta de la semana 1, sin cambios
    ├── pipeline_mlops.md
    ├── diagrama_pipeline.svg
    └── diagrama_pipeline.png
```

---

## 13. Control de cambios

El detalle de cada cambio está en el **[CHANGELOG](CHANGELOG.md)**, con el motivo y la sección afectada. En resumen:

| Aspecto | v1.0.0 (semana 1) | v2.0.0 (esta propuesta) |
|---|---|---|
| Suposiciones | Implícitas | 16 explícitas, con implicación y plan B |
| Tecnologías | Lista de opciones por etapa | Una elegida por necesidad, justificada, con alternativas descartadas |
| Uso por el médico | Servicio en línea u *on-premise* | Tres modos con la misma imagen, incluido el PC del médico sin conexión |
| Ruta de huérfanas | Lista de técnicas posibles | Diseño concreto: B1 (similitud HPO), B2 (detector agrupado) y B3 (ajuste supervisado) |
| CI/CD | Pasos generales | Cuatro workflows concretos, basados en la unidad 2 |
| Monitoreo | Tabla de qué monitorear | Siete capas con pruebas, umbrales, alertas, *runbooks* y monitoreo sin conexión |
| Complejidad | *Feature store*, Kubernetes y LLM sin decidir | Simplificado y justificado; LLM como módulo opcional con LLMOps |
| Diagrama | Etapas generales | Planos numerados, alineados con las secciones |

---

## Referencias

* Ávila, D. *Material de las sesiones del curso MLOps*: Introducción a MLOps; MLOps Engineer vs. otros roles; The MLOps Role; Docker Tutorial; Proyecto hands-on; ML model monitoring: from books to real applications; LLMOps & Ops comparison. Universidad Icesi.
* Ávila, D. *mlops-sample*. https://github.com/avila196/mlops-sample
* ml-ops.org. *MLOps Principles*. https://ml-ops.org/content/mlops-principles
* Google Cloud. *MLOps: Continuous delivery and automation pipelines in machine learning*. https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning
* Evidently AI. *Model monitoring for ML in production*. https://www.evidentlyai.com/ml-in-production/model-monitoring
* Orphanet / Orphadata. *Free access data from Orphanet*. https://www.orphadata.com
* Human Phenotype Ontology. https://hpo.jax.org
* HL7. *FHIR R4*. https://hl7.org/fhir/R4/
* Documentación de MLflow, Apache Airflow, DVC, Pandera, Evidently, Fairlearn, Flower, Trivy y Sigstore cosign.
* Lundberg, S. y Lee, S.-I. (2017). *A Unified Approach to Interpreting Model Predictions*. NeurIPS.
* Treveil, M. et al. (2020). *Introducing MLOps*. O'Reilly Media.
* Gift, N. y Deza, A. (2021). *Practical MLOps*. O'Reilly Media.
* Congreso de Colombia. Ley 1581 de 2012 (protección de datos personales), Ley 1392 de 2010 (enfermedades huérfanas) y Ley 2015 de 2020 (historia clínica electrónica interoperable).
