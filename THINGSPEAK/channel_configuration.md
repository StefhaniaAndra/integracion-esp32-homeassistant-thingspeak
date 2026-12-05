# Configuración del canal ThingSpeak

## 1. Información general

- **Nombre del canal:** Monitoreo de Tanque IoT
- **Channel ID:** 3610131
- **Privacidad:** Privado (Private)
- **Descripción:** Sistema IoT para monitoreo remoto del nivel y volumen de agua mediante ESP32, ESPHome y Home Assistant.

## 2. Variables monitoreadas

| Campo | Variable | Unidad |
|---|---|---|
| Field 1 | Nivel de agua | % |
| Field 2 | Volumen de agua | L |
| Field 3 | Distancia al agua | cm |

## 3. Comunicación

- **Plataforma de adquisición:** ESP32 mediante ESPHome.
- **Plataforma de gestión:** Home Assistant.
- **Protocolo de transmisión:** HTTP.
- **Método de solicitud:** POST.
- **Frecuencia de envío:** Cada 1 minuto.
- **Destino:** API de actualización de ThingSpeak.

## 4. Funcionamiento

Home Assistant obtiene las mediciones de los sensores integrados mediante ESPHome y envía periódicamente los valores de nivel, volumen y distancia al canal de ThingSpeak utilizando solicitudes HTTP POST.

ThingSpeak almacena los registros y permite visualizar el comportamiento de las variables mediante gráficas e historial de datos.

## 5. Seguridad

El canal se encuentra configurado como privado. La clave de escritura (Write API Key) se almacena en el archivo `secrets.yaml` de Home Assistant y no debe publicarse en el repositorio.

Las credenciales de acceso no deben compartirse en capturas de pantalla ni en archivos públicos.
## 6. Payload HTTP POST y correspondencia de variables

Home Assistant transmite los datos del tanque a ThingSpeak mediante una solicitud HTTP POST. El payload se construye utilizando los estados de las entidades de Home Assistant.

### Ejemplo del payload

```yaml
field1={{ states('sensor.medidor_de_tanque_nivel_de_agua') | float(0) }}&field2={{ states('sensor.medidor_de_tanque_volumen_de_agua_2') | float(0) | round(2) }}&field3={{ states('sensor.medidor_de_tanque_distancia_del_agua') | float(0) | round(1) }}
```

### Correspondencia entre entidades y Fields

| ThingSpeak | Variable | Entidad de Home Assistant |
|---|---|---|
| Field 1 | Nivel de agua (%) | `sensor.medidor_de_tanque_nivel_de_agua` |
| Field 2 | Volumen de agua (L) | `sensor.medidor_de_tanque_volumen_de_agua_2` |
| Field 3 | Distancia al agua (cm) | `sensor.medidor_de_tanque_distancia_del_agua` |

La información se envía automáticamente cada minuto mediante una automatización de Home Assistant. La clave privada de escritura se almacena en `secrets.yaml` y no se publica en este repositorio.
