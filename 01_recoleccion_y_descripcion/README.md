# Secciones 1 y 2. Recolección y descripción de los datos

Documento de las **secciones 1 y 2**: de dónde vienen los datos, qué representa cada registro y qué significa cada variable. Todo el código está en el notebook de esta carpeta.

```text
ATUS Yucatán 2025: 9,360 registros × 60 columnas | diccionario: 149 claves
```

---
## 1. Recolección de datos

### 1.1 Ficha de la fuente

| Elemento | Detalle |
|---|---|
| **Institución responsable** | Instituto Nacional de Estadística y Geografía (INEGI), Dirección de Estadísticas Económicas de Registros Administrativos (según la descripción del archivo) |
| **Programa / estadística** | Accidentes de tránsito terrestre en zonas urbanas y suburbanas (ATUS), información anual |
| **Enlace de la fuente** | https://www.inegi.org.mx/programas/accidentes/#microdatos |
| **Fecha de acceso** | Viernes 27 de noviembre de 2026 |
| **Versión o fecha de corte** | Edición anual **2025** (campo `ANIO` = 2025), archivo de microdatos en formato DBF |
| **Archivos utilizados** | `atus_2025.DBF` (microdatos originales), `fd_bd_atus_2025.pdf` (descripción de campos de INEGI), `diccionario_claves_atus_2025.csv` (catálogo de claves) y `atus_2025_yucatan_decodificado.csv` (versión de trabajo) |
| **Cobertura temporal** | Enero a diciembre de 2025 (se verifica abajo) |
| **Cobertura geográfica** | Estado de Yucatán (`EDO` = 31) |
| **Cobertura temática** | Accidentes de tránsito terrestre ocurridos en **zonas urbanas y suburbanas**. Lo que queda fuera de esa cobertura se detalla en la pregunta 1 del caso |

### 1.2 Trazabilidad de los archivos
1. `atus_2025.DBF` es el archivo original descargado de INEGI (microdatos de todo el país).
2. `atus_2025_yucatan_decodificado.csv` es la versión de trabajo derivada del DBF: se filtró `EDO = 31` (Yucatán), se conservaron los campos originales y se agregaron columnas **decodificadas** (nombres en lugar de claves) y **derivadas** (por ejemplo `TOTAL_MUERTOS`, `TOTAL_HERIDOS`, `CON_VICTIMAS`, `INVOLUCRA_MOTO`).
3. La sección 1.5 comprueba que el CSV coincide con el DBF original, la 2.3 documenta cada columna y la 2.5 comprueba que las derivadas coinciden con su fórmula.

### 1.3 Justificación de la selección de datos
- **Fuente oficial y pública:** ATUS es la estadística de INEGI sobre accidentes viales y es la que propone el caso.
- **Un registro por accidente:** permite contar accidentes por municipio, horario, día y tipo, que es lo que piden las preguntas 2 a 5.
- **Variables suficientes:** incluye municipio, hora, día de la semana, tipo de accidente, vehículos involucrados (incluida motocicleta) y víctimas, necesarias para las seis preguntas.
- **Año completo:** 2025 trae los 12 meses, como exige el alcance del caso (un año completo dentro de la cobertura de ATUS).
- **Diccionario oficial:** el PDF de INEGI y el catálogo de claves permiten interpretar los códigos sin suposiciones.

### 1.4 Integración de fuentes
No se integran fuentes distintas: todo proviene de **una sola fuente** (ATUS 2025 de INEGI). El diccionario de claves y el PDF son documentación de esa misma edición, por lo que no hay problema de compatibilidad entre fuentes. La limitante es que no hay datos de población ni de parque vehicular para calcular tasas (pregunta 6).

```text
Año(s) en la base          : [2025]
Entidad(es) en la base     : [31] (31 = Yucatán)
Meses presentes            : 12 de 12
Primer / último mes        : 1 / 12
Municipios con registros   : 53
Municipios en el diccionario: 106
```

| MES_NOMBRE   |   accidentes |
|:-------------|-------------:|
| Enero        |          721 |
| Febrero      |          685 |
| Marzo        |          887 |
| Abril        |          726 |
| Mayo         |          796 |
| Junio        |          710 |
| Julio        |          745 |
| Agosto       |          773 |
| Septiembre   |          796 |
| Octubre      |          814 |
| Noviembre    |          767 |
| Diciembre    |          940 |

