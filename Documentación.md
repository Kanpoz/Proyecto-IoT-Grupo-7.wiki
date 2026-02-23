# 1. Resumen general, motivación, justificación y estructura del documento

**Pregunta Guía:** ¿Cómo diseñar un sistema IoT que mida y analice en tiempo real la concentración de material particulado (PM 2.5 o PM  10 o similar), gases contaminantes (NO₂ o similar) y variables meteorológicas (temperatura, humedad y presión) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas in situ a las autoridades locales de manera efectiva, sin el uso de redes de comunicación? 

---

## 1.1. Resumen

...

---

## 1.2. Motivación

Ante los estudios que demuestran el impacto que ha estado teniendo la calidad del aire en la salud de los habitantes en Colombia, en especial en la región de Sabana Centro-Bogotá se busca diseñar un dispositivo/sistema IoT que tenga un efecto positivo o contribuya a solucionar esta problemática presente en nuestra comunidad, haciendo uso de los conocimientos y saberes adquiridos referentes al internet de las cosas.

_**[Mencionar datos, estadísticas y fuentes que sustenten esta información, se podría indagar en las fuentes propuestas por el profesor en el enunciado del challenge]**_

---

## 1.3. Justificación

Este proyecto se hace necesario ya que ante la necesidad de realizar alertas de forma temprana en situ a las autoridades locales de manera efectiva, los dispositivos IoT se hacen presentes para realizar esta tarea, ya que nos permiten; obtener información de la zona en la que se encuentren en tiempo real, respecto a la calidad del aire como lo es la concentración de material particulado, gases contaminantes presentes y diferentes variables meteorológicas (temperatura, humedad y presión); validar con estos datos la calidad del aire en el lugar; y, cuando sea pertinente, alertar a las autoridades locales de manera efectiva.

---

## 1.4. Estructura del documento

En la presente documentación se presentará tanta información como sea posible que se considere relevante para responder a este reto. En este orden de ideas se hablará: primero, de la solución que se ha propuesto junto con las restricciones que hemos identificado, la arquitectura propuesta y el desarrollo teórico modular; después, de la configuración hecha durante la implementación, los resultados obtenidos y el analisis posterior; luego, de la autoevaluación del prototipo de pruebas; y, finalmente, de las conclusiones obtenidas, los retos presentados durante el desarrollo del proyecto, el trabajo futuro y las referencias que utilizamos.

---

# 2. Solución propuesta

> _**[Solución propuesta: restricciones de diseño identificadas (técnicas, económicas, regulatorias, de espacio, escalabilidad, temporales, etc.), arquitectura propuesta (i.e. diagrama de bloques (hardware y software)), desarrollo teórico modular: criterios de diseño establecidos, diagrama(s) de UML de la solución y de cada módulo software desarrollado, esquemático de hardware diseñados, estándares de diseño de ingeniería aplicadas.]**_

## 2.1. Restricciones de diseño

_**[TO DO: Determinar que gas y PM se va medir, ya que de estos depende la precisión de los sensores y los umbrales en los cuales realizar una alerta]**_

_**[Enlace sobre los umbrales para realizar alertas referentes a la calidad de aire definidas al nivel de Bogotá https://www.perplexity.ai/search/en-cuanto-tiempo-una-alerta-se-C64f0uksSpixJyZbG4eSkQ#0]**_

 ### 2.1.1 Restricciones técnicas:
 * Sistema embebido obligatorio, no disponible Raspberry PI.
 * Sin redes de comunicación, el procedimiento se debe de dar completamente local, in situ.
 * Integración de sensores con diferentes protocolos:
      -* PMS5003 (Supply voltage 4.5V-5.5V) UART 0.8-2.7V
      -* BME280 (Supply voltage 1.71V-3.6V) Digital Sensor I²C or SPI 0.66-2.64V
      -* MQ-135 (Supply voltage 5.0+-0.1V) Digital output 0-5V
 * Limitaciones de voltaje al haber elegido un ESP32, este tiene para su uso un 3.3V.
 * Procesamiento en tiempo real.
 * Interferencias térmicas, consumo de energía y precisión de los sensores.


 ### 2.1.2 Restricciones Económicas
 * Presupuesto limitado cercano a 120.000 pesos colombianos.
 * Los sensores más sofisticados y específicos se salen les presupuesto identificado.
 * Se priorizaron los sensores comerciales mas accesibles y que su prototipado sea en protoboard.
 

 ### 2.1.3 Restricciones Temporales
 * La fecha de entrega con diferentes elementos podría pasarse de la fecha limite fija del challenge.
 

 ### 2.1.4 Restricciones de Espacio 
 * Su diseño debe de ser compacto y funcional. 
 * Se debe de proteger las fuentes, los sensores y los sistemas embebidos
---

## 2.2. Arquitectura propuesta

 La arquitectura es dad de la siguiente maneras: el sistema embebido es aquel que recibirá toda la información y tomara decisiones, por lo que este es el sistema central de procesamiento. Por lo que se querrá hacer de la siguiente manera:
* 1. Capa de sensores. En esta capa los sensores el PMS5003 mide el material particula del aire, el BM280 estará enfocado en la humedad y la temperatura, y el MQ-150 en la detección de X. Hará la toma de estos datos cada x cantidad de tiempo x veces para posterioremente enviarlos al microcontrolador.
* Capa de envió. Aquí los datos serán trasmitidos de cada uno de los sensores a través de los protocolos x y x de este sensor y x y x de este otro.
* Capa de procesamiento. 
* Capa de Decisión.
* Capa de Actuaciones (Alertas).

---

## 2.3. Desarrollo teórico modular

---

## 2.4. Criterios de diseño establecidos

 ### 2.4.1 Criterio Técnico

   Se eligió el ESP32 porque:

   1.  Tiene mayor capacidad de procesamiento
   2.  Soporta diferentes protocolos simultáneamente.
   3.  A largo plazo se va a necesitar utilizar el modulo Wifi.

   Se eligió PMS5003 porque:

   1. Tiene una mayor precisión de material particulado que otros sensores analizados.
   2. Entra en el rango económico propuesto.

   Se eligió MQ-135 porque:

   1. Tiene un bajo costo.
   2. Cumple con los requisitos de análisis de gases.

   Se eligió BME280 porque:

   1. Integra las tres variables a analizar en un solo modulo
   2. Reduce la complejidad
   3. Entra en el rango económico propuesto.

Se puede decir que se priorizo el equilibrio entre el costo total, precisión y la disponibilidad en el mercado para satisfacer, en términos de tiempo limite de entrega, el utiliza miento de todos los sensores y herramientas seleccionadas.

---

## 2.5. Diagramas UML de la solución

---

## 2.6. Esquemáticos de hardware diseñados

---

## 2.7. Estándares de diseño de ingeniería aplicados

---

# 3. Configuración experimental, resultados y análisis

---

# 4. Autoevaluación del protocolo de pruebas

---

# 5. Conclusiones, retos presentados durante el desarrollo del proyecto, trabajo futuro y referencias

---

# 6. Anexos