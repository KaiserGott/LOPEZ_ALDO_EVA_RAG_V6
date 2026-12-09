# Recuperación y generación RAG sobre normativa penal argentina

**Trabajo práctico de Procesamiento del Lenguaje Natural**  
Maestría en Inteligencia Artificial - Universidad de Palermo  
Línea 7: RAG y evaluación de recuperación

**Estudiante:** Aldo Sebastián López  
**Docente:** Hernán Ordiales

---

## 1. Problema y alcance

Se implementó un sistema de recuperación de normativa penal argentina que recibe una consulta en lenguaje natural y devuelve una lista ordenada de hasta cinco leyes relevantes. Para cada ley se conserva el pasaje que produjo el mayor puntaje y que permite justificar el resultado.

- **Entrada:** consulta formulada por una persona.
- **Unidad recuperada:** pasaje de una norma, compuesto por un artículo o por un fragmento de artículo.
- **Unidad evaluada:** ley nacional.
- **Salida:** Top-5 de leyes con puntaje agregado y pasaje de respaldo.
- **Criterio de éxito:** las leyes anotadas como relevantes deben aparecer y ubicarse cerca del primer puesto.

La evaluación de recuperación compara BM25 y búsqueda densa. Como extensión de la versión 6, se agrega una etapa independiente de generación de respuestas a partir del Top-5 denso, con citas a pasajes fuente y evaluación de fidelidad y relevancia mediante RAGAS. Las respuestas son informativas y no constituyen asesoramiento legal.

## 2. Corpus

El corpus contiene **50 leyes nacionales**, obtenidas de Argentina.gob.ar/Normativa. Incluye normas penales sustantivas y procesales, normas de ejecución penal y normativa complementaria vinculada con corrupción, lavado de activos, ciberdelitos, trata, armas y seguridad vial.

**Criterio de selección:** se incluyeron normas nacionales oficiales que regulan directamente delitos o sus sanciones, el proceso penal o la ejecución de penas; también normas complementarias cuando modifican esos regímenes o regulan un área con relevancia penal directa (por ejemplo, drogas, armas, trata, lavado, ciberdelitos, tránsito y corrupción). Se excluyeron normas de otras ramas sin una relación penal directa. La subárea y la fuente oficial de cada ley se registran en `data/corpus_manifest.csv`.

| Indicador | Valor |
|---|---:|
| Normas | 50 |
| Pasajes indexados | 2.058 |
| Mediana de pasajes por ley | 9 |
| Mayor cantidad de pasajes | Ley 27.063: 487 |
| Segunda mayor cantidad | Código Penal (Ley 11.179): 410 |
| Tercera mayor cantidad | Ley 24.660: 246 |

El contenido se guardó en HTML en `data/raw/` y se segmentó por artículo. Los artículos de más de 220 palabras se dividieron en fragmentos. Las 50 entradas del manifiesto registran URL oficial, nombre local, versión utilizada y fecha de descarga.

Se distinguieron textos originales y actualizados. Esto permite reproducir la fuente usada, pero no garantiza que dos presentaciones normativas sean idénticas. Una parte del corpus corresponde a texto actualizado y el resto a texto original, según consta en `data/corpus_manifest.csv`.

El control de calidad detectó una excepción de segmentación: la Ley 23.737 aporta 26 fragmentos, pero todos quedaron con artículo `s/n` porque el formato de sus encabezados no fue detectado. El texto sigue indexado, aunque su trazabilidad a nivel de artículo es menor. No se modificó esa segmentación después de calcular los resultados; corregirla requeriría reconstruir el corpus y volver a ejecutar la evaluación de recuperación.

## 3. Método

### 3.1. Baseline léxico: BM25

BM25 indexa los pasajes después de:

- conversión a minúsculas;
- eliminación de tildes;
- eliminación de una lista de palabras frecuentes;
- tokenización alfanumérica.

Se utilizaron los parámetros habituales del modelo `BM25Okapi`: `k1 = 1.5` y `b = 0.75`.

### 3.2. Recuperación densa

Como alternativa se utilizaron embeddings del modelo `intfloat/multilingual-e5-base`. El texto indexado incorpora el número y nombre de ley, el artículo y el pasaje. Las consultas se prefijan con `query:` y los pasajes con `passage:`. El puntaje corresponde al coseno normalizado entre ambos vectores.

### 3.3. Agregación por ley

Ambos métodos puntúan pasajes y luego asignan a cada ley el puntaje de su mejor pasaje:

\[
score_{ley} = \max_{pasaje \in ley}(score_{pasaje})
\]

Las leyes se ordenan por ese valor máximo. Esta decisión hace que la evidencia conservada sea el pasaje más compatible con la consulta, pero introduce un sesgo favorable a normas extensas, que tienen más oportunidades de producir un pasaje con puntaje alto.