### 1.5 Verificación contra el archivo original de INEGI
Para comprobar la **procedencia** del CSV de trabajo se lee el DBF original con un lector incluido en el repositorio (`src/leer_dbf.py`), se filtra Yucatán (`EDO = 31`) y se compara registro por registro con el CSV.

```text
Registros del DBF original (todo el país): 380,391
Registros de Yucatán en el DBF (EDO = 31): 9,360
Registros del CSV de trabajo             : 9,360
Los 40 campos originales coinciden en todos los registros: True
```

---
## 2. Descripción de los datos

### 2.1 Qué representa cada registro
Cada fila es **un accidente de tránsito terrestre** ocurrido en una zona urbana o suburbana de Yucatán en 2025 y registrado en ATUS. No es una persona ni un vehículo: los vehículos y las víctimas del accidente vienen como conteos en columnas.

### 2.2 Dimensiones del dataset

```text
Filas (accidentes)     : 9,360
Columnas               : 60
Memoria aproximada     : 11.4 MB
Columnas agregadas     : 24 (decodificadas o derivadas, de ANIO a CON_VICTIMAS)
Columnas originales    : 36 (de EDO a OTROHERIDO)
```

### 2.3 Tabla de variables (tipo, unidad y significado)
`Origen` indica si la columna viene **tal cual de INEGI** (Original), si es el **nombre de una clave** (Decodificada) o si **se calculó** (Derivada). `Tipo de dato` es el tipo que lee pandas. `Pregunta(s)` señala dónde se usa en el caso (Complementaria = apoyo para describir o explorar).

