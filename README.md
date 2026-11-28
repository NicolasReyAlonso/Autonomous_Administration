# Diseño de una sistema de administración publica basada en Gemma 4 y aprendizaje

## Puesta en marcha en una máquina nueva

Requisitos: Python 3.12 y git. En el PC, una GPU NVIDIA RTX con driver >= 580
(`nvidia-smi` debe mostrar `CUDA Version: 13.x`). El proyecto se usa en un Mac con
Apple Silicon y en un PC Linux con RTX; ver las notas de `requirements.txt` si el
driver es más antiguo o la gráfica es otra.

```bash
# 1. Código
git clone https://github.com/NicolasReyAlonso/Autonomous_Administration.git
cd Autonomous_Administration

# 2. Entorno (en Ubuntu, si falla: sudo apt install python3.12-venv)
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 3. Comprobar la GPU
python -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.cuda.get_device_name(0), torch.cuda.get_device_capability(0))"
```

### 4. Datos (no están en git)

Los PDF descargados, los fragmentos y los índices están en `.gitignore`. Dos opciones:

- **Copiarlos** desde otra máquina: descomprimir `normativa_datos.zip` en la raíz del
  proyecto (`unzip normativa_datos.zip`), que crea `data/raw`, `data/processed` y `data/index`.
- **Regenerarlos** (la descarga de la ULPGC tarda ~30 min porque su `robots.txt` pide
  10 s entre peticiones):

```bash
python scripts/descargar_normativa.py   # PDF de la ULPGC, la EII y la Ley 39/2015 (BOE) -> data/raw, data/manifests
python scripts/procesar_normativa.py    # texto y fragmentos      -> data/processed
python scripts/indexar_normativa.py     # BM25 + embeddings       -> data/index
```

### 5. Comprobar que todo funciona

```bash
python scripts/evaluar_busqueda.py --modelos Qwen/Qwen3-Embedding-0.6B
```

La fila `híbrido` debería dar un Acierto@5 de ~91 % (31 de las 34 preguntas de
`data/eval/preguntas.jsonl`; puede variar una pregunta según la máquina). Los modelos de
Hugging Face se descargan la primera vez (`~/.cache/huggingface`). Indexar con Qwen3 tarda
~25 min en el Mac (M2, 8 GB; con `--lote 8` para no agotar la memoria) y bastante menos en el PC.

### 6. Hacer preguntas (búsqueda + Gemma 4)