## 4. Protocolo de evaluación

Se anotaron manualmente 40 consultas: 20 para `dev` y 20 para `test`. Cada consulta fue clasificada como cotidiana, por número de ley, con múltiples leyes relevantes o sin cobertura.

| Split | Consultas | Con cobertura | Sin cobertura |
|---|---:|---:|---:|
| Dev | 20 | 16 | 4 |
| Test | 20 | 16 | 4 |
| Total | 40 | 32 | 8 |

Las ocho consultas sin cobertura corresponden a temas ajenos al corpus, como impuestos, jubilación, marcas, trabajo civil o licencias de conducir. Estas consultas no forman parte del cálculo de métricas.

Las etiquetas se definieron por ley antes de comparar los resultados finales. Las métricas utilizadas son:

- **Recall@5:** fracción de leyes relevantes recuperadas dentro del Top-5.
- **nDCG@5:** calidad del orden, con mayor peso para los aciertos tempranos.
- **MRR@5:** inverso de la posición de la primera ley relevante.

Las métricas se calcularon solamente sobre las 16 consultas cubiertas de cada split. No se promediaron las ocho consultas sin cobertura dentro de Recall, nDCG o MRR.

> **Actualización de la versión 6:** las métricas actuales de recuperación se obtuvieron con las **50 leyes y 2.058 pasajes** del corpus. El split `test` ya se había inspeccionado en una etapa exploratoria anterior, cuando el corpus tenía 35 leyes; por lo tanto, que ahora se evalúe con 50 leyes actualiza la cobertura del corpus, pero no elimina la exposición previa ni permite describirlo como una prueba ciega. Una evaluación ciega futura requiere consultas nuevas, anotadas y reservadas antes de cualquier ajuste.

## 5. Resultados

| Split | Método | Recall@5 | nDCG@5 | MRR@5 |
|---|---|---:|---:|---:|
| Dev | BM25 | 0.802 | 0.696 | 0.700 |
| Dev | Densa | **1.000** | **0.933** | **0.927** |
| Test | BM25 | 0.844 | 0.732 | 0.729 |
| Test | Densa | **0.984** | **0.917** | **0.917** |

El enfoque denso superó a BM25 en los tres indicadores en ambos splits. La mejora fue más marcada en nDCG y MRR, lo que indica que no solo recuperó más leyes relevantes, sino que las ubicó antes en el ranking.

La recuperación densa alcanzó todas las leyes relevantes en los 16 casos cubiertos de `dev` y falló solo en un resultado del Top-5 de `test`. BM25 recuperó, en promedio, el 80,2 % de las leyes relevantes en `dev` y el 84,4 % en `test`.

### 5.1. Casos favorables al enfoque denso

- En **q34** ("qué pasa si una persona deja de pagar alimentos"), BM25 obtuvo nDCG 0 y la densa 1. La versión léxica coincidió con otras normas, mientras que embeddings identificó semánticamente la Ley 13.944 sobre asistencia familiar.
- En **q31** ("impide ver a mi hijo"), ocurrió la misma ventaja semántica: BM25 no recuperó la Ley 24.270 y la densa la ubicó correctamente.
- En **q19**, sobre prescripción de delitos sexuales contra menores, el modelo denso llegó a nDCG 1 frente a 0.296 de BM25.
- En consultas de baja coincidencia exacta, como **q09** (grooming) y **q37** (huida tras choque con heridos), la recuperación densa también mostró mayor capacidad de generalización semántica.

### 5.2. Casos favorables a BM25

- En **q23** (prisión domiciliaria), BM25 obtuvo nDCG 0.877 frente a 0.571 de la densa.
- En **q38** (lavado de activos y responsabilidad empresarial), BM25 alcanzó 0.983 y la densa 0.832.
- En **q27** (derechos de la persona imputada), BM25 obtuvo 0.631 frente a 0.500 de la densa.

Estos casos muestran que el modelo denso no domina siempre. Las coincidencias léxicas, especialmente con números de artículos o nombres técnicos, pueden ser decisivas.

## 6. Análisis de errores

Se exportaron en `results/errores_para_comentar.csv` los casos con `Recall@5 < 1`.

