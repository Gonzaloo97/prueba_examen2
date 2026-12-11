# FinBank · Detección de operaciones sospechosas

**Entrega del ensayo:** [PowerPoint editable con los dos diagramas](Diagramas_FinBank.pptx). La primera diapositiva muestra hechos y dimensiones; la segunda, el pipeline completo. El enunciado original está en este repositorio y no se modifica.

## 1. Problema de negocio y tres KPIs

FinBank necesita detectar antes las operaciones sospechosas, reducir pérdidas y evitar que el equipo revise alertas que no aportan valor. Las reglas estáticas generan ruido y no se adaptan bien a cambios de comportamiento. El sistema ordena el trabajo de los analistas; una anomalía por sí sola no bloquea ninguna operación.

| KPI | Cálculo | Para qué sirve |
|---|---|---|
| Pérdida neta por fraude por cada 1.000 € procesados | 1.000 × (importe confirmado perdido − importe recuperado) ÷ importe procesado en el mismo periodo. | Medir el beneficio real sin confundirlo con una caída de volumen. |
| Precisión de las alertas revisadas | Alertas revisadas confirmadas como fraude ÷ alertas revisadas con decisión final. Publicar también el porcentaje revisado. | Saber si las alertas ayudan al analista y detectar sesgo por casos sin revisar. |
| Latencia de alerta (p95) | Percentil 95 del tiempo entre la hora de la operación y la publicación de su alerta. | Ver si la detección llega a tiempo también en los casos más lentos. |

Un **falso positivo** consume tiempo del analista y puede crear fricción a un cliente legítimo. Un **falso negativo** deja sin detectar un fraude y puede generar pérdidas, reclamaciones y reproceso. Se ajusta el umbral según esos costes y el volumen de alertas que el equipo puede revisar, no según la exactitud global.

## 2. Procesamiento de datos

- **Flujo continuo:** operaciones del core y de tarjetas, accesos, señales de dispositivo y ubicación disponibles al operar. Se atienden en segundos porque la alerta pierde valor si llega tarde.
- **Lote diario:** CRM, resoluciones del histórico antifraude y perfiles históricos. Sirve para enriquecer el flujo, evaluar y reconstruir datos. No hace falta que el histórico se actualice con la misma latencia que una operación.
- **Enriquecimiento:** una vez validada, la operación se une por `cliente_id` pseudonimizado y `dispositivo_id` con el perfil vigente antes de su hora y con eventos recientes ya disponibles. Si falta contexto, se marca como incompleto. El sistema registra el motivo y aplica un modo degradado; no interpreta la ausencia de datos como ausencia de riesgo.
- **Duplicados y desorden:** usar `operacion_id` común, conciliando previamente referencias entre el core y tarjetas si describen la misma operación. Releer o reintentar no crea otra operación ni otra alerta. Las ventanas se basan en la hora del evento. Dentro de la tolerancia se actualiza el cálculo; fuera de ella se reprocesa en lote y se conserva la decisión original y su revisión como dos instantes distintos.

## 3. Modelo de datos y almacenamiento

| Tipo / tabla | Granularidad y claves | Qué contiene |
|---|---|---|
| Dimensión CLIENTE | Una versión de perfil por cliente pseudonimizado; `cliente_sk` y fechas de vigencia. | Segmento y atributos estrictamente necesarios para riesgo. |
| Dimensión DISPOSITIVO | Un dispositivo pseudonimizado por `dispositivo_sk`. | Tipo y fecha de primera observación. No se presupone que pertenezca a un único cliente. |
| Dimensión FECHA | Una fila por día; `fecha_sk`. | Calendario para agregar, comparar y auditar. El timestamp exacto queda en los hechos. |
| Hecho OPERACIÓN | Una fila por `operacion_id`; claves a cliente, dispositivo (desconocido si falta) y fecha. | Importe, moneda, canal, clase de operación y hora. |
| Hecho EVALUACIÓN | Una fila por evaluación de una operación; `evaluacion_id`, `operacion_id`. | Puntuación, reglas, versión del modelo y hora. Distingue cálculo original y reproceso. |
| Hecho ALERTA | Una fila por alerta; `alerta_id`, `evaluacion_id` y `caso_id` opcional. | Prioridad, hora de publicación, estado y resolución. |
| Hecho CASO | Una fila por `caso_id`; un caso puede agrupar varias alertas. | Dictamen, importes perdidos y recuperados, y fecha de cierre. Su relación con las alertas permite asignar las etiquetas confirmadas por operación. |

Las señales recientes tienen una retención corta, ajustada a su ventana y a la investigación. Raw se conserva el tiempo necesario para reprocesar y auditar; operaciones, evaluaciones, alertas y casos siguen el plazo de conservación aprobado por FinBank. Se guarda la vigencia del cliente y no se conserva información de tarjetas o identidad innecesaria en analítica. Cifrado, accesos por rol, registro de accesos y borrado programado.

## 4. Predicción y decisión

