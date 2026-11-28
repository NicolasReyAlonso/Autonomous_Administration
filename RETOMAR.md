# Retomar el trabajo: estado a 28-11-2026

Notas para seguir en el otro ordenador. Si usas Claude Code allí, empieza con «lee RETOMAR.md»:
las memorias de Claude se guardan en cada máquina y no viajan con git.

## 1. Lo primero al llegar

```bash
git pull
source .venv/bin/activate
```

1. **Normativa** (`data/raw`, `data/processed`, `data/index`; no está en git): ver el README, sección 4.
   Si ya estaba de antes, comprueba que no esté desfasada: los fragmentos deben llevar
   `vigente_desde`/`vigente_hasta`. Si no, vuelve a ejecutar `procesar_normativa.py`,
   `indexar_normativa.py` y `evaluar_busqueda.py` (híbrido ~91 %).
2. **Casos sintéticos** (no están en git; con la misma semilla salen idénticos):
   ```bash
   python scripts/generar_instancias.py       # 640 casos -> data/sinteticas/instancias.jsonl
   python scripts/preparar_entrenamiento.py   # 576 entrenamiento + 64 validación (necesita el buscador)
   ```
3. **Adaptador y resultados** (opcional): descomprime `traspaso_lora.zip` en la raíz
   (`unzip traspaso_lora.zip`). Contiene `outputs/adapters/resolver-e4b/` (el LoRA entrenado, sus
   registros y los de los intentos fallidos) y `outputs/instancias/` (las tres evaluaciones).

## 2. Qué se puede hacer en cada máquina

| Tarea | Mac (M2, 8 GB) | PC (RTX 5060, 8 GB) |
|---|---|---|
| Mejorar el generador (`generador/`), generar y preparar datos | sí | sí |
| Analizar resultados (`evaluar_instancias.py --resumen FICHERO`) | sí | sí |
| Evaluar con LM Studio (`--sin-pensar`, contexto ≥ 24576) | sin probar con 8 GB | sí, ~15 min |
| Entrenar el LoRA (`entrenar_lora.py`, bitsandbytes solo va con CUDA) | no | sí, ~5 h |
| Evaluar con el adaptador (`--local ... --adaptador`) | no | sí, ~40 min |
| Fusionar el adaptador y pasarlo a GGUF (~16 GB de RAM para E4B en bf16) | no | sí |

O sea: en el Mac se puede preparar la siguiente ronda de datos, y el entrenamiento y la
evaluación se hacen en el PC.

## 3. Dónde estamos

Hecho:
- RAG con vigencia por fecha.
- 21 instancias de prueba con su gold: compensatoria, fecha alternativa, séptima convocatoria y
  cambio de grupo.
- Resolutor y evaluador.
- Generador sintético (640 casos).
- LoRA de Gemma 4 E4B entrenado: 72 pasos, 5 h, pérdida de validación 0,074, sin pasos saltados.

Resultados en los 21 casos de prueba:

| | E4B razonando (LM Studio) | E4B sin razonar (LM Studio) | E4B + LoRA (local) |
|---|---|---|---|
| Decisión correcta | 11/21 (52 %) | 15/21 (71 %) | 15/21 (71 %) |
| Pares de variantes con las dos bien | 5/11 | 6/11 | 5/11 |
| Marca el requisito incumplido | 9/14 | 10/14 | 12/14 |
| Cierre formal correcto | 11/21 | 10/21 | 21/21 |
| Recursos correctos | 12/17 | 10/17 | 16/17 |
| Sin citas `[n]` en la resolución | 11/21 | 16/21 | 21/21 |
| Tiempo por caso | 45 s | 43 s | 117 s |

Ficheros: `outputs/instancias/20261127-2253_google_gemma-4-e4b_pensar.jsonl`,
`outputs/instancias/20261128-2247_google_gemma-4-e4b_sin-pensar.jsonl` y
`outputs/instancias/20261128-2203_google_gemma-4-E4B-it+resolver-e4b_sin-pensar.jsonl`.

**Conclusión.** La subida del 52 % al 71 % viene de quitar el razonamiento previo, no del LoRA. El
LoRA no mejora la decisión, pero sí el documento: formato del Manual casi siempre y JSON válido
sin forzar el esquema. Con 21 casos, uno o dos de diferencia es ruido.

## 4. Fallos que quedan (lo que hay que atacar)

| Caso | Gold → modelo | Qué pasa |
|---|---|---|
| comp-003 | subsanar → estimar | No comprueba la firma (`"firmada": false`). Falla también sin LoRA. |
| comp-004 | desestimar → estimar | Solo con LoRA. Notas 1,5, 1,2 y 4,1, y escribe «2 o más en las tres». |
| comp-008 | desestimar → estimar | ESM es no compensable en 2026; no distingue el régimen, y en 2018 ESM sale mucho como compensable. |
| sep-003 | desestimar → estimar | Escribe «solo computan 4» y aun así marca el requisito como cumplido. |
| fa-001 | estimar → desestimar | Los dos exámenes son de 9:00 a 12:00 y calcula «3 horas de diferencia». |
| fa-004 | estimar → desestimar | Pide como requisito el certificado de comparecencia, que solo se aporta después del examen. Solo hay 13 casos sintéticos `no_oficial`. |

Casi todo son errores al contar o comparar números sin razonar: el modelo copia bien los datos y
saca la conclusión equivocada.

## 5. Siguientes pasos (en este orden)

