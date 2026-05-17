# Diseño de un Sistema IoT para Monitoreo de Calidad del Aire y Generación de Alertas Tempranas
 
---
 
**Abstract - This project aims to design and implement a low-cost IoT system for real-time air quality monitoring in the Sabana Centro region (Cundinamarca), addressing the issue of air pollution, which represents a significant public health risk in Colombia. The problem is mainly associated with particulate matter (PM2.5 and PM10) and pollutant gases such as NO₂, which have been linked to respiratory and cardiovascular diseases.**

**The proposed solution consists of a functional distributed-architecture prototype composed of three layers. The perception and actuation layer is based on an ESP32 microcontroller that acquires environmental variables through PMS5003 (PM2.5/PM10), BMP280 (pressure and temperature), DHT11 (humidity), and MQ-135 (gas detection) sensors, while also generating on-site physical alerts using an LCD 16x2 display, LEDs, and a buzzer. The gateway layer is implemented on a Raspberry Pi, which operates as a local MQTT broker (Mosquitto), stores the collected data in an SQLite database, and retransmits the information to a cloud IoT platform through the same protocol. The visualization and control layer includes an embedded web server hosted on the ESP32 for local WLAN access and the Ubidots platform for global access from any location in Colombia, both restricted to authorized users only.**

**Additionally, the system integrates an Artificial Intelligence module through an API service (Gemini, ChatGPT, or similar), providing prediction and recommendation functions to support decision-making processes by local authorities. The project development includes the stages of design, implementation, validation, and analysis, considering technical, economic, temporal, and connectivity constraints in order to provide an accessible, scalable, and preventive solution for environmental risk management.**
 
**Keywords - Accesos, Servidor embebido, información histórica, tiempo real, Manejo de Alarmas, IoT, MQTT, ESP32, Raspberry PI, IA y Monitoreo en tiempo real.**
 
---
## I. Resumen general, motivación, justificación y estructura del documento
 
**Pregunta Guía:** ¿Cómo diseñar un sistema IoT que mida y analice en tiempo real la concentración de material particulado (PM 2.5 0 PM 10 o similar), gases contaminantes (NO₂ o similar) y variables meteorológicas (temperatura, humedad y presión) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales criticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas "in situ" y en un "tablero de control" local y global a las autoridades locales de manera efectiva?
 
---
 
### A. Resumen
 
El presente proyecto tiene como objetivo el diseño e implementación de un sistema IoT de bajo costo para el monitoreo en tiempo real de la calidad del aire en la región de Sabana Centro (Cundinamarca), como respuesta a la problemática de contaminación atmosférica que representa un riesgo significativo para la salud pública en Colombia, asociada a material particulado (PM2.5 y PM10) y gases contaminantes como NO₂, con vínculos documentados a enfermedades respiratorias y cardiovasculares.

La solución propuesta consiste en un prototipo funcional de arquitectura distribuida compuesta por tres capas. La capa de percepción y actuación está basada en un microcontrolador ESP32 que adquiere variables ambientales mediante los sensores PMS5003 (PM2.5/PM10), BMP280 (presión y temperatura), DHT11 (humedad) y MQ-135 (gases), se genera alertas físicas "in situ" mediante LCD 16x2, LED y buzzer. La capa de Gateway está implementada sobre una Raspberry Pi que actúa como broker MQTT local (Mosquitto), almacena los datos recibidos en una base de datos (SQLite) y los retransmite hacia la plataforma IoT en la nube mediante el mismo protocolo. La capa de visualización y control incluye un servidor web embebido en el ESP32 para acceso local en WLAN, y una plataforma (Ubidots) para acceso global desde cualquier punto de Colombia, ambos con acceso restringido a usuarios autorizados. Adicionalmente, el sistema integra un módulo de Inteligencia Artificial mediante la API de (Gemini/ChatGPT u Otro), que genera funciones de predicción y recomendación para apoyar la toma de decisiones de las autoridades locales.

El desarrollo abarca las etapas de diseño, implementación, validación y análisis, considerando restricciones técnicas, económicas, temporales y de conectividad, con el fin de ofrecer una solución accesible, escalable y orientada a la prevención de riesgos ambientales.
 
---
 
### B. Motivación
 
Ante los estudios que demuestran el impacto que ha estado teniendo la calidad del aire en la salud de los habitantes en Colombia, en especial en la región de Sabana Centro-Bogotá se busca diseñar un dispositivo/sistema IoT que tenga un efecto positivo o contribuya a solucionar esta problemática presente en nuestra comunidad, haciendo uso de los conocimientos y saberes adquiridos referentes al internet de las cosas.
 
La necesidad de este proyecto de IoT surge de la crisis ambiental que enfrenta Colombia, un fenómeno que ha empezado a convertirse en una emergencia de salud pública, estas amenazas invisibles pero de todas formas letales hacen que en recientes investigaciones en la Sabana de Bogotá hallan detectado concentraciones de metales pesados como arsénico, cobalto y cromo hexavalente, los cuales superan los umbrales de riesgo para la población [11]. 
 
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

 - Cobertura: El sistema debe operar tanto en red local (WLAN de la zona supervisada) como en acceso remoto desde cualquier punto de Colombia.
 - Lugar: El servicio para la visualización de los datos debe de estar en tiempo real en el dispositivo.
 - Autorización: El acceso al tablero de control, tanto local como global, debe estar restringido a usuarios autorizados mediante credenciales.
 - Latencia: La medición y transmisión de datos deben ejecutarse desde hilos o rutinas ISR independientes del hilo principal, garantizando que la red no afecte el ciclo de medición.
 - Tiempo: Debido a que su uso esta enfocado en las autoridades y población de comunidades locales el tiempo que deberá estar en funcionamiento antes de necesitar una recarga debe ser de por lo menos 27 horas en adición al tiempo que se necesita para levantar una alerta naranja.

**¿Qué se plantea para lograrlo?**
 
Un sistema distribuido en tres capas: (1) un dispositivo IoT basado en ESP32 que mide variables ambientales mediante sensores especializados, aplica lógica de fusión y genera alertas físicas in situ; (2) un Gateway IoT en Raspberry Pi que recibe los datos por MQTT, los almacena y los reenvía a la nube; y (3) un tablero de control accesible localmente a través del servidor web del ESP32 y globalmente, complementado con un módulo de IA para predicción y recomendación.
 
**¿Cómo lo puedo hacer?**
 
Para la medición de las variables ambientales se utilizara: PMS5003, MQ-135, BMP280 y DHT11, su procesamiento computacional será por medio de microcontrolador ESP32 con FreeRTOS en dos hilos sincronizados por Mutex, el cual de forma periódica estará comprobando las lecturas de los sensores. La comunicación entre ESP32 y RaspBerry PI usa MQTT, con Mosquito como broker. La alerta "in situ" serán por medio de un buzzer, LCD como visualización además de un LED. Además, se implementara un "tablero de control" que permitirá realizar acciones y una visualización de los datos presentado "in situ" e históricamente. Como ultimo, el modulo IA sera un servicio utilizado mediante el uso de API de (Gemini/ChatGPT/Claude). 
 
 
#### 1) Restricciones técnicas:
 
- Se emplea un ESP32 como microcontrolador embebido y una Raspberry Pi como Gateway IoT.
- La medición y transmisión deben ejecutarse desde rutinas ISR o hilos distintos al hilo principal.
- Los datos deben almacenarse en una base de datos local antes de su transmisión a la plataforma IoT.
- La comunicación entre ESP32 y Raspberry Pi, y entre este y la nube, debe usar el protocolo MQTT.
- El tablero de control local se aloja en el servidor web embebido del ESP32, accesible desde la WLAN de la zona.
- El tablero de control global debe ser accesible desde cualquier parte de Colombia.
- Ambos tableros deben tener acceso restringido a usuarios autorizados.
- El sistema debe integrarse con un módulo de IA para generar predicciones o recomendaciones.

