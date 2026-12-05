# Integración ESP32 - Home Assistant - ThingSpeak

## 1. Descripción del proyecto
Sistema IoT para monitoreo remoto del nivel de agua
mediante ESP32, ESPHome y Home Assistant.

## 2. Objetivo
Integrar Home Assistant con ThingSpeak mediante
solicitudes HTTP POST para almacenar y visualizar
las variables adquiridas por el ESP32.

## 3. Arquitectura
ESP32 + HC-SR04 → ESPHome → Home Assistant
→ HTTP POST → ThingSpeak.

## 4. Tecnologías utilizadas
- ESP32
- Sensor ultrasónico HC-SR04
- ESPHome
- Home Assistant
- MQTT
- HTTP POST
- ThingSpeak

## 5. Variables monitoreadas
- Nivel de agua (%)
- Volumen de agua (L)
- Distancia al agua (cm)

## 6. Configuración
Se documentarán los archivos YAML y los pasos
necesarios para implementar la integración.

## 7. Resultados
Se incluirán las evidencias de funcionamiento
y los registros recibidos en ThingSpeak.

## 8. Conclusiones
Pendiente de completar después de las pruebas.

## 9. Estructura del repositorio
Consultar las carpetas ESPHome, HOME_ASSISTANT,
THINGSPEAK y EVIDENCIAS.
