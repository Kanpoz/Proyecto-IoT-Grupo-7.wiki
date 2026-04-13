# Diseño de un Sistema IoT para Monitoreo de Calidad del Aire y Generación de Alertas Tempranas

---

**Abstract - This project presents the design and implementation of a low-cost IoT system for real-time air quality monitoring in the Sabana Centro region (Cundinamarca). The proposed solution uses an ESP32 microcontroller to measure and analyze environmental variables, including particulate matter and pollutant gases. The system provides both on-site alerts through physical devices and a local web-based dashboard accessible via WLAN, enabling real-time data visualization and alert management. The development includes design, implementation, and experimental validation stages, ensuring system reliability. This solution aims to support community environmental monitoring and improve decision-making for public health protection.**

**Keywords - Accesos, Servidor embebido, información histórica, tiempo real y Manejo de Alarmas**

---
## I. Resumen general, motivación, justificación y estructura del documento

**Pregunta Guía:** ¿Cómo diseñar un sistema IoT que mida y analice en tiempo real la concentración de material particulado (PM 2.5 o PM  10 o similar), gases contaminantes (NO₂ o similar) y variables meteorológicas (temperatura, humedad y presión) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas "in situ" y en un "tablero de control" local a las autoridades locales de manera efectiva? 

---

### A. Resumen

El presente proyecto tiene como objetivo el diseño e implementación de un sistema IoT de bajo costo para el monitoreo en tiempo real de la calidad del aire en la región de Sabana Centro (Cundinamarca). Esta iniciativa surge como respuesta a la problemática de contaminación atmosférica en Colombia, la cual representa un riesgo significativo para la salud pública debido a la exposición a material particulado (PM2.5 y PM10) y gases contaminantes como NO₂ y O₃, asociados a enfermedades respiratorias y cardiovasculares.

La solución propuesta consiste en un prototipo funcional basado en un microcontrolador ESP32, capaz de adquirir, procesar y analizar variables ambientales críticas, incluyendo diferentes agentes contaminantes. El prototipo incorpora dos mecanismos de notificación: (1) una alerta “in situ” mediante dispositivos físicos (alarma y visualización en tiempo real), y (2) un tablero de control accesible desde dispositivos conectados a una red WLAN local, alojado en un servidor web embebido en el microcontrolador. Este tablero permite la visualización de datos actuales e históricos, así como la gestión de alertas por parte de las autoridades locales.

El desarrollo del proyecto abarca las etapas de diseño, implementación, validación y análisis de resultados, considerando restricciones técnicas, económicas y de conectividad. Asimismo, se evalúa el desempeño del sistema mediante pruebas experimentales, con el fin de garantizar su funcionalidad y confiabilidad. Así, en conclusión, este proyecto busca contribuir a la vigilancia ambiental comunitaria mediante una solución tecnológica accesible, escalable y orientada a la prevención, facilitando la toma de decisiones informadas para la protección de la salud pública.

---

### B. Motivación

Ante los estudios que demuestran el impacto que ha estado teniendo la calidad del aire en la salud de los habitantes en Colombia, en especial en la región de Sabana Centro-Bogotá se busca diseñar un dispositivo/sistema IoT que tenga un efecto positivo o contribuya a solucionar esta problemática presente en nuestra comunidad, haciendo uso de los conocimientos y saberes adquiridos referentes al internet de las cosas.

La necesidad de este proyecto de IoT surge de la crisis ambiental que enfrenta Colombia, un fenómeno que ha empezado a convertirse en una emergencia de salud pública, estas amenazas invisibles pero de todas formas letales hacen que en recientes investigaciones en la Sabana de Bogotá hallan detectado concentraciones de metales pesados como arsénico, cobalto y cromo hexavalente, los cuales superan los umbrales de riesgo para la población (Revista Cambio, 2025). 

Dado todo lo anterior la implementación de un sistema IoT de monitoreo se vuelve necesario para visibilizar estos contaminantes en tiempo real con un sistema de visualización en tiempo real e histórico, donde el acceso de información restringido ayudara a las autoridades competentes en la respuesta inmediata y una toma de decisiones que mejore la vida de los ciudadanos frente a esta problemática que sigue creciendo constantemente.

