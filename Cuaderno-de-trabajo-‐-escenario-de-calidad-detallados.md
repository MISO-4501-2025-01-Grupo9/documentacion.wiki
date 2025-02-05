## RC-001: Disponibilidad – Acceso al módulo de registro de fabricantes

Escenario 1.1

|ID: RC-001 - Escenario 1.1 | Disponibilidad | Version | 1 |
|----------------------------|----------------|---------|---|
| **Fuente**                 | **Estimulo**   | **Artefacto**                       | **Ambiente**                                 |
| Vendedor                   | Solicitud de acceso al módulo de registro de fabricantes durante alta demanda matutina. | Módulo de Registro de Fabricantes | Operación normal en horario pico (9:00-10:00 AM) |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema responde y permite la navegación en el módulo. | Disponibilidad 99% y respuesta en menos de 2 segundos. |

Escenario 1.2

| ID: RC-001 - Escenario 1.2 | Disponibilidad | Version | 1 |
|----------------------------|----------------|---------|---|
| **Fuente**                 | **Estimulo**   | **Artefacto**                       | **Ambiente**                                   |
| Vendedor                   | Acceso durante una ventana de mantenimiento parcial programado. | Módulo de Registro de Fabricantes | Operación normal con mantenimiento rotativo (1% del tiempo) |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema continúa respondiendo sin afectar la operatividad. | Disponibilidad documentada del 99% mediante monitoreo. |

---

## RC-002: Disponibilidad – Procesamiento de pedidos en picos de demanda

Escenario 2.1

| ID: RC-002 - Escenario 2.1 | Disponibilidad | Version | 1 |
|----------------------------|----------------|---------|---|
| **Fuente**                 | **Estimulo**   | **Artefacto**                |  **Ambiente**                                                      |
| Vendedor                   | Registro masivo de pedidos durante una promoción especial. | Módulo de Registro de Pedidos | Picos de demanda (hasta 400 pedidos/minuto) durante 1 hora. |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema procesa y registra cada pedido sin degradación. | Procesamiento de 100 pedidos/min en condiciones normales y 400 en pico, con tiempos <2 segundos por pedido. |

Escenario 2.2

| ID: RC-002 - Escenario 2.2 | Disponibilidad | Version | 1 |
|----------------------------|----------------|---------|---|
| **Fuente**                 | **Estimulo**   | **Artefacto**                | **Ambiente**                                                      |
| Vendedor                   | Carga continua de pedidos simulada durante 30 minutos (prueba de estrés). | Módulo de Registro de Pedidos | Ambiente de pruebas con carga simulada (100-400 pedidos/minuto).   |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema mantiene la integridad y el rendimiento en el registro de pedidos. | Logs y métricas evidencian el procesamiento conforme a lo especificado. |

---

## RC-003: Disponibilidad – Generación de rutas de entrega
Escenario 3.1

| ID: RC-003 - Escenario 3.1 | Disponibilidad | Version | 1 |
|----------------------------|----------------|---------|---|
| **Fuente**                 | **Estimulo**   | **Artefacto**                        | **Ambiente**                                     |
| Administrador de Logística | Solicitud de generación de rutas para 20 camiones durante la planificación diaria. | Módulo de Generación de Rutas | Operación normal con datos actualizados.         |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema genera rutas de entrega de forma óptima. | Rutas para 20 camiones generadas en menos de 30 segundos. |

Escenario 3.2

| ID: RC-003 - Escenario 3.2 | Disponibilidad | Version | 1 |
|----------------------------|----------------|---------|---|
| **Fuente**                 | **Estimulo**   | **Artefacto**                        | **Ambiente**                                     |
| Administrador de Logística | Solicitud de generación de rutas para 100 camiones en un escenario de alta demanda. | Módulo de Generación de Rutas | Ambiente de pruebas simulando alta carga.        |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema genera rutas de entrega de forma óptima para la carga total. | Verificación de escalabilidad con resultados proporcionales al aumento de carga. |


---

## RC-004: Disponibilidad – Recomendación de ubicación de productos

Escenario 4.1

| ID: RC-004 - Escenario 4.1 | Disponibilidad | Version | 1 |
|----------------------------|----------------|---------|---|
| **Fuente**                 | **Estimulo**   | **Artefacto**                         | **Ambiente**                                   |
| Vendedor                   | Solicitud de recomendación de ubicación al visitar una tienda en condiciones normales. | Algoritmo de Recomendación en la App Móvil | Operación normal, baja a moderada carga.       |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema genera y muestra la recomendación de ubicación de productos. | Procesa al menos 20 solicitudes/minute con respuesta en menos de 2 segundos por solicitud. |

Escenario 4.2

| ID: RC-004 - Escenario 4.2 | Disponibilidad | Version | 1 |
|----------------------------|----------------|---------|---|
| **Fuente**                 | **Estimulo**   | **Artefacto**                         | **Ambiente**                                   |
| Vendedor                   | Solicitud de recomendación durante un pico de demanda (hasta 100 solicitudes/minute por 1 hora). | Algoritmo de Recomendación en la App Móvil | Ambiente de pruebas de alta carga.            |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema genera las recomendaciones sin degradación. | Escala hasta 100 solicitudes/minute, manteniendo tiempos de respuesta <2 segundos. |

---

## RC-005: Seguridad – Bloqueo de acceso no autorizado
Escenario 5.1

| ID: RC-005 - Escenario 5.1 | Seguridad | Version | 1 |
|----------------------------|-----------|---------|---|
| **Fuente**                 | **Estimulo**   | **Artefacto**                    | **Ambiente**                           |
| Usuario no autorizado      | Intento reiterado de acceso con credenciales inválidas. | Módulo de Autenticación             | Operación normal, acceso externo.      |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema bloquea el acceso tras 3 intentos fallidos y registra el evento. | Bloqueo efectivo después del tercer intento y registro inmediato. |

