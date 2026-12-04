# Fase 0 — Cimientos y mediciones

> Objetivo: **decidir con datos**. Criterio de salida: tabla de modelos elegidos con medidas reales,
> licencias revisadas y serie piloto definida (ver [07](07-costes-riesgos-plan.md), §15).

## Estado

| # | Tarea | Dónde | Estado |
|---|---|---|---|
| 0.1 | Script de informe de hardware | `bench/hardware_report.ps1` | ✅ Hecho (probado) |
| 0.2 | Guía de instalación del entorno | `bench/setup_windows.md` | ✅ Hecho |
| 0.3 | Banco de LLM: 32 tareas en español, evaluadores automáticos, métricas de VRAM y velocidad, informe | `bench/llm/` | ✅ Hecho (probado con un Ollama simulado) |
| 0.4 | Revisión humana a ciegas (LLM y voz) | `bench/llm/blind.py`, `bench/media/blind_audio.py` | ✅ Hecho |
| 0.5 | Medidores de ComfyUI y de trabajos GPU | `bench/media/` | ✅ Hecho (ComfyUI sin probar: no está instalado aquí) |
| 0.6 | Registro de licencias | [licencias.md](licencias.md) | 🟡 Creado; falta leer los textos completos |
| 0.7 | Cuestionario de la serie piloto | [serie-piloto.md](serie-piloto.md) | ⏳ Pendiente de tus respuestas |
| 0.8 | **Ejecutar el informe de hardware en el equipo de producción** | — | ⏳ Tú |
| 0.9 | **Instalar el entorno** | `bench/setup_windows.md` | ⏳ Tú (o yo, si trabajo en ese equipo) |
| 0.10 | **Ejecutar el banco de LLM** (`--reps 3`) y la revisión a ciegas | `bench/llm/` | ⏳ Tras 0.9 |
| 0.11 | Medir ComfyUI (Z-Image-Turbo, Qwen-Image-Edit-2511) | `bench/media/comfy_bench.py` | ⏳ Tras 0.9 |
| 0.12 | Generar las imágenes de las tareas de visión y repetir el banco con ellas | `bench/llm/fixtures/imagenes/` | ⏳ Tras 0.11 |
| 0.13 | Prueba de voz: Qwen3-TTS frente a Chatterbox, con escucha a ciegas | `bench/media/` | ⏳ Tras 0.9 |
| 0.14 | Medir faster-whisper (tiempo y VRAM) sobre los audios de 0.13 | `bench/media/gpu_profile.py` | ⏳ Tras 0.13 |
| 0.15 | Informe final de la Fase 0 con las decisiones | `docs/fase0-resultados.md` | ⏳ Al final |

## Orden recomendado en el equipo de producción

1. `bench\hardware_report.ps1` → compárteme `bench/results/hardware.md`.
2. Instalación (`bench/setup_windows.md`, pasos 1-3) → banco de LLM → compárteme `report.md`.
3. Mientras tanto, rellena [serie-piloto.md](serie-piloto.md).
4. ComfyUI y la prueba de voz (pasos 4-6).

## Qué decidiremos con los resultados

| Decisión | Dato que la resuelve |
|---|---|
| Modelo de `local.general` (Qwen3.5-9B frente a Qwen3-8B, Ministral 3 8B y Gemma 4 E4B) | Puntuación en revisión, storyboard y resumen + VRAM + tok/s |
| Modelo de `local.ligero` | Clasificación y formato con la menor VRAM |
| ¿Hace falta un modelo de visión aparte? | Tareas de visión con Qwen3.5-9B |
| ¿Algún modelo local escribe lo bastante bien? | Valoración humana a ciegas de las tareas de escritura |
| Modelo de imagen principal y variante (FP8 o GGUF) | Tiempo por imagen y VRAM pico |
| Motor de voz | Escucha a ciegas + VRAM + tiempo |
| ¿32 GB de RAM bastan? | Informe de hardware + picos de RAM y VRAM medidos |