---

### C. Justificación

Este proyecto se hace necesario ya que ante la necesidad de realizar alertas de forma temprana en situ y una contextualización de los datos reales e históricos para la toma de decisión ayuda a las autoridades locales de manera efectiva, por lo tanto los dispositivos IoT se hacen presentes para realizar esta tarea, ya que nos permiten; obtener información de la zona en la que se encuentren en tiempo real, respecto a la calidad del aire como lo es la concentración de material particulado, gases contaminantes presentes y diferentes variables meteorológicas (temperatura, humedad y presión); validar con estos datos la calidad del aire en el lugar; mostrar de manera amigable información importante y acciones permitentes teniendo en cuenta la información presentada; y, cuando sea pertinente, alertar a las autoridades locales de manera efectiva.

---

### D. Estructura del documento

En la presente documentación se presentará tanta información como sea posible que se considere relevante para responder a este reto. En este orden de ideas se hablará: primero, de la solución que se ha propuesto junto con las restricciones que hemos identificado, la arquitectura propuesta y el desarrollo teórico modular; después, de la configuración hecha durante la implementación, los resultados obtenidos y el análisis posterior; luego, de la autoevaluación del prototipo; y, finalmente, de las conclusiones obtenidas, los retos presentados durante el desarrollo del proyecto, el trabajo futuro y las referencias que utilizamos.

---

## II. Solución propuesta

### A. Restricciones de diseño

**¿Cuáles son la condiciones para su implementación?**

 - Lugar: El servicio para la visualización de los datos debe de estar en tiempo real en el dispositivo.

 - Autorización: Los dispositivos que puedan ver los datos estar previamente seleccionados, es decir, no se puede tener directamente expuesto al publico para su visualización, deben de haber dispositivos preseleccionados o con credenciales que se lo permita.

 - Tiempo: Debido a que su uso esta enfocado en las autoridades y población de comunidades locales el tiempo que deberá estar en funcionamiento antes de necesitar una recarga debe ser de por lo menos 27 horas en adición al tiempo que se necesita para levantar una alerta naranja.


**¿Qué se plantea para lograrlo?**

Un dispositivo IoT que utilice sensores para monitorear uno de los diferentes tipo de material particulado, un gas contaminante y variables meteorológicas (temperatura ambiente, humedad relativa y presión atmosférica) para medir la calidad del aire en tiempo real (una vez por hora, por temas de autonomía) buscando detectar niveles altos de toxicidad (nivel naranja o superior) y si este nivel se mantiene durante el tiempo mínimo (27 horas) para realizar una alerta valida in situ (por medio de un buzzer y un LCD 16x2 que muestre la información pertinente a la alerta), al mismo tiempo, con el acceso autorizado de información en tiempo real (Con el uso de un Dashboard) e información histórica, donde, de la misma forma podrán manipular de manera pertinente diferentes medidas y acciones.

**¿Cómo lo puedo hacer?**

Para la medición del material particulado se utilizara un sensor PMS5003, para el gas contaminante el MQ-135, para las variables meteorológicas el BMP280 y el DHT11. El encargado del procesamiento computacional será el microcontrolador esp32, el cual de forma periódica estará comprobando las lecturas de los sensores indicando por medio de un lcd el nivel de toxicidad actual, si alguna de los anteriores factores superó los umbrales de contaminación estipulados y durante cuanto tiempo se han mantenido por encima. Adicionalmente se cumplirá las condiciones "in situ" para alertar a las autoridades locales por medio de un buzzer y generando un pequeño resumen del por qué se ha activado la alarma. De la misma manera, se implementara un "tablero de control" que permitirá realizar acciones y una visualización de los datos presentado "in situ" e históricamente.


