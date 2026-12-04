# Visualizaciones

## Material recuperado de entregas anteriores
- `codigo/altair_millaray.ipynb`: gráfico de goles por generación y tipo de partido, 430 registros declarados.
- `codigo/altair_angel.ipynb`: gráfico de muestra de 37 registros; no es la misma muestra.
- `codigo/tarea3_original.html`: ranking histórico y galería.
- `base_datos/`: CSV originales y copia UTF-8 de la base de partidos; CSV de ranking transcrito del código original.
- `imagenes/`: imágenes referenciales.

## Implementación web
La especificación existente de Millaray se integra con controles de tipo de partido y los cuatro indicadores definidos por el equipo. El gráfico anual se implementó mediante JavaScript y Vega-Lite con asistencia de IA. En la Entrega 06 se incorporó además el gráfico exportado directamente desde Python y Altair en Colab.

| Recurso | Implementación / datos |
|---|---|
| Cantidad de partidos | `codigo/partidos_por_generacion_altair.ipynb`, `codigo/partidos_por_generacion_altair.html`, `codigo/partidos_por_generacion_altair.json`, `base_datos/partidos_reclasificados.csv`; integrado por iframe en `../../docs/index.html` |
| Comparador | `../../docs/script.js`, `../../docs/datos/altair-equipo.js` y `../../docs/datos/partidos_utf8.csv` |
| Cancha de rendimiento | Cuatro indicadores de la base de partidos; lógica en `../../docs/script.js` |
| Evolución anual | `../../docs/script.js` y base de partidos, período 1998–2026 |
| Ranking y galería | Módulo recuperado de Tarea 3; archivos `goleadores.html`, `goleadores.js` y `goleadores.css` en `../../docs/` |

## Ficha técnica preliminar de la base de partidos
- Fuente principal indicada por el equipo: [Partidos de La Roja](https://www.partidosdelaroja.com/).
- Base de trabajo: 430 registros, 220 oficiales y 210 amistosos según el criterio de reclasificación de Entrega 06.
- Cobertura del comparador: 1990–2026; cuatro períodos asignados según el año del partido.
- Cobertura de la visualización anual: 1998–2026; 358 registros, 188 oficiales y 170 amistosos según la reclasificación.
- Unidad de observación: encuentro de fútbol.
- Indicadores: porcentaje de victorias, goles a favor por partido, goles en contra por partido y diferencia de goles por partido.
- Archivo publicado: `../../docs/datos/partidos_utf8.csv`.
- Control de consistencia: 25 cambios en Tipo, sin cambios en las demás columnas, sin identificadores num_partido duplicados ni valores nulos. Se mantienen los pendientes de cotejo de cobertura, fecha de corte, fuente exacta y criterio de penales. No equivale a una auditoría contra la fuente original.

La ficha de la base de goleadores identifica las fuentes declaradas y las limitaciones de cobertura y fecha de corte.

## Justificación de las visualizaciones

- **Comparador de generaciones:** Decidimos utilizar gráficos de barras para poner a los cuatro períodos frente a frente bajo los mismos indicadores, haciendo visible de inmediato cómo se compara el rendimiento entre etapas, sin perder rigor ni claridad.

- **Cancha interactiva:** Llevamos las estadísticas a la cancha porque es un espacio familiar y concreto para cualquier hincha, lo que ayuda a interpretar los datos desde el juego y no solo desde una planilla.

- **Evolución anual:** Con el gráfico de líneas buscamos seguir el rendimiento año a año para identificar los mejores momentos de La Roja y observar con claridad el descenso posterior, uno de los aspectos que nos interesaba investigar desde un comienzo.

- **Ranking de goleadores:** Esta visualización nos permite dimensionar el aporte individual de cada jugador y distinguir los goles anotados en encuentros oficiales de aquellos convertidos en partidos amistosos.

- **Podio fotográfico:** Decidimos incorporar el podio visual como contrapunto humano a los números, conectando la estadística con la memoria colectiva y los momentos que quedaron grabados en los hinchas. Ver los rostros de los jugadores genera mayor cercanía que observar únicamente una cifra o un texto. Además, estamos hablando de tres cracks de La Roja.

## Registro de decisiones de Entrega 06 (para revisión del equipo)

- Cantidad de partidos: gráfico de barras apiladas con oficiales y amistosos y totales por período, a partir de la observación docente sobre tamaños distintos de las muestras.
- Cancha: selección de defensa, ataque, victorias y diferencia de goles; cambia la zona resaltada y los indicadores comparativos. El recurso no representa posiciones reales de jugadores.
- Goleadores: ficha seleccionable y desglose visual de goles oficiales y amistosos.

## Pendientes de validación

- Verificar las cifras y las fuentes originales.
- Incorporar imágenes actualizadas de las visualizaciones.
- Comprobar las rutas de los archivos de código y las bases de datos.


## Pruebas
En Entrega 05, Angel comprobó los filtros del comparador, su tabla alternativa, el cambio de categoría del ranking y el gráfico anual. En Entrega 06, comprobó localmente el comparador, el gráfico anual, la carga inicial de períodos, el gráfico de Altair integrado y los cuatro botones de la cancha con cambios de zona y cifras. La validación estadística frente a la fuente original sigue pendiente.
