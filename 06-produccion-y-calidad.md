# 11-12. Flujo de producción y estrategia de calidad

> Parte de la [Propuesta técnica de AI Studio](README.md).

## 11. Flujo completo de producción de un vídeo

Ejemplo: **episodio de cuento animado de 4-5 minutos** de una serie existente. Entre corchetes se indica quién ejecuta cada paso (T = código, L = modelo local, D = Dirección, G = modelo generativo, H = humano).

```mermaid
flowchart TD
    A[1. Idea y brief] --> B[2. Dosier de investigación]
    B --> C[3. Guion]
    C --> D{4. Revisión de guion}
    D -- cambios --> C
    D -- ok --> E[5. Storyboard / lista de planos]
    E --> F[6. Resolución de recursos<br/>reutilizar o generar]
    F --> G{¿Recurso nuevo clave?}
    G -- sí --> H1[Aprobación humana del recurso]
    G -- no --> I
    H1 --> I[7. Locución + verificación ASR]
    I --> J[8. Música y efectos]
    J --> K[9. Línea de tiempo + lipsync]
    K --> L[10. Render 16:9]
    L --> M{11. QC automático}
    M -- falla --> K
    M -- ok --> N[12. Empaquetado<br/>título, descripción, miniatura, subtítulos]
    N --> O{13. Aprobación humana final}
    O -- rechazo con notas --> X[Orden de corrección]
    X --> C & E & K
    O -- aprobado --> P[14. Publicación]
    P --> Q[15. Derivar shorts 9:16]
    P --> R[16. Análisis de rendimiento]
```

| # | Paso | Quién | Entrada → Salida | Puntos de control |
|---|---|---|---|---|
| 1 | Idea y brief | D (+L investigador en la Fase 3) | Pool de ideas, biblia, histórico del canal → **brief**: objetivo, edad, mensaje educativo, duración, personajes, formato | Dirección comprueba la variedad frente a los episodios anteriores (riesgo de "contenido no auténtico") |
| 2 | Dosier | L (+D) | Brief → afirmaciones educativas con fuente | Las afirmaciones dudosas se escalan |
| 3 | Guion | **D** | Brief + biblia + dosier → guion estructurado (escenas, diálogos por personaje, acotaciones, duración estimada) | Esquema JSON |
| 4 | Revisión de guion | L (checklists), con escalado a D | Guion → informes de edad/seguridad, pedagogía, hechos y políticas | Máximo 2 iteraciones automáticas; después, Dirección decide |
| 5 | Storyboard | L | Guion + catálogo de la biblioteca → lista de planos (personaje, pose, expresión, fondo, cámara, duración, **recurso existente o nuevo**) | Validación de esquema y de referencias a la biblioteca |
| 6 | Recursos | L (prompts) + G (ComfyUI) + T/L (continuidad) | Peticiones de recurso nuevo → candidatas → selección | Umbral de parecido; **un personaje o fondo nuevo importante requiere aprobación humana** |
| 7 | Locución | G (TTS) + T (ASR) | Diálogos + fichas de voz → una pista por línea | Si la WER supera el umbral, se regenera solo esa línea (máximo 3 veces; luego incidencia) |
| 8 | Música y efectos | T (+G) | Storyboard → selección en la biblioteca con licencia registrada | — |
| 9 | Línea de tiempo | T | Planos + duraciones reales + visemas → `timeline.json` | La duración total debe estar dentro de ±10 % del objetivo |
| 10 | Render | T (Remotion + FFmpeg) | Timeline → MP4 | — |
| 11 | QC automático | T + L(visión) | MP4 → informe de QC | Bloqueante si falla una medida objetiva |
| 12 | Empaquetado | L (variantes) + G (miniatura) + D (elección) | Guion, fotogramas → 3-5 títulos, descripción, etiquetas, 2-3 miniaturas, SRT | Checklist de políticas (título no engañoso, sin "clickbait" para niños) |
| 13 | **Aprobación final** | **H** | Vídeo + resumen de QC + metadatos → aprobado o rechazado con notas | Obligatoria, sin excepción |
| 14 | Publicación | H (Fase 1) / T + H (Fase 3) | Paquete aprobado → vídeo programado, marcado "made for kids" | El humano confirma los ajustes de audiencia y las divulgaciones |
| 15 | Shorts | L (selección de momentos) + T (re-render 9:16) | Timeline + marcas de escena → 1-3 shorts | Pasan por QC y aprobación (lote rápido) |
| 16 | Análisis | T + L → D | API de YouTube Analytics → informe semanal | Alimenta los briefs futuros |

### 11.1 Otros formatos (misma maquinaria, distinta plantilla de flujo)

