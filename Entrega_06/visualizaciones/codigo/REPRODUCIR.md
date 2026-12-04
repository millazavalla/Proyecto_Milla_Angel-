# Reproducción de visualizaciones existentes

Los notebooks originales se mantienen sin modificaciones. Abrirlos en Colab, instalar/importar `pandas` y `altair` y usar la base correspondiente. Para Millaray, si se usa `partidos_utf8.csv`, leer con `encoding="utf-8", sep=";"` en lugar del `latin1` del notebook original. Si se utiliza el CSV original, leer con `encoding="mac_roman", sep=";"`. Ejecutar y revisar las celdas. Se conserva el HTML Altair exportado anteriormente y el JSON extraído de él; los controles de la web usan ese JSON con campos y filtros configurados en JavaScript. El equipo debe validar la adaptación, los indicadores y el resultado de la ejecución.

## Nuevo gráfico de Entrega 06

1. Abrir `partidos_por_generacion_altair.ipynb` en Google Colab.
2. Cargar `../base_datos/partidos_utf8.csv` (la copia anterior a la reclasificación; el nombre de archivo esperado por el notebook es `partidos_utf8.csv`).
3. Ejecutar las celdas en orden, desde las importaciones y la lectura con separador `;` hasta el gráfico final y el recálculo.
4. El cuaderno genera `partidos_reclasificados.csv` y los archivos HTML y JSON de Altair.
5. La web utiliza `docs/datos/partidos_por_generacion_altair.html` integrado mediante iframe. El comparador, cancha y serie anual utilizan los registros reclasificados en `docs/datos/altair-equipo.js`; los códigos de interacción están en `docs/script.js` y `docs/goleadores.js`.

La asistencia de ChatGPT en el código del notebook y en la integración se registra en `../../proceso_desarrollo_y_uso_ia.md`.