1. **q01 - Asistencia alimentaria (`dev`, BM25; vocabulario/agrupación):** el top-1 fue la Ley 26.485 por una coincidencia literal con "cuota alimentaria", aunque la etiqueta relevante era la Ley 13.944. Pasajes de otras normas compitieron en el ranking agregado por ley.
2. **q09 - Grooming (`dev`, BM25; vocabulario):** se recuperó la Ley 11.179, pero no apareció la Ley 26.904 en el Top-5. La consulta cotidiana ("contactar" e "internet") difiere de la terminología normativa.
3. **q11 - Víctimas de trata (`dev`, BM25; agrupación/solapamiento):** se recuperó parte de las leyes relevantes, con Recall@5 0.5. Normas de protección temáticamente próximas desplazaron otra ley anotada como relevante.
4. **q19 - Prescripción de delitos sexuales contra menores (`dev`, BM25; composición de consulta):** el Recall@5 fue 0.333. La consulta combina prescripción y edad de la víctima; BM25 tuvo dificultades para representar esa relación semántica.
5. **q31 - Impedimento de contacto (`test`, BM25; vocabulario):** el Top-5 fue dominado por normas de ejecución penal y el Código Penal. La Ley 24.270 no apareció, pese a que la consulta describe su objeto con vocabulario cotidiano.
6. **q34 - Falta de pago de alimentos (`test`, BM25; vocabulario/agrupación):** coincidencias generales sobre alimentos llevaron a pasajes de otras normas y compitieron con la Ley 13.944 en la agregación por máximo.
7. **q37 - Abandono tras choque con heridos (`test`, BM25; vocabulario):** se obtuvo Recall@5 0.5 y el top-1 fue una norma sobre extinción de acción penal. "Choque" no coincide directamente con la formulación normativa vial.
8. **q38 - Lavado y responsabilidad empresarial (`test`, densa; solapamiento semántico/agrupación):** el Recall@5 fue 0.75. La densa recuperó cuatro de las cinco leyes relevantes, pero no distinguió una norma adicional entre textos jurídicamente próximos.

En estos ocho casos, los resultados sustentan explicaciones por vocabulario, composición semántica y competencia en la agregación por ley; no permiten atribuir un fallo concreto a la segmentación. La excepción de la Ley 23.737 se documenta por separado como limitación del corpus.

## 7. Consultas sin cobertura

Las consultas sin cobertura se separaron deliberadamente de las métricas. Los resultados muestran tanto falsos positivos potenciales como el riesgo de que el sistema dé una apariencia de certeza:

| Consulta | Top-1 BM25 | Top-1 densa |
|---|---|---|
| Reclamo por despido | Ley 27.063 | Ley 27.063 |
| Compra defectuosa | Ley 26.733 | Ley 27.063 |
| Saldo a favor de impuestos | Ley 11.179 | Ley 27.063 |
| Marca comercial | Ley 26.683 | Ley 25.506 |
| Jubilación | Ley 11.179 | Ley 27.375 |
| Devolución de impuesto | Ley 26.394 | Ley 27.063 |
| Registro de nacimiento | Ley 24.660 | Ley 27.375 |
| Licencia de conducir | Ley 11.179 | Ley 25.506 |

El recuperador por sí solo no tiene un mecanismo calibrado de abstención o detección de dominio fuera de cobertura. El Notebook 03 instruye al generador a abstenerse si el contexto no alcanza, pero esta conducta debe medirse y revisarse; no reemplaza un detector validado. Los puntajes tampoco son directamente comparables entre BM25 y el modelo denso.

## 8. Extensión v6: generación y evaluación con RAGAS

El notebook `03_ragas_eval.ipynb` usa el ranking denso del notebook 02 para construir un contexto con hasta cinco pasajes por consulta. Un modelo local genera una respuesta breve, debe abstenerse cuando la evidencia no alcanza y citar las fuentes con ley, artículo e identificador de pasaje. La evaluación RAGAS se limita a las 20 consultas del split `test`, incluidas sus cuatro consultas sin cobertura.

Se reportan **faithfulness** (si las afirmaciones de la respuesta están respaldadas por el contexto) y **answer relevancy** (si la respuesta atiende a la consulta). Estas métricas son complementarias y no sustituyen Recall@5, nDCG@5 o MRR@5: RAGAS evalúa las respuestas generadas, mientras que las métricas anteriores evalúan recuperación contra etiquetas manuales.

La ejecución usa Ollama local (`qwen2.5:7b-instruct` para generar y juzgar) y embeddings locales `intfloat/multilingual-e5-base`; no usa APIs pagas. En la repetición local de verificación, sobre las 20 consultas `test`, RAGAS produjo **faithfulness = 0.7506** y **answer relevancy = 0.2565**, sin valores faltantes. Se usó el mismo modelo para generación y evaluación, por lo que estos puntajes son una valoración automática exploratoria, no una evaluación independiente ni una verdad de referencia.

La inspección de `results/ragas_responses.csv` muestra que las cuatro consultas sin cobertura se responden con abstención. De las 16 consultas cubiertas, **4 tienen una cita que coincide exactamente con ley, artículo y pasaje recuperado**, mientras que 7 se responden con abstención pese a tener cobertura. Esto es consistente con el bajo promedio de relevancia, aunque no debe atribuirse únicamente a las consultas fuera de cobertura: RAGAS también puede puntuar como no relevante una respuesta no comprometida. La salida actual indica que la generación necesita mejorar antes de presentar el módulo como satisfactorio.

