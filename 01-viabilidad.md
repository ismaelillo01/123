# 1. Análisis de viabilidad

> Parte de la [Propuesta técnica de AI Studio](README.md). Fecha de la investigación: 4 de diciembre de 2026.

## 1.1 Veredicto corto

**El proyecto es viable, pero no en la forma más ambiciosa desde el primer día.**

| Objetivo | Viabilidad con 1× RTX 5070 Ti (16 GB) | Comentario |
|---|---|---|
| Cuentos ilustrados animados ("storybook" / motion comic) con voz, música y subtítulos | **Alta** | Formato principal recomendado para el MVP. |
| Vídeos educativos cortos con personajes recurrentes | **Alta** | Mismo motor que el anterior. |
| Canciones infantiles originales con vídeo | **Media-alta** | Depende de la calidad de la música generada en español; hay que probarla (ver [04](04-tecnologias.md)). |
| Shorts derivados de vídeos largos | **Alta** | Si se compone por capas (ver abajo), el formato vertical se vuelve a renderizar en vez de recortarse. |
| Serie animada con "animación natural" generada íntegramente por IA de vídeo | **Baja hoy** | Lento en 16 GB, difícil mantener la coherencia entre planos y caro en tiempo de GPU. Se reserva para planos puntuales. |
| Producción 100 % autónoma sin revisión humana | **No recomendable** | Ni técnica ni comercialmente (políticas de YouTube y seguridad infantil). El propio enunciado ya exige aprobación humana. |

## 1.2 Cambio de enfoque que propongo

El enunciado da por hecho que "animación" significa *generar vídeo con IA*. **Propongo otra base técnica:**

> **Animación 2D por recortes (cut-out) con recursos generados por IA y reutilizados**, montada por código a partir de una línea de tiempo estructurada. La IA de vídeo queda para planos especiales.

Por qué:

