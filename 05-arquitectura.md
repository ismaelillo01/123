# 7-10. Arquitectura, comunicación, memoria y recursos

> Parte de la [Propuesta técnica de AI Studio](README.md).

## 7. Arquitectura general

### 7.1 Principios

1. **Flujo determinista con pasos inteligentes.** El *qué toca ahora* lo decide el código y el *cómo hacerlo bien*, la IA.
2. **Contratos tipados.** Toda entrada y salida entre componentes es JSON validado con un esquema. No hay texto libre entre trabajadores.
3. **Referencias en lugar de copias.** Los mensajes citan IDs de artefactos y nunca copian su contenido.
4. **Idempotencia y caché.** Cada paso tiene una huella (`hash` de entradas + modelo + parámetros). Si ya existe un resultado aprobado con esa huella, no se repite.
5. **Una GPU, un "dueño" a la vez.** El planificador de recursos concede la GPU por turnos.
6. **Humano en los puntos irreversibles.**
7. **Pocas piezas.** Todo corre en una sola máquina Windows sin Docker obligatorio.

### 7.2 Diagrama de componentes

```mermaid
flowchart LR
    subgraph UI["Sala de control (FastAPI + HTMX)"]
        U1[Proyectos] --- U2[Cola de aprobación] --- U3[Incidencias] --- U4[Biblioteca] --- U5[Costes]
    end

    subgraph CORE["Núcleo (Python)"]
        ORQ[Orquestador<br/>máquina de estados por formato]
        COLA[(Cola de tareas<br/>carriles gpu / cpu / api)]
        REC[Gestor de recursos<br/>GPU lease · presupuestos]
        CTX[Constructor de contexto<br/>paquetes por rol]
        GW[Pasarela LLM]
        REG[Registro de roles<br/>roles/*.yaml]
    end

    subgraph DATA["Datos"]
        DB[(SQLite<br/>proyectos · tareas · decisiones · costes)]
        FS[(Almacén de ficheros<br/>sha256)]
        GIT[(Git<br/>biblias · prompts · checklists · flujos)]
    end

    subgraph ENGINES["Motores"]
        OLL[Ollama<br/>LLM locales]
        API[API Anthropic<br/>Dirección]
        CUI[ComfyUI<br/>imagen / vídeo]
        TTS[Servicio TTS<br/>Qwen3-TTS]
        ASR[faster-whisper / WhisperX]
        REN[Remotion + FFmpeg]
    end

    UI <--> ORQ
    ORQ <--> COLA
    COLA --> REC
    REC --> OLL & CUI & TTS & ASR
    ORQ --> CTX --> GW
    GW --> OLL & API
    REG --> CTX
    ORQ <--> DB
    CUI & TTS & REN --> FS
    CTX --> GIT
    COLA --> REN
```

### 7.3 Módulos del núcleo

| Módulo | Problema que resuelve | Quién lo usa | Entrada | Salida |
|---|---|---|---|---|
| **Orquestador** | Saber qué paso sigue en cada proyecto | Todos | Estado del proyecto + resultado del paso | Nuevas tareas, cambio de estado o escalado |
| **Cola de tareas** | Ejecutar trabajo en orden, con reintentos y sin duplicados | Orquestador | Tarea (contrato) | Resultado o error |
| **Gestor de recursos** | Evitar que dos trabajos compitan por la VRAM y respetar los presupuestos | Cola | Petición de GPU (modelo, VRAM estimada) | Concesión, espera o rechazo |
| **Constructor de contexto** | Dar a cada rol **solo** la información que necesita | Pasarela LLM | Rol + tarea + IDs de artefactos | Prompt final (instrucciones del rol + datos mínimos) |
| **Pasarela LLM** | Abstraer el proveedor (local o API), forzar el esquema y medir el coste | Roles L y D | Rol, contexto, esquema | JSON validado + uso (tokens, tiempo, coste) |
| **Registro de roles** | Definir trabajadores sin tocar código | Constructor de contexto | `roles/*.yaml` | Perfiles cargados |
| **Adaptadores de motores** | Hablar con ComfyUI, TTS, ASR y el renderizador | Cola | Parámetros del trabajo | Ficheros en el almacén + metadatos |

### 7.4 Estructura de carpetas prevista (orientativa)

```text
IAEmpresa/
  docs/                 ← esta propuesta
  studio/               ← código del núcleo (Python)
    core/               (orquestador, cola, recursos, contexto, gateway)
    engines/            (adaptadores ComfyUI, TTS, ASR, render)
    qc/                 (comprobaciones automáticas)
    ui/                 (FastAPI + plantillas)
  roles/                ← fichas YAML de cada rol
  schemas/              ← esquemas JSON de entregables
  checklists/           ← checklists de revisión (Markdown)
  pipelines/            ← flujos por formato (YAML)
  series/<serie>/       ← biblia de la serie (personajes, mundo, estilo, voces)
  render/               ← proyecto Remotion (plantillas de animación)
  comfy_workflows/      ← flujos de ComfyUI exportados en formato API
  storage/              ← ficheros generados (fuera de Git)
```

