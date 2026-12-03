# Propuesta de pipeline de MLOps

## Predicción de enfermedades comunes y huérfanas a partir de los síntomas del paciente

* **Curso:** MLOps · Maestría en Inteligencia Artificial Aplicada · Universidad Icesi
* **Entregable:** Parte 1 · Descripción del pipeline de MLOps
* **Estudiantes:** Edgar Mauricio Sanchez Duran y Juan Camilo Cortes Jaramillo

**Contenido:**

1. Resumen de la propuesta
2. Diagrama general
3. Etapa 1: Diseño (requisitos, tipos de datos, restricciones, arquitectura)
4. Etapa 2: Desarrollo (fuentes, validación de datos, modelos, pruebas, registro)
5. Etapa 3: Producción (despliegue, monitoreo, re-entrenamiento, gobierno)
6. Roles involucrados
7. Tecnologías de referencia

---

## 1. Resumen de la propuesta

Se propone un sistema de **apoyo a la decisión clínica**. A partir de los síntomas y los datos clínicos de un paciente, estima si es posible que sufra una enfermedad, ya sea común o huérfana, y clasifica su estado (*no enfermo, leve, aguda, crónica*). **El sistema sugiere y el médico decide** (*human-in-the-loop*).

La propuesta sigue el ciclo de vida de MLOps visto en el curso (**diseño → desarrollo → producción**, con monitoreo y retroalimentación continuos). Lo adapta al reto central del problema: hay enfermedades con muchos datos y enfermedades con muy pocos. Por eso el pipeline comparte la **capa de datos, el despliegue y el monitoreo**, pero tiene **dos rutas de modelado**:

* **Ruta A, enfermedades comunes:** modelos supervisados clásicos, porque hay abundantes casos etiquetados.
* **Ruta B, enfermedades huérfanas:** técnicas para pocos datos, como *transfer learning*, *few-shot*, conocimiento experto, datos sintéticos y aprendizaje federado.

Los principios transversales son automatización, versionamiento (datos, código y modelo), trazabilidad, reproducibilidad, monitoreo continuo y responsabilidad ética en IA.

## 2. Diagrama general

![Diagrama general del pipeline de MLOps](diagrama_pipeline.svg)

*Figura 1. Pipeline end-to-end. Las líneas punteadas son los ciclos de mejora continua: en morado, la retroalimentación del médico (nuevos datos etiquetados); en rojo, los disparadores de re-entrenamiento que vienen del monitoreo.*

---

## 3. Etapa 1: Diseño

### 3.1 Problema y requisitos

| Aspecto | Definición |
|---|---|
| **Usuario** | Médico general o especialista, durante la consulta. |
| **Entrada** | Síntomas (presencia, intensidad y duración), signos vitales, laboratorios, edad, sexo y antecedentes. |
| **Salida** | Probabilidad por enfermedad, estado del paciente (no enfermo / leve / aguda / crónica), factores que explican la predicción y nivel de confianza. Si la confianza es baja o hay sospecha de enfermedad huérfana, el sistema recomienda remitir al especialista. |
| **KPIs** | Sensibilidad mínima acordada con el equipo clínico (p. ej. ≥ 90 % en enfermedades graves), latencia < 1 s por consulta, disponibilidad ≥ 99 % y trazabilidad del 100 % de las predicciones. |

### 3.2 Tipos de datos

| Tipo | Ejemplos | Tratamiento |
|---|---|---|
| Numéricos | Temperatura, frecuencia cardiaca, saturación de O₂, laboratorios | Validación de rangos fisiológicos, imputación y escalado |
| Categóricos / binarios | Presencia de síntomas, sexo, antecedentes | Codificación y mapeo a vocabularios estándar (CIE-10, SNOMED CT, HPO) |
| Ordinales | Intensidad del dolor (0–10), escalas de severidad | Se conserva el orden |
| Texto libre | Motivo de consulta, notas de evolución | Extracción de síntomas con NLP (posible apoyo de un LLM bajo prácticas de LLMOps) |
| Temporales | Duración de los síntomas, evolución de los signos vitales | Ventanas y agregados (p. ej. días con síntomas) |
| Etiquetas | Diagnóstico confirmado (CIE-10 / código ORPHA) | Revisadas por especialistas; llegan **con retraso** |

### 3.3 Restricciones y limitaciones

