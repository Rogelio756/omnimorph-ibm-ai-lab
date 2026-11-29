# Sesión 43: preparación de la reunión con IBM (Fernando Maciel)

**Fecha:** 2026-11-27 · **Agente:** Claude Code · **Rama:** feat-costa-rica

## Pedido
Preparar la reunión de hoy con Fernando Maciel (IBM). Es en línea, compartiendo pantalla. Los objetivos son mostrar avances y resolver dudas del lab.

## Estado al empezar
- La prueba abierta de 12 h terminó el 27/11 a las 05:36. Resultado: unas pocas visitas, 0 preguntas al chat y 0 opiniones.
- El servidor y el túnel estaban apagados.

## Qué se hizo
- Se levantó la app local con `serve.py --port 8600`, sin modo prueba y sin túnel.
- Las 6 páginas responden 200. El chat quedó listo y respondió «¿Cómo fue el 3-0?» por regla.
- Guion nuevo: `docs/resumen_ejecutivo/guion_reunion_ibm_2026-11-27.md`. Incluye:
  - una demo de 10 minutos;
  - los avances desde el 23/11;
  - 6 dudas para Maciel: derechos del video, despliegue local, Orchestrate, otros asistentes, entregables y costo;
  - preguntas difíciles;
  - frases que no hay que decir.
- El guion del 23/11 se conserva, pero tiene cifras viejas: 0.60 RU y «9/9 PASS».

## Apartado sobre el uso de Claude y Gemini junto a Bob (28/11)

Pedido del usuario: documentar en el repositorio cómo se usaron Claude Code y Gemini como apoyo a IBM Bob.

Se creó `docs/uso_de_asistentes_ia.md` con:
- el flujo de trabajo (diseñar, implementar, revisar y aprobar) y ejemplos tomados de `blueprints/`;
- qué hizo cada asistente y en qué sesiones;
- por qué se usaron tres asistentes: revisión cruzada, presupuesto de Bobcoins y la caída de Bob del 25/11;
- cómo se mantuvo la continuidad entre ellos;
- las reglas que se respetaron.

El documento deja claro que la app solo usa IBM Granite. Se revisó que el código de producción no importa ninguna API de terceros.

Se enlazó desde el `README.md` principal y desde `bob_sessions/README.md`.

## Revisión para la entrega y paso a `main` (28/11)

### Revisión
- Reglas: no hay archivos prohibidos, llaves, correos ni imports de modelos de terceros en Git.
- Entregables:
  - 2 y 3 en la raíz;
  - 4 en `bob_sessions/`: 11 exportaciones y 6 capturas.
- Pruebas:
  - crónica 9/9, chat 62/62, métricas 8/8 y radar 10/10;
  - Transmisión 32/33. La 7.3 es una comprobación vieja de que dos archivos no hubieran cambiado.

### Correcciones
- El resumen ejecutivo ya no dice «0,60 RU»: ahora usa tokens y USD.
- El chat dice «Dato del partido» en vez de «✓ Dato verificado».
- Se quitó del README que el proyecto «se está corrigiendo».
- Commit `2fa0e92`.

### Paso a `main`
- `main` (2 commits del 2/11) y `feat-costa-rica` no compartían historia. Se unieron con `--allow-unrelated-histories` en el commit `eb9f6eb`.
- En los 9 archivos repetidos se conservó la versión de la rama.
- De `main` se incorporaron 16 archivos:
  - diagramas;
  - la especificación del motor y el reporte de GPU, con aviso de que son históricos;
  - el índice inicial, también con aviso de histórico;
  - el prompt maestro de Bob;
  - `.bobignore`.
- Se subieron la rama y `main`; los dos quedaron en `eb9f6eb`. Se comprobó en GitHub que `main` muestra los archivos actuales.

### Pendiente (al 27/11)
- El video de 3 minutos. *Resuelto el 28/11: ver «Entrega enviada».*
- Confirmar con el lab el formato y la fecha.
- `DOC_PROBLEMA_SOLUCION.md` y `DOC_TECNOLOGIA.md` ya apuntan a `main`.

### Auditoría de entrega (28/11)
- Nuevo informe `AUDIT_IBM_COMPLIANCE.md`, de solo lectura y sin contar el video, que lo termina el equipo. Veredicto: PASS; rúbrica proyectada 15/20.
- Ajustes que pidió el informe, ya hechos:
  - `DOC_TECNOLOGIA.md` describe la arquitectura como un pipeline determinista con dos puntos donde entra Granite (narrador y chat), no como agentes.
  - El costo del chat va en tokens y USD (de 0.0001 a 0.001 USD por pregunta que llega a Granite), ya no en RU.
  - `.env.example` usa `GITHUB_BRANCH=main`.
  - La prueba 7.3 de Transmisión ahora revisa que `mateo_data.json` y `transmision.json` estén completos. Transmisión pasa 33/33 y el chat 62/62.

