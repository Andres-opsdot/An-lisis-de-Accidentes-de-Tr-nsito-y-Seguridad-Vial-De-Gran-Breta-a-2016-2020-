
# Análisis-de-Accidentes-de-Transito-y-Seguridad-Vial-De-Gran-Breta-a-2016-2020-

**1. Descripción general**
Este proyecto consiste en el desarrollo de un dashboard interactivo en Power BI enfocado en el análisis de accidentes de tránsito ocurridos en Reino Unido durante el periodo 2016–2020.

El objetivo principal es transformar grandes volúmenes de información en indicadores y visualizaciones que permitan comprender el comportamiento de los accidentes, identificar patrones temporales y geográficos, analizar la gravedad de los incidentes y estudiar las características de las víctimas y los vehículos involucrados.

El análisis utiliza información procedente de tres conjuntos de datos principales: accidentes, víctimas y vehículos. Esto permite estudiar diferentes dimensiones de la seguridad vial y obtener una perspectiva más completa que la que proporcionaría una sola tabla de información.
**2. Volumen y estructura de los datos**
El proyecto trabaja con los siguientes registros del dataset original:
- 597,973 registros de accidentes.
- 781,715 registros de víctimas.
- 855,459 registros de vehículos.
La información comprende variables como:
- Fecha y año del accidente.
- Ubicación geográfica mediante latitud y longitud.
- Gravedad del accidente.
- Cantidad de vehículos y víctimas involucradas.
- Edad y sexo de las víctimas.
- Edad y sexo de los conductores.
- Tipo de vehículo.
- Límite de velocidad.
- Condiciones climáticas.
- Condiciones de iluminación.
- Tipo de vía.
- Clasificación del área como urbana o rural.
La estructura permite analizar tanto los accidentes como las características particulares de las personas y vehículos registrados.
**3. Desarrollo y metodología**
Se construyó un modelo de análisis en Power BI utilizando tablas diferenciadas para accidentes, víctimas y vehículos, además de tablas auxiliares de clasificación.

Se desarrollaron medidas DAX para calcular y analizar diferentes indicadores, entre ellos:
- Total de accidentes.
- Accidentes leves, graves y mortales.
- Total de víctimas.
- Víctimas según su gravedad.
- Distribución de víctimas por sexo.
- Edad promedio de las víctimas.
- Total de accidentes vehiculares.
- Accidentes vehiculares según su gravedad.
- Conductores por sexo.
- Edad promedio de los conductores.
- Velocidad promedio.
- Distribución por tipos de vehículos.
- Indicadores relacionados con las condiciones climáticas y las áreas urbanas y rurales.
Se incorporaron visualizaciones como tarjetas KPI, gráficos de líneas, gráficos circulares, medidores, tablas y mapas geográficos.
**4. Análisis de accidentes y víctimas**
La primera página del dashboard está enfocada en comprender la frecuencia y gravedad de los accidentes, así como las características de las personas afectadas.

Se analizan tres categorías principales de gravedad:
- Accidentes leves.
- Accidentes graves.
- Accidentes mortales.
En el dataset se identificaron 481,745 accidentes leves, 108,137 graves y 8,091 mortales.

También se estudia la distribución de las víctimas según su sexo y edad, junto con la evolución de los accidentes durante los cinco años analizados.

El análisis permite observar una tendencia descendente en el número de accidentes registrados, pasando de 136,621 en 2016 a 91,199 en 2020.

Esto representa una disminución aproximada del 33.2% durante el periodo.

Se incorporó un análisis geográfico mediante coordenadas para visualizar la distribución espacial de los accidentes y facilitar la identificación de posibles concentraciones.

Adicionalmente, se consideran variables ambientales y territoriales, como las condiciones climáticas y la clasificación urbana o rural.
**5. Análisis de accidentes vehiculares**
La segunda página se concentra en los vehículos y conductores involucrados en los accidentes.

Se analizan indicadores como:
- Accidentes vehiculares según su gravedad.
- Conductores masculinos y femeninos.
- Edad promedio de los conductores.
- Velocidad promedio registrada.
- Tipos de vehículos involucrados.
- Evolución temporal de los accidentes.
- Distribución geográfica de los registros vehiculares.
Se incorporan comparaciones entre los diferentes tipos de vehículos, permitiendo estudiar su participación dentro de los registros analizados.