| Restricción | Implicación en el pipeline |
|---|---|
| **Datos de salud sensibles** (Ley 1581 de 2012 de habeas data y reserva de la historia clínica) | Anonimización o seudonimización desde la ingesta, cifrado y control de acceso. Despliegue *on-premise* o en nube privada cuando los datos no pueden salir de la institución. |
| **Escasez de datos en enfermedades huérfanas** (a veces decenas de casos; desbalance extremo) | Ruta B de modelado, métricas robustas al desbalance (no *accuracy*) y aprendizaje federado entre hospitales para sumar casos sin mover datos. |
| **Etiquetado costoso y tardío** (requiere especialistas) | *Active learning* para priorizar qué casos revisar; monitoreo con métricas *proxy* mientras llega la etiqueta. |
| **Fuentes heterogéneas** (distintas IPS, formatos y equipos) | Estándares HL7/FHIR, contratos de datos y validación de esquema; drift monitoreado por sede. |
| **Explicabilidad y confianza clínica** | Modelos interpretables o explicaciones SHAP por predicción; *model cards*. |
| **Sesgo** (sexo, edad, región) | Evaluación de equidad por subgrupo antes de desplegar y durante la operación. |
| **Regulación de software médico** | Herramienta de **apoyo**, no de diagnóstico autónomo; registro de auditoría de cada predicción. |
| **Infraestructura variable** en consultorios y hospitales | Servicio liviano en contenedor Docker, ejecutable en un servidor local o en la nube. |

### 3.4 Arquitectura de la solución

1. **Capa de datos compartida:** ingesta, validación, preparación y *feature store* comunes a ambas rutas.
2. **Dos rutas de modelado** (sección 4.3), entrenadas y versionadas de forma independiente.
3. **Capa de combinación en el servicio:** la ruta A entrega probabilidades para enfermedades comunes y la ruta B emite una alerta de *sospecha de enfermedad huérfana* con las enfermedades candidatas más parecidas. Si la incertidumbre es alta, se recomienda remitir.
4. **Servicio de predicción contenerizado** (API REST + interfaz web). **La Parte 2 de este entregable es un prototipo de este componente.**
5. **Monitoreo y retroalimentación** que cierran el ciclo hacia el re-entrenamiento.

---

## 4. Etapa 2: Desarrollo

### 4.1 Fuentes y manejo de los datos

* **Fuentes:**
    * Historias clínicas electrónicas de las IPS aliadas (vía HL7/FHIR).
    * Sistemas de laboratorio.
    * Registros de enfermedades huérfanas (p. ej. el registro nacional definido en la Ley 1392 de 2010 y bases como Orphanet).
    * Ontologías médicas como HPO, que relaciona fenotipos con enfermedades raras.
    * La retroalimentación de los médicos desde producción.
* **Manejo:**
    * Pipelines ETL orquestados y programados (p. ej. Airflow).
    * Una zona cruda y una zona curada.
    * Seudonimización antes de que los datos lleguen al entorno analítico.
    * Versionado de los datos para reproducir cualquier entrenamiento.
    * Catálogo y linaje de datos.

### 4.2 Validación y preparación de datos

* **Validación automática (contratos de datos):**
    * Esquema y tipos.
    * Rangos fisiológicos (p. ej. 20 ≤ FC ≤ 250).
    * Porcentaje de faltantes, duplicados por paciente y códigos válidos.
    * Si una regla crítica falla, **el pipeline se detiene y alerta**, y no se entrena con datos corruptos.
* **Preparación:**
    * Limpieza, imputación y codificación.
    * Normalización de síntomas a vocabulario estándar.
    * Ingeniería de variables (duración, número y combinaciones de síntomas).
    * **Partición estratificada por paciente** para evitar fuga de información, con un conjunto de prueba retenido y, si es posible, una sede externa para validación externa.
* **Feature store:** aplica la misma lógica de transformación en entrenamiento y en inferencia, lo que evita el *training-serving skew*.

### 4.3 Modelos de ML

| Aspecto | Ruta A · Enfermedades comunes | Ruta B · Enfermedades huérfanas |
|---|---|---|
| Datos | Miles de casos por enfermedad | Decenas de casos o menos |
| Formulación | Clasificación multiclase / multietiqueta + estado del paciente | Detección de sospecha (uno-contra-resto) y *ranking* de enfermedades candidatas |
| Modelos | Regresión logística (línea base interpretable), Random Forest, Gradient Boosting (XGBoost / LightGBM), redes neuronales tabulares | *Transfer learning* (pre-entrenar con enfermedades comunes o relacionadas y ajustar), *few-shot* / redes siamesas, similitud de fenotipos con HPO, modelos bayesianos con *priors* de expertos, reglas clínicas híbridas |
| Desbalance | Ponderación de clases y ajuste del umbral de decisión | Datos sintéticos (SMOTE o modelos generativos) validados por expertos, aprendizaje sensible al costo, **aprendizaje federado** entre hospitales |
| Salida | Probabilidad calibrada por enfermedad | Puntaje de sospecha + enfermedades candidatas + recomendación de remisión |

