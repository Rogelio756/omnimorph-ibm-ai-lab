<p align="center">
  <img src="01_diagramas_y_assets/logos/omnimorph_logo_nombre_light.jpg" alt="Logo de Omnimorph: cubo de colores con el nombre OMNIMORPH" width="320"/>
</p>

# Omnimorph · MATEO

> Omnimorph convierte un clip de partido en una explicación táctica en español que un cuerpo técnico puede entender sin ayuda y comprobar en el mismo video.

Esa es la meta del proyecto; `docs/meta_y_funciones.md` explica cómo se llegó a la versión actual y qué falta para el futbol amateur.

La demo analiza un clip de TV ya grabado, de 36 segundos, de **Costa Rica 4–0 San Cristóbal y Nieves** (eliminatorias de Concacaf al Mundial 2026). La visión por computadora ubica a los jugadores y al balón, un motor resume lo que pasa en tramos de 4.5 segundos e IBM Granite (`ibm/granite-4-h-small`, en watsonx.ai) redacta la crónica y responde en el chat.

## Entrega al lab

| Documento | Qué contiene |
|---|---|
| [`ENTREGA_LAB.md`](ENTREGA_LAB.md) | Los textos enviados en el formulario: problema y solución, y tecnología (IBM Bob y watsonx Orchestrate) |
| [`DOC_PROBLEMA_SOLUCION.md`](DOC_PROBLEMA_SOLUCION.md) | Problema, usuario objetivo, solución, funciones, límites y cómo probarlo |
| [`DOC_TECNOLOGIA.md`](DOC_TECNOLOGIA.md) | IBM Bob, watsonx.ai y Granite, arquitectura, monitores y seguridad |
| [`AUDIT_IBM_COMPLIANCE.md`](AUDIT_IBM_COMPLIANCE.md) | Revisión de cumplimiento antes de entregar: entregables, credenciales, modelos, datos y puntuación proyectada |
| [`docs/uso_de_asistentes_ia.md`](docs/uso_de_asistentes_ia.md) | Cómo se repartió el trabajo entre IBM Bob, Claude y Gemini, y las [skills usadas](docs/uso_de_asistentes_ia.md#skills-usadas) |
| [`REFERENCIAS.md`](REFERENCIAS.md) | Referencias científicas: los métodos que implementa el motor y los trabajos relacionados |
| [`bob_sessions/`](bob_sessions/) | Bitácora de cada sesión de desarrollo, con las exportaciones oficiales de IBM Bob |
| [Video de demostración](https://drive.google.com/file/d/1pGUj13kD0mXMI641224ladD3QDO2gKnk/view?usp=sharing) | El video de demostración del equipo, en Google Drive |

## Cómo se ve

Capturas del tablero corriendo en local, el 28/11/2026. Las imágenes del partido vienen de la transmisión de TV y se muestran con fines académicos; los videos no están en el repositorio.

**Inicio.** La portada presenta el producto y lleva a MATEO o a la vista de transmisión.

![Página Inicio](docs/capturas/01_inicio.jpg)

**MATEO.** El tablero principal. Todo sigue un mismo reloj: el video con las marcas de cada jugador, el radar con sus posiciones en la cancha, las métricas del tramo (distancia a su portería, jugadores en campo rival, largo y ancho del bloque), la crónica de IBM Granite y los jugadores que más tiempo aparecen. La línea de arriba divide el clip en 8 tramos de 4.5 s.

![Página MATEO](docs/capturas/02_mateo.jpg)

**Partido.** La ficha del partido con datos de fuentes públicas: marcador, estadio, árbitros, el fichero de jugadores, la comparativa por tiempo, los 4 goles y los 30 eventos.

![Página Partido](docs/capturas/03_partido.jpg)

**Transmisión.** El partido como en la tele, con la voz de MATEO. Un radar pequeño sobre el video, la frase del tramo abajo y, a los lados, cómo está parado cada equipo en ese momento y sus datos del partido completo.

![Página Transmisión](docs/capturas/04_transmision.jpg)

**Método.** Cómo se obtiene cada dato: la ficha técnica del MVP, el flujo de video a tablero, los 9 monitores de la última corrida y lo que el sistema no mide.

![Página Método](docs/capturas/05_metodo.jpg)

## Arrancar el tablero

Requiere Python 3.12. Los comandos son para PowerShell, desde la raíz del repositorio.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dashboard.txt
Copy-Item .env.example .env
.\.venv\Scripts\python.exe dashboard/serve.py
```

Abre <http://localhost:8600>.

Para usar el chat con Granite, edita `.env` antes de arrancar: `IBM_CLOUD_API_KEY`, `WATSONX_URL` y `WATSONX_SPACE_ID` o `WATSONX_PROJECT_ID`. Sin credenciales, todo lo demás funciona igual y el chat indica que Granite no está disponible.

## Páginas

| Página | Contenido | ¿Requiere algo más? |
|---|---|---|
| Inicio | Portada | Sin el video, muestra un fondo animado |
| MATEO | Video, radar, métricas, crónica y jugadores en un mismo reloj | Los videos, para reproducir |
| Partido | Ficha, jugadores, comparativa, goles y eventos | No |
| Transmisión | Vista tipo TV con la voz de MATEO, radar y alineaciones | Los videos, para reproducir |
| Método | Fuentes, flujo, monitores y límites | No |
| Tu opinión | Guía y formulario de la prueba | No |
| Operaciones | Consola interna; solo en la PC que corre el servidor | Credenciales, para comprobar IBM |
| Burbuja de chat | Preguntas sobre el partido | Credenciales de watsonx.ai |

## Herramientas

- **Percepción:** roboflow/sports, YOLOv8, ByteTrack, clasificación por equipo (SigLIP, UMAP y KMeans) y homografía.
- **Motor:** unión de rastros con el algoritmo húngaro y trayectorias Savitzky-Golay.
- **Lenguaje:** solo IBM Granite en watsonx.ai. **Voz:** síntesis local.
- **Web:** HTML, CSS y JavaScript con un servidor en Python.
- **Desarrollo:** IBM Bob como entorno central, con Claude Code y Gemini como apoyo. Ver [cómo se usaron](docs/uso_de_asistentes_ia.md) y las [skills usadas](docs/uso_de_asistentes_ia.md#skills-usadas): The Architect, omnimorph-auditor, Nike Design System (referencia visual) y developing-with-streamlit.

## Límites

- No es en vivo: analiza un clip ya grabado. No se ha probado con video de celular.
- La posición en el radar es aproximada y la calibración está en corrección.
- No muestra velocidades, distancias ni sprints: la calibración todavía no da cifras confiables.
- No mide la posesión del clip, xG ni PPDA. La posesión que aparece en Partido viene de fuentes públicas.
- Los nombres de los jugadores se identificaron a mano: 10 de 46, 5 de ellos validados.
- Los monitores revisan el proceso; no sustituyen la lectura de un analista.

### Chat

- Cada pregunta a Granite gasta cuota de watsonx.ai, así que el servidor limita las peticiones.
- Los goles, los eventos, los rankings y las comparaciones los responde el código con los datos, sin LLM.
- Si las cifras de una respuesta de Granite no coinciden con los datos, se descarta.
- Aun así puede equivocarse: no detecta afirmaciones falsas con cifras reales ni detalles sin cifras.

## Videos

Los videos no están en Git, por regla del proyecto (`AGENTS.md` §3). Sin ellos el reproductor no funciona, pero los datos, el radar y la línea de tiempo sí. Consíguelos con el equipo y cópialos en `dashboard/media/` (videos, audio y subtítulos) y `dashboard/assets/hero/` (portada).

## Datos

- `data/partidos/<partido>/` guarda la configuración y los datos de cada partido; `data/partidos/partido_activo.json` elige cuál se usa.
- Costa Rica vs. San Cristóbal y Nieves: fuentes en `data/partidos/costa_rica_skn_eliminatorias_2026/fer_validacion/FUENTES.md`.
- Brasil 1–7 Alemania (2014) fue el primer partido y se conserva como referencia histórica.
- Tras cambiar los datos del partido, ejecuta `python scripts/export_dashboard_data.py --solo-partido`.

## Pruebas

```powershell
.\.venv\Scripts\python.exe -X utf8 scripts/probar_chat_reglas.py
.\.venv\Scripts\python.exe -X utf8 scripts/probar_transmision.py --hasta 7
```

## Pipeline

`run_pipeline.py` no se puede ejecutar desde un clon limpio con los datos reales: `data/raw/`, `data/clean/` y los videos no están en Git.

> [!WARNING]
> Sin `--use-real`, el pipeline **sobrescribe `data/raw/`** con datos sintéticos.

## Diseño original (2/11)

> [!NOTE]
> Estos diagramas son el plan inicial del 2 de noviembre, no la arquitectura actual. Preveían watsonx Orchestrate y watsonx.governance en la nube, `granite-3-8b-instruct`, tramos de 4.0 s y métricas como velocidad y posesión. Lo que se construyó corre en local, usa `ibm/granite-4-h-small`, tramos de 4.5 s y no mide velocidad ni posesión. La arquitectura vigente está en [`DOC_TECNOLOGIA.md`](DOC_TECNOLOGIA.md).

**Arquitectura planeada: percepción local, IBM Cloud y web local**

![Arquitectura planeada de Omnimorph](01_diagramas_y_assets/imagenes_listas/omnimorph_flujo.png)

**Flujo de operación y desarrollo con IBM Bob planeado**

![Flujo de operación planeado de Omnimorph](01_diagramas_y_assets/imagenes_listas/omnimorph_flujo_operacion.png)

Los editables de Excalidraw están en `01_diagramas_y_assets/editables_excalidraw/`. Los documentos de esa etapa están en `02_documentacion_omnimorph/`: el diseño de la solución, el reporte para el equipo de matemáticas, la especificación del motor y el reporte de GPU.

## Repositorios y fuentes

### Repositorios de datos del equipo

Fernando Tort preparó los datos de cada partido en repositorios propios. De ahí salen la ficha, las estadísticas, los goles y los eventos que usan la página Partido y el chat.

| Repositorio | Contenido |
|---|---|
| [FerTC8/omnimorph-costa-rica-skn-2024](https://github.com/FerTC8/omnimorph-costa-rica-skn-2024) | Costa Rica 4–0 San Cristóbal y Nieves (2024): ficha, alineaciones, estadísticas, goles, eventos y análisis táctico, con sus fuentes |
| [FerTC8/omnimorph-brasil-alemania-2014](https://github.com/FerTC8/omnimorph-brasil-alemania-2014) | Brasil 1–7 Alemania (2014): datos del primer partido del proyecto, que se conserva como referencia |

### Video y modelos

| Fuente | Para qué se usó |
|---|---|
| [Hugging Face · QimingLi/video_human_select_Soccer](https://huggingface.co/datasets/QimingLi/video_human_select_Soccer/tree/main/Soccer) | Los clips de transmisión de los dos partidos (prefijos `HP3zxNuoWXE` para Costa Rica y `L6sbfskaTDQ` para Brasil–Alemania) |
| [roboflow/sports](https://github.com/roboflow/sports) | Base de la percepción: detección de jugadores, balón y líneas de la cancha, seguimiento y radar (licencia MIT) |
| [Roboflow Universe · football-players-detection](https://universe.roboflow.com/roboflow-jvuqo/football-players-detection-3zvbc) | Datos con los que se entrenó el modelo de jugadores, porteros y árbitros |
| [Roboflow Universe · football-ball-detection](https://universe.roboflow.com/roboflow-jvuqo/football-ball-detection-rejhg) | Datos con los que se entrenó el modelo del balón |
| [Roboflow Universe · football-field-detection](https://universe.roboflow.com/roboflow-jvuqo/football-field-detection-f07vi) | Datos con los que se entrenó el modelo de puntos de la cancha, base de la calibración |
| [Hugging Face · google/siglip-base-patch16-224](https://huggingface.co/google/siglip-base-patch16-224) | Separación de jugadores por equipo (con UMAP y KMeans; licencia Apache-2.0) |
| [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) | Modelos de detección (licencia AGPL-3.0) |

Las fuentes públicas de los datos del partido de Costa Rica (FIFA, Concacaf, FotMob, ESPN, Transfermarkt y prensa) están en [`FUENTES.md`](data/partidos/costa_rica_skn_eliminatorias_2026/fer_validacion/FUENTES.md).

## Equipo

| Integrante | LinkedIn |
|---|---|
| Rogelio Leonardo Mendez Macias | [![LinkedIn: rogelio-leonardo-mendez-macias](https://img.shields.io/badge/LinkedIn-rogelio--leonardo--mendez--macias-0A66C2)](https://www.linkedin.com/in/rogelio-leonardo-mendez-macias/) |
| Fernando Tort Cisneros | [![LinkedIn: fertortc](https://img.shields.io/badge/LinkedIn-fertortc-0A66C2)](https://www.linkedin.com/in/fertortc/) |
| Mariana Ramos García | [![LinkedIn: mariana-ramos-garcía](https://img.shields.io/badge/LinkedIn-mariana--ramos--garc%C3%ADa-0A66C2)](https://www.linkedin.com/in/mariana-ramos-garc%C3%ADa-006288415/) |
| Rebeca Giselle Sánchez Sánchez | [![LinkedIn: gisellers](https://img.shields.io/badge/LinkedIn-gisellers-0A66C2)](https://www.linkedin.com/in/gisellers/) |
| Caroline Pamela Lopez Ortega | [![LinkedIn: caroline-pamela-lopez-ortega](https://img.shields.io/badge/LinkedIn-caroline--pamela--lopez--ortega-0A66C2)](https://www.linkedin.com/in/caroline-pamela-lopez-ortega-8b6179332/) |

## Más información

- [`REFERENCIAS.md`](REFERENCIAS.md): referencias científicas del motor y de la percepción, y trabajos relacionados.
- `AGENTS.md`: reglas del proyecto.
- `docs/meta_y_funciones.md`: meta, funciones y correcciones.
- `docs/resumen_ejecutivo/`: un resumen por página.
- `bob_sessions/`: bitácora de cada sesión de desarrollo.
- `dashboard/DESIGN.md`: sistema de diseño.
- `implementacion/dashboard/`: versión anterior en Streamlit, conservada como respaldo.
