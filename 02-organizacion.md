# 2-3. Organigrama, departamentos y trabajadores

> Parte de la [Propuesta técnica de AI Studio](README.md).

## 2.1 Principio de diseño: no todo "trabajador" es un agente

La lista inicial tiene unos 30 puestos. Convertir cada uno en un agente LLM con su propio modelo multiplicaría el consumo de memoria, las llamadas y los puntos de fallo sin mejorar la calidad. Propongo una regla de asignación con cuatro niveles:

| Nivel | Quién lo hace | Cuándo | Ejemplo |
|---|---|---|---|
| **T — Herramienta** | Código determinista (sin IA o con IA no generativa) | Hay una respuesta correcta y comprobable | Medir el volumen del audio, alinear subtítulos, montar la línea de tiempo |
| **L — Local** | Modelo local pequeño con perfil de rol, checklist y esquema JSON | Hace falta criterio acotado o generar texto estructurado | Desglosar un guion en planos, revisar la adecuación a la edad, redactar prompts de imagen |
| **D — Dirección** | IA potente por API | Hace falta gusto, estrategia o razonamiento difícil | Elegir qué producir, escribir o pulir el guion, arbitrar conflictos |
| **H — Humano** | Productor ejecutivo (tú) | Decisiones irreversibles o de responsabilidad | Aprobar la biblia de la serie, los personajes nuevos y la publicación |

Además, los **modelos generativos de medios (G)**, como los de imagen, voz o música, no son "agentes". Son herramientas pesadas que un rol invoca.

**Un mismo modelo local sirve a varios roles.** Lo que distingue a un trabajador es su *perfil*: instrucciones, checklist, esquema de salida, contexto y herramientas. El nombre del modelo no lo distingue. La justificación está en [03](03-modelos-locales.md), §4.5.

## 2.2 Organigrama propuesto (versión inicial)

```mermaid
flowchart TD
    H["👤 Productor ejecutivo (humano)<br/>aprueba biblia, personajes, publicación, presupuestos"]
    D["🧠 Dirección General (API)<br/>estrategia · guion · arbitraje · revisión de resúmenes"]
    C["⚙️ Coordinación de producción (código)<br/>orquestador · colas · presupuestos · GPU"]

    H --> D
    D --> C

    C --> DES["📚 Desarrollo<br/>Investigador · Guionista · Storyboarder"]
    C --> CUM["🛡️ Cumplimiento<br/>Revisor infantil/pedagógico · Verificador · Políticas"]
    C --> ART["🎨 Arte<br/>Diseñador de recursos · Continuidad visual"]
    C --> PRO["🎬 Producción AV<br/>Locución · Sonido/Música · Montaje · Subtítulos"]
    C --> QC["✅ Calidad<br/>QC técnico · QC narrativo/visual"]
    C --> PUB["📈 Publicación y análisis<br/>Empaquetado (títulos/miniaturas) · Analista"]

    QC --> H
```

Son **6 departamentos y 16 roles** (más Dirección). Un rol es un perfil, no un proceso, y la mayoría comparten el mismo modelo local.

### ¿Por qué hay una "Coordinación" que no es una IA?

En la propuesta original, el coordinador de proyectos y el planificador de producción serían agentes. Propongo que sean **el propio orquestador**: una máquina de estados que sabe qué paso sigue, qué hace falta y cuánto presupuesto queda. Planificar un vídeo cuyo flujo ya conocemos no requiere razonamiento de LLM, y hacerlo por código elimina los bucles y la duplicación de trabajo. Cuando hace falta replanificar, el orquestador **escala a Dirección**.

## 2.3 Correspondencia con los puestos propuestos

| Puesto propuesto | Rol en esta propuesta | Nivel | Comentario |
|---|---|---|---|
| Director general | Dirección General | D | |
| Coordinador de proyectos | Coordinación (orquestador) | T | Máquina de estados |
| Planificador de producción | Coordinación (orquestador) | T | Plantillas de flujo por formato |
| Investigador de tendencias | Investigador | L + T | API de YouTube + resumen local |
| Investigador de contenido educativo | Investigador | L (+D) | Dirección valida los datos sensibles |
| Creativo | Dirección General | D | La ideación es estrategia y gusto |
| Guionista | Guionista | D (borrador L opcional) | Ver [03](03-modelos-locales.md) |
| Especialista en narrativas infantiles | Integrado en Guionista + checklist del Revisor infantil | D/L | |
| Asesor pedagógico | Revisor infantil/pedagógico | L | Checklist pedagógica |
| Revisor de adecuación por edades | Revisor infantil/pedagógico | L | Misma pasada, otro apartado |
| Verificador de información | Verificador | L → D | Escala a Dirección las afirmaciones dudosas |
| Revisor de seguridad infantil | Revisor infantil/pedagógico | L | |
| Director artístico | Humano + Dirección (biblia visual) | H/D | Decisión de identidad: no delegable al principio |
| Diseñador de personajes | Diseñador de recursos | L + G | El LLM redacta los prompts y ComfyUI genera |
| Diseñador de escenarios | Diseñador de recursos | L + G | |
| Especialista en continuidad visual | Continuidad visual | T + L(visión) | Embeddings + modelo de visión |
| Director de producción | Coordinación | T | |
| Generador de imágenes | Herramienta del Diseñador | G | ComfyUI |
| Animador | Montaje (motor de animación por recortes) | T | Plantillas de movimiento, no LLM |
| Locutor | Locución | G + T | TTS + verificación por ASR |
| Diseñador de sonido | Sonido/Música | T + G | Biblioteca de efectos + generación de música |
| Editor de vídeo | Montaje | T | Línea de tiempo → render |
| Especialista en subtítulos | Subtítulos | T | Alineación forzada (el texto ya se conoce) |
| Revisor de guiones | Revisor infantil/pedagógico + Dirección | L/D | |
| Revisor audiovisual | QC narrativo/visual | L(visión) | |
| Verificador de audio y sincronización | QC técnico | T | Medidas objetivas |
| Responsable de calidad final | **Humano** (con resumen de QC) | H | Aprobación obligatoria |
| Especialista en títulos y miniaturas | Empaquetado | L + G + D | Local genera variantes y Dirección elige |
| Responsable de publicación | Empaquetado + humano | T + H | Subida manual en la Fase 1 |
| Analista de estadísticas | Analista | T + L | API de YouTube Analytics + resumen |
| Investigador de rendimiento del canal | Analista + Dirección | L/D | Informe semanal |

