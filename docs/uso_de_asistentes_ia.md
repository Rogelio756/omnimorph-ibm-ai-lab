# Cómo se usaron IBM Bob, Claude Code y Gemini

Omnimorph se construyó con **IBM Bob** como entorno central, que es lo que pide el laboratorio. **Claude Code** (Anthropic) y **Gemini** (Google, en Antigravity) se usaron como apoyo para diseñar, revisar e implementar partes concretas.

Cada sesión de trabajo, sea del asistente que sea, quedó registrada en [`bob_sessions/`](../bob_sessions/README.md).

> **La app no usa ninguno de estos asistentes.** El único modelo de lenguaje dentro de Omnimorph es **IBM Granite** (`ibm/granite-4-h-small`) en watsonx.ai: escribe la crónica y responde las preguntas tácticas abiertas del chat. Ni el código de producción ni la app llaman a Anthropic, OpenAI ni Google; el monitor M3 rechaza cualquier modelo que no sea un Granite autorizado. Bob, Claude y Gemini solo se usaron para construir el proyecto.

## Cómo se repartió el trabajo

El flujo habitual tenía cuatro pasos:

1. **Diseñar.** Claude Code o Bob (en modo Plan) analizan el problema y escriben un plano o encargo en [`blueprints/`](../blueprints/), con los pasos y cómo comprobar cada uno.
2. **Implementar.** Bob o Gemini construyen a partir de ese plano.
3. **Revisar.** Otro asistente revisa el resultado contra el código, los datos y la web, y anota correcciones.
4. **Aprobar.** El responsable técnico del equipo aprueba cada commit y cada push. Ningún asistente sube cambios por su cuenta.

Ejemplos de este flujo:

| Trabajo | Plano | Implementó | Revisó |
|---|---|---|---|
| Página Transmisión | `blueprints/transmision-blueprint.md` (Claude) | IBM Bob, sesión 36 | Claude |
| Chat confiable (fase 1) | `blueprints/fase1_chat_confiable.md` (Claude) | IBM Bob, sesión 30 | Claude (`blueprints/fase1_revision_claude.md`) |
| Modo prueba para el equipo | `blueprints/fase3_5_modo_prueba.md` (Claude) | IBM Bob, sesión 32 | Claude (`blueprints/fase3_5_revision_claude.md`) |
| Primera impresión de la web (fase 2) | `blueprints/fase2_primera_impresion.md` (Claude) | Gemini, sesión 31 | Claude |
| Percepción del partido de Costa Rica | `blueprints/encargo_gemini_percepcion_costa_rica.md` | Gemini, sesión 11 | Claude, sesión 12 |
| Experimento de dorsales | `blueprints/encargo_bob_dorsales.md` | IBM Bob, sesión 15 | Claude, sesión 16 |

## Qué hizo cada asistente

| Asistente | Papel principal | Sesiones de ejemplo |
|---|---|---|
| **IBM Bob** | Entorno central. Arrancó el proyecto: evaluación de `roboflow/sports`, pipeline unificado y los 9 monitores con Granite. Construyó páginas completas (Transmisión, Partido), las fases 1 y 3.5 del plan de mejoras y el experimento de dorsales. En modo Plan hizo la auditoría de requerimientos y el plano de estado del proyecto. | 01–05, 15, 18, 20, 23, 26, 30, 32, 36, 37 |
| **Claude Code** | Diseño y revisión: planos para Bob y Gemini, revisión de su trabajo contra el código y los datos, auditorías de cumplimiento y verificación de cifras. También implementó cambios concretos: las páginas Método y Operaciones (sesiones 19 y 22), las reglas del chat (40), la calibración del radar por líneas de la cancha (41), y las reglas del monitor M3 y la animación de la jugada (42). | 08–10, 12–13, 16, 19, 21–22, 24–25, 27–29, 33–35, 38–43 |
| **Gemini (Antigravity)** | Tareas largas con navegador o con mucha investigación: correr los 6 modelos de percepción sobre el clip, llenar la plantilla de datos del partido con 15 fuentes públicas, la página Partido y los ajustes de primera impresión revisados en escritorio y móvil. | 11, 14, 17, 31 |

La sesión 07 se trabajó con los tres y dejó la base para alternar entre ellos sin perder contexto.

## Por qué se usaron tres asistentes

