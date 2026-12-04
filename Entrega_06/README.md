# La Roja bajo la lupa

## Titular
¿Fue la Generación Dorada la mejor generación de La Roja?

## Resumen
La Roja bajo la lupa combina periodismo deportivo y visualización de datos para comparar cuatro períodos de la selección chilena desde 1990.

## Hipótesis
Hipótesis de Entrega 02: la Generación Dorada presenta el mayor porcentaje de victorias y la mejor diferencia de goles en partidos oficiales.

Los resultados de nuestra base de trabajo reclasificada muestran que la Generación Dorada lidera tres de los cuatro indicadores estudiados en partidos oficiales: porcentaje de victorias, goles a favor y diferencia de goles por partido, mientras que la generación de 1990-1997 presenta el mejor registro defensivo. Estos resultados son consistentes con nuestra hipótesis inicial, dentro del universo de registros estudiado.

### Resultados del recálculo (Entrega 06)

| Período | Partidos oficiales | Victorias (%) | Goles a favor/partido | Goles en contra/partido | Diferencia/partido |
|---|---:|---:|---:|---:|---:|
| 1990–1997 | 32 | 34,38 | 1,56 | 1,28 | +0,28 |
| 1998–2006 | 53 | 22,64 | 1,00 | 1,38 | −0,38 |
| 2007–2017 | 85 | 50,59 | 1,62 | 1,29 | +0,33 |
| 2018–2026 | 50 | 20,00 | 0,76 | 1,32 | −0,56 |

La reclasificación y el recálculo están registrados en el [cuaderno ejecutado en Colab](visualizaciones/codigo/partidos_por_generacion_altair.ipynb). La cobertura de 2026 y el tratamiento de tandas de penales requieren cotejo.

A lo largo del semestre, nuestra hipótesis inicial se mantuvo, ya que partimos de la idea de que la Generación Dorada era superior a las anteriores. Nos dimos cuenta de que los datos respaldan esta idea, pero no en todos los aspectos. El hecho de haber separado los partidos por categorías nos permitió observar que otras generaciones también tuvieron sus propias fortalezas y debilidades.

Finalmente, esto nos lleva a preguntarnos qué tan difícil será volver a vivir alegrías como las que nos dio aquella Generación Dorada.

## Autoría y distribución del trabajo

| Elemento | Angel Olmedo González | Millaray Zavalla Velozo |
|---|---|---|
| Datos y visualizaciones | Base inicial de 37 registros; reclasificación, recálculo y ejecución del nuevo notebook de Altair con orientación de ChatGPT | Base ampliada de 430 registros y visualizaciones comparativas de las entregas previas |
| Contenido periodístico | Aportes de contexto futbolístico, revisión de borradores y propuestas editoriales | Aportes de investigación y análisis estadístico de las entregas anteriores |
| Fotografías | Búsqueda, selección, incorporación y registro de fuentes | Sin aporte individual documentado en esta etapa |
| Desarrollo web | Instrucciones, implementación con apoyo de IA y ajustes locales | Aportes de datos y visualizaciones previas incorporados a la webstory |
| Pruebas y publicación | Pruebas locales de Entrega 05 y 06, gestión de archivos, commit y push de Entrega 05 | Configuración de GitHub Pages y comprobación de la publicación inicial |

La distribución recoge los aportes identificados durante el semestre. Angel implementó y comprobó localmente las correcciones finales; Millaray aportó los insumos previos y la configuración de publicación. La tabla debe ser confirmada por ambos integrantes. La asistencia de IA se detalla en [el registro de proceso](proceso_desarrollo_y_uso_ia.md).


## Publicación
- [Webstory en GitHub Pages](https://millazavalla.github.io/Proyecto_Milla_Angel-/)
- [Repositorio grupal](https://github.com/millazavalla/Proyecto_Milla_Angel-)

La Entrega 05 publicada fue comprobada. La Entrega 06 se ha probado localmente y su publicación y verificación remota deben registrarse al finalizar.

## Fuente de datos
- [Partidos de La Roja](https://www.partidosdelaroja.com/), fuente principal indicada por el equipo.
- La atribución de la base inicial a `chile_games.csv` debe cotejarse con la documentación y los datos originales.