#### 2) Restricciones Económicas
 
 - La compra de dispositivos, actualizaciones y procesos no puede superar los 200.000 pesos colombianos.

#### 3) Restricciones Temporales

* El prototipo debe ser completamente funcional para el 25 de mayo.
* El prototipo debe utilizar componentes que se encuentran en el mercado local o los tiempos de entrega sean menores a una semana.

#### 4) Restricciones de Espacio 
* La utilización del Raspberry PI será utilizado únicamente en el campus universitario en espacios establecido.
* El dispositivo debe tener un diseño que permita un fácil manejo e instalación.
* El dispositivo debe de proteger las fuentes, los sensores y los sistemas embebidos.

---
 
### B. Arquitectura del Sistema
 
### 1) Marco Normativo de Referencia
 
**Corte 1 — Normativa de calidad del aire (PM2.5 y gases criterio)**
 
Los umbrales de alerta implementados en el sistema se fundamentan en dos instrumentos normativos complementarios: uno de alcance nacional y otro de alcance distrital, que en conjunto definen los límites legales y operativos para la gestión de la calidad del aire en Bogotá.
 
La Resolución 2254 de 2017 [1] del Ministerio de Ambiente y Desarrollo Sostenible establece la norma nacional de calidad del aire, definiendo los niveles máximos permisibles de contaminantes criterio para todo el territorio colombiano. La Resolución 02840 de 2023 [2] de la Secretaría Distrital de Ambiente y la Secretaría Distrital de Salud de Bogotá adopta el Índice Bogotano de Calidad del Aire y Riesgo en Salud (IBOCA), un indicador adimensional multipropósito que comunica de forma simultánea el riesgo ambiental, el estado de la calidad del aire y las afectaciones en salud para la población bogotana.
 
De esta forma se nos presenta una tabla cuantitativa de los riegos de la contaminación, de esta misma forma los datos cuantitativos; Esta tabla puede ser vista de manera mas especifica, con sus datos concisos, color de la alerta y demás rangos de material contaminantes en la primera Documentación realizada en esta wiki. Si quiere ver mas sobre esto vaya a el apartado o entre al link: https://github.com/Kanpoz/Proyecto-IoT-Grupo-7/wiki/Documentación#1-marco-normativo-de-referencia
 
### Corte 2 — Normativa extendida para variables meteorológicas y gas (nuevo)
 
Para este corte se incorporaron al sistema tres variables adicionales con umbrales cuantitativos documentados: temperatura, humedad relativa y presión atmosférica. Dado que estas variables no constituyen contaminantes criterio en el sentido estricto del IBOCA ni de la Resolución 2254, sus rangos de referencia provienen de normativa técnica laboral internacional y de datos climatológicos locales, que se describen a continuación.
 
**Temperatura y Humedad Relativa — RD 486/1997 y NTP 501 (España)**
 
Los rangos de temperatura (17–27 °C) y humedad relativa (30–70 %) se basan en el Real Decreto 486/1997 [3] de España, que establece disposiciones mínimas de seguridad y salud en lugares de trabajo. Este decreto, analizado en detalle en la Nota Técnica de Prevención NTP 501 [3] del Instituto Nacional de Seguridad y Salud en el Trabajo (INSST), define en su Anexo III las condiciones ambientales aceptables para trabajo sedentario. Estos mismos estándares son referenciados por el Ministerio de Trabajo y Seguridad Social de Uruguay en su tabla de referencia de temperatura y humedad relativa [4], lo que confirma su uso como referencia técnica de aplicación latinoamericana.
 
Es importante aclarar que estas normas son de origen español y no tienen aplicación vinculante en Colombia. Se usan en este proyecto como referencia técnica internacional consolidada, en ausencia de una norma colombiana que fije umbrales numéricos equivalentes para ambientes exteriores de monitoreo.
 
**Presión Atmosférica — Datos climatológicos UNAL/IDEAM (Bogotá)**
 
El rango de presión (748–756 hPa) se deriva de los registros históricos de la Sabana de Bogotá documentados por la Oficina de Gestión Ambiental de la Universidad Nacional de Colombia (OGA-UNAL) [5], que reporta un promedio de 751,9 hPa en el campus Bogotá, con un rango histórico mensual entre 751,1 hPa (diciembre) y 752,1 hPa (agosto) según datos del IDEAM. Los límites 748–756 hPa añaden un margen de seguridad de aproximadamente ±3–4 hPa sobre ese rango, suficiente para detectar eventos atmosféricos extremos o fallos de calibración del BMP280, sin generar falsas alarmas por variaciones normales.
 
**Gas — NIOSH Pocket Guide to Chemical Hazards (CDC, EE.UU.)**
 
El umbral de 200 ppm para el gas detectado por el MQ-135 se basa en el NIOSH Pocket Guide to Chemical Hazards [6] del Centro para el Control y Prevención de Enfermedades (CDC) de los Estados Unidos, que establece para el n-Propanol (1-Propanol, CAS 71-23-8) un Límite de Exposición Recomendado (REL) de TWA: 200 ppm durante una jornada de 10 horas, con un STEL de 250 ppm y un valor IDLH de 800 ppm. El n-Propanol es el compuesto de referencia de la curva "Alcohol" del datasheet del MQ-135, lo que hace este umbral técnicamente coherente con la calibración del sensor.
 
---
 
### 2) Umbrales Seleccionados para el Sistema
 
**Corte 1 — PM2.5 y gas (voltaje)**
 
__PM2.5 — Umbral: 35,5 µg/m³:__
 
El sistema activa una alarma cuando el promedio móvil de PM2.5 supera los 35,5 µg/m³, umbral correspondiente al nivel Naranja o Alerta Fase 1 del IBOCA [2], que indica el inicio de acciones institucionales activas debido a riesgos documentados para la salud, especialmente en poblaciones vulnerables como niños, adultos mayores y personas con enfermedades respiratorias o cardiovasculares.
Antes de comparar este valor con el umbral, se aplica la corrección de Barkjohn et al. (2021) [7], validada por la EPA de EE.UU., que ajusta las mediciones del PMS5003 compensando el efecto higroscópico: en condiciones de humedad alta, las partículas absorben vapor de agua y el sensor sobreestima la concentración hasta en un 20%. Para ello se incorporan datos de temperatura y humedad del BME280/DHT11:
 
`PM2.5_corr = 0,541 × PM2.5_raw − 0,0618 × HR + 0,00534 × T + 3,634`
 
__Gas (MQ-135) — Umbral: 2,0 V:__
 
En la primera entrega, el sensor MQ-135 operaba como indicador cualitativo de presencia de gases a través de su señal analógica de voltaje (0–3,3 V). En aire limpio el voltaje típico es entre 0,1 V y 0,8 V; un valor superior a 2,0 V indicaba presencia significativa de gases potencialmente tóxicos. Dado que el MQ-135 no distingue tipos de gas ni entrega concentración calibrada, su función era complementar la medición de PM2.5 como indicador de degradación del aire.
 
**PM10 — Solo informativo**
 
Aunque el PMS5003 reporta PM10, no se usa como variable de alerta. Kaur & Kelly (2023) [8] evaluaron el desempeño del sensor en entorno vial real y encontraron baja linealidad y sesgo significativo (R² = 0,630) frente a instrumentos de referencia. Esto se debe al diseño óptico del sensor, que no controla adecuadamente el paso de partículas gruesas por el rayo láser. Por ello, PM10 se reporta únicamente como dato informativo en la pantalla LCD y en el tablero de control web.
 
**Corte 2 — Umbrales extendidos y gas en ppm (nuevo)**
 
En esta entrega se incorporaron tres nuevas variables a la lógica de alerta y se actualizó la medición del gas de voltaje a concentración real en ppm. La tabla a continuación resume todos los umbrales activos del sistema:
 
