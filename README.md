# Satisfacción con la vivienda y posicionamiento regional en Chile (EBS 2023)

Modelamiento ordinal de la satisfacción con la vivienda a partir de la Encuesta de
Bienestar Social 2023, con foco en la Región del Maule y en prioridades accionables
para Constructora e Inmobiliaria Independencia.

- **Autores:** Germán Lara, Jorge Correa y Martín Reyes
- **Docente guía:** Dr. José Miguel Zúñiga Núñez
- **Carrera:** Ingeniería en Estadística — Facultad de Ciencias Básicas, UCM
- **Etapa:** 3 — Modelos completos (versión 2)

---

## Contenido

El repositorio versiona la **entrada** (microdatos originales) y lo necesario para
compilar. Todo lo demás es derivado y lo regenera el propio informe:

| Archivo | Contenido |
|---|---|
| `Informe_Bienestar_Vivienda.Rmd` | Informe completo en R Markdown: depuración de microdatos, modelos ordinales bajo diseño muestral complejo, validación fuera de muestra con XGBoost, cartografía e índices regionales, y tablas gerenciales. |
| `Base de datos EBS 2023.dta` | Microdatos originales de la Encuesta de Bienestar Social 2023 (25 MB). Única entrada de datos del flujo. |
| `Libro_de_codigos_EBS_2023.xlsx` | Libro de códigos de la encuesta. |
| `preambulo_informe.tex` | Preámbulo LaTeX: portada, colores, tipografía, cabeceras. |
| `Escudo_UCM.png`, `independencia.png` | Logotipos de la portada. |

## Cómo reproducir

Clonar el repositorio y, desde R con el directorio de trabajo en la raíz:

```r
rmarkdown::render("Informe_Bienestar_Vivienda.Rmd", output_format = "pdf_document")
```

Eso es todo. Con el `.dta` presente y sin caches, el `.Rmd` ejecuta el flujo completo
y genera por sí mismo:

- `base_depurada.rds` y `base_depurada.csv` — base depurada (líneas 488-489 del `.Rmd`).
- `01_base_preparada.rds` — caché determinista de la depuración, para recompilaciones rápidas.
- `Tablas y Figuras/Tablas/` y `Tablas y Figuras/Figuras/` — las carpetas se crean solas y reciben las 42 tablas en CSV (`;`, UTF-8 con BOM, se abren directo en Excel), las figuras en PNG y los índices maestros `00_Indice_de_tablas.csv` y `00_Indice_de_figuras.csv`.
- `Informe_Bienestar_Vivienda.pdf` y, con `output_format = "html_document"`, el HTML.

Requisitos: **XeLaTeX** para el PDF y los paquetes `rmarkdown`, `knitr`, `ggplot2`,
`dplyr`, `tidyr`, `ragg`, `pROC`, `survey`, `MASS`, `mice`, `xgboost`, `haven`.

**La primera compilación es lenta:** se ajustan desde cero los modelos ordinales bajo
diseño muestral, las pruebas de Wald, la imputación múltiple y el XGBoost. Las
siguientes reutilizan `Informe_Bienestar_Vivienda_cache/` y `01_base_preparada.rds`
(controlados por `usar_cache <- TRUE` en la línea 53 y `usar_cache_base <- TRUE` en la
línea 297). Para forzar una recompilación íntegra desde los microdatos, fijar ambos en
`FALSE`. La semilla está fija (`set.seed(2023)`), así que los resultados son
reproducibles.
