# Lectura de las muestras reales

> Los DevEUI mostrados en esta wiki son ficticios. Sustitúyalos por los de su empresa; los valores de medición proceden de las muestras de referencia.

## LT-22222-L

La muestra MQTT v2 reporta `devEUI=0011223344556601`, FPort 2, RSSI -39 dBm y SNR 14 dB. Contiene un objeto ya decodificado:

```text
"object": {
  "RO1_status":"OFF", "RO2_status":"OFF",
  "DO1_status":"H",   "DO2_status":"H",
  "Work_mode":"2ACI+2AVI", "Hardware_mode":"LT22222"
}
```

Las otras mediciones se conservan en ThingsBoard, pero no son objetivos del taller. El nodo opcional de estados LT añade las claves booleanas siguientes:

| Campo original | Condición activa | Clave normalizada |
| :------------- | :--------------- | :---------------- |
| `RO1_status`   | `ON`             | `ro1_active`      |
| `RO2_status`   | `ON`             | `ro2_active`      |
| `DO1_status`   | `L`              | `do1_active`      |
| `DO2_status`   | `L`              | `do2_active`      |

## AM102

La muestra `0011223344556603` usa FPort 85. Reporta temperatura 25.3 °C, humedad 39 %HR y batería 99 %. Node-RED conserva `temperature`, `humidity` y `battery`, junto con los metadatos.

## Hora e interpretación

El flujo usa `time` del gateway para el timestamp de ThingsBoard. Si no es válido, usa la hora de recepción. La clave `timestamp_source` indica el origen: `gateway` o `node_red`. El campo `ts` se expresa en milisegundos Unix.

Los archivos proporcionados son mensajes capturados el 16 de septiembre de 2026. Al reproducirlos después, su telemetría aparece en esa fecha, no necesariamente en los últimos minutos del dashboard. Para una demostración de datos actuales se necesita un uplink nuevo; no cambiar la fecha de una muestra y presentarla como una medición real.

**Comprobación:** Reconozca DevEUI, FPort, dato decodificado y timestamp antes de conectar ThingsBoard.
