# Sección 3. Calidad de datos

Documento de la **sección 3**: evaluación de completitud, unicidad, validez y consistencia, con la tabla de problemas, tratamiento y efecto en los resultados. Genera la base limpia `data/processed/atus_2025_yucatan_limpio.csv`.

## 3. Calidad de datos

Se evalúan las cuatro dimensiones que pide la rúbrica (**completitud, unicidad, validez y consistencia**), se cuantifica cada problema, se justifica su tratamiento y se explica cómo afecta los resultados. Los **valores atípicos y códigos especiales se interpretan antes de modificarse**.

```text
Registros a evaluar: 9,360 | columnas: 60
```

### 3.1 Completitud
Se miden dos cosas: los **valores nulos** y los **códigos que significan "sin información"** (por ejemplo, "Se ignora"), que no aparecen como nulos pero tampoco aportan un dato real.

```text
Columnas con valores nulos:
```

|                |   nulos |   % nulos |
|:---------------|--------:|----------:|
| EDAD_CONDUCTOR |     925 |      9.88 |

```text
Nulos en las variables de las preguntas P1-P5: 0
```

| Variable           | Valor sin información                         |   Registros |   % de los registros |   Completitud efectiva (%) |
|:-------------------|:----------------------------------------------|------------:|---------------------:|---------------------------:|
| EDAD_CONDUCTOR     | Nulo (edad 0 = se fugó; 99 = no especificado) |         925 |                 9.88 |                      90.12 |
| SEXO_CONDUCTOR     | 'Se fugó'                                     |         758 |                 8.1  |                      91.9  |
| ALIENTO_ALCOHOLICO | 'Se ignora'                                   |        2090 |                22.33 |                      77.67 |
| USO_CINTURON       | 'Se ignora'                                   |        3877 |                41.42 |                      58.58 |

![fig_calidad_01_sin_informacion](figuras/fig_calidad_01_sin_informacion.png)

### 3.2 Unicidad
La base **no trae un identificador** de accidente, así que la unicidad se evalúa buscando registros idénticos en todos los campos originales de INEGI y registros que coinciden en fecha, hora y lugar.

| Verificación                                            |   Registros |   % de los registros |
|:--------------------------------------------------------|------------:|---------------------:|
| Filas idénticas en las 60 columnas                      |           0 |                 0    |
| Filas idénticas en todos los campos originales de INEGI |           0 |                 0    |
| Filas que comparten mes, día, hora, minuto y municipio  |          68 |                 0.73 |
| ... y además el mismo tipo de accidente                 |          24 |                 0.26 |

### 3.3 Validez
Cada campo se compara contra el **rango y el catálogo oficial** de INEGI (`fd_bd_atus_2025.pdf` y el diccionario de claves). Se cuentan los registros que incumplen cada regla.

```text
Reglas evaluadas: 20 | reglas con incumplimientos: 0
```

| Regla de validez                            | Variable(s)              |   Registros que incumplen |   % de los registros |
|:--------------------------------------------|:-------------------------|--------------------------:|---------------------:|
| ANIO igual a 2025                           | ANIO                     |                         0 |                    0 |
| EDO igual a 31 (Yucatán)                    | EDO                      |                         0 |                    0 |
| MES entre 1 y 12                            | MES                      |                         0 |                    0 |
| DIA forma una fecha real con ANIO y MES     | DIA                      |                         0 |                    0 |
| HORA entre 0 y 23 (99 = no especificado)    | HORA                     |                         0 |                    0 |
| MINUTOS entre 0 y 59 (99 = no especificado) | MINUTOS                  |                         0 |                    0 |
| MPIO existe en el catálogo de municipios    | MPIO                     |                         0 |                    0 |
| TIPACCID entre 1 y 12                       | TIPACCID                 |                         0 |                    0 |
| DIASEMANA entre 1 y 7                       | DIASEMANA                |                         0 |                    0 |
| URBANA entre 0 y 2                          | URBANA                   |                         0 |                    0 |
| SUBURBANA entre 0 y 3                       | SUBURBANA                |                         0 |                    0 |
| CAUSAACCI entre 1 y 5                       | CAUSAACCI                |                         0 |                    0 |
| CAPAROD entre 1 y 2                         | CAPAROD                  |                         0 |                    0 |
| SEXO entre 1 y 3                            | SEXO                     |                         0 |                    0 |
| ALIENTO entre 4 y 6                         | ALIENTO                  |                         0 |                    0 |
| CINTURON entre 7 y 9                        | CINTURON                 |                         0 |                    0 |
| EDAD entre 12 y 98, o código 0 / 99         | EDAD                     |                         0 |                    0 |
| Cada columna de vehículos entre 0 y 9       | 13 columnas de vehículos |                         0 |                    0 |
| Víctimas entre 0 y 99 en cada columna       | 10 columnas de víctimas  |                         0 |                    0 |
| Al menos un vehículo involucrado            | TOTAL_VEHICULOS          |                         0 |                    0 |

