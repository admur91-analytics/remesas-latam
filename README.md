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
(Pendiente.)

## Limitaciones
- Las remesas se miden con los datos de balanza de pagos del FMI. Según la metodología, cuando faltan datos de un país en ciertos años se completan con el último valor observado, con el siguiente o con estimaciones a partir de razones y tendencias históricas, por lo que algunos valores pueden ser estimados.
- Los datos desde 2005 se basan en la sexta edición del manual de balanza de pagos del FMI, lo que puede introducir cortes en la serie.
- El indicador se expresa como porcentaje del PIB en dólares corrientes: un cambio puede deberse a las remesas, al PIB o al tipo de cambio, sobre todo en Argentina.
- Los valores de Chile son muy pequeños, por lo que se muestran con más decimales.
- El análisis es descriptivo y no explica las causas de los cambios.

## Cómo reproducirlo
(Pendiente de publicar.)