## 2.4 Ficha de cada rol

Cada rol se definirá en un archivo de configuración versionado (`roles/<rol>.yaml`) con estos campos, que responden a lo que pide el enunciado (función, responsabilidades, límites, información que necesita, formato de entrega y destinatario):

```yaml
id: revisor_infantil
nombre: Revisor infantil y pedagógico
departamento: cumplimiento
nivel: L                      # T | L | D | H
modelo: local.general         # alias lógico, no un nombre de modelo concreto
funcion: >
  Comprobar que un guion o storyboard es adecuado para la edad objetivo,
  seguro y pedagógicamente correcto.
responsabilidades: [adecuacion_edad, seguridad_infantil, correccion_pedagogica]
limites:
  - No reescribe el guion; solo señala problemas y propone cambios concretos.
  - No decide publicar ni descartar un proyecto.
entradas: [guion, ficha_publico_objetivo, biblia_serie.tono]
salida_schema: schemas/informe_revision.json
entrega_a: coordinacion
escala_a: direccion           # si hay un problema grave o de duda
presupuesto: {max_tokens_salida: 2000, max_intentos: 2}
checklists: [checklists/edad_3_6.md, checklists/seguridad_infantil.md]
```

### Resumen de roles

| Rol | Recibe | Produce (JSON validado) | Entrega a |
|---|---|---|---|
| **Dirección General** (D) | Resúmenes estructurados, propuestas, incidencias escaladas | Briefs, guiones, decisiones con justificación, órdenes de corrección | Coordinación |
| **Investigador** (L+T) | Tema o nicho, datos de la API de YouTube, fuentes educativas | Dosier de ideas con fuentes; dosier educativo con afirmaciones verificables | Dirección |
| **Guionista** (D) | Brief, biblia de la serie, dosier | Guion estructurado (escenas, diálogos por personaje, acotaciones) | Coordinación → Cumplimiento |
| **Storyboarder** (L) | Guion aprobado, catálogo de recursos existentes | Lista de planos: personajes, pose, expresión, fondo, cámara, duración y recurso reutilizado o nuevo | Coordinación |
| **Revisor infantil/pedagógico** (L) | Guion o storyboard + checklists | Informe: aprobado / cambios requeridos, con severidad y cita del fragmento | Coordinación |
| **Verificador** (L→D) | Afirmaciones factuales extraídas del guion | Cada afirmación marcada como verificada, dudosa o falsa, con fuente | Coordinación / Dirección |
| **Revisor de políticas** (L) | Guion, metadatos y miniatura | Checklist de políticas de YouTube y de "made for kids" | Coordinación |
| **Diseñador de recursos** (L+G) | Petición de recurso + biblia visual | Prompts, imágenes candidatas y metadatos de procedencia | Continuidad |
| **Continuidad visual** (T+L) | Candidatas + referencias aprobadas | Puntuación de parecido, defectos detectados y selección | Coordinación / Humano (si es un recurso nuevo clave) |
| **Locución** (G+T) | Diálogos + ficha de voz de cada personaje | Pistas de audio por línea y tasa de error frente al texto | Montaje |
| **Sonido/Música** (T+G) | Storyboard + biblioteca | Selección de música y efectos (o canción generada) con licencias | Montaje |
| **Montaje** (T) | Storyboard + audios + recursos | Línea de tiempo (JSON) y render 16:9 / 9:16 | QC |
| **Subtítulos** (T) | Guion + audio final | SRT/VTT alineados | Montaje / QC |
| **QC técnico** (T) | Render final | Informe de mediciones (volumen, resolución, cortes, sincronía) | Coordinación |
| **QC narrativo/visual** (L) | Fotogramas clave + guion | Informe de coherencia y defectos visuales | Coordinación |
| **Empaquetado** (L+G+D) | Guion, fotogramas, biblia | Variantes de título, descripción, etiquetas y miniaturas; Dirección elige | Humano |
| **Analista** (T+L) | Estadísticas del canal | Informe semanal con datos y lecturas | Dirección |

## 2.5 Cómo crecerá la organización

- **Fase 1:** Dirección, Guionista, Storyboarder, Revisor infantil/pedagógico, Diseñador de recursos, Locución, Montaje, Subtítulos, QC técnico y aprobación humana.
- **Fase 2:** Continuidad visual, QC narrativo/visual, Verificador, Empaquetado y Sonido/Música con biblioteca.
- **Fase 3:** Investigador de tendencias, Analista, canciones y planos de vídeo generativo.

Un rol nuevo se añade creando su ficha YAML, su esquema y, si hace falta, su herramienta. No exige cambiar el núcleo.