---

## 8. Sistema de comunicación entre agentes

### 8.1 Modelo: pizarra + órdenes de trabajo

Los trabajadores **no hablan entre sí**. Se comunican a través de la base de datos (patrón de "pizarra") mediante tres tipos de documento:

1. **Orden de trabajo** (orquestador → rol)
2. **Entregable** (rol → orquestador)
3. **Incidencia** (rol → superior), para pedir corrección, informar de un problema o pedir ayuda

```json
// Orden de trabajo
{
  "id": "T-0142",
  "proyecto": "P-0007",
  "rol": "storyboarder",
  "paso": "storyboard",
  "entradas": {"guion": "A-0311", "catalogo_recursos": "A-0300"},
  "salida_schema": "schemas/storyboard.json",
  "entrega_a": "coordinacion",
  "presupuesto": {"max_tokens_salida": 6000, "max_intentos": 2},
  "huella": "sha256:…",
  "intento": 1
}
```

```json
// Entregable
{
  "orden": "T-0142",
  "estado": "completado",            // completado | completado_con_reservas | bloqueado
  "artefactos": ["A-0315"],
  "resumen": "24 planos; 19 reutilizan recursos existentes; 5 recursos nuevos.",
  "incidencias": []
}
```

```json
// Incidencia
{
  "origen": "T-0150",
  "tipo": "solicitud_correccion",    // solicitud_correccion | problema | duda | ayuda
  "severidad": "alta",
  "dirigida_a": "guionista",
  "descripcion": "Escena 4: el lobo amenaza con 'comerse' al conejo; excesivo para 3-5 años.",
  "referencia": {"artefacto": "A-0311", "fragmento": "escena 4, línea 3"},
  "propuesta": "Sustituir la amenaza por un malentendido cómico."
}
```

### 8.2 Reglas que evitan las conversaciones interminables y la duplicación

| Regla | Efecto |
|---|---|
| Solo el **orquestador crea tareas**; un rol no puede encargarse trabajo a sí mismo ni a otros | No hay cadenas de agentes que se autoalimentan |
| Cada paso tiene **`max_intentos`** (por defecto, 2 automáticos) | Después se escala: rol → Dirección → humano |
| **Detector de bucle:** si la misma incidencia (por huella del texto y del fragmento) reaparece tras una corrección, se escala de inmediato | Evita los ciclos guionista ↔ revisor |
| **Caché por huella** | No se regenera lo ya aprobado |
| **Presupuesto por proyecto** (API y GPU) con corte duro | Un proyecto descontrolado se detiene y avisa |
| **Tiempo máximo por tarea** | Las tareas colgadas se reintentan o se marcan como fallidas |
| Los mensajes **citan artefactos** y no copian su contenido | Contextos pequeños y sin divergencias de versión |

### 8.3 Cadena de escalado

```text
Trabajador local ──(2 intentos fallidos o severidad alta)──▶ Dirección General
Dirección General ──(duda de criterio, riesgo legal o de seguridad, gasto extra)──▶ Productor humano
```

Dirección puede **intervenir en cualquier departamento** con tres acciones: reasignar una tarea, emitir una orden de corrección con instrucciones o cambiar el estado del proyecto (pausar, cancelar o replanificar).

### 8.4 Qué recibe Dirección (y qué no)

Dirección **nunca** recibe trabajo en bruto, salvo el guion que escribe ella misma. Recibe **resúmenes estructurados** (*digest*) generados por `local.general`:

```json
{
  "proyecto": "P-0007",
  "estado": "revision_guion",
  "semaforo": "ambar",
  "hechos": ["2 incidencias de adecuación corregidas", "1 afirmación dudosa sin resolver"],
  "decision_requerida": "¿Mantener el dato 'los pulpos tienen tres corazones'? Fuente adjunta.",
  "opciones": ["mantener", "eliminar", "reformular"],
  "coste_acumulado": {"api_usd": 0.18, "gpu_min": 12}
}
```

---

## 9. Sistema de memoria

| Capa | Contenido | Dónde | Quién la escribe | Quién la lee |
|---|---|---|---|---|
| **Memoria de proyecto** | Estado, tareas, entregables, incidencias, **historial de decisiones** (quién, qué, por qué), costes | SQLite | Orquestador y roles | Todos (a través del constructor de contexto) |
| **Biblia de la serie** | Personajes (personalidad, forma de hablar, ficha visual, ficha de voz), mundo, tono, reglas pedagógicas, episodios anteriores (resumen) | `series/<serie>/` en Git | Dirección propone y el humano aprueba | Guionista, Storyboarder, Revisores, Diseñador |
| **Biblioteca de recursos** | Imágenes, poses, expresiones, fondos, audios y música, con metadatos: personaje, tipo, estado (aprobado o candidato), **procedencia** (modelo, versión, licencia, prompt, semilla) y embeddings | Almacén + SQLite | Diseñador y Continuidad | Storyboarder (reutilización), Montaje |
| **Memoria de rol** | "Lecciones aprendidas" concretas (por ejemplo: "el revisor marcaba como peligrosa cualquier mención a cocinar; aclarado que con un adulto está bien") | `roles/<rol>.lecciones.md` en Git | Propuestas por Dirección, **aprobadas por el humano** | Ese rol (se inyecta en su prompt) |
| **Memoria de canal** | Informes semanales del analista: qué funciona y qué no | SQLite + Markdown | Analista | Dirección |
| **Caché de resultados** | Huella → artefacto | SQLite | Cola | Cola |