- **Revisión cruzada.** Un asistente revisa lo que hizo otro. Así se encontraron errores que el propio autor no vio. Por ejemplo, en la sesión 29 se compararon las evaluaciones de la app hechas por Claude, Gemini y Bob con la misma guía (`evaluaciones/GUIA_EVALUACION.md`), y de ahí salió el plan de mejoras.
- **Presupuesto de Bob.** Las Bobcoins son limitadas: la primera cuenta se agotó y la cuenta Pro Plus llevaba 156 de 180 el 26/11 (ver sesión 37). Para cuidarlas, el diseño y la revisión se hicieron fuera de Bob y Bob se usó sobre todo para construir.
- **Continuidad.** Cuando Bob no estuvo disponible (error 525 de su servidor el 25/11, sesión 40), el trabajo siguió con Claude y Gemini sin detenerse.

## Cómo se mantuvo la continuidad entre asistentes

- **[`AGENTS.md`](../AGENTS.md):** reglas comunes para todos los asistentes. Solo IBM Granite en el producto, cero llaves en el código y qué archivos no se suben a Git.
- **[`bob_sessions/`](../bob_sessions/README.md):** cada asistente registra su sesión con número consecutivo y actualiza el índice. El siguiente lee la última entrada para retomar.
- **The Architect** (`tools/the-architect/`): la misma herramienta de planos disponible para Bob, Claude y Gemini.
- **Planos en [`blueprints/`](../blueprints/):** el encargo queda escrito, así que cualquier asistente puede implementarlo o revisarlo.

## Skills usadas

Las skills son instrucciones empaquetadas que un asistente carga para una tarea concreta. Estas son las que se usaron en el proyecto:

| Skill | Para qué | Quién la usó | Dónde está |
|---|---|---|---|
| **The Architect** | Diseñar planos de construcción con criterios de aceptación y documentar el código existente antes de cambiarlo (modo *brownfield*) | IBM Bob (plano *brownfield* del 10/11), Claude y Gemini | `tools/the-architect/`; comandos para Bob en `.bob/skills/architect*` y para Claude en `.claude/commands/` |
| **omnimorph-auditor** | Auditar el proyecto: sacar los requerimientos con su fuente, compararlos con el estado real del repo y proponer un plan de mejora | Se creó el 9/11 a partir de la auditoría de la sesión 20 (IBM Bob, modo Plan). Claude la usó en la auditoría de la sesión 38 y en la de entrega (`AUDIT_IBM_COMPLIANCE.md`) | `.bob/skills/`, `.claude/skills/` y `.agents/skills/omnimorph-auditor/` |
| **Nike Design System** ([uiuxskills.com](https://uiuxskills.com/library/nike-2), licencia MIT; no está afiliado a Nike) | Referencia visual para el diseño de la web: un sistema de diseño con su guía (`design.md`) y una instrucción para que el asistente la aplique | El equipo, como base del mockup aprobado del 4/11. `dashboard/DESIGN.md` adapta esa base a un tablero oscuro: fondo `#111111`, texto blanco, botones en píldora, sin color de marca en la interfaz. No se copiaron sus tokens ni componentes | No se guardó en el repositorio; el sistema propio está en `dashboard/DESIGN.md` |
| **developing-with-streamlit** | Construir el primer tablero en Streamlit (`implementacion/dashboard/`), antes de pasar a la web actual | Claude, en las primeras sesiones (4/11) | Viene incluida en el paquete `streamlit`; no se copia al repositorio |

**Motor `omnimorph-engine`.** En el plan del 2/11 el motor matemático se llamaba «skill `omnimorph-engine`» porque iba a publicarse como herramienta de watsonx Orchestrate. No es una skill de asistente: es el código de `implementacion/cloud_tool/omnimorph_engine.py`. Su especificación original está en `02_documentacion_omnimorph/SPEC_MOTOR_OMNIMORPH.md` y su fundamento, en [`REFERENCIAS.md`](../REFERENCIAS.md).

## Límites y reglas que se respetaron

- **Datos del proyecto.** Ningún asistente recibió llaves ni contraseñas. Las corridas con credenciales de watsonx las ejecutó la persona responsable, no el asistente.
- **Revisión humana.** Todo lo que publica la app (cifras, crónica, respuestas del chat) se revisó contra el video y los datos. Por ejemplo, los 8 tramos de la crónica se revisaron a mano (sesión 42).
- **Exportaciones oficiales de Bob.** Están en `bob_sessions/` junto con las capturas de consumo de Bobcoins, como pide el laboratorio. Las sesiones de Claude y Gemini se documentan con reportes propios en la misma carpeta.