Escenario 5.2

| ID: RC-005 - Escenario 5.2 | Seguridad | Version | 1 |
|----------------------------|-----------|---------|---|
| **Fuente**                 | **Estimulo**   | **Artefacto**                    | **Ambiente**                           |
| Usuario malintencionado    | Simulación de ataque de fuerza bruta desde una dirección IP externa. | Módulo de Autenticación y Monitoreo  | Ambiente de pruebas de seguridad (pentesting). |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema identifica y bloquea la IP, generando alerta. | Bloqueo automático y alerta en menos de 5 segundos tras el tercer intento. |


---

## RC-006: Usabilidad – Registro en la App Móvil (Tendero)

Escenario 6.1

| ID: RC-006 - Escenario 6.1 | Usabilidad | Version | 1 |
|----------------------------|------------|---------|---|
| **Fuente**                 | **Estimulo**   | **Artefacto**                    | **Ambiente**                                 |
| Tendero                    | Inicio del proceso de registro en la App Móvil en condiciones normales. | Interfaz de Registro de la App Móvil | Operación normal en dispositivo móvil.        |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema guía al usuario a través del proceso de registro de forma intuitiva. | Proceso completo en menos de 3 minutos. |

Escenario 6.2

| ID: RC-006 - Escenario 6.2 | Usabilidad | Version | 1 |
|----------------------------|------------|---------|---|
| **Fuente**                 | **Estimulo**   | **Artefacto**                    | **Ambiente**                                |
| Tendero                    | Registro de un usuario nuevo con datos incompletos que se corrigen en tiempo real. | Interfaz de Registro de la App Móvil | Prueba de usabilidad en condiciones reales. |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema proporciona retroalimentación clara y permite completar el registro. | Registro completado en menos de 3 minutos, aun con correcciones. |

---

## RC-007: Facilidad de Modificación – Algoritmo de Optimización de Compras

Escenario 7.1
markdown
Copiar
| ID: RC-007 - Escenario 7.1 | Facilidad de Modificación | Version | 1 |
|----------------------------|---------------------------|---------|---|
| **Fuente**                 | **Estimulo**                                           | **Artefacto**                          | **Ambiente**                           |
| Administrador del Sistema  | Necesidad de actualizar parámetros del algoritmo de optimización (punto de reorden). | Algoritmo de Optimización de Compras  | Ambiente de Desarrollo/Mantenimiento   |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema permite modificar los parámetros sin afectar otras funcionalidades. | Modificaciones implementadas en menos de 30 horas/hombre. |

Escenario 7.2

| ID: RC-007 - Escenario 7.2 | Facilidad de Modificación | Version | 1 |
|----------------------------|---------------------------|---------|---|
| **Fuente**                 | **Estimulo**                                           | **Artefacto**                          | **Ambiente**                           |
| Administrador del Sistema  | Incidencia que requiere ajuste urgente del algoritmo (mejora en cálculos).   | Algoritmo de Optimización de Compras  | Ambiente de Mantenimiento fuera de pico |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema permite aplicar parches sin interrumpir la operación global.   | Actualización completa en menos de 30 horas/hombre. |

---

## RC-008: Facilidad de Modificación – Modificación de Reglas Tributarias y Legales
Escenario 8.1

| ID: RC-008 - Escenario 8.1 | Facilidad de Modificación | Version | 1 |
|----------------------------|---------------------------|---------|---|
| **Fuente**                 | **Estimulo**                                           | **Artefacto**                                | **Ambiente**                         |
| Administrador del Sistema  | Cambio en la normativa tributaria en un país que requiere actualización. | Módulo de Reglas Tributarias y Legales       | Ambiente de Desarrollo/Mantenimiento |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema permite actualizar las reglas sin afectar otras funcionalidades.  | Actualización completada en menos de 10 horas/hombre. |

Escenario 8.2

| ID: RC-008 - Escenario 8.2 | Facilidad de Modificación | Version | 1 |
|----------------------------|---------------------------|---------|---|
| **Fuente**                 | **Estimulo**                                           | **Artefacto**                                | **Ambiente**                         |
| Administrador del Sistema  | Revisión y ajuste periódico de las reglas para cambios legales menores.    | Módulo de Reglas Tributarias y Legales       | Ambiente de Mantenimiento programado |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema soporta actualizaciones modulares sin impactar la operatividad.     | Modificación realizada en menos de 10 horas/hombre. |

---

## RC-009: Latencia – Consulta de inventario disponible

Escenario 9.1

| ID: RC-009 - Escenario 9.1 | Latencia | Version | 1 |
|----------------------------|----------|---------|---|
| **Fuente**                 | **Estimulo**                                               | **Artefacto**                        | **Ambiente**                        |
| Vendedor                   | Solicitud de consulta de inventario en tiempo real.         | Módulo de Consulta de Inventario     | Operación normal.                   |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema responde a la solicitud de consulta de inventario.  | Consulta completada en menos de 1 segundo. |

Escenario 9.2

| ID: RC-009 - Escenario 9.2 | Latencia | Version | 1 |
|----------------------------|----------|---------|---|
| **Fuente**                 | **Estímulo**                                               | **Artefacto**                        | **Ambiente**                        |
| Vendedor                   | Consulta de inventario durante un pico de actividad.        | Módulo de Consulta de Inventario     | Ambiente de alta carga.             |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema mantiene la respuesta ágil en la consulta de inventario. | La consulta se completa en menos de 1 segundo. |