Cada corrida queda registrada en un sistema de *tracking* de experimentos (p. ej. MLflow), con sus parámetros, métricas, versión de los datos, *commit* del código y artefactos. Así cualquier modelo es reproducible.

### 4.4 Validación y pruebas

* **Estrategia de validación:**
    * Ruta A: validación cruzada *k-fold* estratificada.
    * Ruta B: validación cruzada anidada, *leave-one-out* o *bootstrap* con intervalos de confianza, porque con pocos datos la varianza es alta.
* **Métricas:**
    * **Sensibilidad (recall) como prioridad**, porque un falso negativo cuesta más que un falso positivo.
    * Especificidad, PR-AUC (más informativa que ROC-AUC con desbalance), F2 y *top-k accuracy* para el *ranking* de huérfanas.
    * **Calibración** (Brier score, curvas de confiabilidad).
* **Comparación con la línea base** (reglas clínicas actuales o el modelo vigente): un modelo solo avanza si la supera (*champion vs. challenger*).
* **Explicabilidad y equidad:** los médicos revisan las explicaciones SHAP para confirmar que tienen sentido clínico, y se comparan las métricas por sexo, edad y sede.
* **Pruebas de software (en CI):**
    * Unitarias de las transformaciones.
    * Pruebas de datos.
    * Pruebas del modelo: casos clínicos de referencia con resultado esperado y pruebas de invariancia.
    * Pruebas de integración de la API, y de carga y latencia.
* **Validación clínica:** primero un estudio retrospectivo y luego un piloto prospectivo supervisado por especialistas.

### 4.5 Registro y versionamiento

Los modelos aprobados pasan a un **registro de modelos** con estados *candidato → staging → producción → archivado*. Cada modelo tiene su *model card*: uso previsto, métricas, limitaciones y subgrupos evaluados. El **metadata store** guarda el linaje completo: qué datos, qué código y qué hiperparámetros produjeron cada versión. Para promover un modelo a producción se requiere **aprobación humana** del equipo clínico y del equipo de MLOps.

---

## 5. Etapa 3: Producción

### 5.1 Despliegue

* **CI/CD** (p. ej. GitHub Actions): cada cambio en el repositorio sigue estos pasos.
    1. Ejecuta las pruebas.
    2. Construye la imagen Docker.
    3. La publica en un registro de contenedores (Azure ACR / AWS ECR).
    4. La despliega en *staging*.
    5. Corre pruebas de humo.
    6. Con aprobación, la promueve a **producción**.
* **Ambientes separados:** desarrollo, *staging* y producción.
* **Tipos de despliegue:**
    * **As-a-service (en línea):** API REST + interfaz web integrada al flujo de la consulta, con respuesta en tiempo real. *Es el caso que se prototipa en la Parte 2.*
    * **Batch:** tamizaje periódico de la población de pacientes para detectar sospechas de enfermedades huérfanas aún no diagnosticadas.
    * **On-premise:** el mismo contenedor corre en el servidor de la institución cuando los datos no pueden salir.
* **Liberación segura:** si algo falla, hay *rollback* inmediato a la versión anterior del registro.
    1. *Shadow*: el modelo nuevo predice en paralelo sin mostrarse al médico.
    2. *Canary*: recibe un porcentaje pequeño del tráfico.
    3. Pasa al 100 %.
* **Escalamiento:** el servicio escala horizontalmente con réplicas detrás de un balanceador.

### 5.2 Monitoreo

**Sí se necesita monitoreo:** es un dominio de alto riesgo y los datos clínicos cambian con el tiempo.

