# Ficha técnica: bases de datos

## Base de partidos (Entrega 02)
Fuente declarada: Partidos de La Roja, chile_games.csv de Ismael Gómez. Unidad: partido masculino; cobertura declarada 1990–2026; 430 registros. Variables originales: num_partido, año, Generación, Rival, Condición, Tipo, Competencia, Goles Chile, Goles Rival, Dif. Goles, Resultado, Ciudad. Copia UTF-8 sin alterar valores; separador punto y coma.

## Reclasificación de Entrega 06

- Archivo original de trabajo conservado: `partidos_utf8.csv`. Archivo corregido: `partidos_reclasificados.csv`.
- Fuente declarada por el equipo: [Partidos de La Roja](https://www.partidosdelaroja.com/).
- Criterio acordado por Angel: oficiales = Clasificatorias, Copa América, Copa del Mundo y Copa Confederaciones; otras competiciones y casos no confirmados se agrupan como amistosos para esta investigación.
- Se modificó únicamente el campo Tipo de 25 registros. 430 registros antes y después; 220 oficiales y 210 amistosos.
- Comprobación de archivos: no hay valores nulos ni identificadores `num_partido` duplicados; las demás columnas coinciden con la copia UTF-8 anterior.
- Reproducción: [notebook](../codigo/partidos_por_generacion_altair.ipynb). El CSV de la web conserva el nombre `docs/datos/partidos_utf8.csv` y contiene la versión reclasificada.
- Cobertura: 1990–2026 en la base, con 4 registros de 2026. No se ha verificado exhaustividad ni fecha exacta de corte frente a la fuente original. La serie anual usa 1998–2026 (358 registros).

| Período | Oficiales | Amistosos | Total |
|---|---:|---:|---:|
| 1990–1997 | 32 | 40 | 72 |
| 1998–2006 | 53 | 46 | 99 |
| 2007–2017 | 85 | 82 | 167 |
| 2018–2026 | 50 | 42 | 92 |
| Total | 220 | 210 | 430 |

## Muestra Angel
37 registros, 11 variables; se conserva como antecedente y no se mezcla con la base ampliada.

## Ranking Tarea 3
Nueve registros reproducidos del array JavaScript original. Fuentes declaradas ANFP/FIFA/RSSSF; fuente específica, cifras y fecha de corte pendientes de cotejo; la base corresponde a carreras internacionales completas, no al mismo período de la base de partidos. Los créditos fotográficos faltantes se atribuyeron a ANFP según la verificación informada por Angel.

Pendiente del equipo: enlace exacto a chile_games.csv, cobertura, criterios de penales, contraste de la clasificación de competencias y completitud frente a la fuente, fuentes independientes efectivamente utilizadas y documentación del proceso de limpieza original.
