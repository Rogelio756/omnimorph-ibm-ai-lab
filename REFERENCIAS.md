# Referencias científicas

Este documento reúne la literatura detrás del motor táctico (`implementacion/cloud_tool/omnimorph_engine.py`) y de la percepción. Está dividido en dos partes para no exagerar lo que hace el código:

- **Métodos que el código implementa.** Algoritmos que están en el motor, con los parámetros que usa hoy.
- **Trabajos relacionados.** Literatura de análisis de futbol con datos de posición que orientó el diseño o sirve de contexto. Omnimorph **no** implementa sus modelos (control del campo, valor esperado de la posesión, xG ni presión).

Cada referencia se comprobó en su fuente original el 28/11/2026.

---

## 1. Métodos que el código implementa

| Paso del motor | Qué hace en Omnimorph | Referencia |
|---|---|---|
| Equipo de cada rastro | Asigna a cada `track_id` el equipo más frecuente a lo largo del clip (moda), para que una sombra o un cuadro mal clasificado no cambie de equipo al jugador | Votación por mayoría, como en la afiliación de equipo de [1] |
| Separación por equipo | Agrupa a los jugadores por color de uniforme con embebidos de SigLIP, reducidos con UMAP y agrupados con KMeans | [2], [3] |
| Seguimiento | Sigue a cada jugador entre cuadros con ByteTrack | [4] |
| Calibración de la cámara | Calcula la homografía imagen → cancha a partir de puntos y líneas de la cancha, con RANSAC para descartar puntos malos. La matriz se normaliza (H / H[2,2], 8 grados de libertad) y se suaviza en el tiempo con una media exponencial (α = 0.3) | [5], [6], [7] |
| Unión de rastros | Une fragmentos del mismo jugador con el algoritmo húngaro. Solo considera parejas del mismo equipo, separadas por hasta 1 s y a una distancia alcanzable (3 m más lo que se puede correr a 9.5 m/s en ese hueco) | [8] |
| Trayectorias | Suaviza la posición de cada jugador con un filtro Savitzky-Golay (ventana de 9 cuadros, polinomio de grado 3). La velocidad se limita a 9.5 m/s y solo se usa como control interno: la web no la muestra | [9] |
| Tramos tácticos | Divide el clip en 8 tramos (4.5 s en el clip de 36 s) y calcula, por equipo, la distancia a su portería, el porcentaje de jugadores en campo rival y el largo y el ancho que ocupan | Diseño propio; el reporte de error del radar sigue la idea de evaluar posiciones en el plano de la cancha de [1] |

**Referencias de los métodos**

