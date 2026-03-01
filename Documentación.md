# 1. Resumen general, motivación, justificación y estructura del documento

**Pregunta Guía:** ¿Cómo diseñar un sistema IoT que mida y analice en tiempo real la concentración de material particulado (PM 2.5 o PM  10 o similar), gases contaminantes (NO₂ o similar) y variables meteorológicas (temperatura, humedad y presión) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas in situ a las autoridades locales de manera efectiva, sin el uso de redes de comunicación? 

---

## 1.1. Resumen

Este proyecto presenta el diseño y desarrollo de una prototipo funcional de bajo costo basado en IoT para el monitoria in situ de la calidad del aire en la región Sabana Centro y Bogotá D.C. El sistema fue diseñado para medir variables ambientales como material particulado, gases contaminantes y variables meteorológicas, integrando duchas señales mediante lógica de fusión para generar alertas tempranas.

El prototipo implementa un microcontrolador como sistema embebido principal, encargado de solicitar, procesar y analizar los datos en tiempo real. Cuando se detecten niveles de toxicidad peligrosos según umbrales definidos, el sistema activa un alarma física y notificación visual local, cumpliendo con las restricciones técnicas planteadas en este reto.

Durante el desarrollo se abordaron restricciones técnicas, económicas y de validación experimental, empleando simulación en Wokwi como etapa preliminar antes de la implementación física. Los resultados obtenidos demuestran la viabilidad de una solución IoT escalable y de bajo costo para la vigilancia ambiental.


---

## 1.2. Motivación

Ante los estudios que demuestran el impacto que ha estado teniendo la calidad del aire en la salud de los habitantes en Colombia, en especial en la región de Sabana Centro-Bogotá se busca diseñar un dispositivo/sistema IoT que tenga un efecto positivo o contribuya a solucionar esta problemática presente en nuestra comunidad, haciendo uso de los conocimientos y saberes adquiridos referentes al internet de las cosas.

_**[Mencionar datos, estadísticas y fuentes que sustenten esta información, se podría indagar en las fuentes propuestas por el profesor en el enunciado del challenge]**_

---

## 1.3. Justificación

Este proyecto se hace necesario ya que ante la necesidad de realizar alertas de forma temprana en situ a las autoridades locales de manera efectiva, los dispositivos IoT se hacen presentes para realizar esta tarea, ya que nos permiten; obtener información de la zona en la que se encuentren en tiempo real, respecto a la calidad del aire como lo es la concentración de material particulado, gases contaminantes presentes y diferentes variables meteorológicas (temperatura, humedad y presión); validar con estos datos la calidad del aire en el lugar; y, cuando sea pertinente, alertar a las autoridades locales de manera efectiva.

---

## 1.4. Estructura del documento

En la presente documentación se presentará tanta información como sea posible que se considere relevante para responder a este reto. En este orden de ideas se hablará: primero, de la solución que se ha propuesto junto con las restricciones que hemos identificado, la arquitectura propuesta y el desarrollo teórico modular; después, de la configuración hecha durante la implementación, los resultados obtenidos y el análisis posterior; luego, de la autoevaluación del prototipo de pruebas; y, finalmente, de las conclusiones obtenidas, los retos presentados durante el desarrollo del proyecto, el trabajo futuro y las referencias que utilizamos.

---

# 2. Solución propuesta

> _**[Solución propuesta: restricciones de diseño identificadas (técnicas, económicas, regulatorias, de espacio, escalabilidad, temporales, etc.), arquitectura propuesta (i.e. diagrama de bloques (hardware y software)), desarrollo teórico modular: criterios de diseño establecidos, diagrama(s) de UML de la solución y de cada módulo software desarrollado, esquemático de hardware diseñados, estándares de diseño de ingeniería aplicadas.]**_

## 2.1. Restricciones de diseño

_**[TO DO: Determinar que gas y PM se va medir, ya que de estos depende la precisión de los sensores y los umbrales en los cuales realizar una alerta]**_

