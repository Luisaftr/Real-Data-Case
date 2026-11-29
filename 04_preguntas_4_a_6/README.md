# Sección 5. Preguntas 4 a 6

Documento de las **preguntas 4 a 6** del Caso 4: tipos de accidente y gravedad, motocicletas e información necesaria para evaluar riesgo.

## 5. Respuestas a las preguntas 4 a 6
Se usa la **base limpia**. Las definiciones operativas son: un accidente **con víctimas** es el que tiene al menos un herido o un fallecido (`CON_VICTIMAS = 1`), y un accidente **con motocicleta** es aquel donde participó al menos una motocicleta (`INVOLUCRA_MOTO = 1`), sin importar el tipo de accidente.

```text
Base limpia: 9,360 accidentes | con víctimas: 4,041 (43.2%)
```

### Pregunta 4. ¿Qué tipos de accidente son los más frecuentes y cuáles tienen mayor proporción de eventos con heridos o fallecidos?
La frecuencia se mide con el número de accidentes y la gravedad con el **porcentaje de accidentes con víctimas** dentro de cada tipo. Los tipos con **menos de 30 accidentes** se señalan porque su porcentaje es poco estable.

| Tipo de accidente                     |   Accidentes |   % del total de accidentes |   Con víctimas |   % con víctimas |   Con fallecidos |   % con fallecidos | Muestra          |
|:--------------------------------------|-------------:|----------------------------:|---------------:|-----------------:|-----------------:|-------------------:|:-----------------|
| Colisión con motocicleta              |         4270 |                       45.62 |           2128 |             49.8 |               24 |               0.56 | Suficiente       |
| Colisión con vehículo automotor       |         2431 |                       25.97 |            398 |             16.4 |                5 |               0.21 | Suficiente       |
| Colisión con objeto fijo              |         1108 |                       11.84 |            360 |             32.5 |                5 |               0.45 | Suficiente       |
| Volcadura                             |          639 |                        6.83 |            501 |             78.4 |                7 |               1.1  | Suficiente       |
| Salida del camino                     |          296 |                        3.16 |            167 |             56.4 |                7 |               2.36 | Suficiente       |
| Colisión con ciclista                 |          275 |                        2.94 |            177 |             64.4 |                4 |               1.45 | Suficiente       |
| Colisión con peatón (atropellamiento) |          241 |                        2.57 |            241 |            100   |                6 |               2.49 | Suficiente       |
| Colisión con animal                   |           71 |                        0.76 |             47 |             66.2 |                1 |               1.41 | Suficiente       |
| Caída de pasajero                     |           22 |                        0.24 |             22 |            100   |                0 |               0    | Pequeña (n < 30) |
| Incendio                              |            7 |                        0.07 |              0 |              0   |                0 |               0    | Pequeña (n < 30) |

```text
Tipos más frecuentes: Colisión con motocicleta (45.6%), Colisión con vehículo automotor (26.0%), Colisión con objeto fijo (11.8%)
Mayor proporción con víctimas (n >= 30):
                    Tipo de accidente  Accidentes  % con víctimas  % con fallecidos
Colisión con peatón (atropellamiento)         241           100.0              2.49
                            Volcadura         639            78.4              1.10
                  Colisión con animal          71            66.2              1.41
                Colisión con ciclista         275            64.4              1.45

Chi-cuadrada = 1,602.2 (gl = 9), p = 0.00e+00; V de Cramér = 0.41
```

![fig_p4_tipos_frecuencia_y_gravedad](figuras/fig_p4_tipos_frecuencia_y_gravedad.png)