Variable | Umbral | Fuente
-- | -- | --
PM2.5 corregido | $> 35,5$ µg/m³ | IBOCA — Res. 02840/2023 [2]
Gas (n-Propanol) | $> 200$ ppm | NIOSH REL TWA — CDC [6]
Temperatura | $< 17$ °C o $> 27$ °C | RD 486/1997 / NTP 501 [3]
Humedad relativa | $< 30$ % o $> 70$ % | RD 486/1997 / NTP 501 [3]
Presión atmosférica | $< 748$ hPa o $> 756$ hPa | OGA-UNAL / IDEAM [5]
PM10 | Solo informativo | Kaur & Kelly (2023) [8]
 
**Gas (MQ-135) — Corte 2: umbral en ppm de n-Propanol (200 ppm)**
 
La principal mejora respecto al corte 1 es la conversión de la señal analógica del MQ-135 a una concentración real en ppm de n-Propanol (CAS 71-23-8), usando la curva de sensibilidad del datasheet mediante regresión potencial [9]:
 
`Rs  = RL × (Vcc − Vout) / Vout
ppm = 102,2 × (Rs_corr / Ro)^(−2,473)`
 
Donde Rs_corr es la resistencia corregida por temperatura y humedad según Akhtar et al. (2018) [10], y Ro es la resistencia en aire limpio obtenida por calibración. El umbral de 200 ppm corresponde al NIOSH REL TWA para n-Propanol [6]: el límite de exposición recomendado para una jornada de 10 horas, a partir del cual se documentan efectos sobre el sistema respiratorio, ocular y nervioso central.
 
**Temperatura — Umbral: 17–27 °C**
 
Basado en el RD 486/1997 [3], Anexo III, que establece que la temperatura en locales de trabajo sedentario debe estar entre 17 °C y 27 °C. Este rango es coherente con las condiciones habituales de la Sabana de Bogotá (7–19 °C promedio), donde temperaturas por encima de 25–27 °C son inusuales y pueden correlacionarse con condiciones de inversión térmica que agravan la dispersión de contaminantes. Se usa como referencia técnica internacional dado que no existe norma colombiana equivalente con valores numéricos específicos para ambientes exteriores de monitoreo.
 
**Humedad Relativa — Umbral: 30–70 %**
 
También derivado del RD 486/1997 [3] vía NTP 501. Por debajo del 30 %, el aire seco favorece la acumulación de cargas electrostáticas que pueden dañar los componentes del sistema (riesgo ESD) y resecar las mucosas. Por encima del 70 %, se potencia el efecto higroscópico del PMS5003 (error de hasta 20 % en PM2.5 sin corrección), aumenta el riesgo de corrosión en la electrónica y favorece el crecimiento de moho en el entorno.
 
Presión Atmosférica — Umbral: 748–756 hPa
 
La Sabana de Bogotá registra una presión promedio de 751,9 hPa con variación anual entre 751,1 hPa (diciembre) y 752,1 hPa (agosto), según datos de la OGA-UNAL [5]. El rango 748–756 hPa añade un margen de ±3 a ±4 hPa sobre ese rango histórico. Valores fuera de este intervalo en periodos cortos sugieren eventos atmosféricos extremos (tormentas, frentes fríos) o fallos de calibración del BMP280, en cuyo caso el dato de presión podría contaminar el cálculo de otras variables contextuales.
 
---
 
### C. Arquitectura propuesta y desarrollo teórico modular
 
 
El sistema de monitoreo de calidad del aire se estructura en cuatro módulos funcionales
claramente diferenciados: el **Módulo de Percepción**, el **Módulo de Computación**,
el **Módulo de Actuadores** y el **Módulo de Dispositivos Finales**. Esta arquitectura
concurrente se ilustra en el diagrama de bloques detallado (Sección 2.5). Cada módulo
cumple un rol específico en un flujo de datos diseñado para operar en tiempo real
mediante multitarea, yendo desde la captura de señales ambientales hasta la
visualización en un tablero de control web local.
 
---
 
### 1. Módulo de Percepción (Sensores)
 
Este módulo es la interfaz física entre el entorno y el sistema. Está compuesto por
cuatro sensores que operan de forma simultánea y continua, cada uno especializado en
una dimensión distinta de la calidad del aire y la meteorología:
 
- **PMS5003 (Material Particulado):** Encargado de medir la concentración de PM2.5 y
  PM10 en µg/m³ mediante conteo láser de partículas. Se comunica con el
  microcontrolador a través del protocolo **UART** (*Universal Asynchronous
  Receiver-Transmitter*) a 9600 baudios.
- **BME280 (Presión y Temperatura):** Sensor meteorológico de alta precisión que mide
  temperatura (°C) y presión barométrica (hPa). Se comunica mediante el protocolo
  **I2C** (*Inter-Integrated Circuit*). Sus lecturas son fundamentales para el cálculo
  de la corrección Barkjohn.
- **DHT11 y MQ-135 (Humedad y Gases):** Estos sensores entregan señales al sistema a
  través de interfaces analógicas y digitales dedicadas (ADC y Digital), capturadas por
  los pines GPIO del microcontrolador. El DHT11 provee la humedad relativa (%), dato
  crítico para corregir el efecto higroscópico en el PMS5003. El MQ-135 detecta gases
  tóxicos (NH₃, Alcohol, CO₂).
---
 
### 2. Módulo de Computación (ESP32 y Arquitectura de Hilos)
 
El núcleo del sistema es el microcontrolador **ESP32**, el cual gestiona la complejidad
de los sensores, algoritmos y conectividad mediante un sistema operativo en tiempo real
(**FreeRTOS**). Para garantizar que las tareas críticas de medición no se vean
interrumpidas por la latencia de la red Wi-Fi o las peticiones web, la lógica interna
se divide en dos hilos de ejecución concurrentes y asíncronos:
 
#### A. Hilo 1 — Medición y Control Local
 
Este hilo opera de forma cíclica (cada 2 segundos) y tiene la **prioridad más alta**,
ya que gestiona directamente el hardware y la seguridad local. Ejecuta tres capas
lógicas secuenciales:
 
**Lógica de Sensores — Adquisición y Drivers**
 
Gestiona la comunicación física con cada sensor, coordinando los protocolos UART, I2C
y ADC. Captura las señales crudas en cada ciclo de ejecución.
 
**Lógica de Procesamiento — Fusión y Compensación**
 
Aplica técnicas de fusión de datos multimodal. Utiliza las lecturas del DHT11 y BMP280
para corregir los errores físicos del PMS5003 mediante la ecuación de Barkjohn et al.
(2021), validada por la EPA. Además, implementa un **promedio móvil** sobre las últimas
10 lecturas para suavizar el ruido de los sensores.
 
**Lógica de Decisión — Decisión y Salida Local**
 
Evalúa los datos corregidos frente a los umbrales definidos (por ejemplo, 35,5 µg/m³
para PM2.5 según el IBOCA). Si se supera un umbral, este hilo toma control directo e
inmediato del **Módulo de Actuadores** (LCD, LED, Buzzer) para generar la alerta
física, sin depender de la red.
 
#### B. Hilo 2 — Comunicación y Servidor Web
 
Este hilo opera de forma **asíncrona** al hilo de medición y gestiona toda la
interacción con la red Wi-Fi. Ejecuta la **Lógica de Comunicación**, que incluye
mantener la conexión a la WLAN y correr un servidor web embebido. Su función principal
es atender las peticiones HTTP entrantes y servir el tablero de control (*Dashboard*)
web con los datos actualizados a los dispositivos finales conectados.
 
#### C. Sincronización de Hilos mediante Mutex
 
Debido a que el Hilo 1 genera datos actualizados y el Hilo 2 necesita leer esos mismos
datos para mostrarlos en la web, existe un riesgo de **condición de carrera** (*race
condition*): leer un dato mientras está siendo escrito puede resultar en valores
corruptos.
 
Para solucionar esto, el sistema implementa un mecanismo de sincronización basado en un
**Mutex** (*Mutual Exclusion object*). El flujo es el siguiente:
 