1. Somers, V., Joos, V., Cioppa, A., Giancola, S., *et al.* (2024). *SoccerNet Game State Reconstruction: End-to-End Athlete Tracking and Identification on a Minimap*. CVPR 2024 Workshops (CVsports), 3293–3305. [arXiv:2404.11335](https://arxiv.org/abs/2404.11335)
2. Zhai, X., Mustafa, B., Kolesnikov, A., & Beyer, L. (2023). *Sigmoid Loss for Language Image Pre-Training* (SigLIP). ICCV 2023. [arXiv:2303.15343](https://arxiv.org/abs/2303.15343)
3. McInnes, L., Healy, J., & Melville, J. (2018). *UMAP: Uniform Manifold Approximation and Projection for Dimension Reduction*. [arXiv:1802.03426](https://arxiv.org/abs/1802.03426)
4. Zhang, Y., Sun, P., Jiang, Y., *et al.* (2022). *ByteTrack: Multi-Object Tracking by Associating Every Detection Box*. ECCV 2022. [arXiv:2110.06864](https://arxiv.org/abs/2110.06864)
5. Hartley, R., & Zisserman, A. (2004). *Multiple View Geometry in Computer Vision* (2.ª ed.). Cambridge University Press.
6. Fischler, M. A., & Bolles, R. C. (1981). *Random Sample Consensus: A Paradigm for Model Fitting with Applications to Image Analysis and Automated Cartography*. Communications of the ACM, 24(6), 381–395.
7. Baysal, S., Duygulu, P., & Kayalar, C. (2012). *A discussion on homography between stationary multi-camera systems and the soccer field model*. 20th Signal Processing and Communications Applications Conference (SIU), IEEE. [doi:10.1109/SIU.2012.6204759](https://doi.org/10.1109/SIU.2012.6204759)
8. Kuhn, H. W. (1955). *The Hungarian method for the assignment problem*. Naval Research Logistics Quarterly, 2(1–2), 83–97.
9. Savitzky, A., & Golay, M. J. E. (1964). *Smoothing and Differentiation of Data by Simplified Least Squares Procedures*. Analytical Chemistry, 36(8), 1627–1639.

---

## 2. Trabajos relacionados

Estos trabajos ayudan a explicar por qué Omnimorph mide lo que mide y qué deja fuera. No son la fuente de ningún parámetro del motor.

| Trabajo | Qué aporta | Relación con Omnimorph |
|---|---|---|
| Wu & Swartz, control del campo con un modelo de movimiento [10] | Mide qué equipo «es dueño» de cada zona según cuánto tardan los jugadores en llegar, con velocidad y aceleración máximas por jugador | Contexto para la métrica de territorio. Omnimorph no calcula control del campo: compara la posición de los dos bloques |
| Higgins *et al.*, control del campo en seis temporadas de la Premier League [11] | Aplica el control del campo a gran escala con datos de seguimiento profesionales | Muestra lo que se puede medir con datos de seguimiento de calidad, que hoy no tenemos con video de TV |
| Fernández, Bornn & Cervone, valor esperado de la posesión (EPV) [12] | Descompone el valor de cada momento de la posesión en pases, conducciones y tiros | Fuera del alcance: Omnimorph no mide posesión ni valor de las acciones |
| Anzer & Bauer, xG con datos de posición y eventos sincronizados [13] | Modelo de probabilidad de gol que sincroniza eventos y posiciones | Fuera del alcance: Omnimorph no calcula xG. Sirve de referencia para la sincronía entre eventos y posiciones |
| WorldPose, poses 3D en el Mundial 2022 [14] | Conjunto de datos con parámetros de cámaras de transmisión y poses 3D de los jugadores | Referencia para mejorar la calibración de cámaras de transmisión, uno de los siguientes pasos |

**Referencias de los trabajos relacionados**

10. Wu, L., & Swartz, T. B. *A New Metric for Pitch Control based on an Intuitive Motion Model*. Simon Fraser University. [PDF](https://www.sfu.ca/~tswartz/papers/pitch_control.pdf)
11. Higgins, J., Galla, T., Prestidge, B., & Wyatt, T. (2023). *Measuring the pitch control of professional football players using spatiotemporal tracking data*. Journal of Physics: Complexity, 4(2), 025008. [doi:10.1088/2632-072X/acb67d](https://doi.org/10.1088/2632-072X/acb67d)
12. Fernández, J., Bornn, L., & Cervone, D. (2021). *A framework for the fine-grained evaluation of the instantaneous expected value of soccer possessions*. Machine Learning, 110, 1389–1427. [doi:10.1007/s10994-021-05989-6](https://doi.org/10.1007/s10994-021-05989-6)
13. Anzer, G., & Bauer, P. (2021). *A Goal Scoring Probability Model for Shots Based on Synchronized Positional and Event Data in Football (Soccer)*. Frontiers in Sports and Active Living, 3, 624475. [doi:10.3389/fspor.2021.624475](https://doi.org/10.3389/fspor.2021.624475)
14. Jiang, T., Billingham, J., Müksch, S., *et al.* (2024). *WorldPose: A World Cup Dataset for Global 3D Human Pose Estimation*. ECCV 2024. [arXiv:2501.02771](https://arxiv.org/abs/2501.02771)

---

La derivación de las fórmulas del motor está en [`investigacion/FORMULAS_Y_FUNDAMENTOS.md`](investigacion/FORMULAS_Y_FUNDAMENTOS.md).
