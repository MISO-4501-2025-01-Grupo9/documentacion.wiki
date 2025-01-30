## Restricciones

### Restricción 1

El proyecto completo, incluyendo diseño de arquitectura, pruebas de concepto, experimentos y desarrollo del prototipo funcional, debe completarse en un plazo máximo de 16 semanas (8 semanas para arquitectura y 8 para desarrollo). La fecha límite es inamovible debido a la necesidad de presentar el prototipo a los inversores de riesgo.

|  | **Restricciones de negocio** |
|---|---|
|**Objetivo de la restricción**|Cumplir con el plazo de entrega del proyecto.|
|**Usuario que expresa esta restricción**|Director de CCP (Encargado de la estrategia de la empresa).|
|**Justificación para esta restricción**|Necesidad de presentar un prototipo funcional a los inversores de riesgo para asegurar el financiamiento del proyecto.|
|**Cómo considera que pueda afectar la arquitectura del sistema esta restricción**|Limita el tiempo disponible para el diseño e implementación de la arquitectura, lo que a su vez puede impactar la complejidad de la solución, la cantidad de pruebas que se pueden realizar y la posibilidad de iterar sobre el diseño. Obliga a priorizar funcionalidades y a enfocarse en una arquitectura mínima viable que cumpla con los requisitos esenciales del prototipo. Podría afectar la escalabilidad, mantenibilidad y la posibilidad de incorporar funcionalidades no esenciales en el futuro, así como la robustez de la solución.|

### Restricción 2

Se cuenta con un presupuesto limitado para un equipo de arquitectura de 4 personas por 8 semanas y un equipo de desarrollo de 4 personas por 8 semanas. Esto limita la cantidad de recursos humanos y el tiempo disponible para el desarrollo.

|  | **Restricciones de negocio** |
|---|---|
|**Objetivo de la restricción**|Ajustarse al presupuesto disponible para el proyecto.|
|**Usuario que expresa esta restricción**|Director de CCP (Encargado de la estrategia de la empresa).|
|**Justificación para esta restricción**|Limitaciones financieras de la empresa.|
|**Cómo considera que pueda afectar la arquitectura del sistema esta restricción**|Limita la cantidad de recursos humanos que pueden participar en el diseño e implementación de la arquitectura. Esto puede afectar la complejidad de la solución, la cantidad de funcionalidades que se pueden desarrollar y la calidad del código. Obliga a buscar soluciones eficientes y a optimizar el uso del tiempo de los equipos de arquitectura y desarrollo. Podría impactar el desempeño y la escalabilidad del sistema a futuro.|

### Restricción 3

El componente web del sistema debe ser desarrollado utilizando Angular para el front-end.

|  | **Restricciones de tecnología** |
|---|---|
|**Objetivo de la restricción**|Definir el marco de trabajo para el desarrollo del front-end web.|
|**Usuario que expresa esta restricción**|Director de Tecnología |
|**Justificación para esta restricción**|Experiencia previa del equipo de desarrollo con Angular.|
|**Cómo considera que pueda afectar la arquitectura del sistema esta restricción**|Define la tecnología a utilizar en la capa de presentación del componente web. Esto implica que la arquitectura debe ser compatible con Angular y que los desarrolladores deben tener experiencia en este framework. Afecta la selección de librerías y herramientas de desarrollo, y la forma en que se integrará el front-end con el back-end.|

### Restricción 4

El componente web del sistema debe ser desarrollado utilizando Python con Flask para el back-end.

|  | **Restricciones de tecnología** |
|---|---|
|**Objetivo de la restricción**|Definir el lenguaje de programación y el framework para el desarrollo del back-end web.|
|**Usuario que expresa esta restricción**|Director de Tecnología |
|**Justificación para esta restricción**|Experiencia del equipo de desarrollo con Python y Flask|
|**Cómo considera que pueda afectar la arquitectura del sistema esta restricción**|Define la tecnología a utilizar en la capa de lógica de negocio y acceso a datos del componente web. Esto implica que la arquitectura debe ser compatible con Python y Flask, y que los desarrolladores deben tener experiencia en estas tecnologías. Afecta la selección de librerías, herramientas de desarrollo y bases de datos, y la forma en que se implementarán los servicios web y la integración con el front-end.|

