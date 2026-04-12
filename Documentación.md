# Diseño de un Sistema IoT para el Monitoreo de Calidad del Aire y Generación de Alertas Tempranas en Sabana Centro (Colombia)

---

## Resumen

Este documento presenta el diseño y desarrollo de un prototipo funcional de bajo costo basado en IoT para el monitoreo en tiempo real de la calidad del aire en la región Sabana Centro y Bogotá D.C. El sistema mide material particulado (PM2.5), gases contaminantes y variables meteorológicas, integrando múltiples señales mediante lógica de fusión para generar alertas tempranas.

El prototipo utiliza un microcontrolador ESP32 como sistema embebido principal para procesar y analizar datos en tiempo real. Cuando se detectan niveles peligrosos de contaminación según umbrales definidos, el sistema activa una alarma física y una notificación visual local, sin depender de redes de comunicación.

Durante el desarrollo se consideraron restricciones técnicas, económicas y experimentales, utilizando simulación en Wokwi como etapa preliminar. Los resultados demuestran la viabilidad de una solución IoT escalable y de bajo costo para vigilancia ambiental.

---

## Palabras clave

IoT, calidad del aire, PM2.5, fusión de sensores, ESP32, monitoreo ambiental, edge computing.

---

## I. Introducción

La contaminación del aire se ha convertido en un problema crítico de salud pública en Colombia, especialmente en regiones urbanas como Bogotá y la Sabana Centro. Estudios recientes indican que la mala calidad del aire está asociada a miles de muertes anuales, evidenciando la necesidad de sistemas de monitoreo en tiempo real.

Adicionalmente, investigaciones recientes han detectado la presencia de metales pesados como arsénico, cobalto y cromo hexavalente en el aire de la Sabana de Bogotá, lo que incrementa los riesgos para la salud.

En este contexto, se propone el diseño de un sistema IoT capaz de medir variables ambientales críticas, integrarlas mediante fusión de sensores y generar alertas tempranas locales sin depender de conectividad externa.

---

## II. Planteamiento del problema y motivación

La necesidad de este sistema surge debido a:

- El incremento de la contaminación ambiental en Colombia  
- La falta de herramientas accesibles de monitoreo en tiempo real  
- La necesidad de alertas inmediatas para autoridades locales  

El sistema propuesto busca:

- Obtener datos ambientales en tiempo real  
- Procesar la información localmente (edge computing)  
- Generar alertas físicas sin depender de internet  

---

## III. Restricciones de diseño

### A. Requisitos funcionales

El sistema debe:

- Medir PM2.5, gases contaminantes, temperatura, humedad y presión  
- Operar en tiempo real  
- Generar alertas cuando se superen umbrales  
- Mostrar información localmente  

---

### B. Restricciones ambientales

- Altura de instalación: 3 a 10 metros  
- Separación mínima de 10 metros de obstáculos  
- Flujo de aire sin interferencias  
- Superficie estable  

---

### C. Restricciones operativas

- Autonomía mínima: 27 horas  
- Alimentación con batería  
- Funcionamiento sin conexión a red  

---

### D. Restricciones económicas

- Costo máximo del prototipo: 150,000 COP  

---

## IV. Umbrales de calidad del aire

### A. Marco normativo

El sistema se fundamenta en:

- Resolución 2254 de 2017 (Colombia)  
- Resolución 02840 de 2023 (IBOCA)  

Estos definen niveles de contaminación y riesgo para la salud.

---

### B. Umbrales implementados

- **PM2.5:** 35.5 µg/m³ (nivel de alerta inicial)  
- **Gas (MQ-135):** 2.0 V (indicador cualitativo de contaminación)  

El valor de PM2.5 es corregido mediante la ecuación de Barkjohn et al. (2021):

PM2.5_corregido = 0.541 × PM2.5_raw − 0.0618 × HR + 0.00534 × T + 3.634

Esta corrección compensa el efecto de la humedad en las mediciones.

---

## V. Arquitectura del sistema

El sistema se divide en tres módulos principales:

### A. Módulo de percepción

Incluye sensores:

- PMS5003 → material particulado (UART)  
- BME280 → temperatura, humedad, presión (I2C)  
- MQ-135 → gases (ADC)  

---

### B. Módulo de computación

El ESP32 ejecuta:

- Adquisición de datos  
- Filtrado (promedio móvil)  
- Fusión de sensores  
- Corrección de PM2.5  
- Evaluación de umbrales  

Condición de alerta:

ALERTA si: PM2.5 > 35.5 || Gas > 2.0

---

### C. Módulo de actuación

Incluye:

- LCD 16x2 → visualización  
- LED → alerta visual  
- Buzzer → alerta sonora  

---

## VI. Criterios de diseño

### A. Selección de componentes

- **ESP32:** alta capacidad y múltiples protocolos  
- **PMS5003:** buena precisión en PM2.5  
- **MQ-135:** bajo costo  
- **BME280 / DHT11:** medición meteorológica  

Se priorizó el balance entre costo, precisión y disponibilidad.

---

## VII. Validación experimental

Se utilizó Wokwi para simular:

- Lectura de sensores  
- Variación de variables  
- Activación de alertas  
- Visualización en LCD  

Los resultados permitieron validar la lógica del sistema antes de la implementación física.

---

## VIII. Evaluación del sistema

El sistema cumple con:

- Integración de sensores  
- Procesamiento en tiempo real  
- Generación de alertas  

Sin embargo, se requieren mejoras para lograr mayor robustez y validación en entornos reales.

---

## IX. Conclusiones

1. Es posible desarrollar un sistema IoT de bajo costo para monitoreo ambiental.  
2. La fusión de sensores mejora la evaluación de la calidad del aire.  
3. El sistema permite generar alertas locales efectivas sin conectividad.  

---

## X. Retos del desarrollo

### A. Simulación

- Falta de sensores reales en Wokwi  
- Uso de valores simulados  

---

### B. Programación

- Problemas de comunicación UART  
- Sincronización de sensores  

---

### C. Hardware

- Manejo de voltajes del ESP32  
- Interferencias en I2C  

---

## XI. Trabajo futuro

- Integración de WiFi  
- Uso de baterías de litio  
- Desarrollo de aplicaciones web  
- Visualización de datos en tiempo real  

---

## XII. Referencias

[1] Ministerio de Ambiente y Desarrollo Sostenible, "Resolución 2254 de 2017".

[2] Secretaría Distrital de Ambiente, "Resolución 02840 de 2023 - IBOCA".

[3] K. Barkjohn et al., "PM2.5 correction equation", Atmospheric Measurement Techniques, 2021.

[4] K. Kaur y F. Kelly, "Performance evaluation of PMS5003", Atmospheric Environment, 2023.

[5] Greenpeace Colombia, "Calidad del aire en Colombia", 2025.

[6] Mazo González, "Crisis ambiental en Colombia", Infobae, 2025.