| Variable           | Origen                                         | Tipo conceptual            | Tipo de dato (pandas)   | Unidad de medida                | Significado                                                                                                       | Pregunta(s)    |
|:-------------------|:-----------------------------------------------|:---------------------------|:------------------------|:--------------------------------|:------------------------------------------------------------------------------------------------------------------|:---------------|
| ANIO               | Original                                       | Numérica discreta (fecha)  | int64                   | Año                             | Año de referencia de la información (2025).                                                                       | Contexto       |
| MES_NOMBRE         | Decodificada de MES                            | Categórica ordinal         | str                     | Mes                             | Nombre del mes en que ocurrió el accidente.                                                                       | Complementaria |
| DIA                | Original                                       | Numérica discreta (fecha)  | int64                   | Día del mes (1 a 31)            | Día del mes en que ocurrió el accidente.                                                                          | Complementaria |
| DIA_SEMANA_NOMBRE  | Decodificada de DIASEMANA                      | Categórica ordinal         | str                     | Día de la semana                | Día de la semana del accidente (lunes a domingo).                                                                 | P3             |
| HORA               | Original                                       | Numérica discreta (hora)   | int64                   | Hora (0 a 23)                   | Hora en que ocurrió el accidente.                                                                                 | P3             |
| MINUTOS            | Original                                       | Numérica discreta (hora)   | int64                   | Minutos (0 a 59)                | Minutos de la hora del accidente.                                                                                 | Complementaria |
| FRANJA_HORARIA     | Derivada de HORA                               | Categórica ordinal         | str                     | Franja de 6 horas               | Madrugada (0-5 h), Mañana (6-11 h), Tarde (12-17 h) y Noche (18-23 h).                                            | P3             |
| MUNICIPIO          | Decodificada de MPIO                           | Categórica nominal         | str                     | Nombre de municipio             | Municipio de Yucatán donde ocurrió el accidente.                                                                  | P2             |
| ZONA               | Derivada de URBANA y SUBURBANA                 | Categórica nominal         | str                     | Urbana / Suburbana              | Zona donde ocurrió el accidente.                                                                                  | P1             |
| LUGAR_URBANO       | Decodificada de URBANA                         | Categórica nominal         | str                     | Categoría                       | En zona urbana: intersección o no intersección. En suburbana: No aplica.                                          | P1             |
| LUGAR_SUBURBANO    | Decodificada de SUBURBANA                      | Categórica nominal         | str                     | Categoría                       | En zona suburbana: camino rural, carretera estatal u otro camino. En urbana: No aplica.                           | P1             |
| TIPO_ACCIDENTE     | Decodificada de TIPACCID                       | Categórica nominal         | str                     | Categoría                       | Tipo de accidente (colisión con vehículo, con motocicleta, volcadura, etc.).                                      | P1, P4         |
| CAUSA_PROBABLE     | Decodificada de CAUSAACCI                      | Categórica nominal         | str                     | Categoría                       | Causa probable o presunta: conductor, peatón o pasajero, falla del vehículo, mala condición del camino, otra.     | Complementaria |
| CAPA_RODAMIENTO    | Decodificada de CAPAROD                        | Categórica nominal         | str                     | Categoría                       | Pavimentada o no pavimentada.                                                                                     | Complementaria |
| SEXO_CONDUCTOR     | Decodificada de SEXO                           | Categórica nominal         | str                     | Categoría                       | Sexo del conductor presunto responsable (incluye la categoría 'Se fugó').                                         | Complementaria |
| EDAD_CONDUCTOR     | Derivada de EDAD (0 y 99 pasan a nulo)         | Numérica discreta          | float64                 | Años                            | Edad del conductor presunto responsable. Nulo cuando se fugó (0) o no se especificó (99).                         | Complementaria |
| ALIENTO_ALCOHOLICO | Decodificada de ALIENTO                        | Categórica nominal         | str                     | Sí / No / Se ignora             | Si el conductor presunto responsable tenía aliento alcohólico.                                                    | Complementaria |
| USO_CINTURON       | Decodificada de CINTURON                       | Categórica nominal         | str                     | Sí / No / Se ignora             | Si se usaba cinturón de seguridad.                                                                                | Complementaria |
| TOTAL_VEHICULOS    | Derivada: suma de las 13 columnas de vehículos | Numérica discreta (conteo) | int64                   | Vehículos                       | Total de vehículos involucrados en el accidente.                                                                  | Complementaria |
| INVOLUCRA_MOTO     | Derivada: 1 si MOTOCICLET > 0                  | Binaria (0/1)              | int64                   | Indicador                       | 1 si al menos una motocicleta participó en el accidente, sea cual sea su tipo.                                    | P5             |
| TOTAL_MUERTOS      | Derivada: suma de las 5 columnas *MUERTO       | Numérica discreta (conteo) | int64                   | Personas                        | Total de personas fallecidas en el accidente.                                                                     | P4, P5         |
| TOTAL_HERIDOS      | Derivada: suma de las 5 columnas *HERIDO       | Numérica discreta (conteo) | int64                   | Personas                        | Total de personas heridas en el accidente.                                                                        | P4, P5         |
| TIPO_SEVERIDAD     | Derivada de TOTAL_MUERTOS y TOTAL_HERIDOS      | Categórica ordinal         | str                     | Categoría                       | Con fallecidos si hay muertos; con heridos si no hay muertos pero sí heridos; solo daños materiales en los demás. | P4             |
| CON_VICTIMAS       | Derivada: 1 si muertos + heridos > 0           | Binaria (0/1)              | int64                   | Indicador                       | 1 si el accidente tuvo al menos un herido o fallecido.                                                            | P4, P5         |
| EDO                | Original                                       | Código categórico          | int64                   | Clave de entidad                | Clave de la entidad federativa (31 = Yucatán).                                                                    | Contexto       |
| MES                | Original                                       | Numérica discreta (fecha)  | int64                   | Mes (1 a 12)                    | Mes de referencia de la información.                                                                              | Complementaria |
| MPIO               | Original                                       | Código categórico          | int64                   | Clave de municipio              | Clave del municipio (se interpreta con el diccionario).                                                           | P2             |
| DIASEMANA          | Original                                       | Código categórico          | int64                   | Clave (1 = lunes a 7 = domingo) | Día de la semana; 0 = certificado cero y 8 = no especificado.                                                     | P3             |
| URBANA             | Original                                       | Código categórico          | int64                   | Clave                           | 0 = zona suburbana; 1 = intersección; 2 = no intersección.                                                        | P1             |
| SUBURBANA          | Original                                       | Código categórico          | int64                   | Clave                           | 0 = zona urbana; 1 = camino rural; 2 = carretera estatal; 3 = otro camino.                                        | P1             |
| TIPACCID           | Original                                       | Código categórico          | int64                   | Clave (0 a 12)                  | Tipo de accidente según el catálogo de INEGI.                                                                     | P1, P4         |
| AUTOMOVIL          | Original                                       | Numérica discreta (conteo) | int64                   | Vehículos                       | Número de vehículos tipo 'Automóvil' involucrados.                                                                | Complementaria |
| CAMPASAJ           | Original                                       | Numérica discreta (conteo) | int64                   | Vehículos                       | Número de vehículos tipo 'Camioneta para pasajeros' involucrados.                                                 | Complementaria |
| MICROBUS           | Original                                       | Numérica discreta (conteo) | int64                   | Vehículos                       | Número de vehículos tipo 'Microbús' involucrados.                                                                 | Complementaria |
| PASCAMION          | Original                                       | Numérica discreta (conteo) | int64                   | Vehículos                       | Número de vehículos tipo 'Camión urbano de pasajeros' involucrados.                                               | Complementaria |
| OMNIBUS            | Original                                       | Numérica discreta (conteo) | int64                   | Vehículos                       | Número de vehículos tipo 'Ómnibus' involucrados.                                                                  | Complementaria |
| TRANVIA            | Original                                       | Numérica discreta (conteo) | int64                   | Vehículos                       | Número de vehículos tipo 'Trolebús o tranvía' involucrados.                                                       | Complementaria |
| CAMIONETA          | Original                                       | Numérica discreta (conteo) | int64                   | Vehículos                       | Número de vehículos tipo 'Camioneta de carga' involucrados.                                                       | Complementaria |
| CAMION             | Original                                       | Numérica discreta (conteo) | int64                   | Vehículos                       | Número de vehículos tipo 'Camión de carga' involucrados.                                                          | Complementaria |
| TRACTOR            | Original                                       | Numérica discreta (conteo) | int64                   | Vehículos                       | Número de vehículos tipo 'Tractor con o sin remolque' involucrados.                                               | Complementaria |
| FERROCARRI         | Original                                       | Numérica discreta (conteo) | int64                   | Vehículos                       | Número de vehículos tipo 'Ferrocarril' involucrados.                                                              | Complementaria |
| MOTOCICLET         | Original                                       | Numérica discreta (conteo) | int64                   | Vehículos                       | Número de vehículos tipo 'Motocicleta' involucrados.                                                              | P5             |
| BICICLETA          | Original                                       | Numérica discreta (conteo) | int64                   | Vehículos                       | Número de vehículos tipo 'Bicicleta' involucrados.                                                                | Complementaria |
| OTROVEHIC          | Original                                       | Numérica discreta (conteo) | int64                   | Vehículos                       | Número de vehículos tipo 'Otro vehículo' involucrados.                                                            | Complementaria |
| CAUSAACCI          | Original                                       | Código categórico          | int64                   | Clave (1 a 5)                   | Causa probable o presunta del accidente.                                                                          | Complementaria |
| CAPAROD            | Original                                       | Código categórico          | int64                   | Clave (1 a 2)                   | Capa de rodamiento: 1 = pavimentada; 2 = no pavimentada.                                                          | Complementaria |
| SEXO               | Original                                       | Código categórico          | int64                   | Clave (1 a 3)                   | Sexo del conductor presunto responsable: 1 = se fugó; 2 = hombre; 3 = mujer.                                      | Complementaria |
| ALIENTO            | Original                                       | Código categórico          | int64                   | Clave (4 a 6)                   | Aliento alcohólico: 4 = sí; 5 = no; 6 = se ignora.                                                                | Complementaria |
| CINTURON           | Original                                       | Código categórico          | int64                   | Clave (7 a 9)                   | Uso de cinturón: 7 = sí; 8 = no; 9 = se ignora.                                                                   | Complementaria |
| EDAD               | Original                                       | Numérica discreta          | int64                   | Años                            | Edad del conductor presunto responsable; 0 = se ignora porque se fugó; 99 = no especificado.                      | Complementaria |
| CONDMUERTO         | Original                                       | Numérica discreta (conteo) | int64                   | Personas                        | Número de víctimas: conductor muerto.                                                                             | P4, P5         |
| CONDHERIDO         | Original                                       | Numérica discreta (conteo) | int64                   | Personas                        | Número de víctimas: conductor herido.                                                                             | P4, P5         |
| PASAMUERTO         | Original                                       | Numérica discreta (conteo) | int64                   | Personas                        | Número de víctimas: pasajero muerto.                                                                              | P4, P5         |
| PASAHERIDO         | Original                                       | Numérica discreta (conteo) | int64                   | Personas                        | Número de víctimas: pasajero herido.                                                                              | P4, P5         |
| PEATMUERTO         | Original                                       | Numérica discreta (conteo) | int64                   | Personas                        | Número de víctimas: peatón muerto.                                                                                | P4, P5         |
| PEATHERIDO         | Original                                       | Numérica discreta (conteo) | int64                   | Personas                        | Número de víctimas: peatón herido.                                                                                | P4, P5         |
| CICLMUERTO         | Original                                       | Numérica discreta (conteo) | int64                   | Personas                        | Número de víctimas: ciclista muerto.                                                                              | P4, P5         |
| CICLHERIDO         | Original                                       | Numérica discreta (conteo) | int64                   | Personas                        | Número de víctimas: ciclista herido.                                                                              | P4, P5         |
| OTROMUERTO         | Original                                       | Numérica discreta (conteo) | int64                   | Personas                        | Número de víctimas: otro muerto.                                                                                  | P4, P5         |
| OTROHERIDO         | Original                                       | Numérica discreta (conteo) | int64                   | Personas                        | Número de víctimas: otro herido.                                                                                  | P4, P5         |

