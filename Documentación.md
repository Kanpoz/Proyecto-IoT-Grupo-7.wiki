# Diseño de un Sistema IoT para Monitoreo de Calidad del Aire y Generación de Alertas Tempranas

---

**Abstract - This project presents the design and development of a low-cost, IoT-based functional prototype for on-site air quality monitoring in the Sabana Centro region and Bogotá, D.C. The system was designed to measure environmental variables such as particulate matter, air pollutants, and meteorological variables, integrating these signals through fusion logic to generate early warnings. The prototype uses a microcontroller as the main embedded system, responsible for acquiring, processing, and analyzing data in real time. When hazardous toxicity levels are detected based on defined thresholds, the system triggers a physical alarm and a local visual notification, meeting the technical requirements of this challenge. During development, technical, economic, and experimental validation constraints were addressed, using simulation in Wokwi as a preliminary stage prior to the physical implementation. The results obtained demonstrate the viability of a scalable, low-cost IoT solution for environmental monitoring. The development, technical, economic, and experimental validation constraints were addressed, using simulation in Wokwi as a preliminary stage prior to the physical implementation. The results obtained demonstrate the viability of a scalable, low-cost IoT solution for environmental monitoring.**

**Keywords - Restricciones, IoT, Sensores y Umbrales.**

---

## I. Resumen general, motivación, justificación y estructura del documento

**Pregunta Guía:** ¿Cómo diseñar un sistema IoT que mida y analice en tiempo real la concentración de material particulado (PM 2.5 o PM  10 o similar), gases contaminantes (NO₂ o similar) y variables meteorológicas (temperatura, humedad y presión) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas in situ a las autoridades locales de manera efectiva, sin el uso de redes de comunicación? 

### A. Resumen

Este proyecto presenta el diseño y desarrollo de una prototipo funcional de bajo costo basado en IoT para el monitoria in situ de la calidad del aire en la región Sabana Centro y Bogotá D.C. El sistema fue diseñado para medir variables ambientales como material particulado, gases contaminantes y variables meteorológicas, integrando duchas señales mediante lógica de fusión para generar alertas tempranas.

El prototipo implementa un microcontrolador como sistema embebido principal, encargado de solicitar, procesar y analizar los datos en tiempo real. Cuando se detecten niveles de toxicidad peligrosos según umbrales definidos, el sistema activa un alarma física y notificación visual local, cumpliendo con las restricciones técnicas planteadas en este reto.

Durante el desarrollo se abordaron restricciones técnicas, económicas y de validación experimental, empleando simulación en Wokwi como etapa preliminar antes de la implementación física. Los resultados obtenidos demuestran la viabilidad de una solución IoT escalable y de bajo costo para la vigilancia ambiental.

### B. Motivación

Ante los estudios que demuestran el impacto que ha estado teniendo la calidad del aire en la salud de los habitantes en Colombia, en especial en la región de Sabana Centro-Bogotá se busca diseñar un dispositivo/sistema IoT que tenga un efecto positivo o contribuya a solucionar esta problemática presente en nuestra comunidad, haciendo uso de los conocimientos y saberes adquiridos referentes al internet de las cosas.

La necesidad de este proyecto de IoT surge de la crisis ambiental que enfrenta Colombia, un fenómeno que ha empezado a convertirse en una emergencia de salud pública. Según datos del Instituto Nacional de Salud (INS) reportados en 2025, la contaminación del aire es responsable de aproximadamente 18,000 muertes anuales en el país, lo que equivale al 8% del total de defunciones anuales. A pesar de los esfuerzos por reducir el impacto, centros urbanos densamente poblados como Bogotá, Medellín y Cali operan bajo niveles de material particulado que superan hasta en seis veces los límites de seguridad establecidos por la Organización Mundial de la Salud (OMS).