1. **Coherencia de personajes.** Si un personaje es un conjunto de imágenes aprobadas (poses, expresiones, bocas), cada aparición es idéntica por construcción. Generar vídeo plano a plano introduce deriva visual que luego hay que detectar y corregir.
2. **Coste de GPU.** Una imagen tarda segundos y un clip de vídeo de unos segundos tarda minutos. No encontré una medición fiable de Wan 2.2 en una RTX 5070 Ti. Como referencia, una fuente mide en una RTX 4090, que es más rápida, ~1 min 45 s para imagen→vídeo y ~3 min 15 s para texto→vídeo con la configuración por defecto ([Apatero](https://apatero.com/blog/ai-video-generation-speed-benchmarks-2025)).
3. **Sincronía labial y de audio.** Si la boca cambia según las marcas de tiempo de los fonemas del audio, la sincronía es exacta por diseño.
4. **Reutilización.** Fondos, poses y expresiones aprobados forman una biblioteca que abarata cada episodio nuevo. Es el principal ahorro a medio plazo.
5. **Formatos múltiples.** Una línea de tiempo por capas se puede renderizar en 16:9 y en 9:16 sin perder encuadre.
6. **Es un estilo legítimo y muy usado en contenido infantil** (cuentos animados, canciones con personajes).

## 1.3 Riesgos que condicionan la viabilidad

Se detallan en [07-costes-riesgos-plan.md](07-costes-riesgos-plan.md). Los decisivos son:

### a) Monetización en YouTube (riesgo de negocio n.º 1)

- En julio de 2025 YouTube rebautizó su política de "contenido repetitivo" como **"contenido no auténtico"** para dejar claro que incluye el contenido producido en masa o repetitivo. El 16 de julio de 2026 la aclaró con tres tipos que no se pueden monetizar: **(1) contenido repetitivo o hecho con plantillas, con poca variación entre vídeos**, (2) contenido "perturbador" diseñado para manipular emocionalmente y (3) personajes de IA que representan a personas reales. Un canal con demasiado contenido de cualquiera de los tres pierde la monetización ([TechCrunch, 20/07/2026](https://techcrunch.com/2026/07/20/youtube-clarifies-policies-around-ai-slop-and-upsetting-videos/)).
- YouTube también afirma que usar IA no excluye por sí mismo de la monetización y que se puede crear "más volumen de contenido de alta calidad" con ella (declaraciones de Matt Halprin en el mismo artículo).
- Para contenido infantil existen **principios de calidad** propios: el contenido "made for kids" de baja calidad puede perder anuncios o llevar a la **suspensión del Programa de Socios**. Se consideran de baja calidad, entre otros, los vídeos excesivamente comerciales, los que fomentan conductas negativas, los "falsamente educativos", los que dificultan la comprensión y los sensacionalistas o engañosos ([Ayuda de YouTube: buenas prácticas de contenido infantil](https://support.google.com/youtube/answer/10774223)).

**Consecuencia para la arquitectura:** el sistema **no** debe optimizar el número de vídeos, sino la calidad y la variedad. Por eso incluyo un control de "variación entre episodios" y la revisión humana obligatoria (ver [06](06-produccion-y-calidad.md)). La IA directora debe tener como objetivo explícito "pocos vídeos y buenos".

### b) Contenido "made for kids"

Los vídeos marcados como dirigidos a niños tienen funciones restringidas (por ejemplo, comentarios desactivados y anuncios no personalizados), lo que suele reducir los ingresos por visualización. **No he verificado cifras actuales de RPM** y no las doy. Hay que contar con ello en el plan de negocio, que queda fuera del alcance de este documento.

### c) Calidad narrativa en español con modelos pequeños

No encontré ningún benchmark fiable de escritura creativa en español para modelos pequeños (ver [03](03-modelos-locales.md)). Mi valoración técnica es que un modelo local de 4-9 B escribe en español de forma correcta pero genérica. Como el guion es el producto, **propongo que lo escriba o pula la IA directora** y que los modelos locales hagan el trabajo voluminoso y estructurado. El coste de esa decisión es de céntimos por vídeo (ver [07](07-costes-riesgos-plan.md)).

### d) El cuello de botella real será la GPU y la persona revisora

Con una sola GPU, texto, imagen, voz y vídeo compiten por los mismos 16 GB. El rendimiento lo limitan el tiempo de GPU y el tiempo humano de revisión, no la "cantidad de agentes". La arquitectura está diseñada en torno a esa realidad (ver [05](05-arquitectura.md), §10).

## 1.4 Hardware: lo que se sabe y lo que falta

| Componente | Dato | Implicación |
|---|---|---|
| CPU | Intel Core i9-14900KF (sin gráfica integrada) | Sobra para FFmpeg, orquestación, Whisper en CPU y descarga parcial de modelos. |
| GPU | NVIDIA RTX 5070 Ti, 16 GB, arquitectura Blackwell | Necesita software compilado para CUDA 12.8 o superior (PyTorch reciente, ComfyUI y Ollama actuales). Admite formatos FP8/NVFP4, que ComfyUI ya aprovecha en la serie RTX 50 ([ejemplo](https://dev.to/jovan_chan_9500711396d4e6/comfyui-nvfp4-in-2026-3x-faster-image-generation-on-rtx-50-series-and-the-right-format-for-rtx-2i8b), fuente no oficial). |
| RAM | **Pendiente de comprobar** en el equipo de producción | Ver tabla siguiente. |
| Disco | Pendiente | Recomiendo un NVMe dedicado de ≥1 TB para modelos y caché (los modelos de imagen y vídeo ocupan decenas de GB). |

> Nota: la comprobación automática de hardware se hizo en el equipo desde el que se redacta este documento, que **no** es el de producción. Se descartó a petición del usuario. Hay que repetirla en el equipo con la i9-14900KF (tarea de la Fase 0).

**Límites según la RAM:**

| RAM | Qué permite | Qué no |
|---|---|---|
| 32 GB | Todo el MVP: LLM de 4-9 B en GPU, imagen con modelos de hasta ~6 B en BF16 o de 20 B cuantizados, TTS, Whisper, montaje. | Descargar a RAM modelos MoE grandes (por ejemplo, de 26-35 B) o Wan 2.2 14B con holgura. |
| 64 GB | Además, descarga parcial de modelos MoE de ~26-35 B a CPU y vídeo de 14B con offload. | — |

**No recomiendo comprar RAM ni otra GPU ahora.** Solo estaría justificado si en la Fase 2 las mediciones demuestran que un modelo que no cabe en 32 GB aporta una mejora clara de calidad.

## 1.5 Conclusión

Viable si se cumplen tres condiciones:

1. MVP con **un formato** (cuento animado de 3-6 min) y **una serie** con 2-3 personajes.
2. **Flujo de trabajo determinista con pasos inteligentes**, en lugar de una "conversación entre agentes" (ver [05](05-arquitectura.md)).
3. **Calidad por encima de volumen**, con aprobación humana en los puntos clave.
