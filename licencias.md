# Registro de licencias

> Fase 0 · Última actualización: 4 de diciembre de 2026.
> **No es asesoramiento legal.** El objetivo es saber qué se usa, bajo qué condiciones y qué falta comprobar.
> Ningún componente entra en producción sin el estado ✅ (texto completo de la licencia leído y archivado).

## Leyenda

| Estado | Significado |
|---|---|
| ✅ | Texto completo de la licencia leído y archivado en `licencias/` (pendiente de crear la carpeta) |
| 🟡 | Licencia confirmada por la model card, el repositorio o varias fuentes, pero **el texto completo no se ha leído aún** |
| 🟠 | Dato de una sola fuente secundaria o de memoria: **hay que verificarlo** |
| ⛔ | Descartado por licencia |

## Componentes candidatos

| Componente | Uso | Licencia | Estado | Condiciones o notas a revisar | Fuente |
|---|---|---|---|---|---|
| Qwen3.5 (0.8B-9B) | LLM local | Apache 2.0 | 🟡 | Mantener avisos de licencia si se redistribuye el modelo | [HF](https://huggingface.co/Qwen/Qwen3.5-0.8B) |
| Qwen3 (1.7B-8B) | LLM local | Apache 2.0 | 🟠 | — | Model cards de Qwen |
| Ministral 3 (3B/8B/14B) | LLM local | Apache 2.0 | 🟡 | — | [Mistral](https://mistral.ai/news/mistral-3) |
| Gemma 4 | LLM local | Apache 2.0 (según Google) | 🟡 | Comprobar si hay una política de uso adicional | [Google](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/) |
| Qwen3-VL | Visión | Apache 2.0 | 🟡 | — | [HF](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct) |
| Ollama | Runtime LLM | MIT | 🟠 | — | Repositorio oficial |
| llama.cpp / llama-swap | Runtime alternativo | MIT | 🟠 | — | Repositorios oficiales |
| ComfyUI | Motor de imagen y vídeo | GPL-3.0 | 🟡 | Se usa como servicio sin modificarlo ni distribuirlo; la GPL no alcanza a las imágenes generadas. **Los custom nodes tienen licencias propias**: registrar cada uno | [Wikipedia](https://en.wikipedia.org/wiki/ComfyUI), [ecosyste.ms](https://awesome.ecosyste.ms/projects/github.com%2FComfy-Org%2FComfyUI) |
| Qwen-Image / Qwen-Image-Edit-2511 | Imagen | Apache 2.0 | 🟡 | — | [HF](https://huggingface.co/Qwen/Qwen-Image-Edit-2511) |
| Qwen-Image-Layered | Separar capas | Desconocida | 🟠 | Comprobar antes de probar | [Blog ComfyUI](https://blog.comfy.org/p/qwen-image-edit-2511-and-qwen-image) |
| Z-Image-Turbo | Imagen rápida | Apache 2.0 | 🟡 | Incluye codificador Qwen3-4B (Apache 2.0) | [HF](https://huggingface.co/leejet/Z-Image-Turbo-GGUF) |
| FLUX.2 [klein] 4B | Imagen rápida | Apache 2.0 (según BFL) | 🟠 | Su model card menciona también la licencia no comercial: **aclarar** | [BFL](https://bfl.ai/blog/flux2-klein-towards-interactive-visual-intelligence) |
| SDXL | Respaldo de imagen | CreativeML OpenRAIL++-M | 🟠 | Permite uso comercial con restricciones de uso | — |
| Wan 2.2 | Vídeo generativo | Apache 2.0 | 🟡 | — | [vdf.ai](https://vdf.ai/blog/best-local-video-generation-models/) |
| LTX-2.x | Vídeo generativo | Licencia comunitaria LTX-2 | 🟡 | Gratis por debajo de 10 M$ de ingresos anuales del grupo; por encima, licencia comercial | [Licencia](https://huggingface.co/Lightricks/LTX-2.3/blob/main/LICENSE) |
| Qwen3-TTS | Voz | Apache 2.0 | 🟡 | No clonar voces reales sin consentimiento | [GitHub](https://github.com/QwenLM/Qwen3-TTS) |
| Chatterbox Multilingual v3 | Voz | MIT | 🟡 | Marca de agua PerTh incrustada por defecto | [Resemble](https://resemble.ai/learn/models/chatterbox-multilingual) |
| ACE-Step 1.5 | Música | MIT (model card) | 🟠 | Confirmar los términos sobre el uso comercial de lo generado | [GitHub](https://github.com/ACE-Step/ACE-Step-1.5) |
| faster-whisper | ASR | MIT | 🟠 | Los pesos de Whisper de OpenAI son MIT | — |
| WhisperX | Alineación | BSD-2-Clause | 🟡 | **El modelo de alineación para español (wav2vec2) tiene su propia licencia**: registrarlo | [DEV](https://dev.to/dibi8/whisperx-22k-stars-production-asr-setup-guide-2026-3o13) |
| Remotion | Render | Licencia propia de Remotion | 🟡 | Gratis para ≤3 personas; revisar los cambios de la versión 5.0 | [Precios](https://www.remotion.dev/docs/license/pricing) |
| FFmpeg | Procesado AV | LGPL/GPL según la compilación | 🟠 | Uso como ejecutable externo; no se distribuye | — |
| Rhubarb Lip Sync | Lipsync (opción) | MIT (según mirrors) | 🟠 | — | — |
| Claude (API de Anthropic) | Dirección | Términos comerciales de Anthropic | 🟠 | Revisar las condiciones de uso comercial del contenido generado | — |

## Descartados

| Componente | Motivo |
|---|---|
| FLUX.1 [dev], FLUX.1 Kontext [dev], FLUX.2 [dev], FLUX.2 [klein] 9B | Licencia no comercial de Black Forest Labs |
| XTTS-v2 (Coqui) | Coqui Public Model License (no comercial) 🟠 |
| F5-TTS (pesos) | CC-BY-NC 🟠 |
| Fish Speech / OpenAudio | CC-BY-NC-SA 🟠 |

## Recursos de terceros (música, efectos, fuentes)

Cada pista, efecto o fuente tipográfica debe tener en la biblioteca su origen, su licencia y el enlace a la licencia. Sin esos datos, no se usa.

## Tareas pendientes de la Fase 0

- [ ] Crear `licencias/` y guardar el texto de cada licencia de los componentes elegidos.
- [ ] Pasar a ✅ todo lo que se vaya a usar en la Fase 1.
- [ ] Registrar los custom nodes de ComfyUI que se instalen.