### Restricción 5
El equipo de trabajo no podrá ser de más de 4 personas, tanto para arquitectura como para desarrollo

|  | **Restricciones de negocio** |
|---|---|
|**Objetivo de la restricción**|Definir el tamaño del equipo de trabajo|
|**Usuario que expresa esta restricción**|Director de CCP|
|**Justificación para esta restricción**|Restricciones presupuestales|
|**Cómo considera que pueda afectar la arquitectura del sistema esta restricción**|Limita la cantidad de features que se pueden desarrollar en el timepo estipulado.  La arquitectura debe considerar el número de personas trabajando en el desarrollo para poder entregar en el timepo establecido.


### Restricción
Se cuenta con un presupuesto limitado basado en un equipo de 4 personas durante 16 semanas. Considerando un salario promedio para desarrolladores en Colombia de COP $10,000,000 mensuales (como referencia), el presupuesto aproximado para salarios sería de COP $320,000,000.

|  | **Restricciones de negocio** |
|---|---|
|**Objetivo de la restricción**| Ajustarse al presupuesto de personal disponible para el proyecto.|
|**Usuario que expresa esta restricción**| Director de CCP.|
|**Justificación para esta restricción**| Limitaciones financieras de la empresa. Se debe optimizar el uso de los recursos.|
|**Cómo considera que pueda afectar la arquitectura del sistema esta restricción**| Limita el alcance del proyecto en términos de funcionalidades y complejidad. Se deben priorizar las funcionalidades más críticas y buscar una arquitectura eficiente y simple que pueda ser desarrollada y mantenida por un equipo pequeño. Se deben evitar soluciones que requieran un alto costo de implementación o mantenimiento. La restricción presupuestal afectará la elección de tecnologías, la posibilidad de usar servicios de terceros y el nivel de automatización que se puede alcanzar.|


### Restricción 7

La infraestructura de cómputo y servicios en la nube para el sistema se debe implementar utilizando Google Cloud Platform (GCP).

|  | **Restricciones de tecnología** |
|---|---|
|**Objetivo de la restricción**| Definir la plataforma de nube a utilizar.|
|**Usuario que expresa esta restricción**| Director de Tecnología |
|**Justificación para esta restricción**| Se debe a la experiencia previa del equipo de desarrollo con GCP|
|**Cómo considera que pueda afectar la arquitectura del sistema esta restricción**| La arquitectura del sistema debe ser diseñada teniendo en cuenta los servicios y las capacidades que ofrece GCP. Se deben utilizar los servicios de GCP de manera óptima para cumplir con los requisitos de la aplicación y las restricciones del proyecto. Afecta la selección de servicios de cómputo, almacenamiento, bases de datos, redes, seguridad, entre otros. Además, implica que el equipo de desarrollo debe tener conocimientos y experiencia en el uso de GCP.|


### Restricción 8

El componente movil del sistema debe ser desarrollado utilizando Kotlin para Android


|  | **Restricciones de tecnología** |
|---|---|
|**Objetivo de la restricción**| Definir lenguaje del componente movil.|
|**Usuario que expresa esta restricción**| Director de Tecnología |
|**Justificación para esta restricción**| Se debe a la experiencia previa del equipo de desarrollo con Kotlin|
|**Cómo considera que pueda afectar la arquitectura del sistema esta restricción**| Define la tecnología a utilizar en la aplicación movil. Esto implica que la arquitectura debe ser compatible con Kotlin y Android, y que los desarrolladores deben tener experiencia en estas tecnologías. Afecta la selección de librerías y herramientas de desarrollo.|