```text
Origen
Original        40
Decodificada    11
Derivada         9

Tipo conceptual
Numérica discreta (conteo)    26
Código categórico             11
Categórica nominal            10
Categórica ordinal             4
Numérica discreta (fecha)      3
Numérica discreta (hora)       2
Numérica discreta              2
Binaria (0/1)                  2
```

### 2.4 Variables seleccionadas para el Caso 4
Se trabajará con las variables marcadas P1 a P5 en la tabla (las necesarias para responder las seis preguntas). Las marcadas como **Complementaria** se usan para describir el contexto y explorar patrones adicionales. `EDO`, `ANIO` y `EDAD` original quedan como contexto o respaldo.

| Pregunta | Variables clave |
|---|---|
| P1. Cobertura de ATUS | `ZONA`, `LUGAR_URBANO`, `LUGAR_SUBURBANO`, `TIPO_ACCIDENTE` |
| P2. Municipios con más accidentes | `MUNICIPIO` |
| P3. Horarios y días de la semana | `FRANJA_HORARIA`, `HORA`, `DIA_SEMANA_NOMBRE` |
| P4. Tipos de accidente y gravedad | `TIPO_ACCIDENTE`, `TOTAL_MUERTOS`, `TOTAL_HERIDOS`, `TIPO_SEVERIDAD`, `CON_VICTIMAS` |
| P5. Motocicletas | `INVOLUCRA_MOTO`, `MOTOCICLET`, `CON_VICTIMAS` |
| P6. Información adicional para evaluar riesgo | No se resuelve con esta base: requiere población, parque vehicular y kilómetros recorridos |