| Qué se monitorea | Cómo | Acción |
|---|---|---|
| **Infraestructura y servicio** | Latencia, tasa de errores, disponibilidad, CPU y memoria | Alerta al equipo de MLOps; auto-escalamiento |
| **Calidad de los datos de entrada** | Esquema, faltantes, valores fuera de rango | Rechazar o marcar la solicitud y revisar la integración con la historia clínica |
| **Covariate shift:** cambia P(X) (p. ej. nueva sede con población mayor, nuevo equipo de laboratorio) | Estadísticos resumen, Kolmogorov-Smirnov (numéricas), χ² (categóricas), PSI, Jensen-Shannon, Wasserstein | Análisis de causa raíz; re-entrenar si el drift persiste |
| **Concept shift:** cambia P(Y\|X) (p. ej. nuevos criterios diagnósticos, epidemias, nuevas variantes) | Desempeño contra diagnósticos confirmados; tasa de desacuerdo del médico con la sugerencia | Re-entrenamiento o rediseño del modelo |
| **Distribución de las predicciones** | Proporción de cada estado y de alertas de enfermedades huérfanas | Detecta degradación **antes** de tener etiquetas |
| **Desempeño del modelo** | Sensibilidad, PR-AUC y calibración por ventana de tiempo | Si cae bajo el umbral: alerta y re-entrenamiento |
| **Sesgo y equidad** | Métricas por subgrupo (sexo, edad, sede) | Revisión por el comité clínico y ético |

Los resultados se ven en *dashboards* para los equipos técnico y clínico, con **alertas por umbrales** y análisis de causa raíz.

### 5.3 Re-entrenamiento y retroalimentación

* **Sí habrá datos nuevos de forma continua.** Cada consulta en la que el médico confirma o corrige el diagnóstico genera un ejemplo etiquetado. En las enfermedades huérfanas **cada caso confirmado es especialmente valioso**.
* **Disparadores del re-entrenamiento:**
    1. **Programado:** p. ej. mensual para la ruta A, o cuando se acumulan N casos nuevos para la ruta B.
    2. **Por drift** significativo y persistente.
    3. **Por caída del desempeño** bajo el umbral.
    4. **Por la incorporación de nuevas enfermedades** o nuevos criterios clínicos.
* El re-entrenamiento ejecuta **el mismo pipeline automatizado**, con las mismas validaciones. El modelo nuevo compite con el vigente (*champion vs. challenger*) y solo se promueve con aprobación; nunca reemplaza al actual de forma automática.
* **Active learning:** los casos en los que el modelo tiene más incertidumbre se priorizan para que los revisen los especialistas.

### 5.4 Gobierno

* Auditoría de cada predicción: versión del modelo, entrada seudonimizada, salida y fecha.
* Control de acceso por rol y políticas de retención de datos.
* Revisión periódica por un comité clínico y ético.

---

## 6. Roles involucrados

| Rol | Responsabilidad principal |
|---|---|
| Data Engineer | Ingesta, calidad de datos, *feature store* |
| Data Scientist | Exploración, modelado y validación de ambas rutas |
| ML / MLOps Engineer | Automatización del pipeline, CI/CD, despliegue, monitoreo y re-entrenamiento |
| Médicos especialistas | Etiquetado, validación clínica y retroalimentación |
| Desarrolladores | Integración con la historia clínica y la interfaz del médico |
| Seguridad / legal | Cumplimiento de privacidad y regulación |

## 7. Tecnologías de referencia (opcional)

| Etapa | Opciones |
|---|---|
| Orquestación de pipelines | Apache Airflow, Kubeflow Pipelines |
| Versionado de datos | DVC, lakeFS |
| Validación de datos | Great Expectations, Pandera |
| Feature store | Feast |
| Experimentos y registro de modelos | MLflow |
| Aprendizaje federado | Flower |
| Contenedores y CI/CD | Docker, GitHub Actions |
| Registro de imágenes y despliegue | Azure ACR / AWS ECR, Azure Web App, Kubernetes |
| Monitoreo | Evidently AI, Prometheus + Grafana |

## Referencias

* Ávila, D. *Material de las sesiones del curso MLOps*: Introducción a MLOps; MLOps Engineer vs. otros roles; Docker Tutorial; Hands-on project; ML model monitoring; LLMOps & Ops comparisons. Universidad Icesi.
* ml-ops.org. *MLOps Principles*. https://ml-ops.org/content/mlops-principles
* Google Cloud. *MLOps: Continuous delivery and automation pipelines in machine learning*.
* Evidently AI. *Model monitoring for ML in production*. https://www.evidentlyai.com/ml-in-production/model-monitoring
* Treveil, M. et al. (2020). *Introducing MLOps*. O'Reilly Media.
* Gift, N. y Deza, A. (2021). *Practical MLOps*. O'Reilly Media.