**Respuesta P4.** Los tipos más frecuentes son la **colisión con motocicleta (45.6%, 4,270 accidentes)**, la colisión con vehículo automotor (26.0%) y la colisión con objeto fijo (11.8%). Los tipos con **mayor proporción de eventos con víctimas** (con al menos 30 accidentes) son el **atropellamiento (100%)**, la **volcadura (78.4%)**, la colisión con animal (66.2%) y la colisión con ciclista (64.4%), muy por encima del promedio estatal de 43.2%. Los tipos con mayor proporción de eventos con fallecidos son el atropellamiento (2.49%) y la salida del camino (2.36%). Caída de pasajero (100%, n = 22) e incendio (0%, n = 7) tienen muestras pequeñas y no se interpretan. La gravedad **depende del tipo** de accidente (V de Cramér = 0.41). Que todos los atropellamientos tengan víctimas puede reflejar que los atropellamientos sin lesiones casi no se registran; es una hipótesis, no un resultado de la base.

### Pregunta 5. ¿Qué porcentaje de accidentes involucra motocicletas y cómo cambia la proporción con víctimas cuando hay una motocicleta?

```text
Accidentes que involucran motocicleta (INVOLUCRA_MOTO = 1): 5,570 de 9,360 = 59.5%
Solo 'Colisión con motocicleta' (tipo de accidente)     : 4,270 de 9,360 = 45.6%
Con motocicleta en otro tipo de accidente               : 1,300 (13.9%)
```

| Grupo           |   Accidentes |   Con víctimas |   % con víctimas |   Con fallecidos |   % con fallecidos |   Heridos (personas) |   Heridos por accidente |   Fallecidos (personas) |
|:----------------|-------------:|---------------:|-----------------:|-----------------:|-------------------:|---------------------:|------------------------:|------------------------:|
| Con motocicleta |         5570 |           3197 |             57.4 |               47 |               0.84 |                 4121 |                    0.74 |                      47 |
| Sin motocicleta |         3790 |            844 |             22.3 |               12 |               0.32 |                 1135 |                    0.3  |                      29 |
| Total           |         9360 |           4041 |             43.2 |               59 |               0.63 |                 5256 |                    0.56 |                      76 |

```text
Con motocicleta: 57.4% con víctimas | Sin motocicleta: 22.3%
Diferencia: +35.1 puntos porcentuales (IC 95%: 33.3 a 37.0)
Razón de proporciones: 2.58 veces | Chi-cuadrada = 1,132.9, p = 2.31e-248
```

| Tipo                            |   Accidentes |   Con_victimas |   Pct |
|:--------------------------------|-------------:|---------------:|------:|
| Colisión con motocicleta        |         4270 |           2128 |  49.8 |
| Otro tipo de accidente con moto |         1300 |           1069 |  82.2 |

```text
La proporción con víctimas es mayor con motocicleta en 18 de 18 municipios con 100 o más accidentes
```

| MUNICIPIO       |   Con motocicleta |   Sin motocicleta |   Diferencia (puntos porcentuales) |
|:----------------|------------------:|------------------:|-----------------------------------:|
| Tixkokob        |              83.9 |              22.2 |                               61.7 |
| Hunucmá         |              60.8 |               0   |                               60.8 |
| Motul           |              75.7 |              18.6 |                               57.1 |
| Valladolid      |              66   |               9.7 |                               56.3 |
| Umán            |              64   |               8.7 |                               55.3 |
| Tekax           |              65.5 |              13.3 |                               52.2 |
| Ticul           |              61   |               9.6 |                               51.4 |
| Mérida          |              92.8 |              42.2 |                               50.6 |
| Tecoh           |              87.1 |              43.3 |                               43.8 |
| Progreso        |              51.4 |              12.7 |                               38.6 |
| Peto            |              60.1 |              26.3 |                               33.8 |
| Muna            |              50.6 |              17.9 |                               32.7 |
| Oxkutzcab       |              30.8 |               0   |                               30.8 |
| Dzilam González |              70   |              40   |                               30   |
| Conkal          |              34.3 |               5.1 |                               29.2 |
| Tizimín         |              29.4 |               6.1 |                               23.2 |
| Izamal          |              39.8 |              19.7 |                               20.1 |
| Kanasín         |              23.4 |               6   |                               17.5 |

![fig_p5_motocicleta_y_gravedad](figuras/fig_p5_motocicleta_y_gravedad.png)

