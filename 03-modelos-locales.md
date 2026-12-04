# 4-5. Modelos de IA: selección local, comparativa y dirección

> Parte de la [Propuesta técnica de AI Studio](README.md).

## 4.1 Aviso sobre los datos

- No he encontrado **ningún benchmark fiable de escritura creativa en español para modelos pequeños**. Las guías que lo intentan se contradicen entre sí o evalúan en inglés ([ejemplo de contradicción](https://www.promptquorum.com/local-llms/best-local-llms-for-creative-writing), [comparativa general en español](https://www.siliconflow.com/articles/en/best-open-source-llm-for-spanish)).
- Por eso **no** cito puntuaciones de benchmark como criterio de decisión. La selección final se hará con un **banco de pruebas propio** (§4.6) sobre nuestras tareas reales en español.
- Las cifras de memoria son **aproximaciones** de cuantización Q4 (pesos), salvo cuando se indica una fuente. A la cifra hay que sumarle la caché KV del contexto (orientativamente 0,5-2 GB para contextos de 8-16 k tokens en modelos de este tamaño, a medir).
  - Regla práctica: **Q4_K_M ≈ 0,6 GB por cada mil millones de parámetros**.

## 4.2 Panorama actual (diciembre de 2026)

La familia Qwen ha avanzado bastante desde los modelos Qwen3 del enunciado:

| Familia | Tamaños relevantes | Licencia | Notas | Fuente |
|---|---|---|---|---|
| **Qwen3** (2025) | 1.7B, 4B, 8B, 14B, 30B-A3B | Apache 2.0 | Los del enunciado. Maduros, con muchas cuantizaciones disponibles. | Model cards de Qwen |
| **Qwen3.5 small** (marzo de 2026) | 0.8B, 2B, 4B, 9B | Apache 2.0 | **Multimodales nativos** (texto + imagen), 262 k de contexto. En 4 bits, el 9B ocupa ~6 GB, el 4B ~3 GB y el 2B menos de 2 GB. Según Artificial Analysis, el 4B y el 9B son los más capaces de su tamaño, aunque **alucinan mucho en preguntas de conocimiento** (80-82 %). | [Artificial Analysis](https://artificialanalysis.ai/articles/qwen3-5-small-models), [HF](https://huggingface.co/Qwen/Qwen3.5-0.8B) |
| **Qwen3.8-27B** (agosto de 2026) | 27B denso | Apache 2.0 | Ocupa ~16-17 GB cuantizado, así que **no cabe con holgura en 16 GB**. Las fuentes no coinciden sobre si sus pesos se publicaron. | [DataNorth](https://datanorth.ai/news/alibaba-releases-qwen3-8-27b), [OrcaRouter](https://www.orcarouter.ai/blog/qwen-3-8-27b-open-weights-leak) |
| **Qwen4-35B-A3B** (≈4 de diciembre de 2026) | 35B MoE, ~3B activos | Apache 2.0 (según fuentes secundarias) | **Recién publicado; sin verificar.** Candidato para la fase de escritura local con descarga parcial de expertos a RAM. | [cellcog](https://cellcog.ai/blog/qwen4-35b-a3b/), [trendingtopics](https://www.trendingtopics.eu/qwen4-35b-alibaba-open-weight-artificial-analysis-en/) |
| **Gemma 4** (Google, 2026) | E2B, E4B, 26B MoE (3,8B activos), 31B denso | Apache 2.0 | El 26B MoE ocuparía ~15-16 GB en Q4 (estimación por cálculo), por lo que necesita descarga parcial a RAM. | [Blog de Google](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/) |
| **Ministral 3** (Mistral, diciembre de 2025) | 3B, 8B, 14B (base / instruct / razonamiento) | Apache 2.0 | Lista el español entre sus idiomas y entiende imágenes. El 14B ocuparía ~8,5-9 GB en Q4 (estimación). | [Mistral](https://mistral.ai/news/mistral-3), [HF 14B](https://huggingface.co/mistralai/Ministral-3-14B-Instruct-2512) |
| **Qwen3-VL** (octubre de 2025) | 2B, 4B, 8B, 32B, 30B-A3B | Apache 2.0 | Especializado en visión. Alternativa para el control de calidad visual si Qwen3.5 no basta. | [HF 4B](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct) |
| **Phi** (Microsoft) | Phi-4-mini y otros | MIT | **No lo he verificado para 2026.** Históricamente ha estado más orientado al inglés y al razonamiento que a la redacción en español. No lo priorizo. | — |

## 4.3 Respuestas a las preguntas del enunciado

| Pregunta | Respuesta | Grado de certeza |
|---|---|---|
| ¿Qué modelos escriben mejor historias? | En local, los más grandes que quepan (Ministral 3 14B, Gemma 4 26B MoE o Qwen4-35B-A3B con descarga a RAM). **Mi recomendación es no confiar el guion final a un modelo local** y dejarlo en Dirección. | Media: no hay benchmark en español |
| ¿Cuáles destacan en razonamiento? | Qwen3.5-9B lidera su tamaño en el índice de Artificial Analysis. Los modos de razonamiento ("thinking") ayudan pero gastan tokens y tiempo. | Media (fuente única) |
| ¿Cuáles siguen bien instrucciones? | Con **salida estructurada forzada** (gramática o esquema JSON en el runtime), la diferencia entre modelos de 4-9 B se reduce mucho para tareas de formato. | Alta para el formato; el contenido hay que medirlo |
| ¿Cuáles generan mejor respuestas estructuradas? | Cualquiera, si el runtime restringe la salida a un esquema (Ollama y llama.cpp lo hacen). Con esta técnica la estructura queda garantizada, aunque el contenido puede seguir siendo erróneo. | Alta ([Ollama](https://docs.ollama.com/capabilities/structured-outputs)) |
| ¿Cuáles sirven para revisar contenido? | Las revisiones con checklist cerrada funcionan bien con 4-9 B. **Los modelos pequeños no son fiables como verificadores de datos** (alucinación elevada), así que esa tarea se escala. | Media-alta |
| ¿Cuáles van mejor en español? | Qwen, Gemma y Mistral declaran soporte para español. No hay datos comparativos fiables, así que **hay que medirlo**. | Baja: falta evidencia |
| ¿Qué cuantizaciones convienen? | Q4_K_M para ≥7-9 B; Q5_K_M o Q6_K para 2-4 B (más sensibles a la cuantización); Q8_0 para ≤2 B. | Práctica habitual; validar en el banco |
| ¿Cuánta memoria necesitan? | Ver la tabla de §4.4. | Aproximado |
| ¿Cuáles pueden ejecutarse a la vez? | Un modelo general de ~9 B + uno pequeño de 2 B caben juntos (~8-9 GB), pero **no** junto a un modelo de imagen grande. Ver [05](05-arquitectura.md), §10. | Cálculo |
| ¿Qué pueden hacer los modelos muy pequeños? | Clasificar, enrutar, extraer campos, corregir formato, resumir textos cortos, puntuar contra checklists simples y generar variantes de títulos. | Alta |

## 4.4 Selección recomendada (a confirmar en la Fase 0)

Uso **alias lógicos**. El código nunca nombra un modelo concreto, así que cambiarlo es un cambio de configuración.

| Alias | Uso | Candidato principal | Alternativas a medir | Memoria (aprox., Q4) |
|---|---|---|---|---|
| `local.general` | Storyboard, revisiones con checklist, prompts de imagen, resúmenes para Dirección, empaquetado | **Qwen3.5-9B** (texto + visión) | Qwen3-8B (preferencia inicial del enunciado), Ministral 3 8B, Gemma 4 E4B | ~6 GB + KV |
| `local.ligero` | Enrutado, clasificación, validación y reparación de formato, etiquetas | **Qwen3.5-2B** | Qwen3-1.7B, Qwen3.5-4B | ~1,5-2 GB |
| `local.vision` | QC de imágenes y fotogramas | **El mismo Qwen3.5-9B** (multimodal nativo) | Qwen3-VL-8B | ~6 GB + codificador de visión |
| `local.escritura` *(opcional)* | Borradores largos cuando la GPU está libre | Ministral 3 14B | Gemma 4 26B MoE / Qwen4-35B-A3B con descarga a RAM (requieren medición y posiblemente 64 GB) | ~9 GB / ~16-20 GB |
| `local.embeddings` | Búsqueda semántica en la biblioteca (Fase 3) | Un modelo de embeddings pequeño y multilingüe (por ejemplo, la familia Qwen3-Embedding; **licencia y tamaño por verificar**) | — | <1,5 GB |

**Por qué Qwen3.5-9B como modelo principal y no Qwen3-8B:** es más reciente, ocupa lo mismo, tiene la misma licencia Apache 2.0 y **entiende imágenes**, así que un solo modelo cargado cubre texto y control visual. Qwen3-8B se mantiene como alternativa probada. Si Qwen3.5 diera problemas de soporte en el runtime (por ejemplo, con la visión en Ollama, **que no he verificado**), se usaría Qwen3-8B + Qwen3-VL-8B.

## 4.5 ¿Un modelo por trabajador o un modelo con muchos perfiles?

**Un modelo con muchos perfiles**, salvo que el banco de pruebas demuestre lo contrario. Motivos:

1. **La VRAM es el recurso escaso.** Cambiar de modelo obliga a descargar unos GB y cargar otros. Son segundos, pero cuando se repite cientos de veces al día compite con la generación de imágenes.
2. **La especialización real se consigue con contexto**: instrucciones del rol, checklist, ejemplos, esquema de salida y la información precisa. Dos modelos de 8 B de familias distintas difieren menos entre sí que un buen perfil frente a uno malo.
3. **Mantenimiento.** Un solo modelo implica una sola cuantización que vigilar, un solo comportamiento que conocer y un único conjunto de prompts que afinar.

Solo se separan modelos cuando hay un motivo medible:

- Tareas triviales de alto volumen → `local.ligero`, por velocidad.
- Escritura creativa → Dirección (API), por calidad.
- Visión, si el modelo general no la cubre bien → `local.vision`.

## 4.6 Banco de pruebas de modelos (Fase 0)

Antes de fijar modelos se construye un pequeño banco de evaluación con **20-40 tareas reales en español**:

| Tarea | Cómo se puntúa |
|---|---|
| Desglosar un guion en planos (JSON) | Validación de esquema + comparación con una referencia hecha a mano |
| Revisar un guion con errores sembrados (miedo excesivo, dato falso, palabra inadecuada) | Proporción de errores detectados y de falsos positivos |
| Redactar prompts de imagen coherentes con la biblia | Revisión humana a ciegas (escala 1-5) |
| Resumir un informe para Dirección | Fidelidad (sin datos inventados) + longitud |
| Escribir un fragmento de cuento (solo para el alias de escritura) | Comparación a ciegas frente a la salida de Dirección |
| Describir defectos en imágenes con fallos sembrados (manos, texto, deriva de personaje) | Proporción de defectos detectados |

Para cada modelo y cuantización se medirán: **calidad, tokens/s, tiempo de carga, VRAM máxima y tasa de JSON válido**. Esto sustituye los benchmarks genéricos por evidencia propia. Es la única forma honesta de elegir para el español y para nuestras tareas.

## 4.7 Runtime de modelos locales

| Opción | Ventajas | Inconvenientes | Veredicto |
|---|---|---|---|
| **Ollama** (MIT) | Instalación trivial en Windows, API sencilla, carga y descarga con `keep_alive` (`0` descarga al momento; 5 min por defecto), salida restringida a **esquema JSON** y API compatible con OpenAI ([docs](https://docs.ollama.com/capabilities/structured-outputs), [API](https://cdn.jsdelivr.net/gh/ollama/ollama@0.9.0/docs/api.md)) | Menos control fino que llama.cpp (por ejemplo, en la descarga de expertos MoE) y versiones de modelo empaquetadas por terceros | **Elegido para las Fases 0-1** |
| **llama.cpp server + llama-swap** (MIT) | Control total de cuantización, descarga parcial a CPU, gramáticas. llama-swap gestiona grupos de modelos y libera VRAM tras un TTL de inactividad ([config](https://github.com/mostlygeek/llama-swap/wiki/Configuration)) | Más configuración; la propia comunidad describe los grupos de llama-swap como difíciles de entender | **Plan B** y opción para MoE grandes |
| vLLM / SGLang | Muy alto rendimiento por lotes | Pensados para Linux (en Windows requieren WSL2) y **reservan la VRAM por adelantado**, lo que choca con compartir la GPU con ComfyUI | Descartados |
| LM Studio | Interfaz cómoda | Aplicación propietaria; menos adecuada como servicio automatizado | Descartado como base |

**Decisión:** todo el acceso a LLM pasa por una **pasarela propia** (`llm_gateway`) con interfaz común (`generar(rol, entrada, esquema)`). Así se puede pasar de Ollama a llama.cpp, o de local a API, **sin tocar los roles**.

## 4.8 IA de Dirección

Precios oficiales de Anthropic (caché de la documentación del 3 de noviembre de 2026), por millón de tokens:

| Modelo | Entrada | Salida | Uso propuesto |
|---|---|---|---|
| Claude Sonnet 5.5 (`claude-sonnet-5-5`) | 2,00 $ | 10,00 $ | **Dirección por defecto**: guiones, decisiones y revisiones |
| Claude Opus 5.5 (`claude-opus-5-5`) | 4,00 $ | 20,00 $ | Decisiones estratégicas puntuales (biblia de serie, plan mensual), cuando la calidad importa más que el coste |
| Claude Haiku 5.5 (`claude-haiku-5-5`) | 0,10 $ | 0,50 $ | Ver la nota siguiente |

Otras palancas de ahorro documentadas: **caché de prompts** (las lecturas de caché cuestan una fracción de la entrada, por ejemplo 0,10 $/M en Sonnet 5.5), útil porque la biblia de la serie se repite en cada llamada, y **API Batch con un 50 % de descuento** para tareas no urgentes, como el informe semanal.

**Nota crítica sobre Haiku 5.5.** A 0,10 $ / 0,50 $ por millón de tokens, el coste de API de un modelo pequeño es del mismo orden que la electricidad de la GPU local, y **no ocupa la GPU**. La GPU es el cuello de botella para imagen, voz y vídeo. Respeto la preferencia por los modelos locales (privacidad, independencia, aprendizaje), pero la pasarela permitirá enrutar cualquier rol de texto a la API si las mediciones de la Fase 1 muestran que la GPU está saturada. **La decisión será tuya y se tomará con datos.**

Alternativas a Anthropic (OpenAI, Google y otras): la pasarela es agnóstica, pero **no he verificado sus precios actuales**. Si quieres compararlas, hay que hacerlo antes de la Fase 1.