#### 1) Restricciones técnicas:

 - No se puede utilizar RaperryPI.
 - La medición se debe de ejecutar desde una rutina de servicio de interrupción (ISR) o hilo diferente al principal de ejecución.
 - La "notificación de control" local se debe alojar en tiempo real al dispositivo IoT.
 - La conexión de la notificación de control es restringido a dispositivos autorizados y conectados a la WLAN.
 - No esta disponible el uso de MQTT.

#### 2) Restricciones Económicas

 - La compra de dispositivos, actualizaciones y procesos no puede superar los 170.000 pesos colombianos.

#### 3) Restricciones Temporales
* El prototipo debe ser completamente funcional para el 20 de abril.
* El prototipo debe utilizar componentes que se encuentran en el mercado local o los tiempos de entrega sean menores a una semana.

#### 4) Restricciones de Espacio 
* El dispositivo debe tener un diseño que permita un fácil manejo e instalación
* El dispositivo debe de proteger las fuentes, los sensores y los sistemas embebidos.

---

### B. Arquitectura del Sistema

### 1) Marco Normativo de Referencia

Los umbrales de alerta implementados en el sistema se fundamentan en dos instrumentos normativos complementarios: uno de alcance nacional y otro de alcance distrital, que en conjunto definen los límites legales y operativos para la gestión de la calidad del aire en Bogotá.

Utilizando la **Resolución 2254 de 2017** del Ministerio de Ambiente y Desarrollo Sostenible donde establece la norma nacional de calidad del aire, definiendo los niveles máximos permisibles de contaminantes criterio para todo el territorio colombiano. Una segunda resolución utilizada y vista para este marco es la **Resolución 02840 de 2023** de la Secretaría Distrital de Ambiente y la Secretaría Distrital de Salud de Bogotá donde adopta el **Índice Bogotano de Calidad del Aire y Riesgo en Salud (IBOCA)**, un indicador adimensional multipropósito que comunica de forma simultánea el riesgo ambiental, el estado de la calidad del aire y las afectaciones en salud para la población bogotana.

De esta forma se nos presenta una tabla cuantitativa de los riegos de la contaminación, de esta misma forma los datos cuantitativos; Esta tabla puede ser vista de manera mas especifica, con sus datos concisos, color de la alerta y demás rangos de material contaminantes en la primera Documentación realizada en esta wiki. Si quiere ver mas sobre esto vaya a el apartado o entre al link:

---

__Tabla 1. Atributos Cualitativos y Cuantitativos del IBOCA__

*Fuente: Resolución 02840 de 2023, Secretaría Distrital de Ambiente & Secretaría Distrital de Salud, Bogotá.*

| Color | Nivel de Riesgo | Nivel de Actuación | IBOCA | PM2.5 NowCast (µg/m³) | PM10 (12h) (µg/m³) | O₃ (8h) (µg/m³) | NO₂ (1h) (µg/m³) | SO₂ (1h) (µg/m³) | CO (8h) (µg/m³) |
|---|---|---|---|---|---|---|---|---|---|
| 🟢 Verde | Bajo | Prevención | 0 – 50 | 0 – 12,0 | 0 – 27,2 | 0 – 72 | 0 – 28,5 | 0 – 9,6 | 0 – 2.549 |
| 🟡 Amarillo | Moderado | Prevención | 51 – 100 | 12,1 – 35,4 | 27,3 – 63,8 | 73 – 107 | 28,6 – 84,1 | 9,7 – 38,5 | 2.550 – 5.022 |
| 🟠 Naranja | Regular | Alerta Fase 1 | 101 – 150 | 35,5 – 55,4 | 63,9 – 95,5 | 108 – 137 | 84,2 – 132,2 | 38,6 – 63,5 | 5.023 – 7.165 |
| 🔴 Rojo | Alto | Alerta Fase 2 | 151 – 200 | 55,5 – 151,2 | 95,6 – 246,7 | 138 – 281 | 132,3 – 361,9 | 63,6 – 182,7 | 7.166 – 17.384 |
| 🟣 Morado | Peligroso | Emergencia | 201 – 500 | 151,3 – 500,4 | 246,8 – 800,4 | 282 – 809 | 362,0 – 1.202,6 | 182,8 – 619,2 | 17.385 – 54.802 |