| Formato | Diferencias con el flujo base |
|---|---|
| **Historia educativa** | Más peso en los pasos 2 y 4 (verificación); un personaje "presentador" recurrente |
| **Serie animada** | Igual que el base, con biblia de continuidad entre episodios (resúmenes de capítulos anteriores en la biblia) |
| **Canción original** | Paso 3 = letra + estructura (D). Paso 7 = generación de canción (ACE-Step) en lugar de TTS. Paso 9 sincroniza la animación con el tempo y los subtítulos tipo karaoke |
| **Vídeo largo (15-30 min)** | Recopilación de episodios + transiciones, o episodio largo dividido en actos. Sale casi gratis si la biblioteca es buena |
| **Short nativo** | Guion de 30-60 s, plantilla vertical, ritmo más rápido |

### 11.2 Lo que **no** hace el flujo

- No publica sin aprobación humana.
- No regenera recursos aprobados salvo petición explícita.
- No inventa personajes nuevos sin pasar por la biblia y por la aprobación humana.

---

## 12. Estrategia de control de calidad

### 12.1 Defensa en capas

```text
Capa 1: Prevención   → biblia, checklists dentro del prompt del guionista, esquemas JSON
Capa 2: Medición     → comprobaciones objetivas (audio, vídeo, WER, sincronía, similitud)
Capa 3: Juicio IA    → revisores locales con checklist; escalado a Dirección
Capa 4: Humano       → aprobación de recursos clave y del vídeo final
```

Cuanto antes se detecta un error, más barato es corregirlo. Un problema de edad en el guion cuesta céntimos; en el vídeo renderizado, horas de GPU. Por eso la revisión más intensa se hace sobre el **guion y el storyboard**, antes de gastar GPU.

### 12.2 Matriz de comprobaciones

| Aspecto | Dónde | Cómo | ¿Bloquea? |
|---|---|---|---|
| Coherencia narrativa | Guion, storyboard | `local.general` con checklist (personajes coherentes con la biblia, causa-efecto, final claro) | Sí, si la severidad es alta |
| Adecuación a la edad | Guion | Checklist por tramo de edad (vocabulario, duración de escenas, miedo, conflicto) | Sí |
| Corrección educativa | Guion | Extracción de afirmaciones → verificación con fuente; las dudosas van a Dirección | Sí |
| Seguridad infantil | Guion, storyboard, miniatura | Checklist (conductas imitables peligrosas, estereotipos, sustos, comercialismo) | Sí |
| Derechos y licencias | Recursos, música, modelos | **Registro de procedencia** obligatorio en cada artefacto; lista blanca de modelos y licencias; ningún personaje o marca de terceros (checklist + revisión humana) | Sí |
| Continuidad visual | Recursos, fotogramas | Similitud de embeddings frente a la referencia + `local.vision` | Sí, por debajo del umbral |
| Calidad de imagen | Recursos | `local.vision`: manos, texto ilegible, artefactos | Sí |
| Calidad de audio | Pistas y mezcla | Sonoridad integrada y pico real dentro del objetivo (por ejemplo, en torno a −14 LUFS y ≤ −1 dBTP, objetivos habituales para plataformas; **confirmar los valores**), sin saturación, sin silencios inesperados | Sí |
| Fidelidad de la locución | Pistas | WER frente al guion (umbral a calibrar) | Sí |
| Sincronización | Timeline | La sincronía es exacta por construcción; QC comprueba la deriva y la alineación de los subtítulos | Sí |
| Subtítulos | SRT | Texto idéntico al guion, duración y caracteres por línea dentro de los límites | Sí |
| Políticas de YouTube | Paquete final | Checklist: made for kids, principios de calidad infantil, título y miniatura no engañosos, sin comercialismo, divulgación de contenido sintético cuando proceda | **Revisión humana** |
| **Variación entre episodios** | Brief y guion | Similitud del nuevo guion con los anteriores (embeddings o solapamiento) por encima de un umbral → aviso a Dirección | Aviso |

### 12.3 Aprobaciones humanas (mínimas, pero obligatorias)

| Momento | Qué se aprueba | Frecuencia |
|---|---|---|
| Creación de una serie | Biblia, personajes y voces | Una vez por serie |
| Recurso nuevo clave | Personaje nuevo, nueva hoja de modelo, escenario principal | Ocasional |
| Vídeo final | Vídeo + metadatos + miniatura | Siempre |
| Cambios de política del sistema | Lecciones de rol, presupuestos, umbrales | Ocasional |

**Objetivo de diseño:** que la revisión final de un vídeo de 5 minutos se haga en unos 10-15 minutos de tiempo humano gracias al resumen de QC. Es un objetivo, no una medición; se medirá en la Fase 1.

### 12.4 Límites que evitan el descontrol

| Límite | Valor inicial propuesto (ajustable) |
|---|---|
| Iteraciones automáticas por paso | 2 |
| Regeneraciones de una línea de voz | 3 |
| Candidatas por recurso nuevo | 4 |
| Presupuesto de API por vídeo | 2 $ (corte duro) |
| Presupuesto de API mensual | 50 $ (corte duro + aviso al 80 %) |
| Minutos de GPU por vídeo | A fijar tras medir en la Fase 1 |
| Segundos de vídeo generativo por episodio (Fase 3) | 10-20 s |
