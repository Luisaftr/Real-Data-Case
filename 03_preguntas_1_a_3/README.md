# Sección 4. Preguntas 1 a 3

Documento de las **preguntas 1 a 3** del Caso 4: cobertura de ATUS, municipios con más accidentes y distribución por horario y día.

## 4. Exploración y respuestas a las preguntas 1 a 3
Las respuestas parten de la **base limpia** generada en la sección de calidad (`data/processed/atus_2025_yucatan_limpio.csv`). Cada respuesta se apoya en resultados obtenidos con código.

```text
Base limpia: 9,360 accidentes | 53 municipios | año 2025
```

### Pregunta 1. ¿Qué tipos de accidentes y vías cubre la fuente y cuáles quedan fuera de su cobertura?

**Cobertura según INEGI.** ATUS registra accidentes de tránsito terrestre ocurridos en **zonas urbanas y suburbanas no federales**. La información proviene de registros administrativos de las autoridades de tránsito estatales y municipales. Fuente: [programa ATUS de INEGI](https://www.inegi.org.mx/programas/accidentes/default.html) y descripción de archivo `fd_bd_atus_2025.pdf`.

```text
Tipos de accidente en el catálogo: 12 | con registros en Yucatán 2025: 10
```

|   Clave | Tipo de accidente                     |   Accidentes en Yucatán 2025 |   % del total | ¿Aparece en la base?   |
|--------:|:--------------------------------------|-----------------------------:|--------------:|:-----------------------|
|       1 | Colisión con vehículo automotor       |                         2431 |         25.97 | Sí                     |
|       2 | Colisión con peatón (atropellamiento) |                          241 |          2.57 | Sí                     |
|       3 | Colisión con animal                   |                           71 |          0.76 | Sí                     |
|       4 | Colisión con objeto fijo              |                         1108 |         11.84 | Sí                     |
|       5 | Volcadura                             |                          639 |          6.83 | Sí                     |
|       6 | Caída de pasajero                     |                           22 |          0.24 | Sí                     |
|       7 | Salida del camino                     |                          296 |          3.16 | Sí                     |
|       8 | Incendio                              |                            7 |          0.07 | Sí                     |
|       9 | Colisión con ferrocarril              |                            0 |          0    | No (0 registros)       |
|      10 | Colisión con motocicleta              |                         4270 |         45.62 | Sí                     |
|      11 | Colisión con ciclista                 |                          275 |          2.94 | Sí                     |
|      12 | Otro                                  |                            0 |          0    | No (0 registros)       |

| Tipo de vía                  |   Accidentes |   % del total |
|:-----------------------------|-------------:|--------------:|
| Urbana: Intersección         |         5145 |         54.97 |
| Urbana: No intersección      |         3325 |         35.52 |
| Suburbana: Otro camino       |          453 |          4.84 |
| Suburbana: Carretera estatal |          437 |          4.67 |
| Suburbana: Camino rural      |            0 |          0    |

![fig_p1_tipos_de_via](figuras/fig_p1_tipos_de_via.png)

```text
Tipos de accidente del catálogo sin registros en Yucatán 2025: ['Colisión con ferrocarril', 'Otro']
Tipos de vía del catálogo sin registros en Yucatán 2025: ['Suburbana: Camino rural']
Municipios con al menos un accidente: 53 de 106 (50.0%)
Registros con 'certificado cero' (TIPACCID = 0): 0
```

**Respuesta P1.** ATUS cubre accidentes en **zonas urbanas y suburbanas no federales**. En Yucatán 2025 aparecen **10 de los 12 tipos** del catálogo (no hay "colisión con ferrocarril" ni "otro") y **4 de los 5 tipos de vía**: urbana en intersección (55.0%) y en no intersección (35.5%), y suburbana en otro camino (4.8%) y carretera estatal (4.7%); no hay registros en "camino rural". El 90.5% de los accidentes es urbano. **Quedan fuera** los accidentes en carreteras federales y los que no llegan a un registro de las autoridades de tránsito; además, 53 de 106 municipios no tienen ningún registro ni "certificado cero".

### Pregunta 2. ¿Qué municipios concentran más accidentes registrados?

```text
Los 3 municipios con más accidentes concentran 49.5% del total estatal; los 5 primeros, 62.2%.
```

|   Posición | Municipio   |   Accidentes |   % del total estatal |   % acumulado |
|-----------:|:------------|-------------:|----------------------:|--------------:|
|          1 | Mérida      |         2055 |                 21.96 |         21.96 |
|          2 | Kanasín     |         1482 |                 15.83 |         37.79 |
|          3 | Valladolid  |         1099 |                 11.74 |         49.53 |
|          4 | Progreso    |          672 |                  7.18 |         56.71 |
|          5 | Ticul       |          511 |                  5.46 |         62.17 |
|          6 | Tizimín     |          509 |                  5.44 |         67.61 |
|          7 | Umán        |          311 |                  3.32 |         70.93 |
|          8 | Izamal      |          282 |                  3.01 |         73.94 |
|          9 | Motul       |          212 |                  2.26 |         76.2  |
|         10 | Peto        |          186 |                  1.99 |         78.19 |

![fig_p2_top10_municipios](figuras/fig_p2_top10_municipios.png)

**Respuesta P2.** **Mérida (2,055 accidentes, 22.0%)**, **Kanasín (1,482, 15.8%)** y **Valladolid (1,099, 11.7%)** concentran 49.5% de los accidentes del estado; con Progreso (7.2%) y Ticul (5.5%) los cinco primeros suman 62.2%, y los diez primeros, 78.2%. La lista compara solo los 53 municipios con registros y se basa en conteos, no en tasas (ver pregunta 6).

### Pregunta 3. ¿Cómo se distribuyen los accidentes por franja horaria y día de la semana?
Los conteos por día se complementan con el **promedio por día** (accidentes ÷ número de veces que ese día ocurrió en 2025), porque 2025 tuvo 53 miércoles y 52 de cada uno de los demás días.

```text
   Franja horaria  Accidentes  % del total
Madrugada (0-5 h)         958        10.24
  Mañana (6-11 h)        2241        23.94
  Tarde (12-17 h)        3279        35.03
  Noche (18-23 h)        2882        30.79
```

| Día de la semana   |   Accidentes |   % del total |   Veces que ocurrió el día en 2025 |   Promedio por día |
|:-------------------|-------------:|--------------:|-----------------------------------:|-------------------:|
| Lunes              |         1310 |         14    |                                 52 |               25.2 |
| Martes             |         1169 |         12.49 |                                 52 |               22.5 |
| Miércoles          |         1235 |         13.19 |                                 53 |               23.3 |
| Jueves             |         1189 |         12.7  |                                 52 |               22.9 |
| Viernes            |         1333 |         14.24 |                                 52 |               25.6 |
| Sábado             |         1560 |         16.67 |                                 52 |               30   |
| Domingo            |         1564 |         16.71 |                                 52 |               30.1 |

```text
Accidentes por día de la semana y franja horaria:
```

| DIA_SEMANA_NOMBRE   |   Madrugada (0-5 h) |   Mañana (6-11 h) |   Tarde (12-17 h) |   Noche (18-23 h) |   Total |
|:--------------------|--------------------:|------------------:|------------------:|------------------:|--------:|
| Lunes               |                 165 |               310 |               480 |               355 |    1310 |
| Martes              |                  79 |               332 |               425 |               333 |    1169 |
| Miércoles           |                  70 |               325 |               480 |               360 |    1235 |
| Jueves              |                  99 |               299 |               428 |               363 |    1189 |
| Viernes             |                 131 |               305 |               459 |               438 |    1333 |
| Sábado              |                 178 |               332 |               496 |               554 |    1560 |
| Domingo             |                 236 |               338 |               511 |               479 |    1564 |
| Total               |                 958 |              2241 |              3279 |              2882 |    9360 |

```text
Hora con más accidentes: 12:00 h (600 accidentes)
Tarde + noche (12 a 23 h): 65.8% del total
Día con mayor promedio diario: Domingo (30.1 accidentes por día)
Sábado y domingo: 33.4% de los accidentes (2 de 7 días = 28.6% si fueran parejos)
Celda día-hora más cargada: Sábado a las 21:00 h (115 accidentes)
```

![fig_p3_franja_y_dia](figuras/fig_p3_franja_y_dia.png)

![fig_p3_mapa_calor_hora_dia](figuras/fig_p3_mapa_calor_hora_dia.png)

**Respuesta P3.** Por franja, la **tarde (12 a 17 h) concentra 35.0%** (3,279 accidentes) y la **noche (18 a 23 h) 30.8%**; juntas suman 65.8%. La mañana tiene 23.9% y la madrugada 10.2%. Por día, **domingo (30.1 accidentes por día) y sábado (30.0)** superan a los demás; martes es el más bajo (22.5). Sábado y domingo reúnen 33.4% de los accidentes (28.6% si fueran parejos) y en madrugada el domingo (236) y el sábado (178) triplican al miércoles (70). La hora con más accidentes es las 12:00 h (600) y la combinación más cargada es el **sábado a las 21:00 h (115 accidentes)**.