```text
29 variables seleccionadas (P1 a P5):
['DIA_SEMANA_NOMBRE', 'HORA', 'FRANJA_HORARIA', 'MUNICIPIO', 'ZONA', 'LUGAR_URBANO', 'LUGAR_SUBURBANO', 'TIPO_ACCIDENTE', 'INVOLUCRA_MOTO', 'TOTAL_MUERTOS', 'TOTAL_HERIDOS', 'TIPO_SEVERIDAD', 'CON_VICTIMAS', 'MPIO', 'DIASEMANA', 'URBANA', 'SUBURBANA', 'TIPACCID', 'MOTOCICLET', 'CONDMUERTO', 'CONDHERIDO', 'PASAMUERTO', 'PASAHERIDO', 'PEATMUERTO', 'PEATHERIDO', 'CICLMUERTO', 'CICLHERIDO', 'OTROMUERTO', 'OTROHERIDO']
```

|                   | tipo   |   nulos |   valores_distintos |
|:------------------|:-------|--------:|--------------------:|
| DIA_SEMANA_NOMBRE | str    |       0 |                   7 |
| HORA              | int64  |       0 |                  24 |
| FRANJA_HORARIA    | str    |       0 |                   4 |
| MUNICIPIO         | str    |       0 |                  53 |
| ZONA              | str    |       0 |                   2 |
| LUGAR_URBANO      | str    |       0 |                   3 |
| LUGAR_SUBURBANO   | str    |       0 |                   3 |
| TIPO_ACCIDENTE    | str    |       0 |                  10 |
| INVOLUCRA_MOTO    | int64  |       0 |                   2 |
| TOTAL_MUERTOS     | int64  |       0 |                   4 |
| TOTAL_HERIDOS     | int64  |       0 |                   7 |
| TIPO_SEVERIDAD    | str    |       0 |                   3 |
| CON_VICTIMAS      | int64  |       0 |                   2 |
| MPIO              | int64  |       0 |                  53 |
| DIASEMANA         | int64  |       0 |                   7 |
| URBANA            | int64  |       0 |                   3 |
| SUBURBANA         | int64  |       0 |                   3 |
| TIPACCID          | int64  |       0 |                  10 |
| MOTOCICLET        | int64  |       0 |                   4 |
| CONDMUERTO        | int64  |       0 |                   3 |
| CONDHERIDO        | int64  |       0 |                   4 |
| PASAMUERTO        | int64  |       0 |                   4 |
| PASAHERIDO        | int64  |       0 |                   7 |
| PEATMUERTO        | int64  |       0 |                   2 |
| PEATHERIDO        | int64  |       0 |                   5 |
| CICLMUERTO        | int64  |       0 |                   2 |
| CICLHERIDO        | int64  |       0 |                   3 |
| OTROMUERTO        | int64  |       0 |                   1 |
| OTROHERIDO        | int64  |       0 |                   1 |

