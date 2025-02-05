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

| ID: RC-002 - Escenario 2.1 | Disponibilidad | Version | 1 |
|----------------------------|----------------|---------|---|
| **Fuente**                 | **Estimulo**   | **Artefacto**                |  **Ambiente**                                                      |
| Vendedor                   | Registro masivo de pedidos durante una promoción especial. | Módulo de Registro de Pedidos | Picos de demanda (hasta 400 pedidos/minuto) durante 1 hora. |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema procesa y registra cada pedido sin degradación. | Procesamiento de 100 pedidos/min en condiciones normales y 400 en pico, con tiempos <2 segundos por pedido. |


| ID: RC-002 - Escenario 2.2 | Disponibilidad | Version | 1 |
|----------------------------|----------------|---------|---|
| **Fuente**                 | **Estimulo**   | **Artefacto**                | **Ambiente**                                                      |
| Vendedor                   | Carga continua de pedidos simulada durante 30 minutos (prueba de estrés). | Módulo de Registro de Pedidos | Ambiente de pruebas con carga simulada (100-400 pedidos/minuto).   |
| **Respuesta**              | **Medida de la Respuesta** |
| El sistema mantiene la integridad y el rendimiento en el registro de pedidos. | Logs y métricas evidencian el procesamiento conforme a lo especificado. |


---

## RC-003: Disponibilidad – Generación de rutas de entrega


---

## RC-004: Disponibilidad – Recomendación de ubicación de productos


---

## RC-005: Seguridad – Bloqueo de acceso no autorizado


---

## RC-006: Usabilidad – Registro en la App Móvil (Tendero)
---

## RC-007: Facilidad de Modificación – Algoritmo de Optimización de Compras

---

## RC-008: Facilidad de Modificación – Modificación de Reglas Tributarias y Legales

---