### 3.4 Consistencia
La consistencia revisa que **campos relacionados no se contradigan** (por ejemplo, un accidente "colisión con motocicleta" debe tener al menos una motocicleta). Se separan los **errores** (contradicciones lógicas) de las **observaciones por interpretar** (casos raros pero posibles, que no se modifican).

| Regla de consistencia                                     |   Registros que incumplen |   % de los registros |
|:----------------------------------------------------------|--------------------------:|---------------------:|
| DIASEMANA coincide con el día de la semana de la fecha    |                         0 |                    0 |
| Cada accidente es urbano o suburbano, no ambos ni ninguno |                         0 |                    0 |
| 'Colisión con motocicleta' tiene al menos una motocicleta |                         0 |                    0 |
| 'Colisión con ciclista' tiene al menos una bicicleta      |                         0 |                    0 |
| 'Colisión con vehículo automotor' tiene 2 o más vehículos |                         0 |                    0 |
| 'Colisión con peatón' tiene al menos una víctima peatón   |                         0 |                    0 |
| Hay víctimas ciclistas solo si participó una bicicleta    |                         0 |                    0 |
| Sexo 'Se fugó' coincide con edad 0 (se fugó)              |                         0 |                    0 |
| TIPO_SEVERIDAD 'Solo daños materiales' no tiene víctimas  |                         0 |                    0 |

| Observación                                                                     |   Registros | Interpretación                                                                                                                             |   % de los registros |
|:--------------------------------------------------------------------------------|------------:|:-------------------------------------------------------------------------------------------------------------------------------------------|---------------------:|
| Objeto fijo, volcadura o salida del camino con 2 o más vehículos                |         940 | Posible: el accidente puede involucrar a más de un vehículo aunque el tipo registrado sea el de la primera colisión.                       |                10.04 |
| Víctima peatón en un accidente que no es 'colisión con peatón'                  |           8 | Posible: un accidente de varios vehículos puede alcanzar también a un peatón.                                                              |                 0.09 |
| Motocicleta presente en un accidente cuyo tipo no es 'colisión con motocicleta' |        1300 | Esperado: la motocicleta puede participar en otros tipos (con ciclista, peatón, objeto fijo...). Por eso la pregunta 5 usa INVOLUCRA_MOTO. |                13.89 |

### 3.5 Valores atípicos y códigos especiales
Antes de modificar cualquier valor extremo se revisa su **contexto**: un valor atípico puede ser un hecho real y grave, no un error.

```text
 Fallecidos en el accidente  Accidentes
                          0        9301
                          1          56
                          2           2
                         16           1
```

|                   | Registro extremo                |
|:------------------|:--------------------------------|
| MES_NOMBRE        | Septiembre                      |
| DIA               | 13                              |
| DIA_SEMANA_NOMBRE | Sábado                          |
| HORA              | 18                              |
| MUNICIPIO         | Kopomá                          |
| ZONA              | Suburbana                       |
| LUGAR_SUBURBANO   | Carretera estatal               |
| TIPO_ACCIDENTE    | Colisión con vehículo automotor |
| TOTAL_VEHICULOS   | 3                               |
| AUTOMOVIL         | 1                               |
| MICROBUS          | 1                               |
| TRACTOR           | 1                               |
| CONDMUERTO        | 1                               |
| PASAMUERTO        | 15                              |
| PASAHERIDO        | 2                               |
| TOTAL_MUERTOS     | 16                              |
| TOTAL_HERIDOS     | 3                               |

```text
Conductores de 12 a 17 años: 338 | de 80 años o más: 24
```

| Variable        |   Valor máximo | Referencia                       |   Registros por encima del umbral |
|:----------------|---------------:|:---------------------------------|----------------------------------:|
| TOTAL_MUERTOS   |             16 | El siguiente valor más alto es 2 |                                 1 |
| TOTAL_HERIDOS   |              9 | Percentil 99.9 = 4.6             |                                 2 |
| TOTAL_VEHICULOS |              7 | Percentil 99.9 = 4.0             |                                 5 |
| EDAD_CONDUCTOR  |             88 | Rango Tukey: -6 a 78 años        |                                32 |

![fig_calidad_02_atipicos](figuras/fig_calidad_02_atipicos.png)

### 3.6 Tabla de problemas, tratamiento y efecto en los resultados

