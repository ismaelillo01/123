# AI Studio — Propuesta técnica (v0.1, borrador para revisión)

> Productora audiovisual de contenido infantil gestionada por agentes de IA.
> Investigación realizada el **4 de diciembre de 2026**. **Aún no hay código**: este documento es la base para revisar y aprobar la arquitectura.

## Índice

| # | Documento | Entregables del enunciado |
|---|---|---|
| 1 | [Viabilidad](01-viabilidad.md) | 1. Análisis de viabilidad |
| 2 | [Organización](02-organizacion.md) | 2. Organigrama · 3. Departamentos y trabajadores |
| 3 | [Modelos](03-modelos-locales.md) | 4. Modelos locales recomendados · 5. Comparativa de alternativas |
| 4 | [Tecnologías](04-tecnologias.md) | 6. Tecnologías por departamento |
| 5 | [Arquitectura](05-arquitectura.md) | 7. Arquitectura · 8. Comunicación · 9. Memoria · 10. Recursos de hardware |
| 6 | [Producción y calidad](06-produccion-y-calidad.md) | 11. Flujo de producción · 12. Control de calidad |
| 7 | [Costes, riesgos y plan](07-costes-riesgos-plan.md) | 13. Costes · 14. Riesgos · 15. Plan por fases |
| — | [Fase 0: estado y tareas](fase0.md) · [Licencias](licencias.md) · [Serie piloto](serie-piloto.md) | Seguimiento de la Fase 0 |

## Resumen ejecutivo

1. **Es viable**, empezando por un formato concreto: **cuentos animados de 3-6 minutos** con animación 2D por recortes, voz sintética, música y subtítulos. La "animación natural" generada íntegramente con IA de vídeo **no es viable hoy** con una GPU de 16 GB a una calidad y coherencia aceptables; se reserva para planos puntuales.
2. **Propongo un cambio de enfoque:** no una "empresa de 30 agentes que conversan", sino un **flujo de producción determinista** (máquina de estados) en el que cada paso lo ejecuta lo más barato que lo haga bien: **código → modelo local → IA directora → humano**. Quedan **6 departamentos y 16 roles** (más Dirección), y la mayoría de los roles locales comparten **un único modelo** con perfiles distintos.
3. **El guion lo escribe la IA directora.** Cuesta céntimos por vídeo (≈0,3 $ con Claude Sonnet 5.5) y es lo que más determina la calidad. Los modelos locales hacen el trabajo voluminoso: storyboard, revisiones con checklist, prompts de imagen, resúmenes y metadatos.
4. **El coste de la IA directora no es el problema económico** (≈10-30 $/mes para 20 vídeos). Los límites reales son **el tiempo de GPU y el tiempo humano de revisión**. La arquitectura gira en torno a una **GPU compartida por turnos**.
5. **El mayor riesgo es de negocio, no técnico:** las políticas de YouTube sobre **"contenido no auténtico"** (aclaradas en julio de 2026) y los **principios de calidad del contenido infantil** penalizan la producción en masa y repetitiva. El sistema debe optimizar la calidad y la variedad, no el volumen.

## Decisiones principales (para aprobar o discutir)

| Área | Propuesta | Alternativa principal |
|---|---|---|
| Enfoque de animación | 2D por recortes con recursos IA reutilizables | Vídeo generativo por plano (descartado como base) |
| Orquestación | Orquestador propio y ligero (Python + Pydantic + SQLite) | LangGraph |
| Comunicación | Pizarra en BD + órdenes de trabajo, entregables e incidencias tipadas | Chat entre agentes (descartado) |
| LLM local principal | **Qwen3.5-9B** (Apache 2.0, texto + visión) para casi todos los roles | Qwen3-8B, Ministral 3 8B/14B, Gemma 4 |
| LLM local ligero | Qwen3.5-2B | Qwen3-1.7B |
| Runtime local | Ollama detrás de una pasarela propia | llama.cpp + llama-swap |
| Dirección | Claude Sonnet 5.5 (Opus 5.5 para decisiones estratégicas puntuales) | Otros proveedores (precios no verificados) |
| Imagen | ComfyUI + Qwen-Image-Edit-2511 (coherencia) + Z-Image-Turbo (rapidez) | FLUX.2 klein 4B, SDXL |
| Voz | Qwen3-TTS (diseño de voces originales, español) | Chatterbox Multilingual v3 |
| Música | Biblioteca libre de derechos; ACE-Step 1.5 para canciones (Fase 3) | Servicios comerciales |
| Montaje | Línea de tiempo JSON → Remotion + FFmpeg | Blender |
| Subtítulos | Alineación forzada (WhisperX) + verificación con faster-whisper | Transcripción pura |
| Interfaz | FastAPI + HTMX | Streamlit, React |
| Publicación | Manual en la Fase 1; API con aprobación humana en la Fase 3 | — |

