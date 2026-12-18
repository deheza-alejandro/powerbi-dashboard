<div align="center"> <!-- rumdl-disable-line first-line-heading -->

# powerbi-dashboard

Dashboard multipágina en Power BI Desktop para monitorear ventas,
rentabilidad y logística de un **caso de estudio** de venta y distribución
de productos de tecnología, mobiliario y material de escritorio,
con múltiples centros de distribución en Argentina.

![Power BI Desktop](https://img.shields.io/badge/Herramienta-Power_BI_Desktop-F2C811?logo=powerbi&logoColor=black)
[![Exportación PDF](https://img.shields.io/badge/Exportaci%C3%B3n-PDF-C00000)](dashboard-export.pdf)

[Ver dashboard completo en PDF](dashboard-export.pdf) • [Modelo de datos](#modelo-de-datos)

![Página de Ventas del dashboard, con ventas por mes, por año agrupadas por mes y acumuladas YTD](images/dashboard-overview.png)

*Figura 1. Página de Ventas: sumatoria de ventas por mes,
por año agrupado por mes y acumuladas anuales (YTD).
El resto de las páginas está en el PDF exportado.*

</div>

## Resumen

El proyecto se basa en un **caso de estudio** de una empresa de venta y
distribución de productos de tecnología, mobiliario y material de
escritorio, con múltiples centros de distribución en Argentina.

La fuente de datos estuvo compuesta por 9 archivos `.xlsx`,
estructurados bajo un esquema en estrella. Mi tarea fue construir
el dashboard en Power BI Desktop a partir de esos datos.

El repositorio contiene:

- La exportación completa en PDF (`dashboard-export.pdf`), para
  revisar el dashboard sin instalar Power BI Desktop.
- Una muestra parcial de la tabla de hechos de ventas
  (`sample-sales.csv`, con encabezado y 9 registros).
- El archivo editable de Power BI Desktop (`dashboard.pbix`), con
  el modelo, las medidas y las visualizaciones.

## Resultados

Período analizado: **mayo de 2021 a abril de 2025**, con 5.475
órdenes, 794 clientes, 213.813 unidades vendidas y un lucro total
de \$ 1.515.595.

- **El volumen vendido no coincide con la rentabilidad.** "Papel" fue
  la subcategoría más vendida (30.781 unidades), pero el mayor lucro
  lo aportó "Teléfonos y comunicación" (\$ 313.130).
- **"Mesas" es la subcategoría crítica:** tuvo el mayor costo de envío
  promedio (\$ 57) y, a la vez, un lucro negativo de −\$ 98.008.
- **La forma de envío "Aéreo Normal" concentró el 74,8 % de las unidades entregadas**
  (159.878 de 213.813). El retraso promedio fue similar en las tres formas de envío (2,0–2,1 días)
- **El lucro también se concentró por provincia:** Mendoza (\$ 209.368)
  y Salta (\$ 194.662) fueron las provincias con mayor lucro.

## Qué construí

- Un dashboard multipágina en Power BI Desktop para monitorear y
  comparar el desempeño comercial y logístico del caso.
- Medidas de ventas mensuales y acumuladas anuales (YTD), lucro,
  margen valorizado, cantidad vendida, cantidad de órdenes, costo
  promedio de envío y días de retraso de envío.
- Filtros contextuales por página y jerarquías de tiempo, producto
  y geografía.
- Mapas geográficos de lucro por ubicación de clientes, por
  provincia y gerente, y por centro de distribución.
- Análisis de rentabilidad por categoría y subcategoría de producto.

### Páginas y preguntas que responde

| Página o tema | Pregunta que responde |
| --- | --- |
| Ventas | ¿Cómo evolucionaron las ventas por mes, por año y en acumulado anual (YTD)? |
| Productos y rentabilidad | ¿Qué productos y subcategorías se vendieron más y cuáles generaron mayor lucro, y cómo evolucionó el lucro por categoría en el tiempo? |
| Envíos y logística | ¿Qué forma de envío concentró más entregas, cuántos días de retraso tuvo y cómo evolucionó la cantidad entregada en el tiempo? |
| Costos de envío | ¿Qué costo de envío promedio tuvo cada subcategoría, embalaje y producto, y cómo se relacionó con los días de retraso? |
| Clientes y segmentos | ¿Quiénes fueron los principales clientes por lucro, agrupados por segmento? |
| Gerentes y geografía | ¿Cómo evolucionaron el margen valorizado y el lucro por gerente-provincia, y dónde se concentró el lucro en Argentina? |
| Análisis complementarios | ¿Cómo se relacionaron el descuento promedio con la cantidad vendida, y el lucro con las ventas, por subcategoría en el tiempo? |

## Medidas clave

| Medida | Descripción |
| --- | --- |
| Ventas | Sumatoria de `Valor Venta`, por mes y por año |
| Ventas YTD | Ventas acumuladas en el año, agrupadas por mes |
| Lucro | Sumatoria de `Lucro`, total y por producto, cliente, provincia y tiempo |
| Margen valorizado | Margen expresado en valores monetarios, por Gerente-Provincia y Año-Mes |
| Cantidad vendida | Sumatoria de `Cantidad`, total y por subcategoría de producto |
| Cantidad de órdenes | Órdenes del período y sus aperturas por cliente, producto, gerente-provincia, forma de envío y tiempo |
| Clientes | Cantidad de clientes distintos en el período |
| Costo promedio de envío | Promedio de `Costo Envio`, por subcategoría, embalaje y producto |
| Días de retraso de envío | Diferencia entre `Fecha_Envio` y `Fecha Venta`, promediada por forma de envío y por producto |
| Descuento promedio | Promedio de `Descuento`, por subcategoría de producto y trimestre |

## Modelo de datos

Los datos estaban estructurados bajo un esquema en estrella: una tabla de hechos
de ventas (`Programación`, ver Figura 2) y 9 dimensiones, incluida la dimensión
Tiempo construida a partir de las fechas de la tabla de hechos.

![Modelo en estrella con la tabla de hechos Programación al centro y sus dimensiones alrededor](images/data-model.png)

*Figura 2. Modelo de datos: tabla de hechos `Programación` y sus
nueve dimensiones.*

## Cómo explorar el dashboard

Hay dos formas de revisar el proyecto:

1. **Sin instalar nada:** abrir
   [`dashboard-export.pdf`](dashboard-export.pdf). Es la
   exportación completa del dashboard construido en Power BI
   Desktop. Como es un PDF estático, no permite usar los filtros
   ni la interactividad de las visualizaciones.
2. **Interactivo:** abrir [`dashboard.pbix`](dashboard.pbix) en
   Power BI Desktop (Windows). Ahí funcionan los filtros
   contextuales por página, las jerarquías y los mapas.

> [!NOTE]
> La muestra incluida alcanza para inspeccionar la estructura de
> la tabla de hechos, pero no para reconstruir el dashboard desde
> cero: no incluye las dimensiones ni los 9 archivos `.xlsx`
> originales de la fuente.