Más allá del material particulado común, la motivación de este desarrollo se fundamenta en la aparición de amenazas invisibles pero letales. Recientes investigaciones en la Sabana de Bogotá han detectado concentraciones de metales pesados como arsénico, cobalto y cromo hexavalente, los cuales superan los umbrales de riesgo para la población (Revista Cambio, 2025). Por esto, la implementación de un sistema IoT de monitoreo se vuelve necesario para visibilizar estos contaminantes en tiempo real permitiendo una respuesta inmediata y una toma de decisiones que mejore la vida de los ciudadanos frente a esta problemática que sigue creciendo constantemente.

### C. Justificación

Este proyecto se hace necesario ya que ante la necesidad de realizar alertas de forma temprana en situ a las autoridades locales de manera efectiva, los dispositivos IoT se hacen presentes para realizar esta tarea, ya que nos permiten; obtener información de la zona en la que se encuentren en tiempo real, respecto a la calidad del aire como lo es la concentración de material particulado, gases contaminantes presentes y diferentes variables meteorológicas (temperatura, humedad y presión); validar con estos datos la calidad del aire en el lugar; y, cuando sea pertinente, alertar a las autoridades locales de manera efectiva.

### D. Estructura del documento

En la presente documentación se presentará tanta información como sea posible que se considere relevante para responder a este reto. En este orden de ideas se hablará: primero, de la solución que se ha propuesto junto con las restricciones que hemos identificado, la arquitectura propuesta y el desarrollo teórico modular; después, de la configuración hecha durante la implementación, los resultados obtenidos y el análisis posterior; luego, de la autoevaluación del prototipo de pruebas; y, finalmente, de las conclusiones obtenidas, los retos presentados durante el desarrollo del proyecto, el trabajo futuro y las referencias que utilizamos.

---

## II. Solución propuesta

### A. Restricciones de diseño

**¿Qué necesita hacer el prototipo?**
Debe ser capaz de monitorear la calidad del aire en puntos críticos de la región Sabana Centro y alertar a la comunidad y autoridades locales ante niveles de toxicidad peligrosos.

**¿Cuáles son la condiciones para su implementación?**

* **Lugar**: La altura del muestre debe ser de 3-10m (o incluso más alta); Debe haber una separación de 10m de edificios/arboles; sin barreras que alteren el flujo de aire evitando fuentes puntuales no representativas como chimeneas; en un suelo estable.

* **Tiempo**: Debido a que su uso esta enfocado en las autoridades y población de comunidades locales el tiempo que deberá estar en funcionamiento antes de necesitar una recarga debe ser de por lo menos 27 horas en adición al tiempo que se necesita para levantar una alerta naranja.

**¿Qué se plantea para lograrlo?**

Un dispositivo IoT que utilice sensores para monitorear uno de los diferentes tipo de material particulado, un gas contaminante y variables meteorológicas (temperatura ambiente, humedad relativa y presión atmosférica) para medir la calidad del aire en tiempo real (una vez por hora, por temas de autonomía) buscando detectar niveles altos de toxicidad (nivel naranja o superior) y si este nivel se mantiene durante el tiempo mínimo (27 horas) para realizar una alerta valida in situ (por medio de un buzzer y un LCD 16x2 que muestre la información pertinente a la alerta).

**¿Cómo lo puedo hacer?**

Para la medición del material particulado se utilizara un sensor PMS5003, para el gas contaminante el MQ-135, para las variables meteorológicas el BMP280 y el DHT11. El encargado del procesamiento computacional será el microcontrolador esp32, el cual de forma periódica estará comprobando las lecturas de los sensores indicando por medio de un lcd el nivel de toxicidad actual, si alguna de los anteriores factores superó los umbrales de contaminación estipulados y durante cuanto tiempo se han mantenido por encima. Adicionalmente comprará que se cumplan las condiciones para alertar a las autoridades locales por medio de un buzzer y generando un pequeño resumen del por qué se ha activado la alarma.

