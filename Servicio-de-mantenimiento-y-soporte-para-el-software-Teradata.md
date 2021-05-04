# Descripción de la empresa
La empresa que recibe el servicio es del área de las tarjetas de crédito. Los productos que maneja son: Venta de tarjeta de créditos, seguros, avances en efectivo, superavances entre otros relacionados a servicios financieros.

La base de datos Teradata almacena la información de gestión de la empresa, se ingestan diariamente las transacciones de los productos mencionados y se cargan los modelos de datos departamentales para la explotación de la información a través de: Reportes en herramientas BI, Acceso a vistas preconstruidas, acceso a laboratorios de datos, entre otros mecanismos para consultar la información.

# Descripción del servicio
El servicio de mantenimiento y soporte posee las siguientes características:

* “Teradata Access” es el portal de soporte y servicios 24x7 de Teradata basado en la web. https://access.teradata.com
* Descarga de Software y parches.
* Ingreso de incidentes y/o requerimientos.
* Seguimiento de incidentes 24x7.
* Enlace a documentos.

## Problemas e Incidentes
Un problema se define como una falla de un producto hardware o software necesario para cumplir con el servicio entregado al cliente. Generalmente, un problema se refiere a un producto que no está funcionando dentro de sus especificaciones particulares. Un incidente es una solicitud de servicios. A cada incidente el cliente solicita asignar un nivel de severidad que puede ser ajustado en base a los criterios acordado de severidades.

## Severidad de los Incidentes
* Severidad 1: Un sistema de misión crítica para el negocio ha dejado de funcionar, se ha corrompido o deteriorado tan severamente que se ha tornado inutilizable y se requiere atención inmediata para que el sistema vuelva a funcionar.
* Severidad 2: El sistema funciona y está operando, pero existe un problema que tiene un impacto serio y constante a diario sobre el negocio, lo que requiere acción inmediata y esfuerzos urgentes para resolverlo.
* Severidad 3: Un problema que tiene un impacto medio sobre el negocio; se requieren esfuerzos para resolverlo, los cuales pueden realizarse a lo largo de los varios días subsiguientes.
* Severidad 4: Un problema que tiene un bajo impacto sobre las operaciones; no se requiere resolución a corto plazo; se necesita investigación adicional, información o aclaraciones sobre la documentación para tratar la cuestión.

# SLA
Los acuerdos de nivel de servicio entre Teradata y el cliente son:
* Severidad 1: Respuesta remota en 30 minutos, Respuesta On-site 2 horas.
* Severidad 2: Respuesta remota en 30 minutos, Respuesta On-site 4 horas.
* Severidad 3: Respuesta remota en 1 hora, Respuesta On-site 4 horas.
* Severidad 4: Respuesta remota en 2 horas, Respuesta On-site siguiente día hábil.

Nota: Los SLAs comprometidos no tienen un acuerdo de multas entre el cliente y Teradata.

# SLI
Como objetivo Teradata quiere medir la experiencia de sus clientes con el servicio de mantenimiento y soporte, para ello se ha definido las siguientes métricas:
* SLI 1: % de respuestas remoto en tiempo
* SLI 2: % de respuestas on-site en tiempo

Ambas métricas medidas por: Cliente, Tipo de Severidad y por día.
Para el cálculos de los SLIs se consideran los siguientes datos:
* Severidad 1: Respuesta remota en 20 minutos, Respuesta On-site 1.5 horas.
* Severidad 2: Respuesta remota en 20 minutos, Respuesta On-site 3 horas.
* Severidad 3: Respuesta remota en 30 minutos, Respuesta On-site 4 horas.
* Severidad 4: Respuesta remota en 40 minutos, Respuesta On-site 6 horas.

# SLO
Los niveles de servicio objetivo son más exigentes a los definidos en los SLA, Teradata tiene como foco asegurar una excelencia en el servicio y para ello ha definido tiempos más exigentes para responder a sus clientes.

Se define los siguientes SLOs:
* Para SLI 1: 99,5% respuestas remoto en tiempo
* Para SLI 2: 99% respuestas on site en tiempo

Por Cliente, Tipo de Severidad y por día. 