**Respuesta P5.** **59.5% de los accidentes (5,570 de 9,360) involucra al menos una motocicleta**; solo 45.6% está registrado como "colisión con motocicleta" y otro 13.9% son accidentes de otro tipo donde también participó una moto. Cuando hay motocicleta, **57.4% de los accidentes tiene víctimas, frente a 22.3% cuando no la hay**: +35.1 puntos porcentuales (IC 95%: 33.3 a 37.0), es decir, **2.58 veces** más (p < 0.001). También sube la proporción con fallecidos (0.84% vs 0.32%). La diferencia aparece en **los 18 municipios** con 100 o más accidentes, por lo que no depende de un solo lugar. Es una asociación: no mide por sí sola el efecto causal de la moto.

### Pregunta 6. ¿Qué información adicional permitiría evaluar el riesgo vial entre municipios, más allá del número de accidentes?
Comparar municipios solo con **conteos** mide cuántos accidentes se registraron, no qué tan **riesgoso** es circular. Primero se verifica con código qué hay (y qué falta) en la base, y luego se enumera la información necesaria.

```text
Columnas con población, parque vehicular, kilómetros o aforo en la base: ninguna
```

| Medida                                             |   Valor |
|:---------------------------------------------------|--------:|
| Municipios del estado (catálogo)                   |   106   |
| Municipios con al menos 1 accidente                |    53   |
| Municipios sin ningún registro                     |    53   |
| Municipios con menos de 10 accidentes              |     9   |
| Mediana de accidentes por municipio                |    44   |
| % del total en los 3 municipios con más accidentes |    49.5 |
| % del total en los 10 con más accidentes           |    78.2 |

![fig_p6_concentracion_municipal](figuras/fig_p6_concentracion_municipal.png)

**Respuesta P6.** Con **conteos**, Mérida, Kanasín y Valladolid parecen los más riesgosos, pero **el número de accidentes sigue de cerca el tamaño de la población** (correlación de 0.81 entre accidentes y habitantes). Al normalizar por **10,000 habitantes** (Censo 2020, INEGI) el orden cambia: el estado promedia **40.3** accidentes por 10,000 habitantes; **Mérida baja a 20.7**, mientras **Valladolid (128.6), Ticul (126.2), Kanasín (104.4) y Progreso (101.8)** quedan muy por encima. Los municipios pequeños pueden tener tasas altas con pocos casos (Dzilam González, 160.3, con 100 accidentes), así que conviene confirmar con varios años antes de concluir. Solo 53 de 106 municipios tienen registros, y la tasa no distingue entre cero accidentes y falta de captación. Para completar la evaluación de riesgo también faltarían **parque vehicular, longitud vial y kilómetros recorridos**, que la base no incluye.

| Información adicional                       | Qué permite calcular                                           | Posible fuente                                                     |
|:--------------------------------------------|:---------------------------------------------------------------|:-------------------------------------------------------------------|
| Población por municipio                     | Tasa de accidentes por cada 10,000 habitantes                  | INEGI, Censo de Población y Vivienda 2020 / proyecciones de CONAPO |
| Parque vehicular registrado por municipio   | Accidentes por cada 1,000 vehículos registrados                | INEGI, Vehículos de motor registrados en circulación               |
| Longitud de la red vial por municipio       | Accidentes por kilómetro de vialidad                           | INEGI, Red Nacional de Caminos                                     |
| Volumen de tránsito o kilómetros recorridos | Accidentes por millón de vehículos-kilómetro (exposición real) | Aforos de las autoridades de tránsito (no disponibles en ATUS)     |
| Criterio de captación de cada municipio     | Saber si 'cero accidentes' es cero real o falta de registro    | INEGI, metodología ATUS y fuentes informantes                      |

```text
Municipios con accidentes y población: 53 de 106
Tasa por 10,000 habitantes calculada para 53 municipios
Tasa estatal: 40.3 accidentes por 10,000 habitantes
Municipio con más accidentes por habitante: Dzilam González (160.3)
```
