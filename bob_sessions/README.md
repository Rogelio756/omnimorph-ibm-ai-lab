# bob_sessions — Reportes de Sesiones IBM Bob IDE

Esta carpeta contiene los reportes Markdown de cada sesion de desarrollo
realizada con **IBM Bob IDE** para el proyecto **Omnimorph**.

Requerimiento del IBM SkillsBuild AI Experiential Learning Lab:
> "Es obligatorio exportar e incluir la carpeta `bob_sessions` con los
> reportes Markdown de las sesiones de tareas y capturas de pantalla
> en el repositorio final."

---

Además de Bob, algunas sesiones se trabajaron con Claude Code o Gemini; cada fila lo indica. El reparto se explica en [`docs/uso_de_asistentes_ia.md`](../docs/uso_de_asistentes_ia.md).

## Sesiones documentadas

| Archivo | Fecha | Descripcion |
|---|---|---|
| `sesion_01_evaluacion_inicial.md` | 2026-10-08 | Evaluacion del repositorio `roboflow/sports` — 6 modos de percepcion, diagnóstico de compatibilidad |
| `sesion_02_pipeline_unificado.md` | 2026-10-13 | Experimento A/B/C/C2 — pipeline unificado `-43%` mas rapido, generacion de parquets |
| `sesion_03_arquitectura_accesibilidad.md` | 2026-10-15 | Arquitectura formal + analisis `worldcupvoice` + prompt accesibilidad visual (frame 300) |
| `sesion_04_pipeline_omnimorph_9monitores.md` | 2026-11-02 | Implementacion completa Etapas 1-5 + 9 monitores PASS + `ibm/granite-4-h-small` online |
| `sesion_05_deploy_orchestrate_github.md` | 2026-11-04 | FastAPI + IBM watsonx Orchestrate + GitHub + bob_sessions |
| `sesion_06_mateo_dashboard.md` | 2026-11-04 | Dashboard MATEO en paralelo H.264, radar 2D independiente y audio TTS 60s |
| `sesion_dashboard_omnimorph_2026-11-04.md` | 2026-11-04 | Construcción de la capa visual en `dashboard/`: sistema de diseño, páginas HTML y componentes CSS |
| `sesion_07_arquitectura_hibrida_y_the_architect.md` | 2026-11-04 | Análisis híbrido (Fernando Maciel), repo Brasil-Alemania, The Architect y ramas Git |
| `sesion_08_auditoria_y_migracion_brasil_alemania.md` | 2026-11-04 | Auditoría del repo, migración corregida de datos, página de análisis y chatbot con Granite |
| `sesion_09_visual_chat_flotante_y_fichero.md` | 2026-11-04 | Mejora visual, transiciones, audio de MATEO, chat flotante, fichero de jugadores y hallazgo de identificadores repetidos |
| `sesion_10_cambio_a_costa_rica_y_partido_configurable.md` | 2026-11-09 | Elección del clip de Costa Rica vs. San Cristóbal y Nieves por cortes de cámara, reparto entre agentes y partido configurable en engine, narrador, M3 y chatbot |
| `sesion_11_percepcion_costa_rica_gemini.md` | 2026-11-09 | Ejecución de los 6 modelos de percepción sobre Costa Rica vs. San Cristóbal y Nieves (clip 15, 1080 frames), parametrización de etiquetas en scripts y verificación cuantitativa (Gemini) |
| `sesion_12_costa_rica_activo_pipeline.md` | 2026-11-09 | Revisión de la percepción de Gemini, Costa Rica como partido activo y pipeline 9/9 con Granite real |
| `sesion_13_dashboard_web_costa_rica.md` | 2026-11-09 | Dashboard web con Costa Rica, corrección de fps en videos, página Partido en preparación, chatbot en modo solo clip, sección del comercial junto a los logos de IBM y diagnóstico del ruido de velocidad |
| `sesion_14_datos_partido_gemini.md` | 2026-11-09 | Investigación y llenado completo de `PLANTILLA_datos_partido.xlsx` (Ficha, Alineaciones, Estadísticas, Eventos y 15 Fuentes públicas) para Costa Rica vs. San Cristóbal y Nieves (Gemini) |
| `sesion_15_dorsales_bob.md` | 2026-11-10 | Experimento de reconocimiento de dorsales con dataset de Roboflow (4,114 imgs, CC BY 4.0). YOLOv8n-cls: 84.3 % original / 69.2 % degradado. Cobertura en clip TV 720p: 0/20 rastros. Conclusión: no sirve en transmisión TV; propuesta IBM Granite Vision (IBM Bob) |
| `sesion_16_identificacion_manual_dorsales.md` | 2026-11-09 | Revisión del experimento de Bob (el modelo falla, el video sí deja leer dorsales), identificación manual de 10 jugadores en 13 rastros y nombres "por validar" en MATEO |
| `sesion_17_pagina_partido_gemini.md` | 2026-11-09 | Conversión de plantilla a JSON (`contexto_partido`, `estadisticas_partido`, `cronologia_goles`), generalización de `export_partido()`, `partido.js`, `fichero.js` y `partido.html` para mostrar Costa Rica vs. SKN y verificación en navegador (Gemini) |
| `sesion_18_propuesta_pagina_metodo_bob.md` | 2026-11-09 | Propuesta de Bob (modo Ask) para una página "Método" ante un club profesional, con la tabla de correcciones de cifras de Claude Code |
| `sesion_19_pagina_metodo.md` | 2026-11-09 | Página "Método" (principios, flujo con monitores, niveles de confianza, límites y gobernanza) con todas las cifras exportadas de los monitores en `metodo.json` |
| `sesion_20_requerimientos_y_mejoras.md` | 2026-11-10 | Auditoría de requerimientos y plan de mejora: 28 reqs, 6 Sugeridos, matriz de cumplimiento 9/9 PASS, plan antes/después de la demo con 6 mejoras priorizadas (IBM Bob, modo Plan). Revisión de Claude Code: el riesgo del SYSTEM_PROMPT de Brasil ya estaba cubierto por la protección `chat_datos_completos` (commit 9cd476f) |
| `sesion_21_fusion_rastros_mateo.md` | 2026-11-09 | Unión en MATEO de los rastros partidos que la identificación manual asignó al mismo jugador (Madrigal 12/59, Ugalde 2/74, Lassiter 18/70): 49 → 46 jugadores, sin tocar el motor |
| `sesion_22_operaciones_y_ficha_tecnica.md` | 2026-11-09 | Página Operaciones (9 monitores con observado vs. límite, terminal en vivo del consumo del chat y conexión con IBM Cloud IAM y watsonx.ai sin gasto) y ficha técnica con diagrama de flujo del MVP en Método |
| `sesion_23_estado_actual_plano.md` | 2026-11-10 | Plano de estado actual para el equipo (IBM Bob, modo Plan): diagrama de arquitectura, stack, mapa de carpetas, páginas del tablero, monitores M1–M4 con resultados reales, uso de IBM y tabla de estado antes/después de la demo. Guardado en `blueprints/estado_actual_2026-11-10.md` |
| `sesion_24_revision_plano_y_pagina.md` | 2026-11-10 | Revisión del plano de la sesión 23 contra el código (Claude Code): 4 correcciones (cómo arrancar la demo sin regenerar, pendientes del M2.4 y de caída de red, Orchestrate a después de la demo, detalles del mapa) y publicación del plano como página para el equipo |
| `sesion_25_validacion_fer.md` | 2026-11-14 | Datos del partido validados por Fer (repo FerTC8, commit 8010944): minutos, nombres, IDs oficiales, estadísticas 1T/2T, xG retirado, `validado: true`; `rastros_dorsales.json` con 5 jugadores validados y 5 por validar. Chat completo generalizado por partido (bloque `chat` en `partido.config.json`) y activado para Costa Rica; Brasil sin cambios |
| `sesion_26_pagina_partido_fer.md` | 2026-11-14 | Página Partido con datos de Fer: colores uniforme CRC/SKN, jugadas reales de los 4 goles con mini-cancha SVG, pestaña Eventos (30 cronológicos + timeline_partido.svg), Fichero con rol táctico + rendimiento FotMob, Comparativa con 22 métricas adicionales, Ficha con contexto competitivo + datos no disponibles + diagramas Fer. Sin commit |
| `sesion_27_eventos_y_filtro_chat.md` | 2026-11-14 | Filas de Eventos sin desarmarse (columnas fijas), filtro de tema del chat antes de Granite (rechaza programación, recetas, política, prompt) y seguimientos cortos de eventos respondidos por regla |
| `sesion_28_evaluacion_usuario.md` | 2026-11-14 | Evaluación como jefe de análisis de un club (media 3.1/5, chat 8/11 con 3 errores en PASS) y guía común para que Bob y Gemini evalúen igual (`evaluaciones/`) |
| `sesion_29_comparativa_evaluaciones.md` | 2026-11-14 | Comparativa de las evaluaciones de Claude, Gemini y Bob (3.1 / 3.25 / 3.9), hallazgos verificados (móvil de Gemini y pestaña Eventos de Bob descartados) y lista única de mejoras: el chat con Granite falla en 3, 4 y 9 con PASS. Análisis de experiencia de usuario: 11 problemas con sugerencia y recorrido recomendado para la demo. Plan de mejoras en `evaluaciones/PLAN_MEJORAS_2026-11-14.md` (4 fases + prueba con el equipo, decisiones D1–D7). Reparto: Claude diseña y revisa, Bob implementa la fase 1 (`blueprints/fase1_chat_confiable.md`) y Gemini la fase 2 |
| `sesion_30_fase1_chat_confiable.md` | 2026-11-14 | Fase 1 del plan de mejoras: A1 (rankings de jugadores por regla), A2 (preguntas tácticas desde analisis_tactico.md de Fer), A3 (rechazo de recomendaciones), A4 (equipos ajenos en fuera_de_tema) y A6 (tarjetas sin marcas de fuente). 22/22 pruebas OK. 11/11 preguntas de la guía correctas con 0 PASS falsos. Sin commit |
| `sesion_31_fase2_primera_impresion.md` | 2026-11-14 | Fase 2 del plan de mejoras (primera impresión): textos sin jerga en Inicio y Mateo (B1, B2, B3, D-a, D-e), Operaciones fuera del menú principal y en pie de página (B5, D-d), etiquetas de origen y trazabilidad plegable en el chat (B6, A5), Top 5 jugadores sin números internos ni rastros dudosos (C2, 6.1, 6.2) y coherencia de etiqueta 2024 y esquema 3-4-2-1 entre páginas (D-b/6.3, D-c/6.4). Verificado en escritorio y móvil (375 px) con capturas antes/después (Gemini). Sin commit |
| `sesion_32_modo_prueba.md` | 2026-11-14 | Fase 3.5: modo prueba para el equipo (túnel Cloudflare 48 h, 15 preguntas/persona, cookie `om_prueba`, `/api/opinion`, página «Tu opinión», `probar_modo_prueba.py` 15/15 OK) + correcciones R8–R12 en `chat_agent.py` (`probar_chat_reglas.py` 34/34 OK). Sin commit |
| `sesion_33_lanzamiento_prueba.md` | 2026-11-14 | Lanzamiento de la prueba de 48 h por túnel de Cloudflare (fin 16/11 15:08), arreglo del chat por el túnel (f82f052), verificación pública y mensajes para el equipo y para IBM (Claude Code) |
| `sesion_34_relanzar_prueba.md` | 2026-11-15 | Caída de la prueba por apagado automático de Windows (1:29 a. m.), relanzamiento con URL nueva, blindaje de energía de la laptop, análisis de migración a IBM Cloud (Code Engine + COS) y cierre anticipado de la prueba el 16/11 con 0 opiniones en el formulario. Sin cambios de código (Claude Code) |
| `sesion_35_blueprint_transmision.md` | 2026-11-21 | Cierre de la ronda 3, ideas de crecimiento (amateur y TV), revisión de páginas (Operaciones se ve apagada por el túnel) y blueprint de la página «Transmisión» para Bob (Claude Code) |
| `sesion_36_pagina_transmision.md` | 2026-11-22 | Construcción completa de la página Transmisión en 7 pasos (blueprint v3, sin km/h): export, lógica pura, HTML/CSS/JS, protagonista por cercanía al balón, radar, alineaciones, voz de MATEO, menú. 30/30 pruebas OK, 7/7 tags (IBM Bob) |
| `sesion_37_presupuesto_bobcoins.md` | 2026-11-23 | Registro del estado del presupuesto: cuenta anterior agotada (~40), cuenta activa Pro Plus 155.90/180.00 Bobcoins (87% consumido, ~24 restantes, reseteo 2 dic). Recomendaciones para optimizar consumo hasta el reseteo (IBM Bob) |
| `sesion_38_auditoria_cumplimiento.md` | 2026-11-23 | Auditoría de cumplimiento: reglas técnicas del programa y del proyecto en orden; faltan capturas y exportación oficial de Bob en `bob_sessions/` y llevar `feat-costa-rica` a `main` (Claude Code) |
| `sesion_39_meta_y_validacion.md` | 2026-11-24 | Claude Code — Meta fundamental, funciones y correcciones C1–C5; validación de la web y causa del error del radar |
| `sesion_40_chat_y_textos.md` | 2026-11-25 | Claude Code — Goles del chat por regla, textos de la web y README (C4–C5); Bob caído por error 525 |
| `sesion_41_revision_c1.md` | 2026-11-25 | Claude Code — Revisión de C1 contra el video y calibración por líneas (C1b) |
| `sesion_42_entregables_y_revision_tramos.md` | 2026-11-26 | Claude Code — Exportaciones de Bob y capturas (entregable 4), documentos de problema y solución y de tecnología (entregables 2 y 3), revisión humana de los 8 tramos: 8 de 8 |
| `sesion_43_reunion_maciel.md` | 2026-11-27 al 29 | Claude Code — Reunión con Fernando Maciel (IBM), paso a `main`, auditoría de entrega, portada del repositorio, entrega enviada al lab y portada final del README |