1. Cuando el Hilo 1 termina de procesar los datos, **toma** el Mutex, escribe los
   nuevos valores en las variables compartidas y **suelta** el Mutex de inmediato.
2. Cuando el Hilo 2 necesita responder a una petición web, espera a que el Mutex esté
   libre, lo **toma** para leer los datos de forma segura y lo **suelta**
   inmediatamente.
Este patrón de *snapshot* garantiza la integridad de la información en todo momento,
sin que ninguno de los dos hilos bloquee al otro durante más de microsegundos.
 
---
 
### 3. Módulo de Actuadores
 
Este módulo materializa la respuesta física inmediata del sistema en el lugar de la
medición. Está compuesto por tres elementos de salida controlados directamente por la
**Lógica de Decisión del Hilo 1**:
 
- **LCD 16x2:** Interfaz de visualización local conectada vía I2C. Presenta vistas
  alternadas de datos climáticos y contaminantes. En estado de alerta, muestra el
  mensaje de advertencia y los valores que la activaron.
- **LED y Buzzer:** Actuadores de alerta visual y sonora, controlados mediante señales
  digitales (pines GPIO). Se activan de forma intermitente durante los ciclos de alarma
  para garantizar la notificación incluso cuando el operador no tiene línea de visión
  directa con el LCD.
---
 
### 4. Módulo de Dispositivos Finales (Visualización Remota en LAN)
 
Este módulo representa la interfaz de usuario extendida y permite el monitoreo remoto
dentro del área de cobertura de la red local.
 
- **Conectividad Wi-Fi:** El ESP32 utiliza su pila Wi-Fi integrada para actuar como
  estación (**STA**) conectada a la WLAN de la zona. Esto le asigna una dirección IP
  dentro de la red local y habilita la comunicación TCP/IP con los demás dispositivos
  conectados.
- **Teléfonos y Computadores — Dashboard Web:** Cualquier dispositivo final
  (smartphone, tablet, laptop) conectado a la misma red local (LAN) que el ESP32 puede
  acceder al sistema. Al ingresar la dirección IP del ESP32 en un navegador web, el
  **Hilo 2** sirve una página HTML dinámica que funciona como tablero de control. Este
  tablero muestra en tiempo real los datos procesados, el estado de la alarma y los
  indicadores de calidad del aire, permitiendo a las autoridades monitorear la situación
  sin necesidad de estar físicamente frente al dispositivo de medición.
---
 
### 1) Arquitectura del Servidor Web Embebido
 
El servidor web embebido constituye el núcleo de la interfaz de usuario remota del sistema. A diferencia de las arquitecturas web convencionales —donde el servidor y el cliente son máquinas separadas con recursos ilimitados— este servidor opera íntegramente dentro del microcontrolador ESP32, compartiendo sus 520 KB de SRAM y su procesador de doble núcleo con las tareas de medición de sensores, control de actuadores y conectividad Wi-Fi. Esta restricción de recursos define las decisiones de diseño más importantes del módulo.
 
#### Modelo de operación: servidor asíncrono no bloqueante
 
La librería seleccionada para implementar el servidor es **ESPAsyncWebServer** junto con **AsyncTCP** como capa de transporte TCP. Este par de librerías implementa un modelo de E/S orientado a eventos, en contraposición al modelo síncrono de `WebServer.h` estándar de Arduino. La diferencia es fundamental para este sistema:
 
En un servidor **síncrono**, el hilo de ejecución queda bloqueado esperando a que cada request se complete antes de atender el siguiente. Dado que el ESP32 también debe leer sensores cada 2 segundos y controlar actuadores físicos, un bloqueo de red prolongaría los ciclos de medición, comprometiendo la respuesta de la alarma in situ.
 
En el modelo **asíncrono** de ESPAsyncWebServer, las conexiones entrantes son gestionadas por la tarea interna `async_tcp`, anclada al núcleo 1 de la CPU. Esta tarea opera completamente mediante callbacks: cuando llega un request HTTP, se invoca el handler correspondiente y retorna de inmediato, sin esperar a que la respuesta se transmita. La transmisión de datos ocurre en segundo plano, gestionada por la pila TCP/IP de lwIP. Esto permite que el ESP32 atienda múltiples clientes simultáneos —por ejemplo, dos navegadores conectados al mismo tiempo— sin degradar ni la respuesta de red ni el ciclo de medición.
 
#### Requerimientos funcionales del servidor
 
A partir del enunciado del reto y de las restricciones de diseño identificadas, se definieron los siguientes requerimientos mínimos para el módulo del servidor web:
 
| # | Requerimiento |
|---|---|
| R1 | Servir un tablero de control (*dashboard*) accesible desde un navegador web en PC o celular |
| R2 | Mostrar el valor actual de todas las variables ambientales monitoreadas |
| R3 | Mostrar un histórico reciente de las variables físicas de interés |
| R4 | Emitir notificaciones visuales ante cualquier eventualidad o alerta activa |
| R5 | Permitir desactivar la alarma física desde el tablero |
| R6 | Restringir el acceso al tablero exclusivamente a dispositivos autorizados |
| R7 | Operar dentro de la WLAN ofrecida por la alcaldía (modo estación Wi-Fi) |
| R8 | No utilizar MQTT ni servicios externos de mensajería |
 
#### Endpoints del servidor y su correspondencia con los requerimientos
 
El servidor define siete rutas HTTP, cada una con un propósito específico y trazable a los requerimientos anteriores:
 
| Método | Ruta | Handler | Requerimiento |
|--------|------|---------|---------------|
| `GET` | `/` | `handleDashboard` | R1, R2, R4 — Sirve el dashboard HTML o redirige al login |
| `GET` | `/login` | `handleLoginPage` | R6 — Formulario de autenticación |
| `POST` | `/login` | `handleLoginPost` | R6 — Validación de credenciales y creación de sesión |
| `GET` | `/data` | `handleData` | R2 — JSON con la lectura más reciente (polling cada 2 s) |
| `GET` | `/history` | `handleHistory` | R3 — JSON con las últimas 50 lecturas históricas |
| `POST` | `/alarm/off` | `handleAlarmOff` | R5 — Silencia la alarma física sin reactivación automática |
| `POST` | `/alarm/enable` | `handleAlarmEnable` | R5 — Re-habilita la vigilancia de alarma |
 
#### Actualización de datos en tiempo real: polling HTTP
 
Para satisfacer el requerimiento R2 de visualización en tiempo real, el dashboard implementa una estrategia de **polling periódico**: el JavaScript del navegador ejecuta `fetch('/data')` cada 2 segundos mediante `setInterval`, parsea el JSON de respuesta y actualiza el DOM de la página sin recarga. El intervalo de 2 segundos se alinea deliberadamente con el ciclo de medición de `measurementTask`, de modo que cada poll coincide con una nueva lectura disponible.
 
Este enfoque fue seleccionado sobre la alternativa de **Server-Sent Events (SSE)**, que inicialmente fue implementada pero descartada tras análisis de estabilidad. El problema con SSE en este contexto es que `AsyncEventSource::send()` itera sobre la lista interna de clientes conectados y escribe en cada socket, mientras que la tarea `async_tcp` modifica simultáneamente esa misma lista al gestionar nuevas conexiones o desconexiones. Esta condición de carrera no está protegida por un mutex en la librería, lo que producía corrupción de heap y activaba el Task Watchdog Timer (WDT), reiniciando el sistema. El polling HTTP, al ser stateless por naturaleza, elimina completamente este problema: cada request es una transacción independiente y cerrada, sin estado compartido entre la tarea de medición y la capa TCP.
 
#### Almacenamiento del HTML: PROGMEM
 
