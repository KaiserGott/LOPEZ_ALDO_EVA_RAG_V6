# Trabajo práctico: recuperación y generación RAG

**Procesamiento del Lenguaje Natural - Maestría en Inteligencia Artificial**  
Universidad de Palermo - Línea 7: RAG y evaluación de recuperación

## Objetivo

Comparar BM25 y recuperación densa sobre un corpus de normativa penal argentina, y agregar generación de respuestas evaluada con RAGAS. El sistema conserva los pasajes que respaldan cada resultado y cada respuesta.

## Resultado principal

| Split | Método | Recall@5 | nDCG@5 | MRR@5 |
|---|---|---:|---:|---:|
| Dev | BM25 | 0.802 | 0.696 | 0.700 |
| Dev | Densa | 1.000 | 0.933 | 0.927 |
| Test | BM25 | 0.844 | 0.732 | 0.729 |
| Test | Densa | 0.984 | 0.917 | 0.917 |

## Alcance

- 50 leyes oficiales descargadas de Argentina.gob.ar.
- 2.058 pasajes indexados.
- 40 consultas anotadas: 32 con cobertura y 8 fuera de cobertura.
- Relevancia binaria a nivel de ley.
- Evaluación de recuperación y evaluación RAGAS de fidelidad/relevancia son etapas separadas.
- Sin búsqueda híbrida ni reranking.

## Estructura
```
data/corpus_manifest.csv   50 leyes, URL oficial, versión fuente, fecha de descarga
data/queries.csv           40 consultas anotadas (20 dev, 20 test)
data/raw/                  HTML descargado de Argentina.gob.ar
data/processed/            passages.csv y embeddings en caché
01_corpus.ipynb            descarga, parseo y segmentación
02_retrieval_eval.ipynb    BM25, embeddings, agregación por ley, métricas, errores
03_ragas_eval.ipynb        generación local con citas y evaluación RAGAS
results/                   métricas de retrieval/RAGAS, evidencia, errores, respuestas y configuraciones
Informe_Aldo_López.md      informe académico completo
```

## Cómo reproducir
1. Usar Python 3.11.9 (versión validada). En Windows, crear y activar el entorno con `py -3.11 -m venv .venv` y `.venv\Scripts\Activate.ps1`; luego ejecutar `pip install -r requirements.txt`.
   Las dependencias se instalan desde la terminal; los notebooks no las instalan automáticamente.
2. Revisar `data/corpus_manifest.csv`: las 50 entradas apuntan a Argentina.gob.ar; `version_fuente` distingue texto `actualizado` u `original`.
3. Abrir la carpeta en VS Code, seleccionar el kernel Python 3.11 del entorno `.venv` y ejecutar `01_corpus.ipynb` completo. La extracción usa el contenido normativo de la página y, si detecta uno o dos artículos, los conserva en lugar de mezclarlos con el texto de navegación.
4. Ejecutar `02_retrieval_eval.ipynb` sobre las 40 consultas. El notebook valida que manifiesto y pasajes contengan las 50 leyes. La caché de embeddings se identifica por una huella del texto indexado, así que los cambios en el corpus generan embeddings nuevos. Las etiquetas por ley están en `leyes_relevantes`; el campo vacío identifica consultas intencionalmente fuera de cobertura.
5. Para RAGAS, instalar [Ollama](https://ollama.com/), descargar `qwen2.5:7b-instruct` con `ollama pull qwen2.5:7b-instruct` e iniciar el servicio. Ejecutar primero el notebook 02 y luego `03_ragas_eval.ipynb`. La evaluación usa el modelo E5 multilingüe local para embeddings y las consultas `test`, el Top-5 denso y los pasajes ya guardados; no envía consultas ni respuestas a servicios externos ni requiere una API key.
6. Interpretar las métricas de recuperación solo sobre consultas con leyes relevantes; revisar además resultados y puntajes de las consultas sin cobertura para detectar falsos positivos. `results/top5_evidence.csv` guarda una fila por consulta, método y posición (ley, puntaje agregado y pasaje fuente); `results/ragas_responses.csv`, `results/ragas_metrics.csv` y `results/ragas_config.json` guardan las respuestas, métricas y configuración usada.

Las consultas se separan por tipo y split para permitir análisis temático y comparación dev/test. Los resultados de recuperación actuales se calcularon sobre las 50 leyes. El split `test` fue examinado previamente durante la etapa exploratoria con 35 leyes; por eso volver a evaluarlo con 50 leyes no lo convierte en una prueba ciega. Para una evaluación final ciega, reservar y anotar consultas nuevas antes de ajustar método, segmentación o generación. Las referencias de respuesta para cualquier métrica que las requiera deben ser revisadas y completadas manualmente en la plantilla que genera el notebook 03.
No se usan APIs pagas. No incluir credenciales ni archivos `.env`.

El notebook reutiliza por defecto los HTML que ya existan en `data/raw/` y descarga los archivos faltantes. Cada descarga valida que el dominio sea Argentina.gob.ar, que el título corresponda al número de ley y que coincida con `version_fuente`. Cambiá `FORCE_DOWNLOAD = True` si querés volver a descargar y actualizar todos los documentos; no confundas el nombre local `archivo` con el enlace web `url`.