> **Nota:** Los valores de PM2.5 corresponden a la media móvil ponderada NowCast. Los valores de gases corresponden a medias móviles horarias según el período indicado para cada contaminante. Un IBOCA superior a 500 mantiene los atributos del nivel morado y se comunica exclusivamente en términos de concentración.

---

### 2) Umbrales Seleccionados para el Sistema

__PM2.5 — Umbral: 35,5 µg/m³:__

El sistema activa la alarma cuando el promedio móvil de PM2.5 supera los **35,5 µg/m³**, valor que corresponde exactamente al límite inferior del nivel **Naranja / Alerta Fase 1** del IBOCA. Este es el primer nivel en el que el índice establece una respuesta activa por parte de las autoridades, y donde la literatura documenta efectos en salud para grupos vulnerables como niños, adultos mayores y personas con enfermedades cardiovasculares o respiratorias.

Sin embargo, el valor de PM2.5 que llega al microcontrolador no se usa directamente: antes de compararlo con el umbral, se aplica la corrección de **Barkjohn et al. (2021)**, validada por la EPA de Estados Unidos. Esta ecuación compensa el **efecto higroscópico**, fenómeno por el cual las partículas absorben vapor de agua en condiciones de alta humedad y aparecen artificialmente más grandes ante el sensor láser del PMS5003, inflando la lectura hasta un 20% respecto al valor real. La ecuación integra simultáneamente la temperatura y la humedad relativa del BME280 para producir un valor corregido más cercano al que entregaría un instrumento de referencia


Esta fusión entre el sensor de partículas y el sensor meteorológico es lo que justifica la arquitectura multimodal del sistema: sin la corrección, el umbral de 35,5 µg/m³ podría activarse falsamente en días de alta humedad, o peor aún, subestimarse en días secos. La corrección garantiza que la comparación contra el umbral normativo sea técnicamente válida.

__Gas (MQ-135) — Umbral: 2,0 V:__

El sensor MQ-135 no entrega su salida en unidades de concentración (ppm), sino como una **señal de voltaje analógico** proporcional a la resistencia interna del elemento sensor, la cual varía en función de la presencia y concentración de gases como NH₃, CO₂, benceno, humo y otros compuestos orgánicos volátiles. El conversor ADC de 12 bits del ESP32 transforma esta señal al rango de 0 a 3,3 V.

En condiciones de aire limpio, la resistencia del sensor es alta y el voltaje de salida se mantiene bajo, típicamente entre 0,1 V y 0,8 V. A medida que aumenta la concentración de gases contaminantes, la resistencia disminuye y el voltaje sube. El umbral de **2,0 V** fue definido como el punto a partir del cual la señal indica una presencia significativa de gases potencialmente tóxicos en el ambiente, equivalente a una degradación notable de la calidad del aire que justifica una alerta preventiva.

Es importante aclarar que el MQ-135 no distingue entre tipos de gas ni entrega una concentración calibrada para un compuesto específico. Su uso en este sistema es como **indicador cualitativo de presencia de gases**, complementario al PM2.5 y no como variable de alerta principal.

---

__Por qué no se usa PM10 como variable de alerta:__

Aunque el PMS5003 reporta valores de PM10 en el mismo paquete de datos que PM2.5, la literatura científica reciente demuestra que estas lecturas no son suficientemente confiables para activar una alarma. **Kaur & Kelly (2023)** evaluaron el desempeño del PMS5003 en un entorno vial real y encontraron que el sensor presenta baja linealidad y un sesgo significativo para PM10, con un coeficiente de determinación R² = 0,630 comparado contra un instrumento de referencia. Esto significa que más del 37% de la variabilidad en las lecturas de PM10 no está siendo capturada correctamente por el sensor.

