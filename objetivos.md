# Objetivos

### Objetivo 1
**Incrementar la participación de mercado en un 3% durante los próximos 4 años, alcanzando todos los lugares de cada país, incluso en zonas remotas, y mejorando el servicio de venta y distribución de productos.**

|| Objetivo de negocio |
| ------------- | ------------- |
|**Descripción del objetivo**| Incrementar la participación de mercado|
|**Tiempo de cumplimiento**| 4 años|
|**Mejora esperada al negocio**| Crecimiento del 3% en participación de mercado, expansión geográfica y mejora en la satisfacción del cliente.|
|**Cómo considera que pueda afectar la arquitectura del sistema este objetivo**| Este objetivo implica que la arquitectura del sistema debe ser escalable para soportar el crecimiento en el número de usuarios (vendedores y clientes), el volumen de datos (productos, transacciones, zonas geográficas) y la concurrencia de operaciones. También requiere que el sistema sea disponible y confiable para operar en zonas remotas con posible conectividad limitada.|

### Objetivo 2
**Reducir el costo de errores en la entrega de pedidos en un 10% en los próximos dos años.**

||Objetivo de negocio|
|---|---|
|**Descripción del objetivo**|Reducir el costo de errores en la entrega de pedidos|
|**Tiempo de cumplimiento**| 2 años|
|**Mejora esperada al negocio**| Reducción del costo anual por errores en entregas en un 10%. Se espera una reducción de USD $80,000 por año.|
|**Cómo considera que pueda afectar la arquitectura del sistema este objetivo**| Este objetivo implica que la arquitectura del sistema debe ser precisa y confiable en la gestión de pedidos e inventarios. Se debe minimizar la posibilidad de errores humanos y garantizar la consistencia de la información en tiempo real. La arquitectura debe soportar mecanismos de validación y verificación en cada etapa del proceso de pedido, desde la toma del pedido por el vendedor hasta la entrega al cliente.|

### Objetivo 3
**Reducir las pérdidas por productos perecederos vencidos en un 60% en el siguiente año.**

||Objetivo de negocio|
|---|---|
|**Descripción del objetivo**|Reducir las pérdidas por inventarios vencidos|
|**Tiempo de cumplimiento**| 1 año|
|**Mejora esperada al negocio**| Reducción de pérdidas de un 60% (USD $270,000) por año.|
|**Cómo considera que pueda afectar la arquitectura del sistema este objetivo**| Este objetivo implica que la arquitectura debe soportar un manejo eficiente y confiable de la información asociada a los inventarios en bodegas, incluyendo fechas de vencimiento y la rotación de productos (PEPS - Primero en Entrar, Primero en Salir). Se requiere una trazabilidad precisa de los productos y alertas tempranas sobre fechas de vencimiento próximas. El sistema debe ser capaz de integrar esta información con los módulos de compras y ventas para optimizar las decisiones de compra y la asignación de inventario.|

### Objetivo 4
**Mejorar la precisión en la compra y gestión de inventarios para evitar la sobrecompra de productos de baja rotación y el desabastecimiento de productos de alta demanda en el próximo año.**

||Objetivo de negocio|
|---|---|
|**Descripción del objetivo**|Mejorar la precisión en la compra y gestión de inventarios|
|**Tiempo de cumplimiento**| Continuo (mejora constante)|
|**Mejora esperada al negocio**| Optimización del capital de trabajo, reducción de costos de almacenamiento y aumento de la satisfacción del cliente por disponibilidad de productos.|
|**Cómo considera que pueda afectar la arquitectura del sistema este objetivo**| Este objetivo implica que la arquitectura del sistema debe ser capaz de integrar y procesar grandes volúmenes de datos de diferentes fuentes (ventas, inventarios, proveedores, eventos del mercado) para generar información precisa y oportuna para la toma de decisiones. Se requiere la implementación de algoritmos de análisis y pronóstico de demanda, así como una alta capacidad de integración entre los módulos de compras, ventas e inventarios. La arquitectura debe ser flexible para adaptarse a cambios en las condiciones del mercado y a la incorporación de nuevas fuentes de información.|

