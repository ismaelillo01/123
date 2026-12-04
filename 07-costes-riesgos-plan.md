# 13-15. Costes, riesgos y plan de desarrollo

> Parte de la [Propuesta técnica de AI Studio](README.md).

## 13. Estimación de costes

> **Todas las cifras son estimaciones con supuestos explícitos.** Se sustituirán por datos reales del libro de costes a partir de la Fase 1.

### 13.1 IA de Dirección (API)

**Supuestos por episodio de 4-5 min** (tokens):

| Llamada | Entrada | Salida (incl. razonamiento) |
|---|---|---|
| Brief y elección de idea | 8.000 | 3.000 |
| Escritura del guion | 15.000 | 8.000 |
| Revisión del guion tras los informes | 12.000 | 5.000 |
| Decisiones sobre resúmenes (2-3) | 10.000 | 2.000 |
| Elección de título y miniatura | 5.000 | 1.000 |
| **Total** | **~50.000** | **~19.000** |

**Coste por episodio** (precios por millón de tokens indicados en [03](03-modelos-locales.md), §4.8):

| Modelo | Entrada | Salida | **Total por episodio** |
|---|---|---|---|
| Sonnet 5.5 (2 $ / 10 $) | 0,10 $ | 0,19 $ | **≈ 0,29 $** |
| Opus 5.5 (4 $ / 20 $) | 0,20 $ | 0,38 $ | **≈ 0,58 $** |

Con un margen ×3 para reintentos e imprevistos, sale **≈ 1 $ por episodio con Sonnet 5.5**. La caché de prompts (la biblia se repite) y el modo Batch (informes no urgentes) lo reducirían.

**Informe semanal de estrategia** (~30.000 de entrada y 5.000 de salida, en Batch al −50 %): **≈ 0,06 $ por semana** con Sonnet 5.5.

**Conclusión importante:** con 20 episodios al mes, Dirección cuesta del orden de **10-30 $ al mes**. **El coste de la IA directora no es el problema económico del proyecto.** Lo son el tiempo de GPU, el tiempo humano y la amortización del equipo. Por eso propongo **gastar en Dirección donde más calidad aporta (el guion)** en lugar de recortar llamadas a toda costa. Aun así, se mantienen los límites duros de [06](06-produccion-y-calidad.md), §12.4.

### 13.2 Electricidad (ejecución local)

**Supuestos:**

