# Auditoría de entrega final: IBM SkillsBuild AI Experiential Learning Lab

**Proyecto:** Omnimorph · MATEO
**Fecha:** 28/11/2026
**Repositorio:** <https://github.com/Rogelio756/omnimorph-ibm-ai-lab>. Es público y la rama por defecto es `main`, en el commit `835963e`, igual que `feat-costa-rica`.
**Alcance:** revisión de solo lectura. No se cambió código y no se hicieron commits. La lista de entregables y la rúbrica salen del pedido de esta auditoría; no se revisaron contra las bases oficiales del lab.
**Fuera del alcance:** el video de 3 minutos (entregable 1). Lo está terminando el equipo, así que no se evalúa aquí. Esta auditoría solo considera lo que ya está en el repositorio.

---

## 1. Resumen ejecutivo

| Área | Resultado |
|---|---|
| **Entregables del repositorio** | **PASS.** Los entregables 2, 3 y 4 cumplen (el 3, tras los ajustes del 28/11). El video (entregable 1) está en preparación y no se evalúa. |
| **Seguridad y credenciales** | **PASS.** No hay llaves, tokens IAM ni secretos en Git. `.env` está ignorado. Existen `.gitignore` y `.bobignore`. |
| **Reglas técnicas y modelos** | **PASS.** Solo se usa `ibm/granite-4-h-small`; no aparece ningún modelo de la lista negra. |
| **Datos** | **PASS, con una nota.** No hay datos personales privados. Los nombres de jugadores son públicos (alineaciones oficiales). El video de TV no está en Git, pero tiene derechos (ver acción 2). |
| **Despliegue local** | **PASS.** `dashboard/serve.py` en `localhost:8600`. La app no depende de la nube. |
| **Rúbrica proyectada** | **15 / 20**, con base solo en lo que hay en el repositorio. |

**Veredicto:** **PASS.** El repositorio cumple las reglas del programa y se puede revisar tal como está en `main`. Los ajustes 1 a 4 de la sección 5 ya están hechos y el video está enlazado. La entrega se envió el 28/11 y el formulario la marca como «Received».

---

## 2. Checklist

### 2.1 Entregables

