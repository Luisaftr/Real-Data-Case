# Caso 4. Accidentes de tránsito en Yucatán (ATUS 2025)

**Universidad Politécnica de Yucatán (UPY) · TSU en Ciencia de Datos e Inteligencia Artificial**
**Materia:** Limpieza, Visualización y Análisis de Datos · **Evaluación Unidad II** (septiembre–diciembre 2026)
**Equipo:** _[escribir integrantes]_

Análisis en Python de los accidentes de tránsito terrestre registrados en zonas urbanas y suburbanas de Yucatán durante 2025, a partir de los microdatos de INEGI (ATUS). Responde las seis preguntas del Caso 4 y documenta la recolección, descripción, calidad y manipulación de los datos.

## Fuente de los datos
| Elemento | Detalle |
|---|---|
| Institución | INEGI, Estadística de Accidentes de Tránsito Terrestre en Zonas Urbanas y Suburbanas (ATUS) |
| Enlace | https://www.inegi.org.mx/programas/accidentes/#microdatos |
| Fecha de acceso | Viernes 27 de noviembre de 2026 |
| Versión / corte | Edición anual 2025 (enero a diciembre) |
| Cobertura | Yucatán (clave 31): 9,360 accidentes en 53 de los 106 municipios |

## Estructura del repositorio
```text
caso4-atus-yucatan-2025/
├── README.md
├── requirements.txt
├── Caso4_ATUS_2025_notebook_completo.ipynb     # todo el análisis en un solo notebook
├── data/
│   ├── raw/          # DBF original, CSV decodificado, diccionario de claves y PDF de INEGI
│   ├── processed/    # base limpia generada en la carpeta 02
│   └── externos/     # plantilla de población por municipio (pendiente de llenar)
├── src/leer_dbf.py   # lector de DBF para comprobar la procedencia de los datos
├── 01_recoleccion_y_descripcion/             # secciones 1 y 2
├── 02_calidad_de_datos/                      # sección 3
├── 03_preguntas_1_a_3/                       # preguntas 1, 2 y 3
├── 04_preguntas_4_a_6/                       # preguntas 4, 5 y 6
└── 05_indicadores_hallazgos_recomendacion/   # indicadores, hallazgos, recomendación y limitaciones
```
Cada carpeta contiene el **notebook** (con código, explicaciones y resultados), un **README.md** con el documento de la sección, y las carpetas `figuras/` y `resultados/` con las gráficas y tablas.

## Cómo ejecutarlo
```bash
pip install -r requirements.txt
jupyter notebook
```
Ejecutar los notebooks en orden (01 a 05), o solo `Caso4_ATUS_2025_notebook_completo.ipynb`. El notebook 02 genera la base limpia que usan los notebooks 03 a 05.

## Resultados principales
- **Mérida, Kanasín y Valladolid** concentran **49.5%** de los accidentes; 53 de 106 municipios no tienen registros.
- **43.2%** de los accidentes tiene heridos o fallecidos.
- **59.5%** de los accidentes involucra una motocicleta; con moto, 57.4% tiene víctimas frente a 22.3% sin moto (2.58 veces).
- **65.8%** de los accidentes ocurre entre las 12 y las 23 h, y el sábado por la noche es el momento más cargado.
- Los atropellamientos (100%) y las volcaduras (78.4%) son los tipos con mayor proporción de víctimas.

## Correspondencia con la rúbrica
| Criterio | Dónde está |
|---|---|
| Contexto del caso (5%) | Encabezado de cada notebook y este README |
| Recolección de datos (10%) | `01_recoleccion_y_descripcion` |
| Descripción de datos (15%) | `01_recoleccion_y_descripcion` |
| Exploración de datos (15%) | `03_preguntas_1_a_3` y `04_preguntas_4_a_6` |
| Calidad de datos (15%) | `02_calidad_de_datos` |
| Manipulación para responder preguntas (20%) | `03_preguntas_1_a_3`, `04_preguntas_4_a_6` y `05_indicadores_hallazgos_recomendacion` |
| Presentación general (10%) y pregunta individual (10%) | Pendiente: presentación de resultados |

## Pendientes del equipo
- Escribir los nombres de los integrantes en el encabezado de los notebooks y de este README.
- Preparar la presentación (10 minutos) y las preguntas (5 minutos).
- Opcional: llenar `data/externos/poblacion_municipios_yucatan_PLANTILLA.csv` con la población del Censo 2020 y guardarlo como `poblacion_municipios_yucatan.csv` para calcular tasas por 10,000 habitantes (pregunta 6).
