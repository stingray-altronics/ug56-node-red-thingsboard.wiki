# Qué significa una respuesta RPC

> Los DevEUI mostrados en esta wiki son ficticios. Sustitúyalos por los de su empresa; los valores de medición proceden de las muestras de referencia.

Una solicitud para RO1 llega a Node-RED con esta estructura:

```json
{"device":"0011223344556601",
 "data":{"id":7,"method":"setRO1","params":true}}
```

La respuesta usa el mismo topic `v1/gateway/rpc`, pero coloca el identificador en el nivel superior:

```json
{"device":"0011223344556601","id":7,
 "data":{"accepted":true,
         "stage":"submitted_to_mqtt_node",
         "executed":false,"output":"RO1","requested":true}}
```

Fuente técnica: [ThingsBoard, solicitud y respuesta Gateway RPC](https://thingsboard.io/docs/reference/gateway-api/rpc/).

## Tres evidencias diferentes

1. **Preparación:** Node-RED valida la solicitud y la entrega a MQTT out local con el payload preparado. Es lo que indica la respuesta anterior; no confirma que el LNS haya aceptado el downlink.

2. **Estado reportado:** el LT envía un uplink y el dashboard actualiza su telemetría. Esto describe el estado informado por el equipo.

3. **Comprobación local:** observar el LED de la salida en el LT y compararlo con el estado reportado. En este taller no se comprueba una carga externa ni se mide eléctricamente el contacto.

Los métodos `getRO1` y equivalentes devuelven un booleano del último uplink almacenado. No realizan un sondeo instantáneo por radio. Si el dato falta o supera `STATE_MAX_AGE_S`, el flujo devuelve un error. El valor inicial de 900 s debe coordinarse con el intervalo real de reporte. El registro puede sustituirlo con `stateMaxAgeS`. Cada salida conserva su propio timestamp: un reporte parcial no renueva datos de otras salidas.

## Reintentos y limitaciones

El flujo evita reenviar un mismo ID RPC para el mismo dispositivo durante dos minutos. La pausa entre escrituras es por dispositivo y se configura con `MIN_COMMAND_GAP_S`, inicialmente dos segundos. Usa memoria temporal: reiniciar Node-RED borra esa protección. No promete entrega exactamente una vez ni actuación en tiempo real.

El JSON público no contiene claves ni tokens. El JSON privado generado por el asistente sí contiene las credenciales MQTT y debe mantenerse fuera de GitHub y de la wiki. Una exportación normal del editor puede omitirlas; no asumir que sustituye un respaldo completo. Esta revisión pasa 28 grupos de pruebas locales de comandos, intervalos, registro y estados; el ensayo integrado con el firmware real y ThingsBoard CE 3.5.0 sigue siendo parte obligatoria de la preparación del instructor.