| # | Entregable | Estado | Evidencia | Qué falta |
|---|---|---|---|---|
| 1 | **Video de demostración (3 min)** | **Enviado, no evaluado** | El equipo lo terminó y se envió el 28/11: [Google Drive](https://drive.google.com/file/d/1pGUj13kD0mXMI641224ladD3QDO2gKnk/view?usp=sharing). El enlace abre sin iniciar sesión. Esta auditoría no revisó su contenido | Enlazado en `README.md`, `DOC_PROBLEMA_SOLUCION.md` y `ENTREGA_LAB.md` |
| 2 | **Documentación del problema y la solución** | **Cumple** | `DOC_PROBLEMA_SOLUCION.md`: problema centrado en el usuario y su tensión (necesita entender rápido, pero desconfía de cifras que no puede comprobar), usuario objetivo, solución en 4 pasos, funcionalidades, límites, cómo probarlo y enlace al prototipo (rama `main`) | Agregar el enlace al video cuando exista |
| 3 | **Declaración técnica** | **Cumple** | `DOC_TECNOLOGIA.md`: IBM Bob como componente central, Granite en watsonx.ai, arquitectura del pipeline, monitor M3, calidad y seguridad. Dice que **no** se usan frameworks de agentes y que Orchestrate y watsonx.governance no están en el flujo | Resuelto el 28/11: el documento describe la arquitectura como pipeline con dos puntos de Granite, no como agentes, y el costo del chat ya va en tokens y USD |
| 4 | **Carpeta `bob_sessions/`** | **Cumple, con una nota** | 57 archivos `.md`: 44 reportes de sesión y 11 exportaciones oficiales de Bob, más los índices. `README.md` con índice de sesiones y una tabla tarea / exportación / captura / Bobcoins. En `capturas/` hay 6 imágenes: historial, detalle de 3 tareas (Task Id, tokens, costo) y la cuenta de Bobcoins (156 de 180) | Solo las tareas desde el 22/11 tienen captura de consumo; las anteriores no se pueden recuperar. El README ya lo explica |

### 2.2 Gobernanza y reglas

| Regla | Estado | Evidencia |
|---|---|---|
| Cero llaves o tokens en Git | **Cumple** | Se buscaron llaves de IBM Cloud, JWT/IAM (`eyJ…`), `Bearer`, CRN con cuenta, Project y Space ID reales y cadenas de 44 caracteres en todos los archivos de Git, incluido `bob_sessions/`. No hubo hallazgos |
| `.env` fuera de Git | **Cumple** | Existe en local y está ignorado (`.gitignore:4`); `git ls-files` no lo lista. Su contenido no se abrió |
| `.env.example` | **Cumple** | Solo trae marcadores (`<pega-tu-api-key-aqui>`) |
| `.gitignore` | **Cumple** | Excluye `.env`, `.mp4`, `.pt`, `.pth`, `.venv/`, `.hf_cache/` y `data/raw` pesado; ninguno está en Git |
| `.bobignore` | **Cumple** | Llegó de `main` el 28/11. Excluye `.env*`, llaves, credenciales y binarios pesados |
| Modelos de la lista negra | **Cumple** | No aparece ninguno: `llama-3-405b-instruct`, `mistral-large`, `mixtral-8x7b-instruct-v01`, `mistral-medium-2502`, `mistral-small-3-1-24b-instruct-2503` ni `pixtral-12b` |
| Solo IBM Granite | **Cumple** | `REQUIRED_MODEL = "ibm/granite-4-h-small"`. M3 rechaza cualquier otro modelo. Sin imports de `openai`, `anthropic` ni `google.generativeai` |
| Datos personales | **Cumple** | Las preguntas al chat, las opiniones y el estado de la prueba no están en Git. Sin correos, teléfonos ni identificaciones |
| Despliegue local | **Cumple** | `dashboard/serve.py` solo acepta Host y Origin locales. `Dockerfile` y `deploy_code_engine.py` existen, pero no se usan ni hay nada desplegado |

---

## 3. Hallazgos de seguridad

| Severidad | Hallazgo | Recomendación |
|---|---|---|
| Ninguna crítica | Sin credenciales expuestas | — |
| Baja | `bob_sessions/bob_export_2026-11-04_continuacion_proyecto.md:977` muestra rutas locales de Windows con el nombre del equipo (`C:\Users\DELLG3~1\…`) | Aceptable. No es una credencial ni dato sensible |
| Baja | `.env.example` decía `GITHUB_BRANCH=master` | Resuelto: ahora dice `main` |
| Informativa | `Dockerfile` y `deploy_code_engine.py` preparan un despliegue en IBM Cloud | Si las bases prohíben desplegar en la nube durante el lab, decir en el README que no se usan |

---

## 4. Matriz de puntuación proyectada (20 puntos)

| Criterio | Puntos | Fortalezas | Áreas de mejora antes de entregar |
|---|---|---|---|
| **Completitud y viabilidad** | **4 / 5** | MVP de punta a punta: video, detección, radar, métricas, crónica de Granite, voz y web de 6 páginas. 9 comprobaciones automáticas. Pruebas: crónica 9/9, chat 62/62, métricas 8/8, radar 10/10 y Transmisión 33/33. El uso de IBM está claro: Granite en watsonx.ai y desarrollo con Bob | Se probó con un solo clip de 36 s. No es tiempo real. Granite escribió 5 de 8 tramos; los otros 3 son plantilla |
| **Creatividad e innovación** | **4 / 5** | Explicación táctica en español que se puede comprobar en el mismo video. Un monitor rechaza lo que contradice los datos. Vista tipo transmisión y animación de la jugada hecha solo con datos | No es agéntico. Si la rúbrica premia agentes, pierde puntos frente a soluciones con Orchestrate. Hay que contarlo como Data Storytelling con gobernanza, no como agentes |
| **Diseño y usabilidad** | **3 / 5** | Web cuidada, en español, con video, radar y crónica en un mismo reloj. Los límites se dicen en pantalla | No hay validación con usuarios reales: 4 rondas de prueba con 0 opiniones. Las evaluaciones internas del 14/11 dieron de 3.1 a 3.9 sobre 5. Hay textos pequeños en celular (9 a 10 px en MATEO) |
| **Eficacia y eficiencia** | **4 / 5** | Una corrida usa 16 llamadas a Granite (11,623 tokens de entrada y 2,275 de salida): unos **0.0013 USD** con el precio público de IBM. La corrida tarda unos 30 s. El chat responde por regla las preguntas de datos, sin gastar tokens. El video se procesa en local, así que no hay costo de GPU en la nube | No se midió la eficacia con un cuerpo técnico real. El partido completo es una proyección (unos 0.20 USD), no algo medido |
| **Total** | **15 / 20** | | Con base solo en el repositorio. Una prueba con un usuario real subiría sobre todo Diseño y usabilidad |

**Sobre el costo en RU:** la cifra medida es de **13,898 tokens por corrida**. La página Método ya no muestra RU, porque la estimación interna anterior (1.84 RU) no seguía la tarifa de IBM. Si se toma la definición de IBM de 1 RU = 1,000 tokens, serían **unos 13.9 RU por corrida**. Esa equivalencia no se confirmó en la tarifa vigente; conviene verificarla antes de citarla. No aplica el costo por CUH, porque no se usaron notebooks.

---

## 5. Acciones inmediatas antes de entregar

| Prioridad | Acción | Dónde |
|---|---|---|
| 1 | En `DOC_TECNOLOGIA.md`, agregar un párrafo que nombre la arquitectura tal como es: pipeline con narrador y chat sobre Granite, reglas y monitor M3. No llamarla «agéntica» salvo que el lab lo exija | `DOC_TECNOLOGIA.md` §4 |
| 2 | Cambiar «0.32 a 0.37 RU por pregunta» por tokens y USD, igual que la página Método | `DOC_TECNOLOGIA.md:48` |
| 3 | Cambiar `GITHUB_BRANCH=master` a `main` | `.env.example` |
| 4 | Actualizar la prueba 7.3 de `probar_transmision.py`, que comprueba que dos archivos no hayan cambiado desde que se construyó la página y ya no aplica | `scripts/probar_transmision.py` |
| 5 | Confirmar con el lab (Fernando Maciel) la fecha límite, si el video va público o no listado, y si las bases piden Orchestrate o prohíben archivos de despliegue en la nube | Reunión |
| Cuando esté el video | Enlazarlo en el README y en el documento del problema. Si se usa imagen de la transmisión, que sean pocos segundos, en pequeño y sin audio, para evitar un reclamo de derechos en YouTube | `README.md`, `DOC_PROBLEMA_SOLUCION.md` |

**Hecho el 28/11:** acciones 1 a 4. La prueba 7.3 ahora revisa que `mateo_data.json` y `transmision.json` se lean y traigan sus secciones; Transmisión pasa 33/33 y el chat 62/62.

**Ya resuelto en esta revisión:** `main` tiene todo el trabajo y los dos commits originales de `main` se conservaron. Los entregables 2 y 3 apuntan a `main`. El resumen ejecutivo ya no cita «0,60 RU». El chat ya no dice «Dato verificado».