Las páginas HTML del login y el dashboard se almacenan como literales de cadena en la sección **PROGMEM** (memoria Flash) del ESP32, declaradas con el calificador `const char HTML[] PROGMEM`. Esta decisión responde a una restricción de recursos crítica: el ESP32 dispone de 4 MB de Flash pero solo ~300 KB de SRAM libre para el usuario. Un HTML de dashboard con gráficas (Chart.js), estilos y lógica JavaScript ocupa aproximadamente 8 KB; almacenarlo en RAM estática consumiría casi el 3% de la memoria disponible, que en un sistema con múltiples tareas activas es significativo. La transmisión desde PROGMEM se realiza con `request->send_P()`, que lee directamente desde Flash sin copiar al heap, evitando la fragmentación de memoria dinámica.
 
#### Sistema de autenticación: formulario HTML con tokens de sesión
 
El acceso al tablero se protege mediante un sistema de autenticación propio, diseñado para operar sobre HTTP sin requerir TLS. Esta decisión está justificada por la inviabilidad técnica de HTTPS en este contexto: la pila TLS (mbedTLS) requiere aproximadamente 50 KB de RAM adicional para buffers de handshake y certificados, un consumo incompatible con el presupuesto de memoria del sistema. Se documentan las siguientes decisiones de diseño de seguridad:
 
**Generación de tokens con TRNG hardware.** Al autenticarse correctamente, el servidor genera un token de sesión de 16 caracteres hexadecimales mediante `esp_random()`, que accede al True Random Number Generator (TRNG) hardware del ESP32. Este generador obtiene entropía del ruido térmico del circuito analógico interno cuando el radio Wi-Fi está activo, produciendo valores genuinamente impredecibles a diferencia de los PRNG determinísticos de software.
 
**Comparación en tiempo constante.** La verificación de contraseñas utiliza `safeCompare()`, una función que compara los strings sin cortocircuito: aunque detecte una diferencia en el primer carácter, continúa iterando hasta el final. Esto previene los *timing attacks*, en los que un atacante podría inferir cuántos caracteres son correctos midiendo el tiempo de respuesta.
 
**Protección contra fuerza bruta.** Cada cuenta mantiene un contador de intentos fallidos independiente. Tras 5 intentos fallidos, la cuenta se bloquea durante 5 minutos. El mensaje de error es idéntico para usuario inexistente y contraseña incorrecta, evitando la enumeración de usuarios válidos.
 
**Cookie HttpOnly.** El token de sesión se envía al navegador como cookie con el atributo `HttpOnly`, que lo hace inaccesible desde JavaScript, protegiéndolo de ataques XSS. La cookie expira a los 30 minutos de inactividad.
 
---
 
### D. Criterios de diseño establecidos
 
#### 1) Criterios de Diseño Técnicos
 
Los criterios de diseño técnicos recogen las restricciones de ingeniería que guiaron las decisiones de implementación del sistema, en particular del módulo de servidor web, donde las limitaciones de recursos del ESP32 hacen que cada elección arquitectural tenga consecuencias directas sobre la estabilidad del sistema.
 
##### a) Ligereza y eficiencia en el uso de memoria
 
El criterio más determinante del diseño del servidor es la minimización del uso de memoria dinámica (heap). El ESP32 tiene un heap disponible de aproximadamente 200–230 KB una vez iniciados FreeRTOS, la pila Wi-Fi y las tareas del sistema. La fragmentación del heap —causada por allocaciones y liberaciones frecuentes de bloques de tamaño variable— puede llevar a fallos de `malloc()` incluso cuando la cantidad total libre parece suficiente.
 
Para cumplir este criterio se adoptaron las siguientes prácticas:
 
- **Buffers estáticos para serialización JSON.** Los buffers de respuesta de `/data` y `/history` se declaran como `static char buf[]` en el stack del handler, evitando allocaciones dinámicas en cada request. El tamaño se calcula con margen: para `/history` con 50 entradas y tres arrays de floats, se reservan 1600 bytes, suficientes para el peor caso (valores de gas de cuatro dígitos).
- **Transmisión directa desde PROGMEM.** El HTML del dashboard (~8 KB) se transmite con `send_P()` sin pasar por el heap, como se explicó en la sección anterior.
- **Patrón snapshot bajo mutex.** Los handlers del servidor no mantienen punteros a los datos compartidos; toman una copia completa de la estructura `DatosAmbientales` (32 bytes) bajo mutex y luego trabajan con esa copia local. Esto minimiza el tiempo de tenencia del mutex (microsegundos) y permite que la serialización JSON ocurra completamente fuera del bloque crítico.
##### b) Capacidad de atención concurrente
 
El servidor debe poder atender simultáneamente a múltiples dispositivos: es razonable que un técnico consulte el dashboard desde su celular mientras una computadora de la alcaldía también lo tiene abierto. El modelo asíncrono de ESPAsyncWebServer satisface este criterio de forma inherente, ya que cada conexión TCP se gestiona de forma independiente mediante callbacks, sin que una bloquee a las otras. Adicionalmente, la tabla de sesiones soporta hasta 8 sesiones activas simultáneas, cubriendo escenarios de uso multi-usuario sin requerir autenticación adicional por cada request.
 
##### c) Separación de responsabilidades entre hilos
 
Un criterio central del diseño es que ninguna tarea debe bloquear a otra durante más tiempo del estrictamente necesario. Esto se materializó en las siguientes decisiones:
 
- `measurementTask` (núcleo 0) nunca espera a que el servidor responda un request; solo toma el mutex por microsegundos para escribir los datos y libera.
- Los handlers HTTP nunca realizan operaciones de larga duración (lecturas de sensores, delays); solo toman el mutex para leer un snapshot y construyen la respuesta con datos locales.
- El stack de `measurementTask` se asignó en 16384 bytes, considerando el overhead de FreeRTOS, los drivers de sensores (PMS5003 usa buffers UART) y las llamadas a `snprintf`. Este valor fue validado mediante `uxTaskGetStackHighWaterMark()`, que reportó un mínimo de ~14000 bytes libres, confirmando que no hay desbordamiento de stack.
##### d) Tiempo real y coherencia de datos
 
El tablero de control debe reflejar condiciones ambientales actuales, no lecturas obsoletas. Dos mecanismos garantizan este criterio:
 
- **Polling cada 2 segundos**, alineado con el ciclo de medición, garantiza que los datos mostrados tengan como máximo 2 segundos de antigüedad.
- **Header `Cache-Control: no-store`** en las respuestas de `/data` instruye al navegador a nunca almacenar en caché la respuesta, forzando una solicitud real al ESP32 en cada ciclo.
Adicionalmente, el indicador de conectividad del dashboard —un círculo verde pulsante que cambia a rojo fijo si el fetch falla— permite al operador detectar visualmente si los datos son potencialmente obsoletos por pérdida de conectividad del ESP32.
 
---
 
### E. Diagramas
 
#### 1) Diagrama del bloques
<img width="1231" height="600" alt="Diagrama de bloques - corte 2 drawio" src="https://github.com/user-attachments/assets/2065ce2a-9202-468d-8ee0-3193c60b6094" />
<strong>Fig. 1.</strong> Diagrama de bloques del sistema de monitoreo de calidad del aire, compuesto por cuatro módulos: Percepción (PMS5003, BMP280, DHT11, MQ-135), Computación (ESP32 con FreeRTOS), Actuadores (LCD 16x2, LED, Buzzer) y Dispositivos Finales (Dashboard web vía WLAN).<br><br>

El sistema se organiza en cuatro módulos interconectados. El **Módulo de Percepción**
captura señales ambientales mediante cuatro sensores (PMS5003 vía UART, BMP280 vía I2C,
DHT11 y MQ-135 vía ADC). Estas señales son procesadas por el **Módulo de Computación**
(ESP32 con FreeRTOS), que ejecuta dos hilos concurrentes: el **Hilo 1** gestiona la
adquisición, la corrección Barkjohn, el promedio móvil y la lógica de alerta; el
**Hilo 2** corre el servidor web embebido para el tablero de control local. Ambos hilos
comparten datos de forma segura mediante un **Mutex**. Ante una alerta, el **Módulo de
Actuadores** (LCD 16x2, LED y Buzzer) responde de forma inmediata y autónoma, sin
depender de la red. Paralelamente, el **Módulo de Dispositivos Finales** permite a
cualquier dispositivo conectado a la WLAN local visualizar el estado del sistema en
tiempo real a través del Dashboard web.
 