#### 1) Restricciones técnicas:
* El sistema de integrar la medición de material particulado (PM2.5, PM10 o similar), gases contaminantes (NO2 o similar) y variables meteorológicas (temperatura, humedad y temperatura).
* El dispositivo debe emplear un microcontrolador para el procesamiento computacional.
* Las notificaciones realizadas tienen que realizar en el sitio donde se encuentre el dispositivo y deberá tener una alarma física.
* El dispositivo debe mostrar en tiempo real los valores de las lecturas hechas por los sensores.
* El dispositivo debe utilizar una batería recargable como fuente de alimentación y ofrecer una autonomía de por lo menos 1 mes antes de volver a cargarlo.

* Interferencias térmicas, consumo de energía y precisión de los sensores.

#### 2) Restricciones Económicas
* El valor del prototipo no debe superar los 150.000 pesos colombianos.

#### 3) Restricciones Temporales
* El prototipo debe ser completamente funcional para el 2 de marzo.
* El prototipo debe utilizar componentes que se encuentran en el mercado local o los tiempos de entrega sean menores a una semana.

#### 4) Restricciones de Espacio 
* El dispositivo debe tener un diseño que permita un fácil manejo e instalación
* El dispositivo debe de proteger las fuentes, los sensores y los sistemas embebidos.

---

### B. Umbrales de Contaminación

### 1) Marco Normativo de Referencia

Los umbrales de alerta implementados en el sistema se fundamentan en dos instrumentos normativos complementarios: uno de alcance nacional y otro de alcance distrital, que en conjunto definen los límites legales y operativos para la gestión de la calidad del aire en Bogotá.

La **Resolución 2254 de 2017** del Ministerio de Ambiente y Desarrollo Sostenible establece la norma nacional de calidad del aire, definiendo los niveles máximos permisibles de contaminantes criterio para todo el territorio colombiano. Esta resolución fija los valores de referencia para PM2.5, PM10, SO₂, NO₂, O₃ y CO, y constituye el piso legal mínimo que cualquier sistema de monitoreo debe considerar.

La **Resolución 02840 de 2023** de la Secretaría Distrital de Ambiente y la Secretaría Distrital de Salud de Bogotá adopta el **Índice Bogotano de Calidad del Aire y Riesgo en Salud (IBOCA)**, un indicador adimensional multipropósito que comunica de forma simultánea el riesgo ambiental, el estado de la calidad del aire y las afectaciones en salud para la población bogotana. A diferencia de la Resolución 2254, el IBOCA no solo define límites, sino que establece niveles de actuación y respuesta institucional ante eventos de contaminación, lo que lo convierte en la referencia operativa directa para el sistema de alerta desarrollado.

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

El sistema de monitoreo de calidad del aire se estructura en tres módulos funcionales claramente diferenciados: el **Módulo de Percepción**, el **Módulo de Computación** y el **Módulo de Actuadores**. Esta arquitectura se ilustra en la sección 2.5 (Diagrama de bloques). Cada módulo cumple un rol específico en el flujo de datos que va desde la captura de señales ambientales hasta la generación de alertas en tiempo real.

---

#### 1) Módulo de Percepción (Sensores)

Este módulo es la interfaz física entre el entorno y el sistema. Está compuesto por tres sensores que operan de forma simultánea y continua, cada uno especializado en una dimensión distinta de la calidad del aire:

El **PMS5003** es el encargado de medir la concentración de material particulado en el aire, entregando valores de PM2.5 y PM10 en µg/m³ mediante conteo láser de partículas en suspensión. Se comunica con el microcontrolador a través del protocolo **UART** (Universal Asynchronous Receiver-Transmitter), transmitiendo tramas de datos binarias a 9600 baudios cada vez que se le solicita una lectura.

El **BME280** es el sensor meteorológico del sistema. Mide temperatura (°C), humedad relativa (%) y presión barométrica (hPa). Su relevancia va más allá del reporte climático: sus lecturas son insumo directo para la corrección de errores del PMS5003, dado que la humedad alta provoca el efecto higroscópico que infla artificialmente las lecturas de material particulado. Se comunica mediante el protocolo **I2C** (Inter-Integrated Circuit) a la dirección `0x76`.