_**[Enlace sobre los umbrales para realizar alertas referentes a la calidad de aire definidas al nivel de Bogotá https://www.perplexity.ai/search/en-cuanto-tiempo-una-alerta-se-C64f0uksSpixJyZbG4eSkQ#0]**_


¿Qué necesita hacer el prototipo?
Debe ser capaz de monitorear la calidad del aire en puntos críticos de la región Sabana Centro y alertar a la comunidad y autoridades locales ante niveles de toxicidad peligrosos.

- Definir que son niveles de toxicidad peligrosos en base al material particulado, gases contaminantes y variables meteorológicas

![Umbrales de contaminación de materiales particulares y gases](https://github.com/user-attachments/assets/ac481136-2595-45cd-9b66-10d6e0518dc5)


¿Cuáles son la condiciones para su implementación?

Lugar: La altura del muestre debe ser de 3-10m (o incluso más alta); Debe haber una separación de 10m de edificios/arboles; sin barreras que alteren el flujo de aire evitando fuentes puntuales no representativas como chimeneas; en un suelo estable.

Tiempo: Debido a que su uso esta enfocado en las autoridades y población de comunidades locales el tiempo que deberá estar en funcionamiento antes de necesitar una recarga debe ser de por lo menos 27 horas en adición al tiempo que se necesita para levantar una alerta naranja.

¿Qué se plantea para lograrlo?

Un dispositivo IoT que utilice sensores para monitorear uno de los diferentes tipo de material particulado, un gas contaminante y variables meteorológicas (temperatura ambiente, humedad relativa y presión atmosférica) para medir la calidad del aire en tiempo real (una vez por hora, por temas de autonomía) buscando detectar niveles altos de toxicidad (nivel naranja o superior) y si este nivel se mantiene durante el tiempo mínimo (27 horas) para realizar una alerta valida in situ (por medio de un buzzer y un LCD 16x2 que muestre la información pertinente a la alerta).

¿Cómo lo puedo hacer?

Para la medición del material particulado se utilizara un sensor PMS5003, para el gas contaminante el MQ-135, para las variables meteorológicas el BMP280 y el DHT11. El encargado del procesamiento computacional será el microcontrolador esp32, el cual de forma periódica estará comprobando las lecturas de los sensores indicando por medio de un lcd el nivel de toxicidad actual, si alguna de los anteriores factores superó los umbrales de contaminación estipulados y durante cuanto tiempo se han mantenido por encima. Adicionalmente comprará que se cumplan las condiciones para alertar a las autoridades locales por medio de un buzzer y generando un pequeño resumen del por qué se ha activado la alarma.


      -* PMS5003 (Supply voltage 4.5V-5.5V) UART 0.8-2.7V
      -* BMP280 (Supply voltage 1.71V-3.6V) Digital Sensor I²C or SPI 0.66-2.64V
      -* MQ-135 (Supply voltage 5.0+-0.1V) Digital output 0-5V
      -* DHT11 (Supply voltage 3V-5.5V) Digital output 0-5V


 ### 2.1.1 Restricciones técnicas:
 * El sistema de integrar la medición de material particulado (PM2.5, PM10 o similar), gases contaminantes (NO2 o similar) y variables meteorológicas (temperatura, humedad y temperatura).
 * El dispositivo debe emplear un microcontrolador para el procesamiento computacional.
 * Las notificaciones realizadas tienen que realizar en el sitio donde se encuentre el dispositivo y deberá tener una alarma física.
 * El dispositivo debe mostrar en tiempo real los valores de las lecturas hechas por los sensores.
 * El dispositivo debe utilizar una batería recargable como fuente de alimentación y ofrecer una autonomía de por lo menos 1 mes antes de volver a cargarlo.

 * Interferencias térmicas, consumo de energía y precisión de los sensores.

 ### 2.1.2 Restricciones Económicas
 * El valor del prototipo no debe superar los 150.000 pesos colombianos.

 ### 2.1.3 Restricciones Temporales
 * El prototipo debe ser completamente funcional para el 2 de marzo.
 * El prototipo debe utilizar componentes que se encuentran en el mercado local o los tiempos de entrega sean menores a una semana.

 ### 2.1.4 Restricciones de Espacio 
 * El dispositivo debe tener un diseño que permita un fácil manejo e instalación
 * El dispositivo debe de proteger las fuentes, los sensores y los sistemas embebidos.
---

## 2.2. Arquitectura propuesta

 La arquitectura es dad de la siguiente maneras: el sistema embebido es aquel que recibirá toda la información y tomara decisiones, por lo que este es el sistema central de procesamiento. Por lo que se querrá hacer de la siguiente manera:
* 1. Capa de sensores. En esta capa los sensores el PMS5003 mide el material partícula del aire, el BM280 estará enfocado en la humedad y la temperatura, y el MQ-150 en la detección de X. Hará la toma de estos datos cada x cantidad de tiempo x veces para posteriormente enviarlos al microcontrolador.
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

   Se eligió BMP280 porque:

   1. Reduce la complejidad
   2. Entra en el rango económico propuesto.
   3. Detecta dos mediciones necesarias como lo son: temperatura y presión atmosférica.

   Se eligió el DHT11 porque:

   1. Coste reducido.
   2. Detecta la medición faltante: humedad

Se puede decir que se priorizo el equilibrio entre el costo total, precisión y la disponibilidad en el mercado para satisfacer, en términos de tiempo limite de entrega, el utiliza miento de todos los sensores y herramientas seleccionadas.

---
## 2.5. Diagramas Diagrama de Bloques de la Arquitectura:
![Diagrama de bloques drawio](https://github.com/user-attachments/assets/52b7b6b3-a4c8-4da3-852a-a3efcaa7d86e)
---


## 2.5. Diagramas UML de la solución
![UMLIoT drawio](https://github.com/user-attachments/assets/c179592f-c506-41e9-8fc7-bbbe7651a7e0)

---

## 2.6. Esquemáticos de hardware diseñados

---

## 2.7. Estándares de diseño de ingeniería aplicados

---

# 3. Configuración experimental, resultados y análisis

## 3.1 Validación en Simulación
Una paso importante para este desarrollo fue por medio de la simulación propuesta, esta hizo el primera paso para el manejo del montaje como la estructuración del código, donde aquí, se probaron escenarios como la subida de datos dado por los sensores simulados y potenciómetros, comportamiento esperado del buzzer, led y LCD. Dado esto, la simulación visual seria:

<img width="647" height="547" alt="Simulacion" src="https://github.com/user-attachments/assets/51b4285e-928a-494d-a10c-73e050a0c46d" />

Se probaron los escenarios en donde se subía la temperatura y humedad, subidas por medio de potenciómetro de PM y gas; dado estas tendencias a subir se empezó a verificar y calibrar las rangos, umbrales y análisis de variables para implementar los sistemas de alarmas por medio del led y buzzer. Al mismo tiempo se implemento el uso del LCD para mostrar los datos entregados y una alarma visual.

Dada las pruebas de esta simulación, y, aunque sensores reales no fueron encontrados en este simulador, los resultados y modelamiento del código utilizado generaron una base solida para las siguientes validaciones del proyecto presentado.

---

# 4. Autoevaluación del protocolo de pruebas

---

# 5. Conclusiones 

---

# 6. Retos presentados durante el desarrollo

## 6.1 Retos en la Simulación

Uno de los restos mas importantes fue la limitación del simulador, no todos los sensores reales estaban disponibles en la Wokwi, por lo que fue necesario:

- Simular las entradas como fue el sensor de gas y material particulado.
- Emulación de valores críticos.
- Ajustar parámetros.

## 6.2 Retos en la Codificación

...

## 6.3 Retos en el Montaje

...

---

# 7. Trabajo futuro

---

# 8. Anexos y referencias