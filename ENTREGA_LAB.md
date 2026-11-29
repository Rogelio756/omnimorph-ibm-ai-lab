# Entrega al IBM SkillsBuild AI Experiential Learning Lab

Estos son los textos que el equipo envía en el formulario de la competencia (*ell-mexico-2h26*). Se publican aquí, igual que en el formulario, para que cualquiera pueda revisarlos junto con el código.

| Campo del formulario | Respuesta |
|---|---|
| Video demonstration URL | <https://drive.google.com/file/d/1pGUj13kD0mXMI641224ladD3QDO2gKnk/view?usp=sharing> |
| Written problem and solution statement | [Sección 1](#1-problema-y-solución) |
| Written statement on technology | [Sección 2](#2-tecnología-ibm-bob-y-watsonx-orchestrate) |
| Code repository | <https://github.com/Rogelio756/omnimorph-ibm-ai-lab> (rama `main`) |

La revisión de cumplimiento antes de entregar está en [`AUDIT_IBM_COMPLIANCE.md`](AUDIT_IBM_COMPLIANCE.md). El detalle de cada texto está en [`DOC_PROBLEMA_SOLUCION.md`](DOC_PROBLEMA_SOLUCION.md) y [`DOC_TECNOLOGIA.md`](DOC_TECNOLOGIA.md).

---

## 1. Problema y solución

**Omnimorph · MATEO: una explicación táctica en español que se puede comprobar en el mismo video.**

**Escenario.** Un club pequeño, una academia o un equipo universitario graba sus partidos, pero no tiene un analista. El cuerpo técnico revisa la grabación a ojo y llega al vestidor con impresiones, no con datos. Las herramientas profesionales existen, pero cuestan, piden personal especializado y entregan tablas en inglés.

**El problema, desde el usuario.** El cuerpo técnico necesita entender, en español y en pocos minutos, dónde estuvo su equipo y dónde estuvo el rival en cada momento del partido, y poder comprobarlo en el mismo video. Si una herramienta dice algo que el video contradice, el técnico deja de confiar en ella.

**La solución.** Omnimorph convierte un clip de partido en una explicación táctica en español, en cuatro pasos:

1. **Ver.** Visión por computadora (YOLOv8, ByteTrack y clasificación por equipo) ubica a jugadores, árbitro y balón en cada cuadro y los pasa a un radar de la cancha.
2. **Medir.** Un motor divide el clip en tramos de 4.5 segundos y calcula, para los dos equipos, la distancia a su portería, el porcentaje de jugadores en campo rival y el largo y el ancho que ocupan.
3. **Explicar.** IBM Granite, en watsonx.ai, redacta una frase por tramo y responde preguntas en un chat. Un monitor revisa cada frase contra los datos del tramo y descarta la que los contradice.
4. **Comprobar.** La web MATEO sincroniza video, radar, métricas y crónica en un mismo reloj, con la voz de MATEO en español.

**Resultados del MVP.** La demo usa un clip real de 36 segundos de Costa Rica 4–0 San Cristóbal y Nieves (eliminatorias de Concacaf al Mundial 2026). El error del radar está medido: mediana de 2.4 m. Los 9 monitores de calidad pasan en la última corrida. Una corrida completa hace 16 llamadas a Granite y cuesta unos 0.0013 USD con el precio público de IBM. El chat responde por regla las preguntas de datos (goles, autores, eventos), sin gastar tokens, y pasa 62 de 62 pruebas.

**Límites que decimos en pantalla.** No es en vivo: analiza un clip ya grabado y solo se ha probado con video de TV. No mide velocidad, distancias, posesión ni xG, porque la calibración todavía no da cifras confiables. Los nombres de 10 jugadores se identificaron a mano.

**Siguiente paso.** Probar con video de celular de un equipo amateur y validar con un cuerpo técnico real que entiende la explicación sin ayuda.

---

## 2. Tecnología: IBM Bob y watsonx Orchestrate

**IBM Bob: el entorno central de desarrollo.** Cada tarea grande empezó con un encargo escrito en `blueprints/` que fijaba alcance, pasos y criterios de aceptación; Bob lo siguió paso a paso y mostró cada commit antes de hacerlo. Con ese método, Bob:

- montó el pipeline unificado de cinco etapas y sus 9 monitores de calidad, con Granite auditado por el monitor M3 (sesiones 01 a 05);
- construyó la página Transmisión en 7 pasos con 30 de 30 pruebas, y la página Partido;
- implementó el chat confiable y el modo prueba para el equipo;
- corrió el experimento de lectura de dorsales, cuyo resultado negativo (0 de 20 en el video real) evitó prometer identificación automática;
- documentó la arquitectura con *The Architect* en modo *brownfield* y evaluó el producto con una rúbrica.

Toda su actividad está en `bob_sessions/`, con exportaciones oficiales y capturas de consumo (unos 196 Bobcoins). Cuando Bob no estuvo disponible (error 525) o se quedó sin saldo, el equipo se apoyó en Claude Code y Gemini con las mismas reglas y la misma bitácora; el reparto está en [`docs/uso_de_asistentes_ia.md`](docs/uso_de_asistentes_ia.md). Esos asistentes solo se usaron para desarrollar: el producto usa únicamente modelos IBM Granite.

**IBM watsonx Orchestrate: el motor táctico como herramienta.** El motor se empaquetó para Orchestrate de dos formas:

- un servidor FastAPI (`implementacion/cloud_tool/api_server.py`) con el endpoint `POST /process`, que corre las fases 1 a 5 del motor y devuelve los 8 tramos tácticos y el estado de los monitores M2.0 a M2.5, descrito en una especificación OpenAPI 3.0 (`implementacion/cloud_tool/openapi_tool.yaml`) para importarlo como herramienta;
- la misma función con el decorador `@tool` del ADK de Orchestrate (`implementacion/cloud_tool/adk_tool.py`).

Se activó el trial de watsonx Orchestrate y el endpoint se validó en local: 8 tramos y los monitores M2.0 a M2.5 en PASS, en 1.6 s. **La importación de la herramienta en el panel de Orchestrate no se completó.** Hoy la demo corre en local, y el narrador y el chat llaman a watsonx.ai directamente.

**IBM watsonx.ai e IBM Granite.** El único modelo de lenguaje es `ibm/granite-4-h-small`, con la biblioteca `ibm-watsonx-ai`. Granite redacta la crónica de cada tramo y responde las preguntas abiertas del chat. El monitor M3 rechaza palabras que el sistema no mide (posesión, velocidad, presión), comprueba que cada número exista en los datos del equipo nombrado y registra cada llamada. Las credenciales solo viven en `.env`, fuera de Git.

**Tipo de arquitectura.** No es un sistema de agentes autónomos: es un pipeline determinista con dos puntos donde interviene Granite. El código decide cuándo llamar al modelo y qué hacer con su respuesta.