El **MQ-135** es un sensor electroquímico de gases que detecta la presencia de compuestos como NH₃, CO₂, benceno y otros gases tóxicos. A diferencia de los anteriores, su salida es una señal analógica de voltaje (0 a 3.3V), que es capturada a través del **conversor ADC** (Analog-to-Digital Converter) de 12 bits integrado en el ESP32 mediante el pin GPIO34.

---

#### 2) Módulo de Computación (ESP32)

El ESP32 es el núcleo del sistema. Recibe las señales de los tres sensores y las transforma en información accionable a través de cuatro capas de procesamiento internas:

__Lógica de sensores — Adquisición y Drivers (Interfaz de Hardware)__

Esta capa gestiona la comunicación física con cada sensor. Su función es coordinar los tres protocolos de comunicación de forma simultánea: **UART** para el PMS5003, **I2C** para el BME280 y **ADC** para el MQ-135. En cada ciclo de ejecución (cada 2 segundos), esta capa captura las señales crudas de todos los sensores y las pone a disposición de las capas superiores.

__Lógica de Procesamiento — Fusión y Compensación__

Los sensores de bajo costo presentan inestabilidad temporal: una lectura puntual puede estar contaminada por ruido eléctrico, vibraciones o condiciones transitorias del entorno. Para mitigar esto, esta capa implementa un **promedio móvil** (*Moving Average*) sobre una ventana de las últimas 10 lecturas, equivalente a 20 segundos de historial. El resultado es una señal suavizada que elimina picos espurios sin introducir retardo significativo en la detección de eventos reales. Además, esta capa sincroniza temporalmente las lecturas de los tres sensores, garantizando que los valores de PM, gases y clima correspondan al mismo intervalo de tiempo antes de ser procesados.

Esta es la capa de mayor complejidad del sistema. Su función es aplicar la **fusión multimodal de sensores**: utilizar las lecturas meteorológicas del BME280 para corregir los errores físicos del PMS5003. Concretamente, se aplica la ecuación de corrección de **Barkjohn et al. (2021)**, validada por la EPA de Estados Unidos, que incorpora humedad relativa y temperatura como variables compensadoras:


Esta corrección es especialmente relevante en Bogotá, donde la humedad relativa frecuentemente supera el 70%, condición en la que el efecto higroscópico puede inflar las lecturas de PM2.5 hasta en un 20% respecto al valor real.

__Lógica de decisión — Decisión y Salida Local (Control de Actuadores)__

Con los datos ya filtrados y corregidos, esta capa evalúa la lógica de alerta definida con base en la **Resolución 2254 de 2017** y el **IBOCA (Resolución 2840 de 2023)**:


El umbral de 35.5 µg/m³ para PM2.5 corresponde al inicio del nivel **Regular / Alerta Amarilla** del IBOCA, primer nivel con efectos documentados en salud para grupos vulnerables. Cuando se activa la alerta, esta capa controla los tiempos de la alarma física (ciclos de 2 segundos de señal + 3 segundos de datos, repetidos dos veces) y gestiona las dos vistas del LCD 16x2 (5 segundos para datos climáticos y 5 segundos para contaminantes), todo ello sin dependencia de redes externas o infraestructura de conectividad.

---

#### 3) Módulo de Actuadores

Este módulo materializa la respuesta del sistema ante las condiciones detectadas. Está compuesto por tres elementos de salida:

El **LCD 16x2** es la interfaz de visualización local. Recibe las instrucciones del ESP32 mediante el protocolo **I2C** y presenta de forma alternada dos vistas de información: datos climáticos (temperatura, humedad, presión) y datos de contaminantes (PM2.5 corregido, PM10 referencial y voltaje de gas). En estado de alerta, el LCD muestra el mensaje de advertencia y los valores que activaron la alarma.

