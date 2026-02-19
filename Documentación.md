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

__**[¿Cúal es el valor real de alertar a las autoridades locales?]**__

---

## 1.4. Estructura del documento

En la presente documentación se presentará tanta información como sea posible que se considere relevante para responder a este reto. En este orden de ideas se hablará: primero, de la solución que se ha propuesto junto con las restricciones que hemos identificado, la arquitectura propuesta y el desarrollo teórico modular; después, de la configuración hecha durante la implementación, los resultados obtenidos y el analisis posterior; luego, de la autoevaluación del prototipo de pruebas; y, finalmente, de las conclusiones obtenidas, los retos presentados durante el desarrollo del proyecto, el trabajo futuro y las referencias que utilizamos.

---

# 2. Solución propuesta

> _**[Solución propuesta: restricciones de diseño identificadas (técnicas, económicas, regulatorias, de espacio, escalabilidad, temporales, etc.), arquitectura propuesta (i.e. diagrama de bloques (hardware y software)), desarrollo teórico modular: criterios de diseño establecidos, diagrama(s) de UML de la solución y de cada módulo software desarrollado, esquemático de hardware diseñados, estándares de diseño de ingeniería aplicadas.]**_

## 2.1. Restricciones de diseño

_**[TO DO: Determinar que gas y PM se va medir, ya que de estos depende la precisión de los sensores y los umbrales en los cuales realizar una alerta]**_

_**[Enlace sobre los umbrales para realizar alertas referentes a la calidad de aire definidas al nivel de Bogota https://www.perplexity.ai/search/en-cuanto-tiempo-una-alerta-se-C64f0uksSpixJyZbG4eSkQ#0]**_

* El tiempo de actualización de los datos no debe superar los x minutos.
* Se debe poder guardar en memoria hasta un registro de las últimas 27 horas, el cual es el tiempo mínimo para activar una alarma naranja.
* Debe mantenerse funcionando x cantidad de tiempo antes de volver a cargarse.
* Debe funcionar bajo x condiciones metereológicas.
* El sensor de PM X debe tener una precisión mínima de +- x.x ug/m3
* El sensor de temperatura debe tener una precisión mínima de...
* El sensor de humedad
* El sensor de presión atmosferíca
* El sensor de gases 
* El costo total del prototipo no debe superar los X...
* El sistema debe funcionar correctamente en temperturas entre x y x.
* El sistema debe operar con niveles de humedad relativa entre 20% y 80%.


---

## 2.2. Arquitectura propuesta

---

## 2.3. Desarrollo teórico modular

---

### 2.4. Criterios de diseño establecidos

---

### 2.5. Diagramas UML de la solución

---

### 2.6. Esquemáticos de hardware diseñados

---

### 2.7. Estandares de diseño de ingenieria aplicados

---

# 3. Configuración experimental, resultados y análisis

---

# 4. Autoevaluación del prótocolo de pruebas

---

# 5. Conclusiones, retos presentados durante el desarrollo del proyecto, trabajo futuro y referencias

---

# 6. Anexos