Para una descripción detallada de cada módulo, sus protocolos de comunicación, la
lógica de sincronización entre hilos y los criterios de diseño aplicados, consultar la
**Sección C — Arquitectura Propuesta y Desarrollo Teórico Modular**.
 
 
---
 
#### 2) Diagramas UML de la solución
<img width="1231" height="800" alt="UML - corte 2 drawio" src="https://github.com/user-attachments/assets/0a825256-57d6-4a9d-9706-45679ecd1ed7" />
<strong>Fig. 2.</strong> Diagrama de actividades UML del sistema distribuido en siete carriles: Sensor de Gas, Sensor Meteorológico, Sensor PM, Hilo Cero (núcleo 0), Sistema de Alertas, Hilo Uno (núcleo 1) y Dispositivo Final.
<br><br><strong>Nota: abrir en otra pestaña o descargar si no se puede visualizar bien.</strong><br><br>
 
El diagrama representa el flujo completo del sistema distribuido en siete carriles
(*swimlanes*): **Sensor de Gas**, **Sensor Meteorológico**, **Sensor PM**, **Hilo Cero**
(núcleo 0), **Sistema de Alertas**, **Hilo Uno** (núcleo 1) y **Dispositivo Final**.
 
El flujo inicia en el **Hilo Cero** con la secuencia de inicialización: sistema,
sensores, LCD, conexión Wi-Fi e inicialización del LED/Buzzer. Tras esto, se lanzan
en paralelo la **tarea de funcionamiento in situ** (Hilo Cero) y la **tarea del
servidor web** (Hilo Uno).
 
En el ciclo de medición, el **Hilo Cero** solicita lecturas simultáneas a los tres
carriles de sensores: el **Sensor de Gas** (MQ-135) mide y envía su valor; el **Sensor
Meteorológico** (BMP280/DHT11) mide temperatura, humedad y presión y envía sus datos;
y el **Sensor PM** (PMS5003) mide PM2.5 y PM10 y envía su trama. Una vez recibidas
todas las lecturas, el Hilo Cero las valida, aplica la lógica de procesamiento
(corrección Barkjohn y promedio móvil) y evalúa la condición **¿Nivel peligroso?**
 
- Si la respuesta es **SÍ**, se activa el **Sistema de Alertas**: se encienden el LED
  y el Buzzer, se muestra el mensaje de alerta en el LCD y el sistema espera a que los
  niveles bajen antes de reiniciar el ciclo.
- Si la respuesta es **NO**, el Hilo Cero muestra los datos normales en el LCD y
  regresa al inicio del ciclo de medición.
De forma completamente asíncrona, el **Hilo Uno** escucha peticiones HTTP entrantes.
Cuando un **Dispositivo Final** (smartphone o PC conectado a la WLAN) ingresa la IP
del ESP32 y envía una petición HTTP, el Hilo Uno ejecuta un `MutexRead` para leer
los datos compartidos de forma segura, genera la respuesta HTML del Dashboard y la
envía al cliente, que muestra el estado actual (alerta o normal) y puede reenviar
nuevas peticiones.
 
Para una descripción detallada de cada componente y la lógica de sincronización entre
hilos, consultar la **Sección C — Arquitectura Propuesta y Desarrollo Teórico Modular**.
 
---
 
#### 3) Esquemáticos de hardware diseñados
 
