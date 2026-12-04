# 6. Investigación tecnológica por área

> Parte de la [Propuesta técnica de AI Studio](README.md).
>
> Cada decisión sigue el mismo formato: **alternativas → elección → ventajas → inconvenientes → requisitos → coste**.
> Criterios por orden de prioridad (del enunciado): calidad, coste, ejecución local, automatización, estabilidad, mantenimiento y licencia comercial.
>
> ⚠️ **Licencias:** resumo lo que dicen las model cards y las fuentes consultadas. **No es asesoramiento legal.** Antes de monetizar, hay que leer el texto completo de cada licencia usada (tarea de la Fase 0, con un registro de licencias en el repositorio).

---

## 6.1 Orquestación de agentes

| Alternativa | Puntos fuertes | Puntos débiles para este proyecto |
|---|---|---|
| **LangGraph** (MIT) | Grafos con estado, puntos de control, pausas con intervención humana; muy usado en producción ([comparativa](https://www.langchain.com/resources/ai-agent-frameworks), fuente del propio fabricante) | Abstracción considerable; no sabe nada de la VRAM, que es nuestro problema central |
| **CrewAI** | Prototipado rápido de "equipos" de agentes | Modelo conversacional entre agentes, justo lo que el enunciado quiere evitar; una fuente lo considera más adecuado para experimentar que para producción ([uvik](https://uvik.net/?p=5378), opinión) |
| **Microsoft Agent Framework** (sucesor de AutoGen y Semantic Kernel) | Flujos en grafo, Python y .NET | Orientado al ecosistema Azure |
| **Pydantic AI** (MIT) | Salidas tipadas, validación y multiproveedor | Es una librería de llamadas a agentes, no un orquestador de flujos largos |
| Temporal / Prefect | Ejecución duradera de nivel industrial | Infraestructura pesada para una sola máquina |
| **Orquestador propio y pequeño** (Python + Pydantic + SQLite) | Encaja exactamente con el problema: flujos conocidos, una GPU compartida, presupuestos y aprobaciones humanas | Hay que escribirlo y mantenerlo (estimo que el núcleo es pequeño) |

**Elección: orquestador propio y ligero**, con modelos Pydantic para los contratos y SQLite para el estado.

- **Por qué:** nuestro flujo es mayoritariamente **conocido de antemano** (guion → revisión → storyboard → recursos → voz → montaje → QC). Es un *workflow con pasos inteligentes*, no un problema de agentes autónomos. Ningún framework de agentes gestiona la VRAM, que es la restricción dominante. Escribir la máquina de estados nos da control total sobre presupuestos, reintentos y bucles.
- **Inconvenientes:** se renuncia al ecosistema de LangGraph (visualizador, integraciones).
- **Mitigación:** los pasos se diseñan como funciones puras (entrada → salida validada). Si en la Fase 3 aparecieran subflujos realmente dinámicos, se podría envolver un paso concreto con LangGraph sin rehacer el sistema.
- **Requisitos:** Python 3.12+, Pydantic, SQLite.
- **Coste:** cero en licencias; tiempo de desarrollo.

## 6.2 Comunicación, tareas y colas

- **Alternativas:** Redis + Celery/RQ, RabbitMQ, Huey (sobre SQLite), o una **tabla de tareas en la base de datos** con "lease".
- **Elección: tabla de tareas en SQLite** con tres carriles de ejecución: `gpu` (un solo trabajador, porque hay una GPU), `cpu` (FFmpeg, alineación, comprobaciones) y `api` (llamadas a Dirección).
- **Ventajas:** sin servicios extra, transaccional junto al estado del proyecto, fácil de inspeccionar.
- **Inconvenientes:** no escala a varias máquinas; para eso habría que migrar a PostgreSQL, y el diseño lo permite.
- **Coste:** cero.
- **Detalle del protocolo:** en [05](05-arquitectura.md), §8.

## 6.3 Memoria, almacenamiento y persistencia

| Necesidad | Elección | Alternativas descartadas por ahora |
|---|---|---|
| Estado de proyectos, tareas, decisiones, costes | **SQLite** (modo WAL) → PostgreSQL si hiciera falta | PostgreSQL desde el día 1 (más operación sin beneficio inmediato) |
| Ficheros generados | **Almacén direccionado por contenido** (`sha256` como nombre) en NVMe, con metadatos en la BD | Almacenamiento de objetos S3/MinIO (innecesario en local) |
| Biblia de series, perfiles de rol, checklists, plantillas | **Archivos YAML/Markdown versionados con Git** | Guardarlos en la BD (se pierde el historial legible) |
| Búsqueda semántica en la biblioteca | **Fase 3:** `sqlite-vec` o LanceDB (embebidos, sin servidor) | Bases vectoriales con servidor (Qdrant, Milvus): sobredimensionadas |
| Copias de seguridad | Disco externo o nube con herramienta incremental (p. ej. restic) | — |

Detalle del sistema de memoria: [05](05-arquitectura.md), §9.

## 6.4 Ejecución de modelos locales e integración de modelos externos

Ver [03-modelos-locales.md](03-modelos-locales.md), §4.7 y §4.8.

- **Resumen:** Ollama detrás de una pasarela propia. Dirección con Claude Sonnet 5.5 mediante el SDK oficial de Anthropic.

## 6.5 Generación de imágenes

**Motor: ComfyUI** (licencia GPL-3.0 según mi conocimiento; **verificar**. Al usarse como servicio local, la GPL no afecta a las imágenes generadas).

- ComfyUI se controla por API HTTP: `/prompt` encola un flujo y `/history` devuelve el resultado ([ejemplo](https://www.runflow.io/blog/comfyui-api-developer-guide)). Según fuentes no oficiales, también tiene un endpoint `/free` para descargar modelos de memoria ([RunComfy](https://docs.runcomfy.com/serverless/instance-proxy-endpoints.md)); **hay que verificarlo** en la versión instalada.
- **Alternativas al motor:** Diffusers (librería Python; más código propio y menos soporte inmediato de modelos nuevos) o Forge/A1111 (orientados a la interfaz, con peor automatización).
- **Inconveniente conocido:** los "custom nodes" de la comunidad se rompen con las actualizaciones. Mitigación: fijar versiones, usar el mínimo de nodos personalizados y tener un entorno de pruebas antes de actualizar.

**Modelos** (solo los que admiten uso comercial):

| Modelo | Licencia | VRAM (según fuentes, a verificar) | Papel propuesto |
|---|---|---|---|
| **Qwen-Image-Edit-2511** | Apache 2.0 ([HF](https://huggingface.co/Qwen/Qwen-Image-Edit-2511)) | FP8 ~16 GB (discutido); versiones GGUF para menos VRAM ([unsloth](https://huggingface.co/unsloth/Qwen-Image-Edit-2511-GGUF)) | **Coherencia de personajes**: nuevas poses o expresiones a partir de referencias aprobadas. Su model card destaca la mejora en coherencia de personajes. |
| **Qwen-Image** (base 20B) | Apache 2.0 | Similar a Edit; requiere cuantización | Imágenes de referencia y fondos de alta calidad |
| **Qwen-Image-Layered** | **A verificar** | — | **Candidato muy interesante:** según el blog de ComfyUI, descompone imágenes en capas, lo que serviría para separar personajes y elementos en la animación por recortes ([blog](https://blog.comfy.org/p/qwen-image-edit-2511-and-qwen-image)) |
| **Z-Image-Turbo** (6B) | Apache 2.0 ([HF](https://huggingface.co/leejet/Z-Image-Turbo-GGUF)) | ~16 GB en BF16 o bastante menos en FP8/GGUF; incluye un codificador de texto Qwen3-4B | Generación **rápida** (8 pasos) de borradores, fondos y objetos |
| **FLUX.2 [klein] 4B** | Apache 2.0 ([blog BFL](https://bfl.ai/blog/flux2-klein-towards-interactive-visual-intelligence)) | Pequeño (sin cifra verificada) | Alternativa rápida; revisar el texto de la licencia en su model card, que también menciona la licencia no comercial |
| SDXL | CreativeML OpenRAIL++ (comercial con restricciones de uso) | ~8 GB | Respaldo con un ecosistema enorme de LoRA y ControlNet |

**Descartados por licencia:** FLUX.1 [dev], FLUX.1 Kontext [dev], FLUX.2 [dev] y FLUX.2 [klein] 9B (licencia **no comercial** de Black Forest Labs, [fuente](https://bfl.ai/blog/flux2-klein-towards-interactive-visual-intelligence)).

**Estrategia de coherencia de personajes** (de menor a mayor coste):

1. **Biblia visual + hoja de modelo** aprobada por una persona (vistas, paleta, proporciones).
2. **Biblioteca de recursos aprobados** (poses, expresiones y bocas): se reutilizan en lugar de regenerarse.
3. **Edición con referencia** (Qwen-Image-Edit) para crear poses nuevas a partir de las aprobadas.
4. **LoRA por personaje principal** entrenada con la hoja de modelo (con herramientas como ai-toolkit o kohya; **verificar** el entrenamiento en 16 GB con el modelo base elegido).
5. **Control automático**: similitud de embeddings frente a las referencias + revisión con modelo de visión (ver [06](06-produccion-y-calidad.md)).

## 6.6 Animación y generación de vídeo

### 6.6.a Animación por recortes (base del sistema)

| Alternativa | Ventajas | Inconvenientes |
|---|---|---|
| **Remotion** (React → vídeo) | Vídeo programático con plantillas, render sin interfaz, gran calidad de *motion graphics* y buen soporte de subtítulos y audio | Licencia: gratis para particulares y empresas de **hasta 3 personas**, uso comercial ilimitado y renders automatizados incluidos; si se supera, licencia de empresa (desde 25 $/puesto/mes o 0,01 $/render con un mínimo de 100 $/mes) ([precios](https://www.remotion.dev/docs/license/pricing)). Añade Node.js al stack. |
| Blender (bpy, sin interfaz) | Gratis (GPL; no afecta a las obras), muy potente, add-ons de lipsync | Curva de aprendizaje alta y más pesado de automatizar y mantener |
| MoviePy / FFmpeg puro | Sencillo y libre | MoviePy es lento; los filtros de FFmpeg se vuelven inmanejables para animación compleja |
| Godot / motores de juego | Animación 2D rica | Sobredimensionado |

**Elección: Remotion** como motor de composición y animación, alimentado por una **línea de tiempo JSON** que genera nuestro sistema. **FFmpeg** se usa para el procesado auxiliar (audio, conversión, comprobaciones).

- **Por qué:** permite crear plantillas de movimiento (respiración, parpadeo, rebote, entrada y salida, paralaje, cámara) que se aplican a cualquier personaje, y renderizar el mismo episodio en 16:9 y 9:16.
- **Riesgo de licencia:** hoy es gratuito para ti. Si la empresa supera 3 personas, hay que pagar o migrar a Blender. La línea de tiempo JSON es **independiente del motor**, lo que mitiga ese riesgo. Su LICENSE anuncia cambios en Remotion 5.0 que **hay que revisar**.

**Sincronía labial:**

- **Opción 1 (preferida):** el español tiene una ortografía muy fonémica. A partir de las marcas de tiempo por palabra y carácter de la alineación forzada (§6.9), un mapeo sencillo de letras a **visemas** (formas de boca) da una sincronía suficiente para animación 2D.
- **Opción 2:** Rhubarb Lip Sync genera formas de boca a partir del audio (6 básicas + 3 opcionales). Su reconocedor por defecto está orientado al inglés y tiene un modo "fonético" ([fuente](https://github.com/AniMesuro/rhubarb-lipsync-tp-integration-godot)). Se probará en español en la Fase 2. Licencia MIT según mirrors (**verificar**).

### 6.6.b Vídeo generativo (planos especiales, Fase 3)

| Modelo | Licencia | VRAM en 16 GB | Comentario |
|---|---|---|---|
| **Wan 2.2** (5B TI2V y 14B) | Apache 2.0 | El 5B cabe con descarga; el 14B (dos expertos de ~14,3 GB en FP8) necesita GGUF o descarga a RAM y va lento. Las fuentes discrepan ([vdf.ai](https://vdf.ai/blog/best-local-video-generation-models/), [thundercompute](https://www.thundercompute.com/blog/best-open-source-ai-video-generation-models)) | **Elegido** para planos de imagen→vídeo puntuales. Las versiones 2.5 y posteriores no se publicaron en abierto. |
| LTX-2.x (Lightricks) | Licencia comunitaria: gratis con **menos de 10 M$ de ingresos anuales** (calculados a nivel de grupo) ([licencia](https://huggingface.co/Lightricks/LTX-2.3/blob/main/LICENSE)) | 16 GB con INT8/NVFP4 según una fuente | Genera audio nativo. Alternativa válida, pero con licencia condicionada. |
| Kandinsky 6.0 Video | MIT según una fuente | Mínimo de 16 GB con descarga; la variante Pro podría requerir ~58 GB de RAM | **No verificado**; vigilar |

**Uso recomendado:** solo para intros, transiciones o "planos estrella", con un límite de segundos por episodio y siempre a partir de una imagen aprobada (imagen→vídeo) para conservar la coherencia.

## 6.7 Generación de voz

| Modelo | Licencia | Español | VRAM (estimaciones comunitarias) | Comentario |
|---|---|---|---|---|
| **Qwen3-TTS** (0.6B / 1.7B) | Apache 2.0 ([informe](https://arxiv.org/html/2601.15621), [GitHub](https://github.com/QwenLM/Qwen3-TTS)) | Sí (10 idiomas) | ~4 GB / ~6-8 GB | **Elegido.** **Diseño de voz por descripción** (crear voces originales sin clonar a nadie) + clonación a partir de 3 s para fijar después esa voz diseñada |
| **Chatterbox Multilingual v3** (Resemble AI) | MIT ([Resemble](https://resemble.ai/learn/models/chatterbox-multilingual)) | Sí, con variantes es-ES y es-MX | Sin dato verificado | **Alternativa.** Incrusta una **marca de agua** inaudible (PerTh) en cada audio, lo cual es positivo para la transparencia. La v1 tenía problemas con el español de España; la v3 dice haberlos corregido. |
| Kokoro-82M | Apache 2.0 | Voces españolas limitadas | Mínima (funciona en CPU) | Respaldo ligero para pruebas |
| XTTS-v2, F5-TTS, Fish Speech/OpenAudio | Licencias **no comerciales** (según mi conocimiento; no verificado en esta investigación) | — | — | **Descartados** |

**Consistencia de voz:** cada personaje tiene una **ficha de voz** (descripción, muestra de referencia aprobada, parámetros y semilla) guardada en la biblia. **Nunca se clonan voces de personas reales** sin consentimiento escrito.

## 6.8 Música y efectos de sonido

| Necesidad | Elección | Alternativas | Notas |
|---|---|---|---|
| Música de fondo | **Biblioteca libre de derechos curada** (por ejemplo, la Biblioteca de audio de YouTube) | Generar música para cada vídeo | Más barato, legalmente más claro y con calidad profesional; se registra la licencia de cada pista |
| Canciones originales | **ACE-Step 1.5** (MIT según su model card; <4 GB en la versión base; la XL necesita ≥12 GB con descarga) ([paper](https://arxiv.org/abs/2602.00744), [GitHub](https://github.com/ACE-Step/ACE-Step-1.5)) | Servicios comerciales (Suno, etc.): sus términos sobre la propiedad de la música dependen del plan; **no verificados** | Declara más de 50 idiomas, **pero no encontré confirmación de la calidad en español**: prueba obligatoria en la Fase 3 |
| Efectos de sonido | **Biblioteca curada** (CC0 / libres de derechos) | Generación (Stable Audio Open: licencia comunitaria con límite de ingresos, **sin verificar**; MMAudio: licencia de pesos por verificar) | Los efectos de dibujos son un conjunto finito: es mejor elegirlos que generarlos |

## 6.9 Edición, montaje y subtítulos

- **Montaje:** el *Montador* (código) convierte el storyboard + las duraciones reales de cada audio en una **línea de tiempo JSON** → Remotion renderiza → FFmpeg normaliza el audio y codifica.
- **Subtítulos:** como el guion ya se conoce, **no hace falta transcribir: basta con alinear**. WhisperX incluye modelos de alineación probados para español ([docs](https://github.com/m-bain/whisperx)); su licencia **está por verificar** (creo que es BSD). Alternativa: stable-ts.
- **Verificación de la locución:** faster-whisper (MIT) transcribe el audio generado y se compara con el guion (tasa de error por palabra, WER). Así se detecta si el TTS se ha saltado, inventado o pronunciado mal una palabra, y se regenera solo esa línea.

## 6.10 Control de calidad automatizado

| Comprobación | Herramienta | Tipo |
|---|---|---|
| Sonoridad y picos | FFmpeg (filtros `ebur128` / `loudnorm`) | Medida objetiva |
| Fotogramas negros o congelados | FFmpeg (`blackdetect`, `freezedetect`) | Medida objetiva |
| Resolución, fps, duración, códec | ffprobe | Medida objetiva |
| Fidelidad de la voz al guion | faster-whisper + WER | Medida objetiva |
| Sincronía de subtítulos | Alineación forzada + desfase máximo | Medida objetiva |
| Parecido del personaje con la referencia | Embeddings de imagen (por ejemplo, DINOv2 o CLIP; licencias **a verificar**) + umbral | Medida + umbral calibrado |
| Defectos visuales (manos, texto, objetos imposibles) | `local.vision` con checklist | Juicio acotado |
| Coherencia narrativa, edad, seguridad, pedagogía | `local.general` con checklists → escalado a Dirección | Juicio acotado |
| Políticas de YouTube | Checklist + revisión humana | Juicio + humano |

## 6.11 Interfaz de administración

| Alternativa | Veredicto |
|---|---|
| **FastAPI + plantillas HTML con HTMX** | **Elegida.** Mismo lenguaje que el backend, sin compilación de frontend y suficiente para listas, formularios, reproductor de vídeo y aprobaciones |
| Streamlit / Gradio | Rápidas para prototipos, pero incómodas para flujos con estado y múltiples vistas |
| React SPA | Más trabajo; solo si la interfaz crece mucho |

Pantallas de la Fase 1: **proyectos** (estado y coste), **cola de aprobación** (ver el vídeo, aprobar o rechazar con notas), **incidencias**, **biblioteca de recursos** y **presupuestos**.

## 6.12 Monitorización

- **Fase 1:** logs estructurados (JSON) en la BD + **libro de costes** (cada llamada y cada trabajo de GPU registra tokens, segundos, VRAM máxima y coste estimado) + muestreo de la GPU vía NVML (`nvidia-smi` / `pynvml`).
- **Más adelante:** Langfuse (núcleo con licencia MIT y autoalojable) para trazas de LLM. Su despliegue requiere varios servicios (Docker y bases de datos), así que solo merece la pena si la depuración de prompts lo justifica.
- Prometheus/Grafana: descartados por ahora, por excesivos.

## 6.13 Gestión de recursos y costes

Integrada en el núcleo (ver [05](05-arquitectura.md), §10, y [07](07-costes-riesgos-plan.md)): presupuesto por proyecto en $ de API y minutos de GPU, con cortes automáticos y escalado.

## 6.14 Publicación

- **Fase 1:** subida **manual** desde YouTube Studio. Tú marcas "made for kids" y las divulgaciones necesarias.
- **Fase 3:** YouTube Data API. `videos.insert` cuesta **1.600 unidades** de una cuota diaria por defecto de 10.000, es decir, unas 6 subidas al día, más que suficiente ([calculadora oficial](https://developers.google.com/youtube/v3/determine_quota_cost)). Algunas versiones antiguas de la página dan otra cifra, así que conviene revisarla al implementar. **Siempre con aprobación humana previa.**