El objetivo es comprender mejor las características de los vehículos y conductores involucrados, así como identificar patrones que puedan orientar investigaciones adicionales sobre seguridad vial.
**6. Principales hallazgos**
A partir del análisis del dataset original se identificaron los siguientes resultados:

Gravedad de los accidentes

El 80.56% de los accidentes registrados fueron clasificados como leves, el 18.08% como graves y el 1.35% como mortales.

Esto permite observar que, aunque los accidentes leves representan la mayor proporción, existe un volumen importante de incidentes con consecuencias graves o mortales.

Evolución temporal

Se identificó una disminución progresiva de los accidentes registrados entre 2016 y 2020. La mayor variación anual se produjo entre 2019 y 2020, con una disminución aproximada del 22.4%.

Este comportamiento constituye un punto importante para investigar los factores que pudieron influir en la movilidad y la seguridad vial durante ese periodo.

Distribución territorial

Se registraron 399,771 accidentes en áreas urbanas y 198,087 en áreas rurales.

Esta diferencia permite estudiar cómo se distribuyen los accidentes según el entorno geográfico, aunque no demuestra por sí misma que las áreas urbanas tengan mayor riesgo por desplazamiento.

Condiciones climáticas

Se identificaron 479,217 accidentes registrados bajo condiciones de clima despejado y sin vientos fuertes.

Este resultado permite estudiar la distribución de los accidentes según las condiciones meteorológicas, teniendo presente que también sería necesario considerar la exposición al tráfico para establecer comparaciones de riesgo.

Características de las personas involucradas

Se obtuvo una edad promedio aproximada de 37.33 años para las víctimas y de 40.55 años para los conductores con edad registrada.

Estos indicadores permiten explorar las características demográficas de las personas involucradas en los incidentes.
**7. Aplicaciones y posibles decisiones**
Este tipo de análisis puede utilizarse como herramienta de apoyo para:
- Identificar zonas geográficas con mayor concentración de accidentes.
- Priorizar investigaciones sobre lugares con alta frecuencia de incidentes graves.
- Analizar la evolución de la seguridad vial a través del tiempo.
- Identificar patrones relacionados con días de la semana y condiciones ambientales.
- Estudiar las características de los vehículos involucrados.
- Orientar campañas de prevención y educación vial.
- Facilitar la elaboración de informes y la toma de decisiones basada en datos.
Los resultados son descriptivos y permiten identificar patrones y asociaciones. Para determinar causas o medir el riesgo real sería necesario incorporar información adicional sobre exposición al tráfico, población, desplazamientos y otros factores externos.
**8. Herramientas y tecnologías**
- Microsoft Power BI: desarrollo del dashboard y visualización de indicadores.
- DAX: creación de medidas y cálculos analíticos.
- Microsoft Excel: archivo fuente y estructura de los datos.
- Power Query: Limpieza e organización de datos.
- 
**9. Conclusión**
Este proyecto demuestra cómo grandes volúmenes de información pueden transformarse en indicadores visuales que facilitan el análisis y la interpretación de problemas reales.

La separación de los datos de accidentes, víctimas y vehículos permite estudiar diferentes perspectivas de un mismo fenómeno, mientras que las visualizaciones facilitan la identificación de tendencias temporales, distribuciones geográficas y características de los incidentes.

Más allá de presentar cifras, el propósito es convertir los datos en información útil que permita comprender mejor el comportamiento de los accidentes de tránsito y apoyar futuras investigaciones y decisiones relacionadas con la seguridad vial.

Proyecto desarrollado en Power BI | Análisis de datos | DAX | Visualización y análisis exploratorio.

## Fuente de datos y licencia
* **Dataset:** UK Road Traffic Data (2016–2020) — STATS19 / UK Department for Transport (DfT).
* **Origen en Kaggle:** [benjaminfox/uk-road-traffic-data-2016-2020](https://www.kaggle.com/datasets/benjaminfox/uk-road-traffic-data-2016-2020)
* **Licencia de los datos:** CC BY 4.0 (Creative Commons Attribution 4.0).
* **Notas:** Los datos originales fueron limpiados en Power Query y modelados en un esquema estrella propio para este dashboard; las medidas DAX y el diseño visual son de autoría propia.