### 2.5 Interpretación de códigos con el diccionario oficial
Las claves se interpretan con la descripción de archivo de INEGI (`fd_bd_atus_2025.pdf`) y el catálogo `diccionario_claves_atus_2025.csv`. Primero se muestran los catálogos y después se comprueba que las columnas decodificadas coinciden con las claves originales.

```text

== MPIO (Yucatán): 106 claves (ejemplo) ==
      variable  clave significado
MPIO (Yucatán)      1       Abalá
MPIO (Yucatán)      2     Acanceh
MPIO (Yucatán)      3        Akil
MPIO (Yucatán)      4        Baca
MPIO (Yucatán)      5      Bokobá

== TIPACCID ==
 clave                           significado
     1       Colisión con vehículo automotor
     2 Colisión con peatón (atropellamiento)
     3                   Colisión con animal
     4              Colisión con objeto fijo
     5                             Volcadura
     6                     Caída de pasajero
     7                     Salida del camino
     8                              Incendio
     9              Colisión con ferrocarril
    10              Colisión con motocicleta
    11                 Colisión con ciclista
    12                                  Otro

== DIASEMANA ==
 clave     significado
     1           Lunes
     2          Martes
     3       Miércoles
     4          Jueves
     5         Viernes
     6          Sábado
     7         Domingo
     8 No especificado

== URBANA ==
 clave                significado
     0 No aplica (zona suburbana)
     1               Intersección
     2            No intersección

== SUBURBANA ==
 clave             significado
     0 No aplica (zona urbana)
     1            Camino rural
     2       Carretera estatal
     3             Otro camino

== CAUSAACCI ==
 clave               significado
     1                 Conductor
     2         Peatón o pasajero
     3        Falla del vehículo
     4 Mala condición del camino
     5                      Otra

== CAPAROD ==
 clave    significado
     1    Pavimentada
     2 No pavimentada

== SEXO ==
 clave significado
     1     Se fugó
     2      Hombre
     3       Mujer

== ALIENTO ==
 clave significado
     4          Sí
     5          No
     6   Se ignora

== CINTURON ==
 clave significado
     7          Sí
     8          No
     9   Se ignora
```

| clave     | decodificada       |   claves distintas |   etiquetas distintas | correspondencia 1 a 1   |
|:----------|:-------------------|-------------------:|----------------------:|:------------------------|
| TIPACCID  | TIPO_ACCIDENTE     |                 10 |                    10 | True                    |
| DIASEMANA | DIA_SEMANA_NOMBRE  |                  7 |                     7 | True                    |
| CAUSAACCI | CAUSA_PROBABLE     |                  5 |                     5 | True                    |
| CAPAROD   | CAPA_RODAMIENTO    |                  2 |                     2 | True                    |
| SEXO      | SEXO_CONDUCTOR     |                  3 |                     3 | True                    |
| ALIENTO   | ALIENTO_ALCOHOLICO |                  3 |                     3 | True                    |
| CINTURON  | USO_CINTURON       |                  3 |                     3 | True                    |
| MPIO      | MUNICIPIO          |                 53 |                    53 | True                    |
| MES       | MES_NOMBRE         |                 12 |                    12 | True                    |