- **Objetivo:** probabilidad de que una operación acabe confirmada como fraudulenta. La etiqueta positiva procede del caso confirmado; la negativa requiere una resolución legítima o que termine una ventana de maduración acordada. Una alerta sin resolver no cuenta como negativa.
- **Variables:** importe normalizado, tipo, canal, hora, diferencia con el perfil histórico, actividad reciente y contexto de dispositivo/autenticación disponible al puntuar. Usar únicamente datos conocidos a la hora de la operación para evitar fuga de información.
- **Modelo inicial:** regresión logística con ponderación de clases y reglas de negocio sencillas. Es rápida e interpretable. Validar por fechas con PR-AUC y recall a una precisión y capacidad de revisión acordadas. Considerar un modelo más complejo solo si mejora frente a esta referencia. Si aún no hay etiquetas suficientes, arrancar con reglas versionadas y revisión humana.
- **Integración:** después del enriquecimiento se calculan score y motivos. Se guarda `operacion_id`, instante, variables disponibles, versiones de modelo/reglas y modo normal o degradado. El lote usa las resoluciones para reevaluar y propone una versión nueva; la versión en producción solo cambia tras validación y aprobación.
- **Acción:** riesgo bajo, registrar; riesgo alto, generar alerta priorizada con motivo e importe en riesgo. El analista revisa y decide de acuerdo con la política de FinBank. La puntuación nunca es por sí sola una orden de bloqueo.

## 5. Automatización y fiabilidad

| Control | Cómo se aplica |
|---|---|
| Continuidad | Cola persistente, consumidor continuo y posición de lectura guardada. Si el consumidor se para, retoma desde el punto confirmado. |
| Recuperación | Reintentos acotados para fallos temporales. Los registros inválidos pasan a cuarentena con motivo y vuelven a validación tras corregirse. Raw permite reconstruir un periodo. |
| Idempotencia | Clave estable de operación y de publicación. La confirmación de lectura se realiza tras persistir el resultado; si se reprocesa un mensaje no se duplica su efecto. |
| Monitorización | Medir retraso de cola, frescura por fuente, rechazados, latencia p95 y volumen de alertas. Una fuente atrasada se identifica explícitamente y genera un aviso técnico. |
| Seguridad y auditoría | Pseudonimización antes de persistir, cifrado, mínimo privilegio y trazabilidad por ID. No guardar secretos ni números completos de tarjeta. Auditar alertas, decisiones y versiones. |

## 6. Arquitectura y pipeline

**Ver la diapositiva 2 del [PowerPoint](Diagramas_FinBank.pptx)**. Las flechas continuas son de datos; las discontinuas indican recuperación, control o feedback.

1. **Fuentes.** El core y tarjetas aportan operaciones; autenticación, dispositivo y geolocalización aportan contexto. CRM e histórico de fraude se extraen a diario.
2. **Ingesta y mensajería.** Los adaptadores convierten cada fuente al contrato común; la cola persistente desacopla productores y procesamiento. El lote entra sin pasar por la cola de eventos.
3. **Bronze / Raw.** Guarda eventos y cortes originales ya minimizados, con origen, hora del evento y hora de recepción. Permite reconstrucción y auditoría.
4. **Calidad y Silver.** Validar esquema, claves y frescura. Los datos válidos se deduplican y se integran; los rechazados se registran en cuarentena para corregir y volver a validar.
5. **Gold y enriquecimiento.** El lote prepara perfiles, etiquetas y KPIs. El flujo continuo combina cada operación limpia con el perfil vigente y las ventanas recientes, sin esperar al lote siguiente.
6. **Evaluación, reglas y alertas.** El modelo y las reglas puntúan la operación; la lógica de decisión registra el resultado y genera una alerta cuando procede. Un panel muestra la cola y cada analista guarda su dictamen.
7. **Operación y feedback.** El orquestador controla dependencias, perfiles y reprocesos. La monitorización cubre frescura, retrasos y calidad. Las resoluciones vuelven a Gold para medir impacto y mejorar reglas y modelo.

## 7. Cómo demostrar el impacto

Establecer una línea base comparable por periodo y canal con los tres KPI del apartado 1. En un primer paso, ejecutar en **modo observación** sin modificar decisiones, registrar puntuaciones y esperar a que maduren las etiquetas. Después, pilotar con despliegue escalonado y comparar con un grupo equivalente que siga usando las reglas actuales; si hay cambios de volumen, composición o política, documentarlos antes de atribuir efectos.

- **Pérdidas:** unir casos confirmados y operaciones mediante las alertas, contar cada caso una vez y comparar pérdida neta por volumen.
- **Eficiencia:** usar la precisión de las alertas revisadas, complementar con alertas por analista y tiempo por alerta, y comprobar que la cobertura de revisión no cae.
- **Oportunidad y fricción:** medir latencia con las marcas de operación y alerta. Vigilar recall sobre casos confirmados maduros y efectos sobre clientes legítimos antes de ampliar el piloto.

**Alcance:** propuesta conceptual. No se han ejecutado operaciones, desplegado el sistema ni medido resultados reales.

**Versión del enunciado:** `fe17d59` (caso FinBank). Se revisaron las dos diapositivas renderizadas y se verificó que sus formas, conectores y texto son editables.
