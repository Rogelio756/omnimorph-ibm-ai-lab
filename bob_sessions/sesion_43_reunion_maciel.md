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