**Decisiones de diseño:**

- **La memoria de los agentes no se modifica sola.** Las lecciones se proponen y se aprueban. Así se evita que un error se convierta en "conocimiento".
- **Sin base vectorial en la Fase 1.** Con pocos cientos de recursos basta con filtrar por metadatos (personaje, pose, expresión). La búsqueda semántica (`sqlite-vec` o LanceDB) llega cuando la biblioteca la necesite (Fase 3).
- **Memoria compartida = BD + biblia. Memoria individual = perfil + lecciones del rol.** Ningún agente guarda historial conversacional entre tareas: cada tarea empieza con un contexto limpio construido a medida, lo que reduce los tokens y los errores.

---

## 10. Gestión de recursos del hardware

### 10.1 Presupuesto de VRAM (16 GB)

Reservo **~1,5-2 GB** para el sistema, el escritorio y la fragmentación. Quedan unos **14 GB útiles**.

| Modo de GPU | Qué hay cargado | VRAM aprox. | Comentario |
|---|---|---|---|
| `TEXTO` | `local.general` (Qwen3.5-9B Q4) + `local.ligero` (Qwen3.5-2B) | ~8-10 GB con KV | Pueden convivir |
| `IMAGEN` | ComfyUI con Qwen-Image-Edit (GGUF/FP8) **o** Z-Image-Turbo | ~10-16 GB | **En exclusiva**: se descargan los LLM |
| `VOZ` | Qwen3-TTS 1.7B + faster-whisper | ~8-11 GB (estimación) | Puede convivir con `local.ligero` |
| `MÚSICA` | ACE-Step 1.5 base | <4 GB (según paper) | Puede convivir con TTS |
| `VIDEO_IA` | Wan 2.2 (5B, o 14B cuantizado con descarga) | Todo | En exclusiva, en lotes nocturnos |
| `RENDER` | Remotion (navegador) + FFmpeg con NVENC | Bajo/moderado | Puede compartir con `TEXTO` |

*(Las cifras de imagen, voz y vídeo proceden de fuentes comunitarias con discrepancias; se medirán en la Fase 0.)*

### 10.2 Planificador de GPU ("lease")

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> TEXTO: tareas LLM pendientes
    IDLE --> IMAGEN: lote de imágenes
    IDLE --> VOZ: lote de locución
    TEXTO --> IMAGEN: cola de texto vacía o umbral de espera de imagen
    IMAGEN --> VOZ
    VOZ --> TEXTO
    IMAGEN --> IDLE
    VOZ --> IDLE
    TEXTO --> IDLE
    IDLE --> VIDEO_IA: ventana nocturna
    VIDEO_IA --> IDLE
```

Reglas:

1. Cada tarea de GPU declara **modo, modelo y VRAM estimada**. El planificador agrupa por modo para **minimizar los cambios de modelo**: es mejor generar 40 imágenes seguidas que alternar texto e imagen 40 veces.
2. **Cambio de modo = descarga explícita:** `keep_alive: 0` en Ollama, `/free` en ComfyUI y liberación del proceso TTS. Después se comprueba con NVML que la VRAM ha bajado antes de conceder la GPU al siguiente modo.
3. **Política anti-inanición:** ninguna tarea espera más de *N* minutos. Si pasa ese tiempo, fuerza el cambio de modo.
4. **Medición real:** cada trabajo registra la VRAM máxima observada, y con esos datos se ajustan las estimaciones.
5. **Si falta memoria (OOM):** un reintento con la variante más ligera del modelo (por ejemplo, GGUF Q4); si vuelve a fallar, se crea una incidencia.
6. **Ventana nocturna** para el vídeo generativo y los renders largos.

### 10.3 CPU y RAM

- El carril `cpu` (FFmpeg, comprobaciones, alineación con WhisperX en CPU si la GPU está ocupada) admite **varios trabajos en paralelo**, limitados por núcleos y RAM.
- **Límite de RAM del sistema** configurable según la cantidad real (32 o 64 GB) para evitar que la descarga a RAM de ComfyUI o los MoE agote la memoria.

### 10.4 Sobre comprar hardware

No se recomienda ninguna compra antes de la Fase 2. Criterio de decisión:

- **Más RAM (64 GB)** solo si el banco de pruebas demuestra que un MoE grande (Gemma 4 26B, Qwen4-35B-A3B) aporta una mejora clara de calidad que justifique su coste, o si el vídeo generativo resulta imprescindible.
- **Segunda GPU o alquiler en la nube** solo si el libro de costes muestra que la GPU está saturada y que el límite de producción es la GPU y no la revisión humana. Para picos puntuales, alquilar es probablemente más barato que comprar (**precios no verificados**).