El **LED** actúa como indicador visual de alerta. Es controlado mediante una señal digital desde el pin GPIO13 del ESP32. Permanece apagado en condiciones normales y se activa de forma intermitente durante los ciclos de alarma.

El **Buzzer** proporciona la alerta sonora. Opera en conjunto con el LED bajo la misma señal digital, emitiendo señal acústica durante los ciclos de alerta para garantizar la notificación incluso cuando el operador no tiene línea de visión directa con el LCD.

---

### D. Criterios de diseño establecidos

#### 1) Criterio Técnico

Se eligió el ESP32 porque:

1. Tiene mayor capacidad de procesamiento  
2. Soporta diferentes protocolos simultáneamente.  
3. A largo plazo se va a necesitar utilizar el modulo Wifi.  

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

### E. Diagramas

#### 1) Diagrama de Bloques de la Arquitectura:
![Diagrama de bloques drawio](https://github.com/user-attachments/assets/52b7b6b3-a4c8-4da3-852a-a3efcaa7d86e)

En este diagrama podemos observar los tres módulos explicados con anterioridad en la estructura el proyecto, en este caso, primero tenemos el modulo de percepción, es decir, tenemos los tres sensores los cuales nos van a proporcionar los datos de la medidas ambientales deseadas y necesitabas, esta luego serán enviada por medio de UART, I2C y ADC al modulo de computación.

En el modulo de computación se encuentra todo el proceso de análisis, procesamiento y conversión de los datos entregados para, luego de esto, ser mandados por medio de I2C al LCD donde va a ser este quien nos va a mostrar de manera visual las medidas temadas por medio de los sensores. Llegado cierto punto y teniendo en cuenta los umbrales, al pasar este umbral se activara el led y el buzzer los cuales reciben señales digitales de ESP32.

---

#### 2) Diagramas UML de la solución
![UMLIoT drawio](https://github.com/user-attachments/assets/c179592f-c506-41e9-8fc7-bbbe7651a7e0)

En este diagrama se explica la forma en la cual se hace el proceso de: obtención de datos, análisis y conversión de medidas, alerta, vuelta al estado normal, su inicio y apagado. Donde, al iniciar y conectar el dispositivo lo primero que se va verificar la conexión del ESP32 con los sensores, en caso de no hacerlo se enviare un error al LCD para verificación de conexión o de error determinado, una ver contactado, se va  a hacer será tomar diez (10) muestras para hacer una calibración de estas, luego inicia el hiper loop para verificar los umbrales, una vez este pase hara la alerta in situ. 

---

#### 3) Esquemáticos de hardware diseñados
![Esquematico](https://github.com/user-attachments/assets/472c76cc-60fb-4a9d-bab9-92deca192489)

En este ultimo, podemos ver la conexión de hardware utilizada, en este caso tenemos los sensores: MQ135, un DHT11, un PMS5006 y un BMP280 cada uno con su medida de material indicada anteriormente, de la misma forma se encuentra una cantidad de tres resistencias de 10 Homs y otras dos de 220 Homs para un total de 5 resistencias, como actuadores tenemos la luz led, el LCD y el buzzer esperando, mostrando e visualizando las acciones vistas, por ultimo pero no menos importante, tenemos el microcontrolador ESP32 que será el modulo de computación para las acciones y procesamiento de datos.

---

### F. Estándares de diseño de ingeniería aplicados

__Estándares Aplicados en el Sistema IoT de Monitoreo de Calidad del Aire:__

El sistema IoT desarrollado integra estándares internacionales, normativas nacionales y principios de ingeniería reconocidos que respaldan la confiabilidad de las mediciones, la validez del procesamiento de datos y la correcta generación de alertas ambientales. Estos marcos conceptuales constituyen la base técnica que define la inteligencia operativa del sistema.

---

#### 1) Estándares de Salud y Calidad del Aire (Umbrales de Alerta)

La lógica de alertas del sistema se fundamenta en estándares oficiales de calidad del aire utilizados por organismos ambientales internacionales y autoridades nacionales. Estos marcos permiten interpretar las mediciones obtenidas por los sensores bajo criterios reales de riesgo para la salud humana.

El sistema adopta el **Air Quality Index (AQI)** de la Agencia de Protección Ambiental de los Estados Unidos (EPA) como referencia principal para la evaluación del material particulado fino (PM2.5). En particular, se emplea el umbral de **35.5 µg/m³**, valor que marca la transición hacia la categoría *“No saludable para grupos sensibles”*. Este límite actúa como punto de activación de alertas preventivas dentro del sistema.

Adicionalmente, el diseño considera la **Resolución 2254 de 2017 de Colombia**, normativa nacional que establece los niveles máximos permisibles de contaminantes atmosféricos. Esta regulación resulta especialmente relevante para el contexto geográfico del proyecto (región Sabana Centro), definiendo límites como **100 µg/m³ para PM10 en un periodo de 24 horas** y **5,000 µg/m³ para monóxido de carbono (CO) en 8 horas**. Dichos valores se incorporan como referencia legal de cumplimiento ambiental.

Siguiendo la metodología establecida por la EPA, el índice general de calidad del aire se determina a partir del contaminante con mayor nivel de riesgo individual. Este principio se implementa en el sistema mediante lógica condicional, donde la superación del umbral en cualquiera de los contaminantes monitoreados activa la alerta global. De esta manera, el sistema prioriza siempre la condición ambiental más crítica.

---

#### 2) Estándares de Rendimiento de Sensores

La selección y operación de los sensores responde a criterios de instrumentación ambiental reconocidos, garantizando que el sistema, aunque de bajo costo, mantenga coherencia con metodologías utilizadas en monitoreo indicativo profesional.

El sensor de material particulado **PMS5003**, basado en tecnología de dispersión láser, sigue principios alineados con los estándares **MCERTS Performance Standards** para monitores indicativos ambientales. Este enfoque valida el uso del conteo óptico de partículas como método confiable para evaluaciones preliminares de calidad del aire.

Por otra parte, la ingeniería del sistema reconoce que los sensores ambientales pueden verse afectados por condiciones externas como temperatura y humedad relativa. En particular, sensores de gases como el MQ-135 y los sensores de partículas presentan variaciones debido al efecto higroscópico, fenómeno mediante el cual la humedad altera el tamaño aparente de las partículas suspendidas.

Para mitigar este comportamiento, el diseño incorpora sensores ambientales auxiliares (BME280 o DHT11), permitiendo compensar las mediciones y reducir errores sistemáticos. Esta práctica sigue recomendaciones ampliamente documentadas en la literatura científica sobre sensores ambientales de bajo costo.

---

#### 3) Estándares de Arquitectura y Comunicación IoT

El sistema adopta principios modernos de arquitectura IoT con el objetivo de asegurar modularidad, eficiencia operativa y facilidad de escalabilidad.

La solución se estructura bajo un modelo de **arquitectura modular de tres capas**, compuesto por la capa de percepción (sensores), la capa de computación (microcontrolador ESP32) y la capa de actuación (sistema de alertas). Esta separación funcional facilita el mantenimiento del sistema y permite futuras ampliaciones sin modificar la lógica central.

En cuanto a la comunicación interna, se emplean protocolos ampliamente estandarizados en sistemas embebidos. El sensor ambiental BME280 utiliza el protocolo **I2C (Inter-Integrated Circuit)**, el cual permite comunicación síncrona eficiente mediante un bus compartido. Por su parte, el sensor PMS5003 transmite datos mediante **UART (Universal Asynchronous Receiver-Transmitter)**, protocolo adecuado para el envío continuo de tramas seriales desde sensores especializados.

Además, el sistema implementa procesamiento **in situ** o *edge computing*, permitiendo que las decisiones críticas se ejecuten directamente en el microcontrolador sin dependencia de redes externas como Wi-Fi o Bluetooth. Esta característica garantiza la disponibilidad del sistema incluso en escenarios de conectividad limitada o fallas de red.

---

#### 4) Estándares de Ingeniería de Datos

Debido a la naturaleza fluctuante de las mediciones ambientales, el sistema incorpora técnicas de procesamiento de datos orientadas a mejorar la estabilidad y confiabilidad de las lecturas.

Las mediciones de material particulado presentan variaciones temporales significativas causadas por turbulencias del aire y ruido electrónico. Para reducir estos efectos, se implementa un **filtrado temporal mediante promedio móvil de 20 segundos**, técnica comúnmente utilizada en sistemas de adquisición de datos ambientales. Este procedimiento suaviza las fluctuaciones instantáneas y disminuye la probabilidad de generar falsas alarmas.

Asimismo, el procesamiento continuo en tiempo real permite evaluar constantemente las condiciones ambientales y reaccionar de forma inmediata ante niveles potencialmente peligrosos, alineándose con prácticas estándar en sistemas de monitoreo ambiental automatizado.

## III. Configuración experimental, resultados y análisis

### A. Validación en Simulación

Una paso importante para este desarrollo fue por medio de la simulación propuesta, esta hizo el primera paso para el manejo del montaje como la estructuración del código, donde aquí, se probaron escenarios como la subida de datos dado por los sensores simulados y potenciómetros, comportamiento esperado del buzzer, led y LCD. Dado esto, la simulación visual seria:

Se probaron los escenarios en donde se subía la temperatura y humedad, subidas por medio de potenciómetro de PM y gas; dado estas tendencias a subir se empezó a verificar y calibrar las rangos, umbrales y análisis de variables para implementar los sistemas de alarmas por medio del led y buzzer. Al mismo tiempo se implemento el uso del LCD para mostrar los datos entregados y una alarma visual.

Dada las pruebas de esta simulación, y, aunque sensores reales no fueron encontrados en este simulador, los resultados y modelamiento del código utilizado generaron una base solida para las siguientes validaciones del proyecto presentado.

---

## IV. Protocolo de Autoevaluación

Para el correcto funcionamiento del proyecto se debe de tener en cuenta la siguiente información:

* El dispositivo IoT ya viene totalmente conectado y con el código implementado para el funcionamiento de los sensores y actuadores; no debería de tocar o cambiar nada de su programación ni en la organización de los sensores allí proporcionados
* Debe de tener una conexión con cable tipo C para poder darle alimentación al dispositivo IoT, esta alimentación debe de ser preferiblemente de cinco volteos (5v), al no seguir esta recomendación puede dañar y/o quemar el dispositivo que alimenta y procesa todo.
* EL mismo dispositivo regula las cargas de alimentación tanto a los sensores como los actuadores, no se cambie las conexiones pues quede generar errores o incluso un falla total en el equipo
* Para verificar la conexión y funcionamiento del dispositivo mire la pantalla del LCD, este le mostrara un mensaje de cargando muestras (con un total de 10), una vez acabo este proceso le mostrara los datos ya analizados y finales.

Como autoevaluación sobre este protocolo y proceso del dispositivo, se logro demostrar que este no necesita intervención inmediata una vez conectado a la fuente de poder para el inicio del proceso del dispositivo, la personas no van a interactuar directamente con: la programación que encontrada, direccionamiento de sensores, manejo de cargas o acciones de actuadores. Una de las grandes desventajas se sitia en la conexión inicial del dispositivo, una conexión con una carga muy elevada pasando los 5 volteos o muy baja hará que el dispositivo quede inutilizable.

---

## V. Conclusiones 

1. El desarrollo del sistema demostró que es posible construir una solución de bajo costo que mida variables ambientales (material particulado, presencia de gases y condiciones meteorológicas) con el uso de sensores accesibles y un microcontrolador para el procesamiento en tiempo real.

2. La solución combina datos de sensores de material particulado, gas contaminante y variables meteorológicas, lo que permite una evaluación más robusta del estado ambienta.

3. El sistema cumple con la generación de alertas físicas e información visual in situ cuando se detectan niveles considerados peligrosos según los umbrales definidos, lo que constituye un avance relevante para la vigilancia ambiental.

---

## VI. Retos presentados durante el desarrollo

### A. Retos en la Simulación

Uno de los restos mas importantes fue la limitación del simulador, no todos los sensores reales estaban disponibles en la Wokwi, por lo que fue necesario:

- Simular las entradas como fue el sensor de gas y material particulado.
- Emulación de valores críticos.
- Ajustar parámetros.

### B. Retos en la Codificación

los retos sobre la realización y la ejecución del código fueron:

- hacer la correcta conexión del computador al microcontrolador ESP 32 (problema de lectura solucionado mediante el botón BOOT).
- lectura con el sensor PMS5003 (No leía bien el uart por tiempos muy largos de envió, se solucionó pidiéndole al sensor los datos mediante pms.requestRead()).

### C. Retos en el Montaje

los retos de la conexión fueron:

- entender cómo manejaba os voltajes del ESP 32 debido a que este usar 3.3V y veníamos usando microcontroladores de 5V (solución: investigar uso de todos los pines).
- interferencias mediante la conexión I2C (se solucionó mirando la documentación y poniendo las dos resistencias correspondientes).

---

## VII. Trabajo futuro

1. Integrar comunicación en tiempo real por medio de modulo Wifi para almacenar datos, visualizar tendencias y habilitar notificaciones remotas.

2. Integrar un sistema de consumo totalmente independiente, en este caso, por medio de baterías de litio.

3. Crear aplicaciones web que permitan visualizar los datos en tiempo real, recibir alertas personalizadas y consultar datos.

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

En esta sección están los enlaces a las conversaciones de Claud, Perplexity, Notebook lm y Chat GPT que usamos para el desarrollo del proyecto con sus explicaciones de cómo validamos la información:

1. https://notebooklm.google.com/notebook/d502ae1f-3fd4-4bff-8b78-2b1cd0175db4  
   * información sobre los sensores, los datos se comprobaron con los datasheets. 

2. https://www.perplexity.ai/search/en-cuanto-tiempo-una-alerta-se-C64f0uksSpixJyZbG4eSkQ  
   * investigación sobre los umbrales y fuentes asociadas a estos, se comprobó mediante documentos de IBOCA (Índice Bogotano de Calidad del Aire y Riesgo en Salud).

3. https://chatgpt.com/share/69a4f8e1-567c-8013-98e6-a9176aef6a70  
   * Primera investigación sobre que sensores usar, se comprobó su funcionalidad mediate sus respectivos datasheets.

4. https://claude.ai/chat/8508bf4f-13dc-4fe0-aa3b-f0853ee24cc9  
   * Con este chat se hizo todo lo relacionado al código, se pulió y se arreglaron algunos bugs, se hicieron versiones sin y con I2C, y sobre la información sobre las referencias 3 y 4 sobre el material particulado 2.5 y 10. se verificó todo consultado las librerías y leyendo los documentos de las referencias. 

---

## X. Rol, actividades y contribuciones de cada uno de los miembros del equipo

__Brayan Presiga:__

- Realización de las actas de reunión.
- Encargado de cablear la solución propuesta.
- Construcción de maqueta.
- Diagrama de esquemático.
- Documentación en general.
- Comprobación del prototipo mediante pruebas.
- Líder del equipo.

__Juan José Campos:__

- Investigación sobre sensores y costos del prototipo.
- Encargado de conseguir los materiales básicos del prototipo.
- Guion del video.
- Hacer simulación en wokwi.
- Diagrama UML.
- Documentación en general.

__Julián Aguirre:__

- Realización del Código.
- Edición del video.
- Investigación sobre los umbrales según resoluciones del gobierno.
- Investigación sobre el tratamiento de datos del PMS 5003.
- Diagrama de bloques.
- Documentación en general.