1. **Motivos con la cuenta explícita en el generador**: primero los valores, luego la
   comparación con el umbral y luego la conclusión. Por ejemplo, «1,5 < 2; 1,2 < 2; 4,1 ≥ 2: solo
   una convocatoria con 2 o más».
   - `generador/compensatoria.py:481` (`requisitos_fondo`: notas de 2 o más, media de 6,5 y de
     6,00, tres convocatorias, 3,00).
   - `generador/septima.py:144` y `:196`: cuenta de convocatorias. Arreglar de paso la concordancia
     «1 figuran».
   - `generador/fecha_alternativa.py:236` y `:262`: dar las dos franjas horarias y decir si se
     solapan o cuántas horas hay entre ellas.
2. **Más casos donde falla**:
   - valores cerca de los umbrales (notas de 1,8 a 2,2; medias de 6,4 a 6,6 y de 5,9 a 6,1);
   - más peso a `sin_firma` (`compensatoria.py:127`) y a `no_oficial`
     (`fecha_alternativa.py:73`);
   - pares de ESM en 2018 frente a 2026 con el mismo expediente.
3. **Más variedad de redacción** en `expone`, expediente e informes: convocatorias nombradas por
   curso, horarios en el informe y no en el `expone`, etc.
   **Ojo:** no copiar los 21 casos de prueba, o la evaluación deja de valer.
4. Opcional: en `rag/resolver.py`, que el código saque la decisión de los requisitos (si alguno
   tiene `cumple=false`, no se estima). Hoy solo arreglaría comp-004.
5. **Repetir la ronda en el PC**: regenerar, preparar, `python scripts/entrenar_lora.py` (5 h,
   con LM Studio sin modelo cargado) y evaluar:
   ```bash
   python scripts/evaluar_instancias.py --local google/gemma-4-E4B-it --adaptador outputs/adapters/resolver-e4b
   ```
   Para no pisar el adaptador actual, usa otra `--salida` en el entrenamiento y pásala como
   `--adaptador`. Hay que comparar con 15/21 en decisión y 20/21 en formato completo.
6. Opcional: fusionar el adaptador con el modelo base (`merge_and_unload` de PEFT sobre E4B en
   bf16, en la CPU del PC), convertirlo a GGUF y cargarlo en LM Studio (~45 s por caso en vez de
   117 s). Hay que comprobar que la conversión de llama.cpp admite el checkpoint de Gemma 4.

## 6. Supuestos jurídicos pendientes de confirmar

Son decisiones de interpretación del gold. Si alguno es distinto, cambian el caso y el generador.

- **comp-008:** se supone que la relación de no compensables de la Junta de Escuela de 13-07-26
  está publicada en el BOULPGC (art. 2.2 del Reglamento 1/2026). Si no lo está, se aplica el
  art. 2.3, todas son compensables y el caso se estima.
- **comp-007:** la asignatura de máster es inventada. Los calendarios de examen de los casos fa
  también son ficticios.
- **Requerimientos (comp-003, sep-002):** siguen el modelo del Manual (págs. 111-113). Los emite
  la Administración del Edificio y no llevan recursos.
- **Casos fa:** el desacuerdo se tramita como incidencia académica ante el Director (Acuerdo de
  25-10-2013).
- **Casos cg:** reutilizan la redacción de la resolución colectiva de 4-11-2024.
- **sep-001:** es una concesión discrecional, pero el generador estima toda petición motivada.
- **Fuera a propósito:** el cambio de grupo sin documentos (las Directrices dicen desestimar y el
  art. 68.1 de la Ley 39/2015 dice requerir) y la convocatoria especial (no está claro quién
  resuelve).

## 7. Trampas técnicas (para no repetir horas de depuración)

**LM Studio**
- El resolutor necesita E4B con contexto **≥ 24576**. Por defecto carga 8192 y la petición falla.
- En el PC, LM Studio es un flatpak (`flatpak run ai.lmstudio.lm-studio`) y el CLI `lms` falla
  («Invalid passkey»). La API REST sí funciona:
  ```bash
  curl -X POST localhost:1234/api/v1/models/load -H "Content-Type: application/json" \
    -d '{"model":"google/gemma-4-e4b","context_length":24576,"parallel":1,"flash_attention":true,"offload_kv_cache_to_gpu":true}'
  curl -X POST localhost:1234/api/v1/models/unload -H "Content-Type: application/json" -d '{"instance_id":"google/gemma-4-e4b"}'
  ```
- El juez Gemma 4 12B no carga en el PC (8 GB). Para juzgar, usa el Mac.

**Entrenamiento y evaluación local**
- Antes de entrenar o evaluar con `--local`, LM Studio tiene que estar sin modelo cargado.
- **Nunca** pongas `save_on_cpu` alrededor de `backward()`: da gradientes NaN, y con ellos el
  error «illegal memory access», tras el primer paso del optimizador. En el paso hacia delante sí
  se puede. El bucle salta los pasos con gradiente no finito y los anota en `pasos_saltados`.
- `--local` sin adaptador no fuerza el esquema JSON: E4B base escribe texto libre y sale error.
  Para comparar con el base, usa LM Studio `--sin-pensar`.

**Procesos en segundo plano**
- `pgrep -f "entrenar_lora.py ..."` encuentra también la propia orden que espera. Mejor esperar
  por el PID de python.
- `setsid nohup ... &` devuelve el PID de `setsid`, no el de python.