|                                                    |   ¿Se cumple? |
|:---------------------------------------------------|--------------:|
| TOTAL_VEHICULOS = suma de 13 columnas de vehículos |             1 |
| TOTAL_MUERTOS = suma de 5 columnas *MUERTO         |             1 |
| TOTAL_HERIDOS = suma de 5 columnas *HERIDO         |             1 |
| CON_VICTIMAS = 1 si muertos + heridos > 0          |             1 |
| TIPO_SEVERIDAD coincide con su regla               |             1 |
| FRANJA_HORARIA coincide con HORA                   |             1 |
| INVOLUCRA_MOTO = 1 si MOTOCICLET > 0               |             1 |
| EDAD_CONDUCTOR nulo cuando EDAD es 0 o 99          |             1 |

### 2.6 Códigos especiales que aparecen en la base
Según INEGI, varias variables usan claves que **no son valores reales** (por ejemplo, `EDAD = 0` significa que el conductor se fugó). Aquí solo se **identifican y cuantifican**; su tratamiento se justifica en la sección 3 (calidad de datos).

| Variable   | Clave   | Significado oficial                |   Registros |   % de los registros |
|:-----------|:--------|:-----------------------------------|------------:|---------------------:|
| EDAD       | 0       | Se ignora porque se fugó           |         758 |                 8.1  |
| EDAD       | 99      | No especificado                    |         167 |                 1.78 |
| SEXO       | 1       | Se fugó                            |         758 |                 8.1  |
| ALIENTO    | 6       | Se ignora                          |        2090 |                22.33 |
| CINTURON   | 9       | Se ignora                          |        3877 |                41.42 |
| HORA       | 99      | No especificado                    |           0 |                 0    |
| MINUTOS    | 99      | No especificado                    |           0 |                 0    |
| DIA        | 0 o 32  | Certificado cero / no especificado |           0 |                 0    |
| DIASEMANA  | 0 u 8   | Certificado cero / no especificado |           0 |                 0    |
| TIPACCID   | 0       | Certificado cero                   |           0 |                 0    |

### 2.7 Alcance de la información
**Qué sí describe la base**
- Accidentes de tránsito registrados en **zonas urbanas y suburbanas** de Yucatán durante 2025, con su ubicación (municipio, tipo de zona), momento (mes, día de la semana, hora), tipo de accidente, vehículos involucrados y víctimas.

**Qué no describe (limitaciones iniciales)**
- Cada registro es un accidente, no una persona: la edad y el sexo corresponden solo al **conductor presunto responsable**, y las víctimas aparecen como conteos sin edad ni sexo.
- No hay población, parque vehicular, kilómetros recorridos ni coordenadas, por lo que **no se pueden calcular tasas** de riesgo entre municipios (pregunta 6).
- Hay municipios de Yucatán sin ningún accidente registrado en la base (se cuantifica abajo). Eso puede reflejar cero accidentes o falta de registro, y con estos datos no se puede distinguir.
- Variables como aliento alcohólico y uso de cinturón tienen muchos registros "Se ignora" (sección 2.6), por lo que su análisis exige cautela.
- Los accidentes ocurridos fuera de la cobertura de ATUS (por ejemplo, fuera de zonas urbanas y suburbanas) no están en la base. Para la pregunta 1 conviene confirmar el alcance exacto en la metodología de INEGI.

```text
Municipios con al menos 1 accidente : 53 de 106
Municipios sin accidentes registrados: 53
Mediana de accidentes por municipio  : 44
Los 3 municipios con más accidentes concentran 49.5% del total estatal
Accidentes en zona urbana            : 90.5%
Accidentes en zona suburbana         : 9.5%
```

---
## Avance del checklist

**Fase 1. Definición y recolección**
- [x] Caso seleccionado (Caso 4, ATUS)
- [x] Fuente oficial identificada (INEGI)
- [x] Dataset y diccionario descargados
- [x] URL y fecha de acceso registradas
- [x] Periodo de referencia identificado (2025)
- [x] Selección justificada

**Fase 2. Descripción**
- [x] Dataset importado en Python
- [x] Filas y columnas identificadas
- [x] Unidad de observación definida
- [x] Variables relevantes, tipos y unidades documentados
- [x] Códigos categóricos interpretados
- [x] Cobertura y limitaciones descritas

**Sigue:** Fase 3, calidad de datos (completitud, unicidad, validez y consistencia).
