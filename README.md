# Enviar S.A. — Dashboard de ventas y distribución (Power BI)

Proyecto basado en un caso de estudio de una empresa de venta y distribución de productos de tecnología, mobiliario y material de escritorio, con múltiples centros de distribución en el país.

La fuente de datos estuvo compuesta por 9 archivos .xlsx, estructurados bajo un esquema en estrella. Mi tarea fue construir el Dashboard en Power BI Desktop a partir de esos datos.

## Dashboard

![Dashboard de ventas y distribución de Enviar S.A.](images/dashboard-overview.png)

[Ver el Dashboard completo en PDF](dashboard-export.pdf)

## Qué construí

- Un Dashboard multipágina en Power BI Desktop para monitorear y comparar el desempeño comercial y logístico del caso.
- Medidas de ventas mensuales y acumuladas anuales (YTD), lucro, margen valorizado, cantidad vendida, cantidad de órdenes, costo promedio de envío y días de retraso de envío (diferencia entre `Fecha_Envio` y `Fecha Venta`).
- Filtros contextuales por página y jerarquías de tiempo, producto y geografía.
- Mapas geográficos de lucro por ubicación de clientes, por provincia y gerente, y por centro de distribución.
- Análisis de rentabilidad por categoría y subcategoría de producto.

## Páginas y preguntas que responde

| Página o tema | Pregunta que responde |
| --- | --- |
| Ventas | ¿Cómo evolucionaron las ventas por mes, por año y en acumulado anual (YTD)? |
| Productos y rentabilidad | ¿Qué productos y subcategorías se vendieron más y cuáles generaron mayor lucro? |
| Envíos y logística | ¿Qué forma de envío concentró más entregas, cuántos días de retraso tuvo y qué costo de envío promedio implicó por producto, subcategoría y embalaje? |
| Clientes y segmentos | ¿Quiénes fueron los principales clientes por lucro, agrupados por segmento? |
| Gerentes y geografía | ¿Cómo evolucionó el margen valorizado por gerente-provincia y dónde se concentró el lucro? |
| Análisis complementarios | ¿Cómo se relacionaron el descuento promedio y la cantidad vendida en el tiempo? |

## Modelo de datos

Los datos estaban estructurados bajo un esquema en estrella: una tabla de hechos de ventas (con Fecha Venta y Fecha_Envio, de donde surge la dimensión Tiempo) y 8 dimensiones.

![Modelo de datos: tabla de hechos Programación y sus dimensiones](images/data-model.png)

La tabla de hechos central es **Programación** (la tabla de hechos de ventas), con `Cantidad`, `Valor Venta`, `Descuento`, `Lucro`, `Precio Unitario`, `Costo Envio` y `Margen`. Las 9 dimensiones son: Tiempo, Producto, Cliente, SegmentoCliente, Provincias, CentroDistribucion, FormaDeEnvio, Embalaje y Prioridad.

Jerarquías del modelo:

- **Tiempo:** Año → Trimestre → Mes → Día
- **Producto:** Categoría → Subcategoría → Producto
- **Provincias:** País → Región → Provincia, con un gerente asociado a cada provincia
- **Forma de Envío:** Empresa → Forma de Envío

## Alcance y hallazgos

Período analizado: **mayo de 2021 a abril de 2025**, con 5.475 órdenes, 794 clientes, 213.813 unidades vendidas y un lucro total de $ 1.515.595.

- La forma de envío con mayor cantidad entregada fue **Aéreo Normal**, con 159.878 unidades (74,8 % del total), frente a Transporte Rodoviário (28.651) y Aéreo Rápido (25.284).
- **Papel** fue la subcategoría más vendida (30.781 unidades), pero el mayor lucro lo aportó **Teléfonos y comunicación** ($ 313.130): volumen vendido y rentabilidad no coinciden.
- **Mesas** tuvo el mayor costo de envío promedio por subcategoría (\$57) y, a la vez, un lucro negativo de −$ 98.008.

## Archivos

- `dashboard-export.pdf`: exportación completa del Dashboard construido en Power BI Desktop.
- `dashboard.pbix`: archivo editable de Power BI Desktop con el que se construyó el Dashboard (modelo, medidas y visualizaciones).
- `sample-sales.csv`: muestra parcial de la tabla de hechos de ventas (encabezado y 9 registros), con las claves dimensionales `SK_*` y las variables de venta, envío y margen.