---

## Exportaciones oficiales de Bob IDE y capturas de consumo

Exportadas desde Bob IDE (menú `...` → «Export Current Task») el 2026-11-26: 11 tareas, del 2026-11-04 al 2026-11-23. Revisadas antes de subir: sin llaves, tokens ni correos. Las tareas anteriores al 2026-11-22 no tienen captura de consumo. Las capturas están en [`capturas/`](capturas/README.md).

| Tarea de Bob | Exportación | Captura de consumo | Bobcoins | Reporte |
|---|---|---|---|---|
| Continuación del proyecto con Bob (2026-11-04) | `bob_export_2026-11-04_continuacion_proyecto.md` | — | — | — |
| Capa visual de Omnimorph: arranque (2026-11-04) | `bob_export_2026-11-04_capa_visual_inicio.md` | — | — | — |
| Capa visual de Omnimorph y tablero MATEO (2026-11-04) | `bob_export_2026-11-04_capa_visual_mateo.md` | — | — | — |
| Cómo trabajar con Bob (2026-11-09) | `bob_export_2026-11-09_como_trabajar.md` | — | — | — |
| Encargo de dorsales (2026-11-10) | `bob_export_2026-11-10_dorsales.md` | — | — | `sesion_15_dorsales_bob.md` |
| Consultoría sin tocar código (2026-11-10) | `bob_export_2026-11-10_consultoria_sin_codigo.md` | — | — | — |
| Plano brownfield para el equipo (2026-11-10) | `bob_export_2026-11-10_architect_brownfield.md` | — | — | — |
| Página Partido de Fer (2026-11-14) | `bob_export_2026-11-14_pagina_partido_fer.md` | — | — | `sesion_26_pagina_partido_fer.md` |
| Evaluación con guía y rúbrica (2026-11-14) | `bob_export_2026-11-14_evaluacion_rubrica.md` | — | — | — |
| Construcción de la página Transmisión (2026-11-22) | `bob_export_transmision.md` | `capturas/bob_sesion_transmision.png`, `capturas/bob_sesion_transmision_detalle.png` (~228.8k tokens) | 45.60 | `sesion_36_pagina_transmision.md` |
| Panel de 100 consumidores (2026-11-23) | `bob_export_panel_100.md` | `capturas/bob_sesion_panel_100_detalle.png` (~76.0k tokens) | 3.31 | — |
| Consulta de consumo de Bobcoins (2026-11-26) | — | `capturas/bob_sesion_consumo_detalle.png` (~19.6k tokens) | 0.685 | `sesion_37_presupuesto_bobcoins.md` |
| Cuenta activa (Pro Plus) | — | `capturas/bobcoins_cuenta_activa.png` | 156 de 180 usados; se renueva el 2026-12-02 | `sesion_37_presupuesto_bobcoins.md` |

---

## Tecnologias IBM utilizadas

| Tecnologia | Uso |
|---|---|
| **IBM Bob IDE** | Entorno central de desarrollo — todas las sesiones |
| **IBM watsonx.ai** | Narracion tactica con `ibm/granite-4-h-small` (Monitor M3) |
| **IBM watsonx Orchestrate** | Orquestacion de herramientas via OpenAPI (trial activo) |
| **IBM Granite** | Modelo `ibm/granite-4-h-small` — generacion de narraciones en espanol |

---

## Resultado final del pipeline

```
run_pipeline.py --use-real  →  9/9 monitores PASS en 63.1 s
Dataset: Brasil vs. Alemania, Semifinal Mundial FIFA 2014 (1800 frames, 60 s)
Modelo LLM: ibm/granite-4-h-small (0.5287 RU, latencia media 1170 ms)
```

---

## Seguridad

Estos reportes NO contienen credenciales, API keys, tokens ni informacion sensible.
El archivo `.env` con las credenciales reales esta en `.gitignore` y nunca se sube al repositorio.
