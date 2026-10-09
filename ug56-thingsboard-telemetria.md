# ThingsBoard CE 3.5.0: telemetría

> Los DevEUI mostrados en esta wiki son ficticios. Sustitúyalos por los de su empresa; los valores de medición proceden de las muestras de referencia.

## Gateway y credenciales

Iniciar sesión con la cuenta de tenant del laboratorio. En Devices, crear `UG56-OpenLab` y marcarlo como gateway en su configuración. Abrir sus credenciales y copiar su Access Token al campo usuario MQTT del broker ThingsBoard en Node-RED. Dejar la contraseña vacía para autenticación por token.

Node-RED implementa la Gateway MQTT API. No es necesario instalar el servicio independiente ThingsBoard IoT Gateway para esta práctica. El token identifica al gateway lógico; cada dispositivo de campo se distingue por su nombre en los mensajes.

El flujo registra cada equipo en `v1/gateway/connect`. Los nombres de los hijos son los DevEUI en minúsculas. Si ya existen otros nombres en un dashboard anterior, cambiar el alias o adaptar expresamente la identificación: no mezclar nombres descriptivos con DevEUI sin una correspondencia.

Fuente técnica: [ThingsBoard Gateway API, registro de dispositivos](https://thingsboard.io/docs/reference/gateway-api/overview/).

## Formato enviado

```text
Topic: v1/gateway/telemetry
{
  "0011223344556603": [
    {"ts":1789588607094,
     "values":{"temperature":25.3,"humidity":39,"battery":99}}
  ]
}
```

La estructura contiene un dispositivo, una lista de mediciones y los valores. El flujo incluye además los metadatos disponibles. El ejemplo ilustra la envoltura; el timestamp exacto de la muestra se obtiene de su campo `time`.

## Primer dashboard

1. Abrir el dispositivo hijo AM102 y revisar Latest telemetry.

2. Crear un dashboard de la empresa. En edición, crear un alias de entidad que seleccione ese dispositivo.

3. Añadir una tarjeta de valor o widget de serie temporal para `temperature`; indicar °C. Añadir `humidity` con %HR y `battery` con %.

4. Crear otro alias que seleccione el LT. Añadir indicadores para las cuatro claves `*_active`. Mantener visible también la hora de la última medición.

5. Guardar y salir del modo edición. Esperar un uplink nuevo y comprobar que el dato cambia o actualiza su fecha.

**Comprobación:** Cada alumno localiza datos del AM102 y estados reales del LT en ThingsBoard.