La causa raíz es física: el diseño óptico del PMS5003 no fuerza partículas individuales a través del punto focal del rayo láser de forma controlada. Para partículas finas como las de PM2.5, esto produce resultados aceptables, pero para partículas gruesas como las de PM10, la incertidumbre de medición crece de forma significativa. Como consecuencia, el sistema incluye PM10 únicamente como **dato informativo** en la pantalla LCD, sin asignarle ningún rol en la lógica de decisión de la alarma. Esta decisión está respaldada explícitamente por Kaur & Kelly (2023), quienes recomiendan que el uso del PMS5003 para PM10 se limite a fines educativos u orientativos.

---

### C. Arquitectura propuesta y desarrollo teórico modular


### 1) Arquitectura Servidor Embebido


---

### D. Criterios de diseño establecidos

#### 1) Criterio Técnico


---

### E. Diagramas

#### 1) Diagrama del Modulo de Software Desarrollado

---

#### 2) Diagramas UML de la solución

---

#### 3) Esquemáticos de hardware diseñados

---


### F. Estándares de diseño de ingeniería aplicados

__Estándares Aplicados en el Sistema IoT de Monitoreo de Calidad del Aire:__

El sistema IoT desarrollado integra estándares internacionales, normativas nacionales y principios de ingeniería reconocidos que respaldan la confiabilidad de las mediciones, la validez del procesamiento de datos y la correcta generación de alertas ambientales. Estos marcos conceptuales constituyen la base técnica que define la inteligencia operativa del sistema.

---

#### 1) Estándares de Arquitectura y Comunicación IoT


---

#### 2) Estándares de Ingeniería de Datos

Debido a la naturaleza fluctuante de las mediciones ambientales, el sistema incorpora técnicas de procesamiento de datos orientadas a mejorar la estabilidad y confiabilidad de las lecturas.

Las mediciones de material particulado presentan variaciones temporales significativas causadas por turbulencias del aire y ruido electrónico. Para reducir estos efectos, se implementa un **filtrado temporal mediante promedio móvil de 20 segundos**, técnica comúnmente utilizada en sistemas de adquisición de datos ambientales. Este procedimiento suaviza las fluctuaciones instantáneas y disminuye la probabilidad de generar falsas alarmas.

Asimismo, el procesamiento continuo en tiempo real permite evaluar constantemente las condiciones ambientales y reaccionar de forma inmediata ante niveles potencialmente peligrosos, alineándose con prácticas estándar en sistemas de monitoreo ambiental automatizado.

## III. Configuración experimental, resultados y análisis

### A. Validaciones

---

## IV. Autoevaluación del protocolo de pruebas



---

## V. Conclusiones 



---

## VI. Retos presentados durante el desarrollo


---

## VII. Trabajo futuro


---

## VIII. Anexos y referencias

> Referencias Bibliográficas y Marco Normativo

### A. Marco Normativo Nacional (Calidad del Aire)

- **Referencia:** Ministerio de Ambiente y Desarrollo Sostenible. (2017). *Resolución 2254 de 2017: Por la cual se adopta la norma de calidad del aire ambiente y se dictan otras disposiciones*. Bogotá, Colombia. https://www.alcaldiabogota.gov.co/sisjur/normas/Norma1.jsp?i=82634  
  - **Uso en el proyecto:** Define los niveles máximos permisibles de contaminantes criterio que el sistema monitorea para evaluar el cumplimiento legal.

---

### B. Marco Normativo Distrital (Gestión del Riesgo - IBOCA)

- **Referencia:** Secretaría Distrital de Ambiente & Secretaría Distrital de Salud. (2023). *Resolución 02840 de 2023: Por la cual se establece el Índice Bogotano de Calidad del Aire y Riesgo en Salud — IBOCA — para la gestión conjunta del riesgo en ambiente y salud en función del estado de la calidad del aire en el Distrito Capital*. Bogotá, Colombia. http://rmcab.ambientebogota.gov.co/Pagesfiles/Resoluci%c3%b3n%202840%20de%202023%20IBOCA.pdf  
  - **Uso en el proyecto:** Establece la metodología para comunicar el riesgo a la salud en tiempo real. Es la base para la modernización de los equipos de medición y la adopción de la metodología NowCast para advertir oportunamente a la población.