La respuesta la redacta Gemma 4 E4B servido por [LM Studio](https://lmstudio.ai):

1. En LM Studio, descargar `gemma-4-E4B-it` (en el PC, el GGUF `Q4_K_M`, ~5 GB: cabe en
   los 8 GB de la RTX 5060 junto con el modelo de embeddings; en el Mac, la versión MLX).
2. Arrancar el servidor: pestaña *Developer* → *Start Server* (o `lms server start`).
   El modelo se carga solo con la primera pregunta.

```bash
python scripts/preguntar.py "¿Cuántos créditos se pueden compensar en un grado de 240 créditos?"
python scripts/preguntar.py                 # modo interactivo
python scripts/preguntar.py --sin-pensar    # sin razonamiento previo: ~9 s por respuesta en vez de ~25 s
python scripts/preguntar.py --fecha 2027-01-15 "..."   # normativa aplicable en esa fecha
```

La búsqueda solo usa la normativa aplicable en una fecha: hoy, o la de `--fecha`. Para una
instancia, esa fecha es la de presentación. Cada documento puede tener `vigente_desde` y
`vigente_hasta` en `data/overrides.json`. Por ejemplo, en la EII una compensatoria pedida
del 2 al 16 de diciembre de 2026 se rige por el reglamento de 2018 (85 %) y una pedida desde
el 8 de enero de 2027 por el Reglamento 1/2026 (75 %).

Vale cualquier servidor con API compatible con OpenAI (`mlx_lm.server`, `llama-server`...):
se elige con `--url` y `--modelo` o con las variables `RAG_LLM_URL` y `RAG_LLM_MODELO`.

### 7. Evaluar las respuestas

```bash
python scripts/evaluar_respuestas.py                # las 31 preguntas, ~25 min
python scripts/evaluar_respuestas.py --sin-pensar   # sin razonamiento previo
```

Gemma 4 E4B responde todas las preguntas y después Gemma 4 12B (si está descargado en LM
Studio; si no, el propio E4B) hace de juez: compara cada respuesta con el texto de los
artículos correctos y la marca como correcta, parcial, incorrecta o sin respuesta. Respuestas,
razonamientos y veredictos quedan en `outputs/evaluaciones/` (`--resumen FICHERO` vuelve a
mostrar el resumen; `--rejuzgar FICHERO` repite solo el juicio).

### 8. Resolver instancias

Dada una instancia de `data/instancias/` (lo que presenta el interesado, su expediente y los
informes), busca la normativa aplicable en la fecha de presentación y Gemma 4 redacta la
resolución completa con el formato del Manual de normalización de la ULPGC (o el
requerimiento de subsanación, o la respuesta del profesorado), junto con la norma aplicable,
cada requisito comprobado, la decisión, el órgano y el recurso.

El prompt ocupa unas 13.000 fichas: **en LM Studio hay que cargar Gemma 4 E4B con un contexto
de 24576 o más** (al cargarlo: *Context Length*, y guardarlo con *Remember settings*; por
defecto carga con 8192 y la petición falla). Con 24576 ocupa ~5,3 GB en la RTX 5060.

```bash
python scripts/resolver_instancia.py data/instancias/compensatoria/comp-001.json
python scripts/resolver_instancia.py data/instancias/cambio_grupo/ --sin-pensar
python scripts/resolver_instancia.py comp-008.json --solo-busqueda   # qué normativa recibe, sin modelo
python scripts/evaluar_instancias.py                                 # las 21 instancias, ~20 min
python scripts/evaluar_instancias.py --tramite septima_convocatoria --sin-pensar
```

`evaluar_instancias.py` mide el acierto en la decisión (en total, por trámite, en matriz de
confusión y en los pares de variantes que solo cambian un dato), si marca el requisito
incumplido y el formato del documento; con `--juez MODELO`, un modelo compara además con el
gold la norma, la motivación, el órgano y el recurso. Los resultados quedan en
`outputs/instancias/`.

### 9. Entrenar el LoRA (Gemma 4 E4B, QLoRA)

Los 21 casos de `data/instancias/` son el conjunto de prueba; para entrenar se generan casos
sintéticos con las reglas de cada norma (paquete `generador/`) y se convierten en ejemplos con
el mismo prompt que usa el resolutor:

```bash
python scripts/generar_instancias.py          # 640 casos (semilla fija) -> data/sinteticas/instancias.jsonl
python scripts/preparar_entrenamiento.py      # búsqueda + prompt + gold -> entrenamiento.jsonl / validacion.jsonl
python scripts/entrenar_lora.py --prueba      # 2 pasos: memoria y tiempo
python scripts/entrenar_lora.py               # 1 época, 576 ejemplos: ~5 h en la RTX 5060
python scripts/evaluar_instancias.py --local google/gemma-4-E4B-it --adaptador outputs/adapters/resolver-e4b
python scripts/evaluar_instancias.py --sin-pensar                     # base para comparar (LM Studio, mismo prompt)
```

La comparación con el modelo base se hace en LM Studio con `--sin-pensar`: `--local` no fuerza el
esquema JSON y E4B sin adaptador escribe la resolución en texto libre, que no se puede evaluar.

Antes de entrenar hay que **descargar el modelo de LM Studio** (la GPU tiene que estar libre).
Cada ejemplo ocupa ~14.000 fichas (12.600 de prompt y 1.600 de respuesta); para que quepa en
8 GB, `rag/local.py` y `scripts/entrenar_lora.py`: cuantizan a 4 bits (NF4) y dejan en la RAM
los embeddings por capa (5,6 GB en E4B) y la tabla de embeddings / `lm_head` (1,25 GB; la
pérdida la recorre por bloques de vocabulario y solo sobre la respuesta); recalculan las
activaciones por capa, con las entradas de cada capa en la RAM durante el paso hacia delante
(`save_on_cpu`); procesan el MLP por trozos; y usan atención local por bloques en las capas de
ventana deslizante (misma pérdida, la mitad de tiempo). Con el ejemplo más largo (15.600
fichas) el pico es de 5,7 GB y cada ejemplo tarda ~36 s. **No** usar `save_on_cpu` también en
el paso hacia atrás: da gradientes NaN tras el primer paso del optimizador y, con ellos, el
error «illegal memory access». E2B (`--modelo google/gemma-4-E2B-it`) cabe con más holgura.

## Estructura

| Ruta | Qué es |
|---|---|
| `scripts/descargar_normativa.py` | Descarga la normativa de la ULPGC y la EII (respeta `robots.txt`) |
| `scripts/descargar_plantillas.py` | Descarga los formularios de instancia y el Manual de normalización (modelos de resolución) a `data/plantillas/` |
| `scripts/extraer_tramites.py` | Convierte las fichas de la sede impresas en PDF (`data/plantillas/tramites/`) en `data/plantillas/tramites.jsonl` |
| `scripts/procesar_normativa.py` | Extrae el texto de los PDF y lo divide por artículos |
| `scripts/indexar_normativa.py` | Construye los índices BM25 y de embeddings |
| `scripts/evaluar_busqueda.py` | Mide la búsqueda con el banco de preguntas |
| `scripts/preguntar.py` | Responde preguntas desde la terminal, citando los artículos |
| `scripts/evaluar_respuestas.py` | Mide las respuestas del RAG con el banco de preguntas (Gemma 12B de juez) |
| `rag/busqueda.py` | Buscador híbrido (`Buscador.cargar()` + `.buscar(pregunta)`) |
| `rag/responder.py` | RAG completo: busca los artículos y Gemma 4 redacta la respuesta con citas |
| `rag/resolver.py` | Resolución de instancias: búsqueda por documentos con la fecha de presentación + Gemma 4 redacta la resolución (JSON con el esquema del gold) |
| `scripts/resolver_instancia.py` | Resuelve una o varias instancias desde la terminal y compara con su gold |
| `scripts/evaluar_instancias.py` | Mide el resolutor con todas las instancias (decisión, pares, formato; juez opcional; `--local` con transformers) |
| `generador/` | Generador de instancias sintéticas con su gold, un módulo por trámite |
| `scripts/generar_instancias.py` | Genera y valida los casos sintéticos (`data/sinteticas/`, no va a git) |
| `scripts/preparar_entrenamiento.py` | Convierte los casos en ejemplos de entrenamiento con el prompt del resolutor |
| `scripts/entrenar_lora.py` | Entrena el adaptador LoRA (QLoRA 4 bits) en 8 GB |
| `rag/local.py` | Gemma 4 en local con transformers (4 bits, PLE en la CPU), con o sin adaptador |
| `data/manifests/` | Metadatos de cada documento descargado |
| `data/overrides.json` | Correcciones manuales de vigencia: normas derogadas que la web no marca y fechas desde/hasta las que se aplica cada una |
| `data/eval/preguntas.jsonl` | Banco de preguntas con su artículo correcto (y `fecha` si la respuesta depende de ella; si no, la del banco, 2026-11-27) |
| `data/instancias/` | Instancias ficticias con su resolución de referencia (formato en su `README.md`) |
| `data/plantillas/aportados/` | Ficheros que no se pueden descargar con el script (formulario en papel de la Instancia General) |