![Esquematico](https://github.com/user-attachments/assets/472c76cc-60fb-4a9d-bab9-92deca192489)
<br>**Fig. 3.** Esquemático de hardware del sistema IoT. Se muestran las conexiones del ESP32 DevKit con el LCD 16x2 (I2C), PMS5003 (UART), BMP280 (I2C), DHT11 (GPIO), MQ-135 (ADC) y buzzer, incluyendo resistencias de pull-up de 10 kΩ y limitadoras de 220 Ω.


---
 
 
### F. Estándares de diseño de ingeniería aplicados
 
__Estándares Aplicados en el Sistema IoT de Monitoreo de Calidad del Aire:__
 
El sistema IoT desarrollado integra estándares internacionales, normativas nacionales y principios de ingeniería reconocidos que respaldan la confiabilidad de las mediciones, la validez del procesamiento de datos y la correcta generación de alertas ambientales. Estos marcos conceptuales constituyen la base técnica que define la inteligencia operativa del sistema.
 
---
 
#### 1) Estándares de Arquitectura y Comunicación IoT
 
##### a) HTTP/1.1 — RFC 7230–7235 (IETF)
 
El servidor implementa el protocolo **HTTP/1.1** definido en las RFC 7230 a 7235 del Internet Engineering Task Force (IETF). Esta versión del protocolo incluye conexiones persistentes (*keep-alive*), que permiten reutilizar el socket TCP para múltiples requests consecutivos del mismo cliente, reduciendo la latencia de conexión en el polling periódico del dashboard. Los métodos HTTP utilizados siguen la semántica REST definida en RFC 7231: `GET` para recuperación de recursos sin efectos secundarios (`/data`, `/history`, `/login`), y `POST` para operaciones que modifican estado en el servidor (`/login`, `/alarm/off`, `/alarm/enable`). Esta distinción es relevante porque los navegadores tratan de forma diferente los métodos GET y POST en términos de caché y reenvío automático.
 
##### b) Modelo cliente-servidor sobre TCP/IP en LAN
 
La arquitectura de red sigue el **modelo cliente-servidor** clásico, donde el ESP32 actúa como servidor HTTP y los dispositivos finales (PC, celular) actúan como clientes. La comunicación ocurre íntegramente dentro de la red de área local (LAN) de la alcaldía, sin atravesar Internet, lo que cumple el requerimiento de operación en WLAN local del enunciado.
 
El ESP32 opera en **modo estación (STA)** de Wi-Fi: se conecta a un punto de acceso existente (la WLAN de la alcaldía) y obtiene una dirección IP mediante DHCP. No actúa como punto de acceso (AP) ni en modo AP+STA, simplificando la gestión de la red y aprovechando la infraestructura existente de la alcaldía.
 
La pila TCP/IP utilizada es **lwIP** (*Lightweight IP*), la implementación de código abierto diseñada específicamente para sistemas embebidos con memoria limitada. lwIP gestiona el fragmentado y reensamblado de paquetes, el control de flujo TCP y el mantenimiento del estado de las conexiones, desacoplando completamente estos detalles de bajo nivel del código de la aplicación.
 
##### c) Arquitectura orientada a eventos (Event-Driven Architecture)
 
El servidor web embebido sigue el patrón de **arquitectura orientada a eventos**, en el que el flujo de ejecución está determinado por eventos externos (requests HTTP entrantes) en lugar de un bucle de polling activo. Este patrón es estándar en sistemas de alta concurrencia con recursos limitados y está documentado como buena práctica en el contexto IoT por la IETF en su RFC 8428 (*Sensor Measurement Lists*) y por la referencia de diseño de sistemas embebidos de Espressif para ESP-IDF.
 
La implementación concreta es la siguiente: ESPAsyncWebServer registra, en tiempo de inicialización, un handler (función callback) por cada ruta HTTP definida. Cuando `async_tcp` recibe y parsea un request, invoca el callback correspondiente con un puntero al objeto `AsyncWebServerRequest`. El handler construye la respuesta y llama a `request->send()`, que encola los datos para transmisión y retorna de inmediato. La transmisión real ocurre de forma asíncrona en el contexto de `async_tcp`, sin bloquear el handler.
 
##### d) Separación entre lógica de negocio y presentación (Patrón MVC adaptado)
 
Aunque un servidor embebido no puede implementar un framework MVC completo, el diseño del módulo aplica una separación análoga de responsabilidades:
 
- **Modelo**: la estructura `DatosAmbientales` y el buffer `historyBuf[]` son el modelo de datos, protegidos por el mutex y actualizados exclusivamente por `measurementTask`.
- **Vista**: los strings HTML en PROGMEM (`LOGIN_HTML`, `DASHBOARD_HTML`) definen la presentación. El JavaScript del dashboard actualiza el DOM de forma dinámica con los datos recibidos vía polling, sin recargar la página.
- **Controlador**: los handlers HTTP (`handleData`, `handleHistory`, `handleAlarmOff`, etc.) actúan como controladores: reciben las peticiones, consultan el modelo mediante snapshot bajo mutex, y delegan la presentación al HTML/JS del cliente.
Esta separación facilita la evolución independiente de cada componente: modificar el diseño visual del dashboard no requiere cambios en los handlers C++, y agregar un nuevo sensor al modelo solo requiere actualizar `buildSensorJSON()` y el JavaScript del cliente.
 
##### e) Seguridad en capa de aplicación: OWASP para sistemas embebidos
 
En ausencia de TLS (inviable por restricciones de RAM), el sistema implementa las mitigaciones de seguridad aplicables en capa de aplicación documentadas por el Open Web Application Security Project (OWASP) para APIs web:
 
- **Autenticación basada en tokens** (OWASP API Security — API2:2023): cada sesión se identifica por un token de 64 bits generado con el TRNG hardware, transmitido como cookie `HttpOnly`.
- **Protección contra fuerza bruta** (OWASP API Security — API4:2023): bloqueo temporal de cuenta tras 5 intentos fallidos consecutivos.
- **Comparación en tiempo constante** (OWASP Testing Guide — WSTG-CRYPST-04): la función `safeCompare()` previene timing attacks sobre la verificación de contraseñas.
- **Sin enumeración de usuarios** (OWASP Testing Guide — WSTG-IDNT-04): el mensaje de error es idéntico para usuario inexistente y contraseña incorrecta.
Se documenta como limitación conocida del prototipo que la ausencia de HTTPS expone los tokens de sesión a interceptación por sniffing de red. En un despliegue de producción, la mitigación correcta sería implementar TLS con certificado autofirmado, previa optimización del consumo de RAM del sistema para liberar los ~50 KB que requiere la pila mbedTLS.
 
---
 
#### 2) Estándares de Ingeniería de Datos
 
Debido a la naturaleza fluctuante de las mediciones ambientales, el sistema incorpora técnicas de procesamiento de datos orientadas a mejorar la estabilidad y confiabilidad de las lecturas.
 
Las mediciones de material particulado presentan variaciones temporales significativas causadas por turbulencias del aire y ruido electrónico. Para reducir estos efectos, se implementa un **filtrado temporal mediante promedio móvil de 20 segundos**, técnica comúnmente utilizada en sistemas de adquisición de datos ambientales. Este procedimiento suaviza las fluctuaciones instantáneas y disminuye la probabilidad de generar falsas alarmas.
 
Asimismo, el procesamiento continuo en tiempo real permite evaluar constantemente las condiciones ambientales y reaccionar de forma inmediata ante niveles potencialmente peligrosos, alineándose con prácticas estándar en sistemas de monitoreo ambiental automatizado.

---

### G. Modelo de Negocio

<img width="1279" height="946" alt="Plan de Negocio IoT" src="https://github.com/user-attachments/assets/b61e2fe4-f0a5-432b-898a-08024e339d32" />

El modelo de negocio se estructura bajo el marco Canvas, pensado para llevar el sistema de un prototipo académico a un producto comercialmente viable.

Podemos decir que, el sistema está dirigido principalmente a alcaldías municipales, complejos industriales y centros con poblaciones vulnerables como colegios y hospitales, su propuesta de valor se centra en ofrecer monitoreo continuo de calidad del aire con autonomía energética, visualización en tiempo real e histórica, y análisis periódicos de la evolución ambiental en la zona.

Los ingresos se querrán generar por tres vías: un pago único por el dispositivo, una suscripción a la plataforma global y extensión de garantía y soporte, todo mediante pago digital. Los costos principales corresponden a producción, logística y mantenimiento de los servicios web, apoyados en socios clave como proveedores de componentes, ensambladores y una entidad certificadora.
 
## III. Configuración experimental, resultados y análisis
 
### A. Validaciones

En el desarrollo del proyecto se realizaron diferentes procesos de validación con el fin de garantizar el correcto funcionamiento del sistema IoT tanto a nivel de hardware como de software. En primer lugar, se validó la adquisición de datos provenientes de los sensores, verificando la consistencia y estabilidad de las mediciones en diferentes condiciones ambientales, esto con el propósito de comprobar la captura variables físicas del entorno y transmitirlas correctamente, descartando errores de codificación o transformación.

Adicionalmente, se realizaron pruebas de conectividad del módulo WiFi del ESP32, asegurando la transmisión continua de datos hacia la plataforma de monitoreo. De la misma forma, se validó la lógica de activación de alarmas, verificando que los umbrales definidos generen respuestas correctas en tiempo real, esto permitiendo confirmar que el sistema cumple con su objetivo principal de monitoreo y alerta "in situ".

De la misma forma, (...) .

Finalmente, se realizaron pruebas integrales del sistema, validando la correcta interacción entre todos los componentes: sensores, microcontrolador, comunicación y visualización de datos enviados.
 
---
 
## IV. Protocolo de Autoevaluación

El protocolo de autoevaluación describe el procedimiento paso a paso para verificar el correcto funcionamiento del sistema completo, desde los sensores hasta la visualización remota. Se organiza en etapas secuenciales; si una etapa falla, no tiene sentido continuar con la siguiente

### Etapa 1 - Verificación de Hardware y Encendido

1. Confirmar que todos los sensores están correctamente conectados al ESP32 según lo implementado en la sección de esquemático de hardware: PMS5003 (UART), BMP280 (I2C), DHT11 (GPIO) y MQ-135 (ADC).
2. Verificar que el LCD 16x2, el LED y el buzzer están conectados a sus pines correspondientes.
3. Conectar la batería o fuente de alimentación utilizada en al ESP32.

**Resultado esperado:** El LCD muestra el mensaje de carga mientras se toman las primeras 10 muestras, después de ello se mostrara las medidas calculadas en tiempo real. Si permanece en blanco o muestra caracteres incorrectos, revisar la conexión I2C del LCD y la dirección del módulo.

### Etapa 2 - Verificación de los Sensores

Una vez el LCD muestra los datos, comprobar cada sensor individualmente:

1. PMS5003 (PM2.5/PM10): Los valores de PM2.5 deben estar en un rango coherente con el ambiente interior. Si se decía, forzar o comprobar una lectura elevada debe de acercarlo a una fuente de polvo o humo y verificar que el valor sube correspondientemente.
2. BMP280 (presión y temperatura): La presión debe estar entre 748 y 756 hPa (Sabana de Bogotá). La temperatura debe ser coherente con el estado del ambiente.
3. DHT11 (humedad): La humedad relativa debe estar entre 30 % y 70 % en condiciones normales.
4. MQ-135 (gas): En aire limpio el valor en ppm debe estar por debajo de 200 ppm, tener cuidado con el sobrecalentamiento y/o temperatura del mismo, este utilizada este para poder calibrarse y tener un funcionamiento completo. Para comprobar funcionamiento acercar un gas (alcohol, encendedor sin llama) y verificar que el valor suba.

**Resultado esperado:** Todos los valores aparecen en el LCD alternando entre variables ambientales y meteorológicas sin congelarse ni mostrar ceros fijos.

### Etapa 3 - Verificación Actuadores y Alertas

1. Para probar el buzzer y el LED deberá de simular condiciones de materiales elevados y que sobrepasen los umbrales previstos, puede utilizar alcohol, talco el polvo, encendedor sin el fuego proporcionado o entre otros.
2. Verificar que, una ves adentro del tablero web el botón de desactivar alarma silencia el buzzer y apaga el LED correctamente.

**Resultado esperado:** Los tres actuadores responden a la condición de alerta y la desactivación remota funciona desde el dashboard.

### Etapa 4 - Verificación Servidor Web

1. Conectar un dispositivo la misma WLAN que el ESP32.
2. Ingresar la dirección IP del ESP32 en un navegador web.
3. Verificar que aparece la pantalla de login. Ingresar credenciales válidas y confirmar que se accede al dashboard.
4. Confirmar que los valores del dashboard coinciden con los que muestra el LCD en ese momento.
5. Esperar al menos 10 segundos y verificar que los datos se actualizan automáticamente sin recargar la página.
6. Intentar acceder con credenciales incorrectas 5 veces seguidas y verificar que la cuenta se bloquea por 5 minutos.

**Resultado esperado:** El dashboard es accesible, muestra datos en tiempo real coherentes con el LCD y el sistema de autenticación funciona correctamente.

### Etapa 5 — Verificación del Gateway (Raspberry Pi) y MQTT

**Resultado esperado:** El broker recibe mensajes del ESP32 y la base de datos SQLite registra cada medición correctamente.

### Etapa 6 — Verificación de la plataforma global 

**Resultado esperado:** Los datos son visibles desde fuera de la red local, actualizándose en cada ciclo de transmisión de la Raspberry Pi.

### Etapa 7 — Módulo de IA 

**Resultado esperado:** La IA, atreves de la API responde de manera rápida y efectiva a los comentarios presentados.

---
 
## V. Conclusiones 


---
 
## VI. Retos presentados durante el desarrollo



---
 
## VII. Trabajo futuro
 

 
---
 
## VIII. Anexos y referencias
 
> Referencias Bibliográficas y Marco Normativo
 
[1] Ministerio de Ambiente y Desarrollo Sostenible de Colombia, "Resolución 2254 de 2017:
    Por la cual se adopta la norma de calidad del aire ambiente y se dictan otras
    disposiciones," Bogotá, Colombia, 2017. [En línea]. Disponible en:
    https://www.alcaldiabogota.gov.co/sisjur/normas/Norma1.jsp?i=82634
 
[2] Secretaría Distrital de Ambiente y Secretaría Distrital de Salud de Bogotá,
    "Resolución 02840 de 2023: Por la cual se establece el Índice Bogotano de Calidad
    del Aire y Riesgo en Salud — IBOCA," Bogotá, Colombia, 2023. [En línea]. Disponible
    en: http://rmcab.ambientebogota.gov.co/Pagesfiles/Resolución 2840 de 2023 IBOCA.pdf
 
[3] Instituto Nacional de Seguridad y Salud en el Trabajo (INSST), "NTP 501: Ambiente
    térmico: inconfort térmico local," Centro Nacional de Condiciones de Trabajo, España,
    1998. [En línea]. Disponible en: https://www.insst.es/documentacion/colecciones-tecnicas/
    ntp-notas-tecnicas-de-prevencion/14-serie-ntp-numeros-471-a-505-ano-1999/
    ntp-501-ambiente-termico-inconfort-termico-local
 
[4] Ministerio de Trabajo y Seguridad Social de Uruguay, "Tabla de referencia de
    temperatura y humedad relativa aplicable a locales cerrados o ambientes interiores
    de trabajo," Montevideo, Uruguay, 2025. [En línea]. Disponible en:
    https://www.gub.uy/ministerio-trabajo-seguridad-social/sites/ministerio-trabajo-
    seguridad-social/files/documentos/publicaciones/TABLA DE REFERENCIA DE TEMPERATURA
    Y HUMEDAD RELATIVA APLICABLE A LOCALES CERRADOS O AMBIENTES INTERIORES DE TRABAJO
    v071125.pdf
 
[5] Oficina de Gestión Ambiental, Universidad Nacional de Colombia, "Reporte Atmosférico
    del mes de enero — Campus Bogotá," Bogotá, Colombia, 2024. [En línea]. Disponible en:
    https://ogabogota.unal.edu.co/wp-content/uploads/2024/04/
    Reporte_Atmosferico-del-mes-de-enero.pdf
 
[6] National Institute for Occupational Safety and Health (NIOSH), "n-Propyl alcohol,"
    NIOSH Pocket Guide to Chemical Hazards, Centers for Disease Control and Prevention
    (CDC), Atlanta, EE.UU., 2019. [En línea]. Disponible en:
    https://www.cdc.gov/niosh/npg/npgd0533.html
 
[7] K. K. Barkjohn, B. Gantt, y A. L. Clements, "Developing and applying an improved
    PM2.5 correction equation for PurpleAir sensors: out of the box and in the field,"
    Atmospheric Measurement Techniques, vol. 14, no. 8, pp. 4617–4637, 2021.
    https://doi.org/10.5194/amt-14-4617-2021
 
[8] K. Kaur y F. J. Kelly, "Performance evaluation of the PMS5003 sensor for PM2.5
    and PM10 in a roadside environment," Atmospheric Environment, vol. 295, p. 119527,
    2023. https://doi.org/10.1016/j.atmosenv.2022.119527
 
[9] D. Gironi, "Cheap CO2 meter using the MQ135 sensor with AVR ATmega,"
    Davide Gironi Blog, ene. 25, 2014. [En línea]. Disponible en:
    https://davidegironi.blogspot.com/2014/01/cheap-co2-meter-using-mq135-sensor-with.html
 
[10] M. S. Akhtar et al., "Influence of Temperature and Humidity on the Output Resistance
     Ratio of the MQ-135 Sensor," International Journal of Advanced Research in Computer
     Science and Software Engineering, vol. 6, no. 4, 2016. [En línea]. Disponible en:
     https://www.researchgate.net/publication/328875972
 
[11] M. Cardozo, "Detectan metales peligrosos en el aire de la sabana de Bogotá: cromo hexavalente, arsénico y cobalto superan los umbrales mínimos de riesgo carcinogénico," Cambio Colombia, 27 de octubre de 2025. [En línea]. Disponible en: https://cambiocolombia.com/medio-ambiente/articulo/2025/10/detectan-metales-peligrosos-en-el-aire-de-la-sabana-de-bogota-cromo-hexavalente-arsenico-y-cobalto-superan-los-umbrales-minimos-de-riesgo-carcinogenico/
 
 
---
 
## IX. Apartado AI
 
En esta sección están los enlaces a las conversaciones de perplexity y notebooklm que usamos para el desarrollo del proyecto con sus explicaciones de cómo validamos la información:
 
1. https://notebooklm.google.com/notebook/d792eed5-6d3b-4be2-a1e2-7123e6365313  
   * información sobre los sensores, los datos se comprobaron con los datasheets. 

2. https://www.perplexity.ai/search/investiga-acerca-de-servidores-PtvYJUYgSxGBNIsiG2vDmw  
   * investigación manejo de servidores embebidos y conceptos involucrados, se comprobó mediante documentación oficial de Espressif Systems.

---
 
## X. Rol, actividades y contribuciones de cada uno de los miembros del equipo
 
__Brayan Presiga:__
 
* Realización de las actas de reunión.
* Encargado de implantación de Hardware y revisión.
* Diagrama de esquemático.
* Documentación en general.
* Comprobación del prototipo mediante pruebas.
* Líder del equipo.

__Juan José Campos:__
* Encargado de conseguir los materiales de la pila.
* Guion del video.
* Diagrama de UML.
* Documentación en general y su estructura.


__Julián Aguirre:__ 
* Realización de actualizaciones de Código.
* Edición del video.
* Investigación sobre el tratamiento de datos del MQ135.
* Diagrama de bloques.
* Documentación en general.