---

### C. Corrección y Calibración de PM2.5 (Barkjohn et al., 2021)

- **Referencia:** Barkjohn, K. K., Gantt, B., & Clements, A. L. (2021). Developing and applying an improved PM2.5 correction equation for PurpleAir sensors: out of the box and in the field. *Atmospheric Measurement Techniques, 14*(8), 4617–4637. https://doi.org/10.5194/amt-14-4617-2021  
  - **Justificación Técnica:** Esta es la fuente de los coeficientes aplicados en el código (`0.541`, `-0.0618`, `0.00534` y `3.634`). La ecuación permite que el sensor PMS5003 alcance una precisión comparable con instrumentos de referencia de la EPA, utilizando la temperatura y humedad del sensor meteorológico para compensar errores de lectura.

---

### D. Evaluación de Desempeño de PM10 (Kaur & Kelly, 2023)

- **Referencia:** Kaur, K., & Kelly, F. J. (2023). Performance evaluation of the PMS5003 sensor for PM2.5 and PM10 in a roadside environment. *Atmospheric Environment, 295*, 119527. https://doi.org/10.1016/j.atmosenv.2022.119527  
  - **Justificación Técnica:** Este estudio fundamenta por qué en la lógica de alerta el PM10 se mantiene como "solo informativo". El sensor PMS5003 muestra una baja linealidad (R² = 0.630) y un sesgo significativo al medir partículas de este tamaño en condiciones reales, por lo que su uso debe ser meramente orientativo y no determinante para activar la alarma.

---

### E. Referencias de Contexto y Motivación (Impacto en Salud y Ambiente)

- **Referencia:** Mazo González, D. (24 de junio de 2025). Crisis ambiental con consecuencias mortales: la contaminación del aire ya cobra miles de vidas en Colombia. Infobae. https://www.infobae.com/colombia/2025/06/25/crisis-ambiental-con-consecuencias-mortales-la-contaminacion-del-aire-ya-cobra-miles-de-vidas-en-colombia/  
  - **Justificación Técnica:** Proporciona la base estadística sobre la mortalidad anual en Colombia (18,000 decesos) y el impacto específico en enfermedades que justifican la urgencia de un sistema de monitoreo preventivo.

- **Referencia:** Cardozo, M. (27 de octubre de 2025). Detectan metales peligrosos en el aire de la sabana de Bogotá: cromo hexavalente, arsénico y cobalto superan los umbrales mínimos de riesgo carcinogénico. Cambio Colombia. https://cambiocolombia.com/medio-ambiente/articulo/2025/10/detectan-metales-peligrosos-en-el-aire-de-la-sabana-de-bogota-cromo-hexavalente-arsenico-y-cobalto-superan-los-umbrales-minimos-de-riesgo-carcinogenico/  
  - **Justificación Técnica:** Sustenta la necesidad técnica de monitorear no solo material particulado y otros agentes químicos de la actividad industrial en la Sabana de Bogotá.

- **Referencia:** Greenpeace Colombia. (12 de marzo de 2025). La calidad del aire en Colombia sigue siendo una amenaza para la salud pública. https://www.greenpeace.org/colombia/noticia/campanas/contaminacion/la-calidad-del-aire-en-colombia-sigue-siendo-una-amenaza-para-la-salud-publica/  
  - **Justificación Técnica:** Establece el marco comparativo frente a los estándares de la OMS, evidenciando que las ciudades colombianas superan hasta en seis veces los límites permitidos, lo que motiva la democratización de datos en tiempo real.

---

## IX. Apartado AI

En esta sección están los enlaces a las conversaciones de ... que usamos para el desarrollo del proyecto con sus explicaciones de cómo validamos la información:



---

## X. Rol, actividades y contribuciones de cada uno de los miembros del equipo

__Brayan Presiga:__

- Realización de las actas de reunión.


__Juan José Campos:__

- Encargado de conseguir los materiales básicos del prototipo.

__Julián Aguirre:__

- Actualización del Código.