# Infraestructura vial afectada por los Niños costeros

*[English version below](#road-infrastructure-affected-by-coastal-el-niño-events)*

**Tablero interactivo:** https://dgarcesg.github.io/infraestructura-vial-fen/


## 1. Tema y pregunta de investigación

**Pregunta:** ¿Cuánta infraestructura vial destruyeron los Niños costeros de 2017 y 2023, dónde se concentró el daño y qué distritos la perdieron en ambos eventos?

| | |
|---|---|
| **Cobertura geográfica** | Perú, a nivel distrital. 1884 distritos con registros en el Sistema de Información Nacional para la Respuesta y Rehabilitación (SINPAD) del Instituto Nacional de Defensa Civil (INDECI)|
| **Cobertura temporal** | De enero de 2016 a mayo de 2024. El foco son las temporadas de lluvias **2016-17** y **2022-23** (de diciembre a mayo). El corte en mayo de 2024 cierra la temporada 2023-24, la última con Niño costero cuyos efectos ya están registrados |
| **Variables** | Puentes destruidos y afectados; km de carretera destruidos y afectados; km de camino rural destruidos y afectados |
| **Peligros incluidos** | Lluvias, huaicos y deslizamientos, e inundaciones, peligros climáticos asociados al Niño costero |

## 2. Descripción del proyecto

El producto es un **dashboard interactivo** ([dgarcesg.github.io/infraestructura-vial-fen](https://dgarcesg.github.io/infraestructura-vial-fen/)), una página estática hecha con HTML, JavaScript y Plotly que corre en el navegador, sin servidor. 

El dashboard muestra 4 indicadores clave, calculados a partir de los registros de emergencias y daños del SINPAD del INDECI: 

- Puentes destruidos. 
- Cuántas veces el daño supera al de una temporada normal, es decir, una temporada de lluvias (de diciembre a mayo) sin ningún mes de Niño costero. La comparación se hace contra la línea base: la mediana de las 4 temporadas normales del periodo.
- Km de carretera destruidos.
- Distritos con destrucción vial. 

Asimismo, el dashboard incluye un mapa distrital del daño y de la reincidencia, elaborado con base en los límites distritales del Instituto Geográfico Nacional (IGN). 

Por otra parte, se incluye una comparación de cada temporada con la línea base, así como un seguimiento del daño mes a mes junto al calentamiento del mar, medido con el Índice Costero El Niño (ICEN) del Instituto Geofísico del Perú (IGP); y se incluyen rankings por departamento y una lista de distritos reincidentes. 

El filtrado es por temporada, indicador, departamento y distrito. Se permite descargar los datos filtrados. 

La pestaña **Emergencia 2026** lista los 1380 distritos que la Presidencia del Consejo de Ministros declaró en estado de emergencia el 2 de noviembre de 2026 mediante Decreto Supremo Nº 149-2026-PCM, por peligro inminente ante intensas precipitaciones pluviales «asociadas al Fenómeno El Niño 2026-2027». Además, muestra cuántos de los distritos que sufrieron daños o destrucción de vías en los Niños costeros de 2017 y 2023 están en esa lista.

## 3. Fuentes de datos y metodología

El registro completo de cada archivo (procedencia, fecha, licencia, tamaño y SHA-256) está en [`datos/fuentes.csv`](datos/fuentes.csv). Los archivos del SINPAD, el IGP y el IGN se descargaron el **01/11/2026**. El Anexo del decreto de la pestaña Emergencia 2026 se transcribió a Excel el **03/11/2026**, desde el Diario Oficial El Peruano.

| Fuente | Archivos | Licencia |
|---|---|---|
| INDECI, SINPAD: [Emergencias y daños a nivel nacional](https://www.datosabiertos.gob.pe/dataset/emergencias-y-da%C3%B1os-nivel-nacional-por-departamento) (Plataforma Nacional de Datos Abiertos) | `BD_2003-2025_EMERGENCIAS.csv`, diccionario y metadatos | ODC-By |
| IGP y ENFEN: [Índice Costero El Niño (ICEN)](http://met.igp.gob.pe/variabclim/indices.html) y la lista oficial de eventos El Niño costero (ENFEN, 2024) | `ICEN.txt`, `lista_eventos_ICEN.html` | Dato público; se cita la fuente |
| IGN, vía OCHA HDX: [límites administrativos del Perú (COD-AB)](https://data.humdata.org/dataset/cod-ab-per), vigentes al 14/07/2020 | `per_admin_boundaries.gdb.zip` (no se versiona: se baja con el script) | CC BY-IGO |
| El Peruano, Normas Legales (03/11/2026): Decreto Supremo Nº 149-2026-PCM y transcripción de su Anexo | `2571017-4.pdf`, `DS_149-2026-PCM_distritos_emergencia.xlsx` | Norma legal |

**Fechas oficiales de los dos eventos** (lista de eventos del IGP basada en el ICEN, criterio ENFEN 2024):

- **Niño costero 2017:** enero a abril de 2017, magnitud moderada.
- **Niño costero 2023:** marzo de 2023 a febrero de 2024, magnitud fuerte.

El ICEN es el índice oficial con el que el ENFEN, la comisión multisectorial del Estado que vigila El Niño, mide el calentamiento del mar frente a la costa peruana. Es el promedio de 3 meses de la anomalía de temperatura del mar en la región Niño 1+2.

**Contexto (no forma parte de los datos analizados).** OSITRÁN reportó en julio de 2026 que más de 80 puentes de carreteras concesionadas siguen en condición crítica. También informó que todavía hay puentes Bailey provisionales, instalados tras El Niño de 2017, que no se han reemplazado ([nota de prensa del 23/07/2026](https://www.gob.pe/institucion/ositran/noticias/1422567-ositran-alerta-que-mas-de-80-puentes-en-situacion-critica-requieren-intervencion-urgente-del-mtc-ante-el-fenomeno-el-nino)). El estado de cada puente se puede consultar en el panel [Puentes en Alerta](https://www.gob.pe/114098-consultar-el-panel-puentes-en-alerta).

### Procesamiento (`scripts/procesar_datos.py`)

1. **Lectura.** El CSV del SINPAD viene en latin-1 y separado por `;`. De sus 49 columnas se usan 20, que se renombran a nombres simples (`ubigeo`, `puentes_destruidos`, etc.).
2. **Fechas.** De 2003 a 2024 usan el formato `dd/mm/aaaa`; 2025 usa `mm/dd/aa`. Se distinguen por el largo del texto. El 100 % de las fechas coincide con las columnas `AÑO` y `MES`.
3. **Periodo.** Se conservan los registros del 01/01/2016 al 31/05/2024: 61 829 de 142 139.
4. **Duplicados.** No hay filas duplicadas. Siete códigos SINPAD se repiten, pero cada par corresponde a eventos distintos (otra fecha, otro distrito y otro peligro), así que se conservan los dos registros de cada par.
5. **UBIGEO.** Se guarda como texto de 6 dígitos y se cruza con el código `adm3_pcode` del IGN.
   - Cruzan directamente 1866 de 1884 distritos.
   - Mazamari y Pangoa se asignan a su polígono conjunto (`120699`).
   - Quedan sin cruce 16 distritos creados después del mapa de 2020: 60 registros viales, todos desde 2022. Se conservan en las tablas, pero no aparecen en el mapa ([`ubigeos_sin_cruce.csv`](datos/procesados/ubigeos_sin_cruce.csv)).
6. **Peligros.** Los nombres se normalizan: mayúsculas, sin tildes y un solo espacio. Se unifican variantes como «LLUVIAS INTENSAS» y «LLUVIA INTENSA»; en el periodo no aparecen, pero sí desde 2025. Luego se agrupan en tres categorías:
   - **Lluvias**
   - **Huaicos y deslizamientos:** incluye derrumbes y aluviones.
   - **Inundaciones:** todas sus variantes.

   El resto queda fuera: sismos, heladas, incendios, aludes, erosión, etc. En el periodo, los peligros excluidos suman 158 puentes destruidos ([`catalogo_peligros.csv`](datos/procesados/catalogo_peligros.csv)).
7. **Valores extremos.** Se revisaron a mano los 22 valores por encima del percentil 99,9 de cada variable ([`revision_extremos.csv`](datos/procesados/revision_extremos.csv)). Solo se anulan dos valores de un mismo registro: Candarave (Tacna), 17/04/2024, con 100 puentes destruidos y 1000 afectados, cuando el máximo del resto del periodo es 40. Los demás son altos pero verosímiles para distritos extensos.
8. **Temporada y El Niño.**
   - `temporada`: de diciembre a mayo; por ejemplo, 2016-17 va de diciembre de 2016 a mayo de 2017.
   - `nino_costero_mes`: el mes cae dentro de un evento oficial.
   - `temporada_con_nino`: al menos un mes de la temporada cae en un evento.

   El evento de 2023 duró de marzo de 2023 a febrero de 2024, así que abarca dos temporadas. Se mide con la 2022-23 porque ahí cayó la mayor parte de su daño: de marzo a mayo de 2023 se destruyeron 492 puentes, frente a 124 entre diciembre de 2023 y febrero de 2024. De junio a noviembre de 2023, fuera de la temporada de lluvias, casi no hubo daño vial.

   El detalle por temporada está en [`temporadas.csv`](datos/procesados/temporadas.csv). La temporada 2015-16 queda incompleta porque empieza en enero de 2016.
9. **Salida.** [`emergencias_viales.csv`](datos/procesados/emergencias_viales.csv) reúne los **10 817 registros** de peligros climáticos con algún daño vial. Los conteos de cada paso están en [`resumen_procesamiento.json`](datos/procesados/resumen_procesamiento.json).

### Indicadores (`scripts/analizar_datos.py`)

- **Km de vía** = Km de carretera (red nacional y departamental) + km de camino rural (red vecinal).
- **Distrito con destrucción:** Tiene al menos un puente destruido o algún km de vía destruido en la temporada.
- **Multiplicador Niño:** El valor de una temporada dividido entre la **línea base**, que es la mediana de las 4 temporadas normales: las que no tienen ningún mes de El Niño costero (2017-18, 2019-20, 2020-21 y 2021-22). Se usa la mediana, y no el promedio, para que una temporada atípica no mueva la línea base. Por ejemplo, 2017-18 tuvo pocos puentes destruidos (61, frente a 175–203 en las otras tres temporadas normales) y muchos km de carretera destruidos (344, frente a 156–181). Con el promedio, la línea base de puentes bajaría a 153,8 y la de carretera subiría a 214,8; con la mediana quedan en 175,5 y 179,6. Así, el Niño 2023 equivale a 3,7 veces la línea base en puentes destruidos, y no a 4,2 veces como resultaría con el promedio.
- **Reincidentes:** Distritos con destrucción vial tanto en 2016-17 como en 2022-23.
- **Concentración:** Porcentaje del total nacional de la temporada que corresponde a los 10 distritos con más daño.
- El 98,2 % de los puentes destruidos del periodo cae entre diciembre y mayo, lo que respalda el corte por temporada.

Las salidas están en `datos/tablas/`: `por_temporada.csv`, `por_temporada_peligro.csv`, `serie_mensual.csv` (nacional y por departamento, con el ICEN), `por_departamento.csv`, `por_distrito.csv`, `reincidentes.csv` y `kpis.json`.

## 4. Hallazgos principales

**1. Los Niños costeros de 2017 y 2023 destruyeron 2,8 y 3,7 veces más puentes que la línea base.**

| Temporada (diciembre a mayo) | Puentes destruidos | Km de carretera destruidos | Distritos con destrucción vial |
|---|---:|---:|---:|
| Línea base (mediana de las 4 temporadas normales) | 175,5 | 180 | 192 |
| **2016-17 · Niño costero 2017** | **498 (2,8×)** | 3308 (18×) | 603 (3,1×) |
| **2022-23 · Niño costero 2023** | **650 (3,7×)** | 1656 (9×) | 572 (3,0×) |

**2. El daño en carreteras se concentra en la costa norte, pero el daño en puentes no.**
- Tumbes, Piura, Lambayeque y La Libertad suman el **43 % (2017) y el 64 % (2023) de los km de vía destruidos**, pero solo el **28 % y el 31 % de los puentes destruidos**.
- Los departamentos con más puentes destruidos fueron Lima Provincias (134) y Áncash (112) en 2017, y Cajamarca (121) y Piura (118) en 2023.
- El daño está disperso: los 10 distritos más golpeados reúnen apenas el 25 % y el 27 % de los puentes destruidos de cada temporada.

**3. 294 distritos perdieron infraestructura vial en los dos Niños, y concentran el 61 % de los puentes destruidos en ambos eventos (696 de 1148).**
- Los departamentos con más reincidentes son Áncash (49), Piura (41), Lima Provincias (40), Ayacucho (36) y Cajamarca (28).
- Los que más puentes perdieron sumando los dos eventos son Cochamarca (Lima Provincias, 32), San Benito (Cajamarca, 30), Supe (Lima Provincias, 26) y Huarmaca (Piura, 25).
- La lista completa está en [`datos/tablas/reincidentes.csv`](datos/tablas/reincidentes.csv).

**4. Cada Niño golpeó de forma distinta.**
- El de 2017 destruyó el doble de km de carretera que el de 2023 (3308 frente a 1656) y casi el triple de km de vía si se suman los caminos rurales (5608 frente a 1885), aunque esta última cifra debe leerse con cautela (ver [Limitaciones](#5-limitaciones)).
- El de 2023 destruyó más puentes: 650 frente a 498.
- En ambos, la mayor parte del daño se registró como «lluvia intensa»: 337 de 498 puentes en 2017 (68 %) y 532 de 650 en 2023 (82 %).

## 5. Limitaciones

- **Subregistro.** El SINPAD recoge lo que reportan las autoridades locales en sus evaluaciones de daños (EDAN). Puede haber daños no reportados o reportados con retraso.
- **El SINPAD no marca qué daños se deben a El Niño.** Se aproxima por la temporada de lluvias (diciembre a mayo) y por las fechas oficiales del ENFEN. Parte del daño de una temporada con Niño puede deberse a otras lluvias.
- **Aumento de los registros.** Sumando todos los peligros, el sistema pasó de 4492–5489 registros anuales en 2018-2020 a 7251–7799 en 2021-2022, sin que hubiera un Niño costero fuerte. Parte del aumento refleja más reportes y no necesariamente más daño. Por eso la línea base usa la mediana y los titulares usan puentes.
- **Los puentes se cuentan sin distinguir su tamaño.** Un puente peatonal pesa lo mismo que uno vehicular.
- **Posible mezcla de unidades en caminos rurales.** El diccionario de datos dice «km o metros» para el camino rural. El total de 2017 (2300 km de camino rural destruidos) debe leerse con cautela.
- **No hay valorización del daño en soles.** El dataset solo trae el costo de la ayuda humanitaria.
- **Mapa distrital de 2020.** 16 distritos creados después no tienen polígono (60 registros viales). Además, cuando un distrito se dividió después de 2017, su daño de 2023 queda en el distrito nuevo, lo que puede subestimar la reincidencia.
- **Línea base corta.** Hay solo 4 temporadas normales en el periodo, y la temporada 2015-16 está incompleta.
- **Valores extremos.** Se excluyó un registro inverosímil (Candarave, 2024). Los demás extremos se conservaron tras revisarlos.
- **Periodo cerrado en mayo de 2024.** Los eventos posteriores no están incluidos.

## 6. Cómo reproducir

```bash
pip install -r requirements.txt
python scripts/obtener_datos.py      # descarga en datos/originales/ y actualiza datos/fuentes.csv
python scripts/procesar_datos.py     # escribe datos/procesados/
python scripts/analizar_datos.py     # escribe los indicadores en datos/tablas/
```

Si un archivo ya existe, `obtener_datos.py` no lo vuelve a descargar: solo verifica su SHA-256 contra `datos/fuentes.csv`. El CSV del SINPAD se versiona en el repositorio porque el portal lo reemplaza cada semestre.

**Dashboard** (página estática en `docs/`):

```bash
python scripts/cruzar_decreto.py     # solo si cambia el Excel del decreto: da su UBIGEO a cada distrito del Anexo
python scripts/preparar_pagina.py    # copia las tablas de datos/tablas/ a docs/datos/
python -m http.server 8000 --directory docs    # y abre http://localhost:8000
```

## 7. Uso de inteligencia artificial

**Claude Code (Anthropic)** me ayudó a escribir los scripts de obtención, procesamiento y análisis, y el dashboard. Yo tomé las decisiones de alcance: el periodo, la línea base y qué afirmaciones incluir. También revisé las cifras contra los datos.

## Estructura

```text
├── README.md
├── requirements.txt
├── docs/                    # la página publicada: index.html, app.js, estilos.css, Plotly y datos
├── datos/
│   ├── fuentes.csv          # procedencia, licencia, fecha y SHA-256 de cada original
│   ├── originales/          # SINPAD, ICEN, eventos El Niño y decreto; los límites del IGN se descargan con el script
│   ├── procesados/          # emergencias_viales.csv, tablas de control y distritos del decreto
│   └── tablas/              # tablas, kpis.json y distritos.geojson que alimentan la página
└── scripts/
    ├── obtener_datos.py     # descarga y registro de fuentes
    ├── procesar_datos.py    # limpieza y unificación
    ├── analizar_datos.py    # indicadores para el dashboard
    ├── cruzar_decreto.py    # UBIGEO de los distritos del Decreto Supremo 149-2026-PCM
    └── preparar_pagina.py   # datos de la página estática (docs/datos/)
```

---

# Road infrastructure affected by Coastal El Niño events

**Interactive dashboard:** https://dgarcesg.github.io/infraestructura-vial-fen/


## 1. Topic and research question

**Question:** How much road infrastructure did the 2017 and 2023 Coastal El Niño events destroy, where was the damage concentrated, and which districts lost it in both events?

| | |
|---|---|
| **Geographic coverage** | Peru, at district level. 1,884 districts with records in the National Information System for Response and Rehabilitation (SINPAD) of the National Civil Defense Institute (INDECI) |
| **Time coverage** | January 2016 to May 2024. The focus is on the **2016-17** and **2022-23** rainy seasons (December to May). The May 2024 cutoff closes the 2023-24 season, the last one with a Coastal El Niño whose effects are already recorded |
| **Variables** | Bridges destroyed and affected; km of highway destroyed and affected; km of rural road destroyed and affected |
| **Hazards included** | Rains, debris flows (*huaicos*) and landslides, and floods: climate hazards associated with Coastal El Niño |

## 2. Project description

The product is an **interactive dashboard** ([dgarcesg.github.io/infraestructura-vial-fen](https://dgarcesg.github.io/infraestructura-vial-fen/)), a static page built with HTML, JavaScript and Plotly that runs in the browser, with no server.

The dashboard shows 4 key indicators, calculated from the emergency and damage records of INDECI's SINPAD:

- Bridges destroyed.
- How many times the damage exceeds that of a normal season, that is, a rainy season (December to May) without any month of Coastal El Niño. The comparison is made against the baseline: the median of the 4 normal seasons in the period.
- Km of highway destroyed.
- Districts with road destruction.

The dashboard also includes a district map of damage and recurrence, built from the district boundaries of the National Geographic Institute (IGN).

In addition, it compares each season with the baseline and tracks damage month by month alongside ocean warming, measured with the Coastal El Niño Index (ICEN) of the Geophysical Institute of Peru (IGP). It also includes rankings by department and a list of repeat districts.

Data can be filtered by season, indicator, department and district, and the filtered data can be downloaded.

The **Emergencia 2026** (Emergency 2026) tab lists the 1,380 districts that the Presidency of the Council of Ministers declared in a state of emergency on November 2, 2026, through Supreme Decree No. 149-2026-PCM, due to imminent danger from heavy rainfall "associated with the 2026-2027 El Niño Phenomenon" (*Fenómeno El Niño 2026-2027*). It also shows how many of the districts that suffered road damage or destruction in each Coastal El Niño, in 2017 and 2023, are on that list.

## 3. Data sources and methodology

The full record of each file (origin, date, license, size and SHA-256) is in [`datos/fuentes.csv`](datos/fuentes.csv). The SINPAD, IGP and IGN files were downloaded on **November 1, 2026**. The Annex of the decree used in the Emergencia 2026 tab was transcribed to Excel on **November 3, 2026**, from the official gazette El Peruano.

| Source | Files | License |
|---|---|---|
| INDECI, SINPAD: [Emergencias y daños a nivel nacional](https://www.datosabiertos.gob.pe/dataset/emergencias-y-da%C3%B1os-nivel-nacional-por-departamento) (emergencies and damage nationwide; National Open Data Platform) | `BD_2003-2025_EMERGENCIAS.csv`, data dictionary and metadata | ODC-By |
| IGP and ENFEN: [Coastal El Niño Index (ICEN)](http://met.igp.gob.pe/variabclim/indices.html) and the official list of Coastal El Niño events (ENFEN, 2024) | `ICEN.txt`, `lista_eventos_ICEN.html` | Public data; source cited |
| IGN, via OCHA HDX: [administrative boundaries of Peru (COD-AB)](https://data.humdata.org/dataset/cod-ab-per), as of July 14, 2020 | `per_admin_boundaries.gdb.zip` (not versioned: downloaded by the script) | CC BY-IGO |
| El Peruano, Normas Legales (November 3, 2026): Supreme Decree No. 149-2026-PCM and transcription of its Annex | `2571017-4.pdf`, `DS_149-2026-PCM_distritos_emergencia.xlsx` | Official legal text |

**Official dates of the two events** (IGP list of events based on the ICEN, ENFEN 2024 criteria):

- **Coastal Niño 2017:** January to April 2017, moderate magnitude.
- **Coastal Niño 2023:** March 2023 to February 2024, strong magnitude.

The ICEN is the official index that ENFEN, the multisectoral government commission that monitors El Niño, uses to measure ocean warming off the Peruvian coast. It is the 3-month average of the sea surface temperature anomaly in the Niño 1+2 region.

**Context (not part of the analyzed data).** In July 2026, OSITRÁN reported that more than 80 bridges on concessioned highways remain in critical condition. It also reported that there are still temporary Bailey bridges, installed after the 2017 El Niño, that have not been replaced ([press release of July 23, 2026](https://www.gob.pe/institucion/ositran/noticias/1422567-ositran-alerta-que-mas-de-80-puentes-en-situacion-critica-requieren-intervencion-urgente-del-mtc-ante-el-fenomeno-el-nino)). The status of each bridge can be checked on the [Puentes en Alerta](https://www.gob.pe/114098-consultar-el-panel-puentes-en-alerta) (Bridges on Alert) panel.

### Processing (`scripts/procesar_datos.py`)

1. **Reading.** The SINPAD CSV is encoded in latin-1 and separated by `;`. 20 of its 49 columns are used, renamed to simple names (`ubigeo`, `puentes_destruidos`, etc.).
2. **Dates.** From 2003 to 2024 they use the `dd/mm/yyyy` format; 2025 uses `mm/dd/yy`. They are told apart by the length of the text. 100% of the dates match the `AÑO` (year) and `MES` (month) columns.
3. **Period.** Records from January 1, 2016 to May 31, 2024 are kept: 61,829 of 142,139.
4. **Duplicates.** There are no duplicate rows. Seven SINPAD codes are repeated, but each pair corresponds to different events (different date, district and hazard), so both records of each pair are kept.
5. **UBIGEO.** Peru's official geographic code is stored as 6-digit text and matched to the IGN `adm3_pcode` code.
   - 1,866 of 1,884 districts match directly.
   - Mazamari and Pangoa are assigned to their joint polygon (`120699`).
   - 16 districts created after the 2020 map remain unmatched: 60 road records, all from 2022 onward. They are kept in the tables but do not appear on the map ([`ubigeos_sin_cruce.csv`](datos/procesados/ubigeos_sin_cruce.csv)).
6. **Hazards.** Names are normalized: uppercase, no accents and single spaces. Variants such as "LLUVIAS INTENSAS" and "LLUVIA INTENSA" are unified; they do not appear in the period, but they do from 2025 onward. Hazards are then grouped into three categories:
   - **Rains**
   - **Debris flows and landslides:** includes rockfalls (*derrumbes*) and alluvial flows (*aluviones*).
   - **Floods:** all their variants.

   The rest are excluded: earthquakes, frost, fires, avalanches, erosion, etc. In the period, the excluded hazards account for 158 destroyed bridges ([`catalogo_peligros.csv`](datos/procesados/catalogo_peligros.csv)).
7. **Extreme values.** The 22 values above the 99.9th percentile of each variable were reviewed by hand ([`revision_extremos.csv`](datos/procesados/revision_extremos.csv)). Only two values from a single record are voided: Candarave (Tacna), April 17, 2024, with 100 bridges destroyed and 1,000 affected, when the maximum for the rest of the period is 40. The others are high but plausible for large districts.
8. **Season and El Niño.**
   - `temporada` (season): December to May; for example, 2016-17 runs from December 2016 to May 2017.
   - `nino_costero_mes`: the month falls within an official event.
   - `temporada_con_nino`: at least one month of the season falls within an event.

   The 2023 event lasted from March 2023 to February 2024, so it spans two seasons. It is measured with 2022-23 because that is where most of its damage fell: 492 bridges were destroyed from March to May 2023, compared with 124 between December 2023 and February 2024. From June to November 2023, outside the rainy season, there was almost no road damage.

   The season-by-season detail is in [`temporadas.csv`](datos/procesados/temporadas.csv). The 2015-16 season is incomplete because it starts in January 2016.
9. **Output.** [`emergencias_viales.csv`](datos/procesados/emergencias_viales.csv) brings together the **10,817 records** of climate hazards with some road damage. The counts for each step are in [`resumen_procesamiento.json`](datos/procesados/resumen_procesamiento.json).

### Indicators (`scripts/analizar_datos.py`)

- **Km of roadway** = Km of highway (national and departmental network) + km of rural road (local network).
- **District with destruction:** Has at least one destroyed bridge or some km of roadway destroyed in the season.
- **Niño multiplier:** The value of a season divided by the **baseline**, which is the median of the 4 normal seasons: those without any month of Coastal El Niño (2017-18, 2019-20, 2020-21 and 2021-22). The median, rather than the mean, is used so that an atypical season does not shift the baseline. For example, 2017-18 had few destroyed bridges (61, compared with 175–203 in the other three normal seasons) and many km of highway destroyed (344, compared with 156–181). With the mean, the bridge baseline would drop to 153.8 and the highway baseline would rise to 214.8; with the median they are 175.5 and 179.6. Thus, the 2023 Niño equals 3.7 times the baseline in destroyed bridges, rather than the 4.2 times the mean would give.
- **Repeat districts:** Districts with road destruction in both 2016-17 and 2022-23.
- **Concentration:** Share of the season's national total accounted for by the 10 most damaged districts.
- 98.2% of the bridges destroyed in the period fall between December and May, which supports the seasonal cut.

The outputs are in `datos/tablas/`: `por_temporada.csv`, `por_temporada_peligro.csv`, `serie_mensual.csv` (national and by department, with the ICEN), `por_departamento.csv`, `por_distrito.csv`, `reincidentes.csv` and `kpis.json`.

## 4. Main findings

**1. The 2017 and 2023 Coastal Niños destroyed 2.8 and 3.7 times more bridges than the baseline.**

| Season (December to May) | Bridges destroyed | Km of highway destroyed | Districts with road destruction |
|---|---:|---:|---:|
| Baseline (median of the 4 normal seasons) | 175.5 | 180 | 192 |
| **2016-17 · Coastal Niño 2017** | **498 (2.8×)** | 3,308 (18×) | 603 (3.1×) |
| **2022-23 · Coastal Niño 2023** | **650 (3.7×)** | 1,656 (9×) | 572 (3.0×) |

**2. Highway damage is concentrated on the northern coast, but bridge damage is not.**
- Tumbes, Piura, Lambayeque and La Libertad account for **43% (2017) and 64% (2023) of the km of roadway destroyed**, but only **28% and 31% of the destroyed bridges**.
- The departments with the most destroyed bridges were Lima Provincias (134) and Áncash (112) in 2017, and Cajamarca (121) and Piura (118) in 2023.
- The damage is dispersed: the 10 hardest-hit districts account for just 25% and 27% of the bridges destroyed in each season.

**3. 294 districts lost road infrastructure in both Niños, and they account for 61% of the bridges destroyed in both events (696 of 1,148).**
- The departments with the most repeat districts are Áncash (49), Piura (41), Lima Provincias (40), Ayacucho (36) and Cajamarca (28).
- The districts that lost the most bridges across both events are Cochamarca (Lima Provincias, 32), San Benito (Cajamarca, 30), Supe (Lima Provincias, 26) and Huarmaca (Piura, 25).
- The full list is in [`datos/tablas/reincidentes.csv`](datos/tablas/reincidentes.csv).

**4. Each Niño hit differently.**
- The 2017 event destroyed twice as many km of highway as the 2023 event (3,308 versus 1,656), and almost three times as many km of roadway once rural roads are added (5,608 versus 1,885), although the latter figure should be read with caution (see [Limitations](#5-limitations)).
- The 2023 event destroyed more bridges: 650 versus 498.
- In both, most of the damage was recorded as "lluvia intensa" (heavy rain): 337 of 498 bridges in 2017 (68%) and 532 of 650 in 2023 (82%).

## 5. Limitations

- **Underreporting.** SINPAD collects what local authorities report in their damage and needs assessments (EDAN). Some damage may go unreported or be reported late.
- **SINPAD does not flag which damage is due to El Niño.** It is approximated by the rainy season (December to May) and by ENFEN's official dates. Part of the damage in a Niño season may be due to other rains.
- **Growth in records.** Across all hazards, the system went from 4,492–5,489 records per year in 2018-2020 to 7,251–7,799 in 2021-2022, without a strong Coastal Niño. Part of the increase reflects more reporting and not necessarily more damage. That is why the baseline uses the median and the headlines use bridges.
- **Bridges are counted regardless of size.** A footbridge counts the same as a vehicular bridge.
- **Possible mix of units in rural roads.** The data dictionary says "km or meters" for rural roads. The 2017 total (2,300 km of rural road destroyed) should be read with caution.
- **No valuation of the damage in soles.** The dataset only includes the cost of humanitarian aid.
- **2020 district map.** 16 districts created afterward have no polygon (60 road records). In addition, when a district was split after 2017, its 2023 damage falls in the new district, which may underestimate recurrence.
- **Short baseline.** There are only 4 normal seasons in the period, and the 2015-16 season is incomplete.
- **Extreme values.** One implausible record was excluded (Candarave, 2024). The other extreme values were kept after review.
- **Period closed in May 2024.** Later events are not included.

## 6. How to reproduce

```bash
pip install -r requirements.txt
python scripts/obtener_datos.py      # downloads to datos/originales/ and updates datos/fuentes.csv
python scripts/procesar_datos.py     # writes datos/procesados/
python scripts/analizar_datos.py     # writes the indicators to datos/tablas/
```

If a file already exists, `obtener_datos.py` does not download it again: it only checks its SHA-256 against `datos/fuentes.csv`. The SINPAD CSV is versioned in the repository because the portal replaces it every six months.

**Dashboard** (static page in `docs/`):

```bash
python scripts/cruzar_decreto.py     # only if the decree's Excel file changes: assigns a UBIGEO to each district in the Annex
python scripts/preparar_pagina.py    # copies the tables from datos/tablas/ to docs/datos/
python -m http.server 8000 --directory docs    # then open http://localhost:8000
```

## 7. Use of artificial intelligence

**Claude Code (Anthropic)** helped me write the data acquisition, processing and analysis scripts, and the dashboard. I made the scope decisions: the period, the baseline and which claims to include. I also checked the figures against the data.

## Structure

```text
├── README.md
├── requirements.txt
├── docs/                    # the published page: index.html, app.js, estilos.css, Plotly and data
├── datos/
│   ├── fuentes.csv          # origin, license, date and SHA-256 of each original file
│   ├── originales/          # SINPAD, ICEN, El Niño events and decree; IGN boundaries are downloaded by the script
│   ├── procesados/          # emergencias_viales.csv, control tables and decree districts
│   └── tablas/              # tables, kpis.json and distritos.geojson that feed the page
└── scripts/
    ├── obtener_datos.py     # download and source registry
    ├── procesar_datos.py    # cleaning and unification
    ├── analizar_datos.py    # indicators for the dashboard
    ├── cruzar_decreto.py    # UBIGEO for the districts of Supreme Decree 149-2026-PCM
    └── preparar_pagina.py   # data for the static page (docs/datos/)
```