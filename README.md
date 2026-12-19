# Remesas en las mayores economías de Latinoamérica

Análisis descriptivo del peso de las remesas recibidas en el PIB de las 6 mayores economías de Latam, 2000-2025, con Excel y Power BI.

## Pregunta que responde
¿Cuánto representan las remesas recibidas en el PIB de las 6 mayores economías de Latinoamérica, y cómo cambió ese peso desde 2000?

Es un análisis descriptivo: muestra la evolución de cada país y no busca explicar sus causas.

## Plan de análisis
Definido antes de ver los resultados:

1. Graficar, para cada país, la evolución del indicador entre 2000 y el último año con dato.
2. Calcular, por país, el cambio en puntos porcentuales entre el primer y el último año con dato.
3. No se calcularán correlaciones ni modelos.

## Datos
- **Países:** Brasil, México, Argentina, Colombia, Chile y Perú, las 6 mayores economías de Latam por PIB nominal en 2025 según el Banco Mundial (ver el [primer proyecto](https://github.com/admur91-analytics/inflacion-mayores-economias-latam.git)).
- **Indicador:** Personal remittances, received (% of GDP), Banco Mundial (World Development Indicators). Consulta: [17-12-2026].
- **Período:** 2000-2025.

### Datos faltantes
- Chile no tiene datos de 2005 a 2008. Los otros cinco países tienen la serie completa en el período.
- Los vacíos no se rellenaron ni se estimaron.

### Archivos en la carpeta `datos`
- `remesas_original.xlsx`: descarga original, sin modificar.
- `remesas_trabajo.xlsx`: versión de trabajo, en formato largo (país, año, valor).

## Estructura del repositorio
- `datos/`: archivos de datos.
- `dashboard/`: archivo de Power BI.
- `capturas/`: imágenes de los gráficos y de la tabla.

## Resultados
![Remesas recibidas (% del PIB), 2000-2025](capturas/grafico_remesas.png)
![Cambio entre 2000 y 2025](capturas/tabla_cambios.png)

| País | 2000 (% del PIB) | 2025 (% del PIB) | Cambio (puntos porcentuales) |
|---|---|---|---|
| Argentina | 0,030 | 0,135 | 0,104 |
| Brasil | 0,206 | 0,209 | 0,003 |
| Colombia | 1,612 | 2,896 | 1,284 |
| Perú | 1,387 | 1,583 | 0,196 |
| Chile | 0,017 | 0,028 | 0,011 |
| México | 1,014 | 3,547 | 2,533 |

### Lo que muestran los datos
- **México** es donde más creció el peso de las remesas: de 1,014 % a 3,547 % del PIB (+2,533 puntos porcentuales). Según el gráfico, alcanzó un máximo cercano a 4,2 % en 2021-2022 y bajó después.
- **Colombia** pasó de 1,612 % a 2,896 % (+1,284 puntos porcentuales), pero no de forma continua: cayó hasta cerca de 1,1 % entre 2012 y 2014 y luego volvió a subir.
- **Perú** se movió en un rango más estable, de 1,387 % a 1,583 % (+0,196 puntos porcentuales).
- **Brasil, Argentina y Chile** tienen un peso mucho menor. Brasil prácticamente no cambió entre 2000 y 2025 (+0,003), Argentina subió 0,104 y Chile 0,011, con valores muy pequeños en todo el período.
- Comparar solo 2000 y 2025 oculta lo que pasó en medio, como la caída de Colombia o el descenso reciente de México. El gráfico muestra esa trayectoria.
- No se analizaron las causas de estos cambios.


## Limitaciones
- Las remesas se miden con los datos de balanza de pagos del FMI. Según la metodología, cuando faltan datos de un país en ciertos años se completan con el último valor observado, con el siguiente o con estimaciones a partir de razones y tendencias históricas, por lo que algunos valores pueden ser estimados.
- Los datos desde 2005 se basan en la sexta edición del manual de balanza de pagos del FMI, lo que puede introducir cortes en la serie.
- El indicador se expresa como porcentaje del PIB en dólares corrientes: un cambio puede deberse a las remesas, al PIB o al tipo de cambio, sobre todo en Argentina.
- Los valores de Chile son muy pequeños, por lo que se muestran con más decimales.
- El análisis es descriptivo y no explica las causas de los cambios.

## Cómo reproducirlo
1. Descarga `remesas_trabajo.xlsx` de la carpeta `datos`.
2. Abre `dashboard/remesas_latam.pbix` en Power BI Desktop.
3. Si Power BI no encuentra el Excel, actualiza la ruta en Transformar datos > Configuración de origen de datos, apuntando a tu copia del archivo.
4. Usa la segmentación de países para ver un país a la vez.
5. La tabla de cambios entre 2000 y 2025 se calculó en Excel.