- Consumo del equipo bajo carga de GPU de ~0,45-0,55 kW: la RTX 5070 Ti tiene un consumo gráfico total de unos 300 W según NVIDIA (dato de memoria; **verificar**), más la CPU y el resto.
- Precio de la energía: el PVPC de 2026 ronda los **0,12-0,16 €/kWh sin impuestos** según el mes ([Selectra/Tarifaluzhora](https://tarifaluzhora.es/noticias/analisis-pvpc-mayo)). Uso **0,20 €/kWh** como valor conservador con impuestos y peajes.

| Horas de GPU por episodio (a medir) | Coste eléctrico por episodio |
|---|---|
| 1 h | ≈ 0,10 € |
| 3 h | ≈ 0,30 € |
| 8 h (con vídeo generativo) | ≈ 0,80 € |

### 13.3 Software y servicios

| Concepto | Coste |
|---|---|
| Ollama, ComfyUI, FFmpeg, Python, SQLite, modelos Apache/MIT | 0 € |
| Remotion | 0 € mientras la empresa tenga ≤3 personas; después, desde 25 $/puesto/mes ([precios](https://www.remotion.dev/docs/license/pricing)) |
| YouTube Data API | 0 € (cuota gratuita) |
| Biblioteca de música y efectos | 0 € con bibliotecas libres; opcionalmente, suscripción a una biblioteca comercial (**no presupuestada**) |
| Copias de seguridad | Disco externo (ya disponible o barato) o nube (pocos €/mes; **no verificado**) |

### 13.4 Resumen

| Concepto | Por episodio (estimación) |
|---|---|
| Dirección (API) | ≈ 0,3-1 $ |
| Electricidad | ≈ 0,1-0,8 € |
| **Total variable** | **≈ 0,5-2 € por episodio** |
| Tiempo humano | **~15-30 min por episodio** (objetivo, a medir) — *el coste real* |

---

## 14. Riesgos técnicos y operativos

| # | Riesgo | Prob. | Impacto | Mitigación |
|---|---|---|---|---|
| R1 | **Pérdida o denegación de la monetización** por "contenido no auténtico" o por los principios de calidad infantil | Media | **Muy alto** | Calidad antes que volumen; control de variación; revisión humana; contenido con valor educativo real; ritmo de publicación moderado |
| R2 | **Ingresos menores** por las restricciones de "made for kids" | Alta | Alto | Asumirlo en el plan de negocio; explorar formatos familiares (no exclusivamente infantiles) solo si encajan con las políticas |
| R3 | Guiones genéricos o "de IA" | Media | Alto | Guion escrito por Dirección, biblia rica, revisión humana y lecciones aprendidas |
| R4 | Deriva visual de los personajes | Media | Alto | Animación por recortes, biblioteca, edición con referencia, LoRA y QC por embeddings |
| R5 | **Cambios de licencia** de modelos o herramientas (Remotion 5.0, LTX y otros) | Media | Medio | Lista blanca de licencias, registro de procedencia, motores intercambiables detrás de adaptadores |
| R6 | **Protección por derechos de autor de obras generadas por IA**: en varias jurisdicciones, las obras sin aportación creativa humana suficiente pueden no estar protegidas, lo que facilita copias | Media | Medio | Aportación humana documentada (biblia, personajes y edición); **consultar a un abogado antes de escalar** (no es asesoramiento legal) |
| R7 | Datos educativos incorrectos (alucinación) | Media | Alto | Extracción de afirmaciones + verificación con fuente + escalado; los modelos pequeños nunca verifican solos |
| R8 | Contenido inadecuado para niños que se cuela | Baja | **Muy alto** | Cuatro capas de QC + aprobación humana obligatoria |
| R9 | Errores de memoria (OOM) y contención de VRAM | Alta al principio | Medio | Planificador de GPU, descargas explícitas, variantes ligeras y medición real |
| R10 | Roturas al actualizar ComfyUI, los custom nodes o los drivers | Alta | Medio | Versiones fijadas, flujos exportados en Git, entorno de pruebas y actualizaciones planificadas |
| R11 | Herramientas pensadas para Linux | Media | Medio | Elegir componentes que funcionen en Windows; WSL2 como plan B |
| R12 | Bucles de agentes o gasto descontrolado | Baja (por diseño) | Medio | Límites de intentos, detector de bucles, presupuestos con corte duro |
| R13 | Cuello de botella humano | Alta | Medio | Resúmenes de QC muy buenos; aprobar por lotes; medir el tiempo de revisión |
| R14 | Pérdida de datos | Baja | Alto | Git para la configuración, copias del almacén y de la BD |
| R15 | Complejidad excesiva (el sistema crece más rápido que su valor) | Media | Alto | Fases con criterios de salida; cada componente nuevo debe justificar el problema que resuelve |
| R16 | Información de modelos muy reciente sin verificar (por ejemplo, Qwen4-35B-A3B) | — | Bajo | Nada entra en producción sin pasar por el banco de pruebas |

---

## 15. Plan de desarrollo por fases

> Las duraciones son orientativas y dependen de la dedicación semanal; lo importante son los **criterios de salida**.

### Fase 0 — Cimientos y mediciones (≈1-2 semanas)

**Objetivo:** decidir con datos, no con suposiciones.

- [ ] Comprobar en el equipo de producción la RAM, el disco, el driver NVIDIA y CUDA.
- [ ] Instalar Ollama, ComfyUI (con soporte para RTX 50), FFmpeg, Python 3.12+ y Node.js.
- [ ] **Banco de pruebas de LLM** (ver [03](03-modelos-locales.md), §4.6): Qwen3.5-9B, Qwen3-8B, Ministral 3 8B/14B, Gemma 4 E4B y Qwen3.5-2B.
- [ ] Medir la VRAM y el tiempo de: Z-Image-Turbo, Qwen-Image-Edit-2511 (GGUF/FP8), Qwen3-TTS 1.7B y faster-whisper.
- [ ] Prueba de voz en español (Qwen3-TTS frente a Chatterbox) con escucha a ciegas.
- [ ] Leer y archivar las licencias de cada componente elegido (`docs/licencias.md`).
- [ ] Contigo: definir la **serie piloto** (público, tono, 2-3 personajes, valores educativos).

**Criterio de salida:** tabla de modelos elegidos con medidas reales; licencias revisadas; serie piloto definida.

### Fase 1 — MVP: un cuento animado de principio a fin (≈4-6 semanas)

**Alcance mínimo:**

- Núcleo: BD, cola con 3 carriles, orquestador con **un** flujo (cuento animado), pasarela LLM (Ollama + Anthropic), planificador de GPU básico y libro de costes.
- Roles: Dirección, Guionista (D), Revisor infantil/pedagógico, Storyboarder, Diseñador de recursos, Locución, Montaje, Subtítulos y QC técnico.
- Biblia de la serie piloto + hojas de modelo aprobadas.
- Animación por recortes básica: poses, parpadeo, bocas por visemas, paralaje y movimientos de cámara.
- Sala de control mínima: proyectos, cola de aprobación y costes.
- Publicación **manual**.

**Criterio de salida:** 3 episodios aprobados por ti; tiempo humano y coste por episodio medidos; ningún bucle sin control.

### Fase 2 — Calidad y reutilización (≈4-6 semanas)

- Biblioteca de recursos con búsqueda por metadatos; reutilización automática en el storyboard.
- Continuidad visual (embeddings + visión), QC narrativo/visual y Verificador.
- LoRA de los personajes principales (si las pruebas lo justifican).
- Empaquetado (títulos y miniaturas) y shorts derivados en 9:16.
- Lecciones de rol con aprobación.
- Decisión con datos: ¿enrutar algún rol de texto a la API para liberar GPU? ¿Hace falta más RAM?

**Criterio de salida:** coste y tiempo por episodio reducidos frente a la Fase 1; ≥50 % de recursos reutilizados por episodio (objetivo).

### Fase 3 — Más formatos y bucle de mejora (≈6-8 semanas)

- Canciones originales (ACE-Step 1.5, tras una prueba de calidad en español).
- Planos de vídeo generativo (Wan 2.2) con límite por episodio.
- Investigador de tendencias y Analista (APIs de YouTube Data y Analytics) → informe semanal a Dirección.
- Publicación por API con aprobación humana previa.
- Búsqueda semántica en la biblioteca.

### Fase 4 — Escala (solo si los datos lo justifican)

- Varias series en paralelo, calendario editorial.
- Migración a PostgreSQL y, si procede, segunda máquina o GPU alquilada para picos.
- Evaluar LangGraph u otras herramientas solo si aparecen flujos realmente dinámicos.

### Qué haría yo en la primera semana de desarrollo (tras tu aprobación)

1. Fase 0 completa, empezando por el banco de pruebas, porque condiciona todo lo demás.
2. Prototipo "de cartón" del renderizador: una escena con dos personajes estáticos, voz TTS, bocas por visemas y subtítulos, montada a mano desde un `timeline.json`. Si esta pieza convence visualmente, el resto del sistema tiene sentido. Si no, hay que replantear el estilo **antes** de construir la "empresa".
