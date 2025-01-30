## Requisitos de Calidad

### Requisito de Calidad 1

| ID: RC-001 | Disponibilidad | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Vendedor, Administrador de Compras| Acceso al módulo de registro de fabricantes y la aplicación móvil | Sistema | Operación normal |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema responde a la solicitud de acceso. | El sistema debe estar disponible 7x24x365|

### Requisito de Calidad 2

| ID: RC-002 | Escalabilidad (Ventas) | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Vendedor| Registro de pedidos | Sistema | Picos de demanda (ej. eventos especiales) |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema procesa los pedidos sin degradación significativa del rendimiento. | El sistema debe procesar 100 pedidos/minuto, escalando a 400 pedidos/minuto durante periodos de hasta una hora.|

### Requisito de Calidad 3

| ID: RC-003 | Escalabilidad (Rutas) | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Administrador de Logística| Generación de rutas de entrega | Sistema | Operación normal y alta demanda |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema genera las rutas de entrega de forma óptima. | El sistema debe generar rutas para 20 camiones en < 5 segundos, escalando a 100 camiones en periodos de 10 segundos.|

### Requisito de Calidad 4

| ID: RC-004 | Escalabilidad (Recomendaciones) | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Vendedor| Solicitud de recomendación de ubicación de productos | Sistema | Operación normal y alta demanda |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema genera la recomendación de ubicación de productos. | El sistema debe procesar 20 solicitudes/minuto, escalando a 100 solicitudes/minuto durante periodos de hasta una hora.|

### Requisito de Calidad 5

| ID: RC-005 | Seguridad | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Atacante, Usuario no autorizado| Intento de acceso no autorizado, detección de operación sospechosa | Sistema | Operación normal |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema bloquea el acceso no autorizado y registra el evento. Detecta operaciones sospechosas.| El sistema debe impedir el acceso no autorizado. Las operaciones sospechosas deben ser detectadas en menos de 2 segundos.|

### Requisito de Calidad 6

| ID: RC-006 | Usabilidad | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Tendero| Registro en la app móvil | Sistema | Operación normal |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema permite el registro del tendero de forma intuitiva y rápida. | El tendero debe poder registrarse en menos de 1 segundo.|

### Requisito de Calidad 7

| ID: RC-007 | Mantenibilidad (Compras) | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Administrador del Sistema| Modificación, actualización o mejora del algoritmo de optimización de compras | Sistema | Desarrollo / Mantenimiento |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema permite la modificación del algoritmo sin afectar otras funcionalidades. | El algoritmo debe poder ser modificado, actualizado o mejorado en menos de 30 horas/hombre.|

### Requisito de Calidad 8

| ID: RC-008 | Mantenibilidad (Tributarias) | Version | 1 |
|---|---|---|---|
|**Fuente**|**Estimulo**|**Artefacto**|**Ambiente**|
|Administrador del Sistema| Modificación de reglas tributarias y legales de un producto en un país | Sistema | Desarrollo / Mantenimiento |
|**Respuesta**|**Medida de la Respuesta**|
|El sistema permite la modificación de las reglas sin afectar otras funcionalidades.| La modificación de las reglas tributarias y legales de un