La configuración, el prompt, los modelos y los parámetros quedan registrados en `results/ragas_config.json`. El notebook crea una plantilla opcional de respuestas de referencia; no se calculan métricas dependientes de esas referencias hasta que hayan sido anotadas y revisadas.

## 9. Decisiones de diseño y limitaciones

### Sesgo por tamaño

La agregación por `max` favorece las leyes con mayor cantidad de pasajes. El Código Penal reúne 410 pasajes y la Ley 27.063 reúne 487. Ambas leyes tienen muchas más oportunidades de contener un pasaje coincidente. Esta limitación debe considerarse al interpretar rankings y errores.

### Calidad de la anotación

Las etiquetas fueron elaboradas manualmente y pueden admitir matices normativos. Las consultas múltiples siguen criterios binarios: una ley es relevante o no lo es, sin distinguir grado de relevancia.

### Fuente y vigencia

Se utilizaron textos oficiales disponibles en Argentina.gob.ar al momento de descarga. Algunos fueron originales y otros actualizados. El corpus no fue auditado por un profesional del derecho y no constituye una base actualizada con validez legal.

### Dificultades encontradas

La principal dificultad fue construir el manifiesto del corpus. Durante los últimos días de trabajo, los servidores de Infoleg presentaron interrupciones, por lo que fue necesario buscar una fuente alternativa y adaptar el proceso de descarga y validación a Argentina.gob.ar/Normativa. Las URLs, versiones fuente y fechas de descarga de los documentos utilizados quedaron registradas en el manifiesto.

La integración de RAGAS y Ollama también fue un desafío, ya que no tenía experiencia previa con estas herramientas. La asistencia de IA fue importante para configurar Ollama localmente, conectar el modelo al flujo de evaluación y resolver errores de integración. La configuración y los resultados se verificaron durante la ejecución; los puntajes bajos de relevancia y los problemas de citación se reportan como limitaciones, no se presentan como una validación exitosa de la generación.

### Alcance excluido

No se implementaron búsqueda híbrida con RRF ni reranking. RAGAS y la generación se agregan en la versión 6, pero su salida depende del modelo local y debe interpretarse junto con las respuestas, contextos y citas exportados. No se reportan métricas de corrección contra una respuesta de referencia hasta disponer de referencias verificadas manualmente.

### Trabajo futuro

Las mejoras pendientes, priorizadas a partir de los resultados obtenidos, son:

1. corregir la segmentación de la Ley 23.737, cuyos 26 pasajes quedaron identificados como `s/n`, reconstruir el corpus y volver a ejecutar la recuperación;
2. crear y reservar consultas nuevas para una evaluación ciega, ya que las consultas `test` actuales se inspeccionaron durante una etapa exploratoria con 35 leyes;
3. mejorar la generación del Notebook 03: en la repetición local, answer relevancy fue 0.257 y solo 4 de las 16 respuestas cubiertas tuvieron citas plenamente trazables;
4. reducir las abstenciones injustificadas en consultas cubiertas y reforzar la validación de que cada cita corresponda exactamente a ley, artículo y pasaje;
5. completar y revisar manualmente las respuestas de referencia antes de calcular métricas RAGAS que dependan de ellas;
6. comparar con un modelo juez distinto del generador para reducir el posible sesgo de autoevaluación;
7. revisar con criterio jurídico las anotaciones, los pasajes y las respuestas generadas;
8. evaluar alternativas de agregación por ley y, si se amplía el alcance, búsqueda híbrida, reranking y un detector de consultas fuera de cobertura calibrado sobre `dev`.

## 10. Reproducibilidad

- **Python:** 3.11.9
- **Modelo denso:** `intfloat/multilingual-e5-base`
- **Semilla:** 42
- **Top-K:** 5
- **Encabezado indexado:** habilitado
- **Pasajes:** 2.058
- **Leyes:** 50
- **Huella del corpus:** `64b7e7365044`
- **APIs pagas:** no utilizadas; generación y juez RAGAS configurados para Ollama local

La configuración de recuperación queda registrada en `results/config.json`; la configuración de RAGAS queda en `results/ragas_config.json`. Los archivos principales de salida son `metrics_summary.csv`, `results_per_query.csv`, `top5_evidence.csv` y `errores_para_comentar.csv`; el notebook 03 genera además `ragas_responses.csv`, `ragas_metrics.csv` y `ragas_summary.csv`.

## 11. Declaración de uso de herramientas de IA

Usé herramientas de IA como ayuda para depurar código (en particular la conexión con Ollama y RAGAS), revisar inconsistencias y afinar la redacción. La selección del corpus, los juicios de relevancia y el análisis de los resultados son propios. Las salidas y métricas se reportan aclarando sus alcances y limitaciones.
