## Requisitos de Calidad

### Requisito de Calidad 1

|ID: RC-001| Disponibilidad | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Usuario Módulo Proveedores Web | Solicitud de Registro de nuevo proveedor | Módulo de Proveedores Web | Operación Normal |
| **Respuesta**         | **Medida de la Respuesta** |
| El sistema responde y permite el registro | Disponibilidad 99% 7x24x365 |

### Requisito de Calidad 2

|ID: RC-002| Latencia | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Usuario Módulo Proveedores Web | Carga masiva de productos del proveedor | Módulo de Proveedores Web | Operación Normal |
| **Respuesta**         | **Medida de la Respuesta** |
| El sistema responde y permite el registro | La carga masiva de productos debe realizarse en menos de 3 segundos. |

### Requisito de Calidad 3

|ID: RC-003| Disponibilidad | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Usuario Módulo Proveedores Web | Registro individual de un producto de un proveedor | Módulo de Proveedores Web | Operación Normal |
| **Respuesta**         | **Medida de la Respuesta** |
| El sistema responde y permite el registro | Disponibilidad 99% 7x24x365 |

### Requisito de Calidad 4

|ID: RC-004| Disponibilidad | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Usuario Módulo Proveedores Web | Carga masiva de productos del proveedor | Módulo de Proveedores Web | Operación Normal |
| **Respuesta**         | **Medida de la Respuesta** |
| El sistema responde y permite el registro | Disponibilidad 99% 7x24x365 |

### Requisito de Calidad 5

|ID: RC-005| Integración | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Usuario Módulo Compras | Consulta de Inventario para una compra | Modulo de compras | Operación Normal |
| **Respuesta**         | **Medida de la Respuesta** |
| El Módulo de compras usa la informacion del Módulo de inventario | La información del inventario se importa en menos de 2 segundos |

### Requisito de Calidad 6

|ID: RC-006| Confidencialidad | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Vendedor | Intenta consultar clientes de otro vendedor | Consulta de clientes por parte de los vendedores | Operación Normal |
| **Respuesta**         | **Medida de la Respuesta** |
| El sistema solo permite que cada vendedor vea sus propios clientes | El sistema deniega el acceso a la información de clientes de otros vendedores. |

### Requisito de Calidad 7
|ID: RC-007| Latencia | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Vendedor | Creación de pedido en línea | Modulo de ventas | Operación Normal |
| **Respuesta**         | **Medida de la Respuesta** |
| El sistema procesa el pedido | El sistema debe procesar 100 pedidos por minuto. |

### Requisito de Calidad 8

|ID: RC-008| Escalabilidad | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Vendedor | Creación de pedido en línea | Modulo de ventas | Alta demanda |
| **Respuesta**         | **Medida de la Respuesta** |
| El sistema procesa los pedidos | El sistema debe procesar 400 pedidos por minuto durante periodos de hasta una hora. |

### Requisito de Calidad 9

|ID: RC-009| Seguridad | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Usuario Módulo Proveedores Web | Intento de acceso al módulo sin credenciales válidas | Módulo de Proveedores Web | Operación Normal |
| **Respuesta**         | **Medida de la Respuesta** |
| El sistema deniega el acceso | Se niega el acceso al usuario y se registra el intento fallido en un log del sistema. |

### Requisito de Calidad 10

|ID: RC-010| Seguridad | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Usuario Aplicacion Movil | Intento de acceso a la aplicación sin credenciales válidas | Aplicacion Movil | Operación Normal |
| **Respuesta**         | **Medida de la Respuesta** |
| El sistema deniega el acceso | Se niega el acceso al usuario y se registra el intento fallido en un log del sistema. |

### Requisito de Calidad 11

|ID: RC-011| Disponibilidad | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Usuario Aplicacion Movil | Acceso y uso de la aplicacion | Aplicacion Movil | Operación Normal |
| **Respuesta**         | **Medida de la Respuesta** |
| La aplicacion responde y permite el registro de información | Disponibilidad 99% 7x24x365 |

### Requisito de Calidad 12

|ID: RC-012| Seguridad | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Usuario Módulo Proveedores Web | Registro de información en el módulo de proveedores | Módulo de Proveedores Web | Operación Normal |
| **Respuesta**         | **Medida de la Respuesta** |
| La aplicación registra la actividad del usuario | Se genera un log detallado con el usuario, la acción realizada y la marca de tiempo. |

### Requisito de Calidad 13

|ID: RC-013| Latencia | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Usuario Módulo Proveedores Web | Registro individual de información (proveedor o producto) | Módulo de Proveedores Web | Operación Normal |
| **Respuesta**         | **Medida de la Respuesta** |
| El sistema confirma el registro de la información | El registro se completa en un máximo de 1 segundo. |

### Requisito de Calidad 14

|ID: RC-014| Latencia | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Usuario Módulo Proveedores Web | Solicitud de reportes y consultas | Módulo de Proveedores Web | Operación Normal |
| **Respuesta**         | **Medida de la Respuesta** |
| El sistema genera los reportes | Los reportes se generan en un máximo de 2 segundos. |

### Requisito de Calidad 15

|ID: RC-015| Latencia | Version | 1 |
|---|---|---|---|
| **Fuente** | **Estimulo** | **Artefacto** | **Ambiente** |
| Usuario Módulo Logística Web | Generación de rutas de entrega | Módulo de Logística Web | Operación Normal |
| **Respuesta**         | **Medida de la Respuesta** |
| Generación de ruta de entrega | El cálculo se debe realizar en menos de 5 segundos. |