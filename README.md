# Integración ESP32 - Home Assistant - ThingSpeak

## 1. Descripción del proyecto

Este proyecto consiste en un sistema IoT para el monitoreo remoto del nivel de agua de un tanque mediante un ESP32 y un sensor ultrasónico HC-SR04.

La adquisición de datos se realiza mediante ESPHome, mientras que Home Assistant permite visualizar las mediciones, gestionar la comunicación MQTT y transmitir la información a la plataforma ThingSpeak mediante solicitudes HTTP POST.

ThingSpeak almacena los datos y permite consultar su comportamiento mediante gráficas e históricos.

## 2. Objetivo general

Implementar una integración IoT entre ESP32, ESPHome, Home Assistant y ThingSpeak para adquirir, procesar, transmitir y visualizar remotamente las variables relacionadas con el nivel de agua de un tanque.

## 3. Arquitectura del sistema

La arquitectura implementada sigue el siguiente flujo:

**ESP32 + HC-SR04 → ESPHome → Home Assistant → HTTP POST → ThingSpeak**

Adicionalmente, se utiliza MQTT mediante Mosquitto para el intercambio de mensajes de estado y comandos ON/OFF. Las mediciones de nivel, volumen y distancia son recibidas por Home Assistant mediante la integración ESPHome.

### Funcionamiento

1. El sensor HC-SR04 mide la distancia entre el sensor y la superficie del agua.
2. El ESP32 procesa las mediciones mediante ESPHome.
3. ESPHome calcula el porcentaje de llenado y el volumen de agua.
4. Home Assistant recibe y visualiza las variables.
5. MQTT permite intercambiar mensajes de estado y comandos ON/OFF dentro del sistema.
6. Una automatización de Home Assistant ejecuta el envío periódico de información a ThingSpeak mediante HTTP POST.
7. ThingSpeak almacena los registros y presenta las variables mediante gráficas.

## 4. Tecnologías y componentes utilizados

| Elemento | Función |
|---|---|
| ESP32 | Unidad de adquisición y procesamiento |
| HC-SR04 | Medición ultrasónica de distancia |
| ESPHome | Configuración y comunicación del ESP32 |
| Home Assistant | Gestión y visualización del sistema |
| MQTT | Intercambio de mensajes de estado y comandos ON/OFF |
| HTTP POST | Transmisión de datos a ThingSpeak |
| ThingSpeak | Almacenamiento y visualización de datos |

## 5. Variables monitoreadas

El sistema transmite tres variables principales:

| Variable | Descripción | Unidad |
|---|---|---|
| Nivel de agua | Porcentaje de llenado del tanque | % |
| Volumen de agua | Cantidad estimada de agua | L |
| Distancia al agua | Distancia medida por el sensor | cm |

## 6. Estructura del repositorio

```text
integracion-esp32-homeassistant-thingspeak/
│
├── ESPHome/
│   ├── esp32_esphome.yaml
│   └── secrets.yaml.example
│
├── HOME_ASSISTANT/
│   ├── automations.yaml
│   ├── configuration.yaml
│   ├── rest_command.yaml
│   ├── scripts.yaml
│   └── secrets.yaml.example
│
├── THINGSPEAK/
│   ├── screenshots/
│   ├── channel_configuration.md
│   └── 04_data_history.csv
│
├── EVIDENCIAS/
│
├── .gitignore
└── README.md
```

## 7. Configuración e implementación

### 7.1. Configuración del ESP32

Se configura el ESP32 mediante ESPHome, estableciendo la conexión Wi-Fi, los pines del sensor ultrasónico y los parámetros de medición.

El archivo de configuración se encuentra en:

`ESPHome/esp32_esphome.yaml`

### 7.2. Configuración de Home Assistant

Home Assistant recibe las variables del ESP32 y permite su visualización mediante entidades y paneles.

Los archivos principales son:

- `configuration.yaml`: configuración general e integración MQTT.
- `automations.yaml`: automatizaciones del sistema y envío periódico de datos.
- `rest_command.yaml`: configuración de las solicitudes HTTP POST a ThingSpeak.
- `scripts.yaml`: script para realizar pruebas de envío manual.
- `secrets.yaml.example`: plantilla para las credenciales necesarias.

### 7.3. Configuración de ThingSpeak

Se creó un canal denominado **Monitoreo de Tanque IoT**, con los siguientes campos:

- Field 1: Nivel de agua (%).
- Field 2: Volumen de agua (L).
- Field 3: Distancia al agua (cm).

El canal recibe los datos mediante solicitudes HTTP POST desde Home Assistant, con una frecuencia configurada de un minuto.

La clave de escritura se almacena en los archivos de secretos de Home Assistant y no se publica en el repositorio.

## 8. Resultados obtenidos

Durante las pruebas se verificó la comunicación entre los componentes y la recepción de información en ThingSpeak.

Se comprobó que:

- El ESP32 adquiere las mediciones del sensor ultrasónico.
- ESPHome calcula el nivel y volumen de agua.
- Home Assistant recibe y visualiza las variables.
- MQTT permite el intercambio de mensajes.
- La automatización ejecuta envíos periódicos a ThingSpeak.
- ThingSpeak almacena los registros y genera gráficas históricas.

En las pruebas con el sensor instalado se obtuvieron mediciones cercanas a:

| Variable | Resultado |
|---|---:|
| Nivel de agua | 54.2–54.5 % |
| Volumen | 1.01 L |
| Distancia | 5.7 cm |

Se descargaron registros históricos en formato CSV para verificar la recepción y almacenamiento de los datos.

## 9. Conclusiones

La implementación permitió integrar diferentes tecnologías IoT para desarrollar un sistema de monitoreo remoto del nivel de agua.

Se comprobó la adquisición de datos mediante ESP32 y ESPHome, la gestión de las variables en Home Assistant, el intercambio de mensajes mediante MQTT y la transmisión periódica hacia ThingSpeak mediante HTTP POST.

La visualización y almacenamiento de los registros en ThingSpeak permitieron verificar el funcionamiento de la integración y consultar el comportamiento de las variables monitoreadas.

## 10. Evidencias

Las evidencias del proyecto se encuentran organizadas en las carpetas:

- `THINGSPEAK/screenshots/`: configuración del canal, campos, gráficas e historial.
- `EVIDENCIAS/`: capturas del funcionamiento de Home Assistant, ESPHome, automatizaciones y MQTT.

## 11. Seguridad

Las credenciales de Wi-Fi, MQTT, ESPHome y ThingSpeak deben configurarse mediante archivos `secrets.yaml`.

Los archivos con credenciales reales no deben publicarse. El repositorio incluye archivos `secrets.yaml.example` como referencia para configurar el sistema.

---

**Proyecto académico: Integración ESP32 - Home Assistant - ThingSpeak.**