| Dimensión    | Problema detectado                               | Cuantificación                                                                           | Tratamiento                                                              | Justificación                                                                                                  | Efecto en los resultados                                                                           |
|:-------------|:-------------------------------------------------|:-----------------------------------------------------------------------------------------|:-------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------|
| Completitud  | Edad del conductor ausente                       | 925 registros (9.9%): 758 se fugaron (edad 0) y 167 sin especificar (99)                 | Se convierten 0 y 99 a nulo (EDAD_CONDUCTOR). No se imputa.              | El 0 no es un dato perdido al azar, significa fuga; imputar una edad inventaría un dato.                       | La edad solo describe a conductores identificados. No afecta P1 a P5, que no usan edad.            |
| Completitud  | Conductor que se fugó                            | 758 registros (8.1%)                                                                     | Se conserva como categoría propia 'Se fugó' en SEXO_CONDUCTOR.           | La fuga es información relevante en sí misma.                                                                  | Los porcentajes por sexo se calculan sobre los conductores identificados, no sobre el total.       |
| Completitud  | Aliento alcohólico y uso de cinturón 'Se ignora' | 2,090 (22.3%) en aliento y 3,877 (41.4%) en cinturón                                     | Se conserva 'Se ignora' como categoría. Nunca se agrupa con 'No'.        | Tratar 'Se ignora' como 'No' subestimaría el alcohol y la falta de cinturón.                                   | No se puede estimar la prevalencia real de ambas condiciones. Son variables complementarias.       |
| Unicidad     | Registros repetidos                              | 0 filas idénticas; 0 idénticas en campos originales                                      | No se elimina ningún registro.                                           | Hay 24 filas con misma fecha, hora y lugar, pero difieren en otros campos: son accidentes distintos.           | El conteo de accidentes (9,360) no se modifica.                                                    |
| Validez      | Valores fuera de rango o de catálogo             | 0 incumplimientos en 20 reglas                                                           | No se requiere corrección.                                               | Todos los campos respetan los rangos y catálogos oficiales de INEGI.                                           | Sin efecto en los resultados.                                                                      |
| Consistencia | Contradicciones entre campos                     | 0 incumplimientos en 9 reglas                                                            | No se requiere corrección.                                               | Día de la semana, zona, tipo de accidente, vehículos y víctimas son coherentes entre sí.                       | Sin efecto en los resultados.                                                                      |
| Consistencia | Motocicleta en accidentes de otro tipo           | 1,300 accidentes (13.9%) con moto cuyo tipo no es 'colisión con motocicleta'             | Se define INVOLUCRA_MOTO (motocicleta presente) para la pregunta 5.      | El tipo de accidente solo describe la colisión principal; la presencia de la moto es más completa.             | El porcentaje con motocicleta es mayor al que daría solo el tipo de accidente.                     |
| Atípicos     | Un accidente con 16 fallecidos                   | 1 registro; el siguiente valor más alto es 2. Representa 21.1% de los fallecidos del año | Se conserva y se marca con OUTLIER_VICTIMAS. Se reporta la sensibilidad. | Es un hecho posible y grave (3 vehículos, incluido un microbús, en carretera estatal), no un error de captura. | Fallecidos por cada 100 accidentes: 0.81 con el caso y 0.64 sin él.                                |
| Cobertura    | Municipios sin accidentes registrados            | 53 de 106 municipios, sin ningún 'certificado cero'                                      | No se imputan ceros ni se estiman accidentes.                            | No se puede distinguir entre cero accidentes y falta de captación.                                             | Los rankings comparan solo los 53 municipios con información.                                      |
| Cobertura    | Solo zonas urbanas y suburbanas no federales     | Alcance de ATUS                                                                          | Se declara como limitación.                                              | Es una característica de la fuente, no del procesamiento.                                                      | Los accidentes en carreteras federales no están en la base: no representa todos los hechos viales. |

### 3.7 Efecto de la limpieza y base lista para el análisis
No se elimina ningún registro: los problemas son de **información faltante o codificada**, no de errores. La limpieza consiste en **marcar** los casos especiales con banderas para que las siguientes secciones puedan filtrarlos o analizarlos con sensibilidad.

```text
Base limpia guardada en data/processed/atus_2025_yucatan_limpio.csv
```

| Medida                      |   Antes |   Después |
|:----------------------------|--------:|----------:|
| Registros                   | 9360    |   9360    |
| Columnas                    |   60    |     63    |
| Nulos en EDAD_CONDUCTOR     |  925    |    925    |
| Accidentes con víctimas (%) |   43.17 |     43.17 |
| Fallecidos (personas)       |   76    |     76    |
| Heridos (personas)          | 5256    |   5256    |