### Portada y documentos de entrega (28/11)
Todo se subió a `feat-costa-rica` y a `main`, con un commit aprobado por el usuario en cada paso.

- **Portada (`README.md`):**
  - Logo del equipo (cubo) arriba. Al unir las ramas el 28/11, el SVG del cubo se había reemplazado por uno provisional; se recuperó el original de `main`.
  - Sección «Cómo se ve» con capturas de Inicio, MATEO, Partido, Transmisión y Método (`docs/capturas/`), tomadas con Edge sin ventana desde el servidor local.
  - Sección «Diseño original (2/11)» con los dos diagramas del plan inicial, marcados como plan y no como arquitectura actual.
  - Sección «Equipo» con los 5 integrantes y sus insignias de LinkedIn.
  - Sección «Repositorios y fuentes»: los repos de datos de Fer (Costa Rica–SKN y Brasil–Alemania), el dataset de Hugging Face, roboflow/sports, los 3 datasets de Roboflow Universe, SigLIP y YOLOv8, con sus licencias.
  - Tabla «Entrega al lab» con los documentos de entrega, la auditoría, las referencias, el reparto entre asistentes y el video.
- **Franja de IBM en la web:** se quitó el logo de watsonx Orchestrate de «Tecnología de IBM en el MVP», porque Orchestrate no forma parte del flujo (`logos.manifest.json`).
- **`ENTREGA_LAB.md`:** los textos del formulario. Problema y solución en 413 palabras y tecnología en 423, con IBM Bob y watsonx Orchestrate. El texto dice que la herramienta se preparó para Orchestrate (FastAPI, OpenAPI y `@tool` del ADK) pero no se importó en el panel.
- **`REFERENCIAS.md`:** referencias científicas. Se revisó un bloque propuesto desde fuera: traía parámetros que no coinciden con el motor (media móvil de 5 cuadros, 9.2 m/s, umbral de presión, kernel gaussiano) y 5 citas con título, revista o autores equivocados. El documento separa los métodos que el código implementa, con sus parámetros reales, de los trabajos relacionados que no se implementan.
- **`docs/uso_de_asistentes_ia.md`:** apartado «Skills usadas» con The Architect, omnimorph-auditor, el Nike Design System de uiuxskills.com (referencia visual del mockup del 4/11) y developing-with-streamlit, y una nota sobre `omnimorph-engine`. Se subieron los comandos de The Architect para Bob (`.bob/skills/architect*`).
- **`DOC_TECNOLOGIA.md`:** la cifra de la crónica decía 2 de 8 frases de Granite; según `governance_audit.jsonl` son 5 de 8 (W0, W2, W5, W6 y W7), con 3 frases corregidas a mano.

### Entrega enviada (28/11)
- **Video de demostración:** <https://drive.google.com/file/d/1pGUj13kD0mXMI641224ladD3QDO2gKnk/view?usp=sharing>. Abre sin iniciar sesión.
- **Repositorio:** <https://github.com/Rogelio756/omnimorph-ibm-ai-lab>, rama `main`.
- Los dos textos del formulario se copiaron de `ENTREGA_LAB.md`.
- El formulario de la competencia marca la entrega como «Received» (1 de 100 envíos permitidos).
- El video quedó enlazado en `README.md`, `ENTREGA_LAB.md`, `DOC_PROBLEMA_SOLUCION.md` y `AUDIT_IBM_COMPLIANCE.md`.

### Portada final del README (29/11)
El periodo de cambios siguió abierto hasta el 29/11 a las 15:00. Commit `0403ea0`, en `feat-costa-rica` y `main`:
- **Animación arriba:** `docs/capturas/00_animacion_datos.gif` (7 s, 720 px), sacada de `outputs/animacion/recreacion_tv.mp4`. Es la jugada recreada solo con posiciones de Omnimorph, no la imagen de la transmisión.
- **Insignias:** IBM Granite, watsonx.ai, IBM Bob, Python 3.12, 9/9 monitores PASS y 62/62 pruebas del chat.
- **Cifras clave:** 36 s en 8 tramos, error mediano del radar de 2.4 m (p90 3.2 m, de `dashboard/data/metodo.json`), 9 de 9 monitores y 0.0013 USD por corrida.
- **Diagrama Mermaid «Cómo funciona»:** la arquitectura actual, con el monitor M3, la plantilla de respaldo y la ruta del chat (regla primero, Granite después). Se comprobó que GitHub lo dibuja.
- **Índice** y secciones técnicas en bloques plegables; los diagramas del plan del 2/11 también quedaron plegados.

### Pendiente
- Agregar en GitHub (About) los temas y el enlace del video como sitio web; lo hace el usuario.
- Avisar al equipo en Slack. El mensaje quedó redactado; lo envía el usuario.
- Opcional: reenviar los textos en inglés o una versión con Orchestrate importado, si el lab lo pide.

