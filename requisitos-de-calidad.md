## Requisitos de Calidad

### Requisito de Calidad 1

| ID: RC-001 | Disponibilidad | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Vendedor| Acceso al módulo de registro de fabricantes | Sistema | Operación normal |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema responde a la solicitud de acceso. | El sistema debe estar disponible un 99% del tiempo |

### Requisito de Calidad 2

| ID: RC-002 | Disponibilidad | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Vendedor| Registro de pedidos | Sistema | Picos de demanda |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema procesa los pedidos sin degradación significativa del rendimiento. | El sistema debe procesar 100 pedidos/minuto, escalando a 400 pedidos/minuto durante periodos de hasta una hora.|

### Requisito de Calidad 3

| ID: RC-003 | Disponibilidad | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Administrador de Logística| Generación de rutas de entrega | Sistema | Operación normal |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema genera las rutas de entrega de forma óptima. | El sistema debe generar rutas para 20 camiones en < 30 segundos|

### Requisito de Calidad 4

| ID: RC-004 | Disponibilidad | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Vendedor| Solicitud de recomendación de ubicación de productos | Sistema | Operación normal  |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema genera la recomendación de ubicación de productos. | El sistema debe procesar 20 solicitudes/minuto, escalando a 100 solicitudes/minuto durante periodos de hasta una hora.|

### Requisito de Calidad 5

| ID: RC-005 | Seguridad | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
| Usuario | Intento de acceso no autorizado | Sistema | Operación normal |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema bloquea el acceso no autorizado y registra el evento.| bloqueo de usuario luego de 3 intentos fallidos |

### Requisito de Calidad 6

| ID: RC-006 | Usabilidad | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Tendero| Registro en la app móvil | Sistema | Operación normal |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema permite el registro del tendero de forma intuitiva y rápida. | El tendero debe poder registrarse en menos de 3 minutos.|

### Requisito de Calidad 7

| ID: RC-007 | Facilidad de Modificación  | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Administrador del Sistema| Modificación, actualización o mejora del algoritmo de optimización de compras | Sistema | Desarrollo / Mantenimiento |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema permite la modificación del algoritmo sin afectar otras funcionalidades. | El algoritmo debe poder ser modificado, actualizado o mejorado en menos de 120 horas/hombre.|

### Requisito de Calidad 8

| ID: RC-008 | Facilidad de Modificación  | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Administrador del Sistema| Modificación de reglas tributarias y legales de un producto en un país | Sistema | Desarrollo / Mantenimiento |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema permite la modificación de las reglas sin afectar otras funcionalidades.| La modificación de las reglas tributarias y legales debe porder realizarse en menos de 120 horas/hombre.|