## Preguntas abiertas para ti

1. **RAM del equipo de producción:** ¿32 o 64 GB? Cambia los límites (ver [01](01-viabilidad.md), §1.4).
2. **¿Aceptas que el guion lo escriba la IA directora** en lugar de un modelo local? Es la decisión que más afecta a la calidad.
3. **¿Aceptas la animación por recortes** como estilo base?
4. **Público objetivo de la serie piloto:** ¿qué edad (por ejemplo, 3-5 o 6-8 años)? ¿Español de España, neutro o latinoamericano? Afecta a las voces y a las checklists.
5. **Proveedor de Dirección:** ¿Anthropic (Claude) o quieres comparar con otros antes?
6. Si las mediciones muestran la GPU saturada, **¿estarías dispuesto a enrutar tareas de texto a una API barata** (por ejemplo, Claude Haiku 5.5 a 0,10 $ / 0,50 $ por millón de tokens) para liberarla?

## Cómo leer las fuentes y las cifras

- Las afirmaciones apoyadas en documentación o artículos llevan **enlace**.
- "**Verificar**" o "**no verificado**" indica que el dato procede de mi conocimiento previo o de una fuente secundaria única. **No se ha inventado ninguna cifra de rendimiento**: donde no hay un dato fiable, se indica y se planifica su medición (Fase 0).
- Los precios de Claude proceden de la documentación oficial de Anthropic (caché del 3 de noviembre de 2026).
- Los resúmenes de licencias **no constituyen asesoramiento legal**.

## Fuentes principales consultadas

- Modelos: [Qwen3.5 small (Artificial Analysis)](https://artificialanalysis.ai/articles/qwen3-5-small-models) · [Qwen3.5-0.8B (HF)](https://huggingface.co/Qwen/Qwen3.5-0.8B) · [Gemma 4 (Google)](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/) · [Mistral 3](https://mistral.ai/news/mistral-3) · [Qwen3.8-27B (DataNorth)](https://datanorth.ai/news/alibaba-releases-qwen3-8-27b) · [Qwen4-35B-A3B (cellcog)](https://cellcog.ai/blog/qwen4-35b-a3b/) · [Qwen3-VL-4B (HF)](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct)
- Runtime: [Ollama structured outputs](https://docs.ollama.com/capabilities/structured-outputs) · [Ollama API](https://cdn.jsdelivr.net/gh/ollama/ollama@0.9.0/docs/api.md) · [llama-swap](https://github.com/mostlygeek/llama-swap/wiki/Configuration)
- Imagen: [Qwen-Image-Edit-2511 (HF)](https://huggingface.co/Qwen/Qwen-Image-Edit-2511) · [ComfyUI blog](https://blog.comfy.org/p/qwen-image-edit-2511-and-qwen-image) · [FLUX.2 klein (BFL)](https://bfl.ai/blog/flux2-klein-towards-interactive-visual-intelligence) · [Z-Image-Turbo GGUF (HF)](https://huggingface.co/leejet/Z-Image-Turbo-GGUF)
- Vídeo: [vdf.ai](https://vdf.ai/blog/best-local-video-generation-models/) · [Thunder Compute](https://www.thundercompute.com/blog/best-open-source-ai-video-generation-models) · [Licencia LTX-2.3](https://huggingface.co/Lightricks/LTX-2.3/blob/main/LICENSE) · [Apatero (tiempos en RTX 4090)](https://apatero.com/blog/ai-video-generation-speed-benchmarks-2025)
- Audio: [Qwen3-TTS (GitHub)](https://github.com/QwenLM/Qwen3-TTS) · [Qwen3-TTS (arXiv)](https://arxiv.org/html/2601.15621) · [Chatterbox Multilingual](https://resemble.ai/learn/models/chatterbox-multilingual) · [ACE-Step 1.5 (arXiv)](https://arxiv.org/abs/2602.00744) · [WhisperX](https://github.com/m-bain/whisperx)
- Montaje: [Precios de Remotion](https://www.remotion.dev/docs/license/pricing)
- YouTube: [TechCrunch, julio de 2026](https://techcrunch.com/2026/07/20/youtube-clarifies-policies-around-ai-slop-and-upsetting-videos/) · [Buenas prácticas de contenido infantil](https://support.google.com/youtube/answer/10774223) · [Cuotas de la Data API](https://developers.google.com/youtube/v3/determine_quota_cost)
- Orquestación: [LangChain: frameworks](https://www.langchain.com/resources/ai-agent-frameworks) · [Comparativa (dev.to)](https://dev.to/gabrielanhaia/picking-an-agent-framework-in-2026-an-honest-verdict-on-six-of-them-1a6h)
- Energía: [Tarifaluzhora, PVPC 2026](https://tarifaluzhora.es/noticias/analisis-pvpc-mayo)
