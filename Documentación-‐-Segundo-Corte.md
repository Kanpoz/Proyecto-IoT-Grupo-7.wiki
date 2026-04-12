# Diseño de un Sistema IoT para Monitoreo de Calidad del Aire y Generación de Alertas Tempranas

---

## I. Resumen general, motivación, justificación y estructura del documento

**Pregunta Guía:** ¿Cómo diseñar un sistema IoT que mida y analice en tiempo real la concentración de material particulado (PM 2.5 o PM  10 o similar), gases contaminantes (NO₂ o similar) y variables meteorológicas (temperatura, humedad y presión) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas in situ a las autoridades locales de manera efectiva, sin el uso de redes de comunicación? 

---

### A. Resumen

Este proyecto presenta el diseño y desarrollo de una prototipo funcional de bajo costo basado en IoT para el monitoria in situ de la calidad del aire en la región Sabana Centro y Bogotá D.C. El sistema fue diseñado para medir variables ambientales como material particulado, gases contaminantes y variables meteorológicas, integrando duchas señales mediante lógica de fusión para generar alertas tempranas.

El prototipo implementa un microcontrolador como sistema embebido principal, encargado de solicitar, procesar y analizar los datos en tiempo real. Cuando se detecten niveles de toxicidad peligrosos según umbrales definidos, el sistema activa un alarma física y notificación visual local, cumpliendo con las restricciones técnicas planteadas en este reto.

Durante el desarrollo se abordaron restricciones técnicas, económicas y de validación experimental, empleando simulación en Wokwi como etapa preliminar antes de la implementación física. Los resultados obtenidos demuestran la viabilidad de una solución IoT escalable y de bajo costo para la vigilancia ambiental.

---

### B. Motivación

Ante los estudios que demuestran el impacto que ha estado teniendo la calidad del aire en la salud de los habitantes en Colombia, en especial en la región de Sabana Centro-Bogotá se busca diseñar un dispositivo/sistema IoT que tenga un efecto positivo o contribuya a solucionar esta problemática presente en nuestra comunidad, haciendo uso de los conocimientos y saberes adquiridos referentes al internet de las cosas.

La necesidad de este proyecto de IoT surge de la crisis ambiental que enfrenta Colombia, un fenómeno que ha empezado a convertirse en una emergencia de salud pública. Según datos del Instituto Nacional de Salud (INS) reportados en 2025, la contaminación del aire es responsable de aproximadamente 18,000 muertes anuales en el país, lo que equivale al 8% del total de defunciones anuales. A pesar de los esfuerzos por reducir el impacto, centros urbanos densamente poblados como Bogotá, Medellín y Cali operan bajo niveles de material particulado que superan hasta en seis veces los límites de seguridad establecidos por la Organización Mundial de la Salud (OMS).

Más allá del material particulado común, la motivación de este desarrollo se fundamenta en la aparición de amenazas invisibles pero letales. Recientes investigaciones en la Sabana de Bogotá han detectado concentraciones de metales pesados como arsénico, cobalto y cromo hexavalente, los cuales superan los umbrales de riesgo para la población (Revista Cambio, 2025). Por esto, la implementación de un sistema IoT de monitoreo se vuelve necesario para visibilizar estos contaminantes en tiempo real permitiendo una respuesta inmediata y una toma de decisiones que mejore la vida de los ciudadanos frente a esta problemática que sigue creciendo constantemente.

---

### C. Justificación

Este proyecto se hace necesario ya que ante la necesidad de realizar alertas de forma temprana en situ a las autoridades locales de manera efectiva, los dispositivos IoT se hacen presentes para realizar esta tarea, ya que nos permiten; obtener información de la zona en la que se encuentren en tiempo real, respecto a la calidad del aire como lo es la concentración de material particulado, gases contaminantes presentes y diferentes variables meteorológicas (temperatura, humedad y presión); validar con estos datos la calidad del aire en el lugar; y, cuando sea pertinente, alertar a las autoridades locales de manera efectiva.

---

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

---

#### 2) Diagramas UML de la solución
![UMLIoT drawio](https://github.com/user-attachments/assets/c179592f-c506-41e9-8fc7-bbbe7651a7e0)

---

#### 3) Esquemáticos de hardware diseñados
![Esquematico](https://github.com/user-attachments/assets/472c76cc-60fb-4a9d-bab9-92deca192489)

---

### F. Estándares de diseño de ingeniería aplicados

__Estándares Aplicados en el Sistema IoT de Monitoreo de Calidad del Aire:__



