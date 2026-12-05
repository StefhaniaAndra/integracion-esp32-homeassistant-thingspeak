# Configuración del canal ThingSpeak

## 1. Información general

- Nombre: Monitoreo de Tanque IoT
- Descripción: Sistema IoT para monitoreo remoto del nivel y volumen de agua mediante ESP32, ESPHome y Home Assistant.
- Visibilidad: Privado

## 2. Variables del canal

| Campo | Variable | Unidad |
|---|---|---|
| Field 1 | Nivel de agua | % |
| Field 2 | Volumen de agua | L |
| Field 3 | Distancia al agua | cm |

## 3. Identificación del canal

- Channel ID: PENDIENTE

## 4. Comunicación

- Protocolo: HTTP
- Método: POST
- Servidor: api.thingspeak.com
- Frecuencia de envío: 1 minuto

## 5. Seguridad

La clave de escritura se almacena en los secretos
de Home Assistant y no se publica en este repositorio.

## 6. Evidencias

Las capturas de configuración y funcionamiento
se encuentran en la carpeta screenshots.
