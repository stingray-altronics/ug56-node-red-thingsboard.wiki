# Conexión MQTT entre LNS y Node-RED

> Los DevEUI mostrados en esta wiki son ficticios. Sustitúyalos por los de su empresa; los valores de medición proceden de las muestras de referencia.

## Dos conexiones distintas

Node-RED corre dentro del UG56. El broker local indicado por el instructor está en `127.0.0.1:1883`, sin TLS.

En la asistente de configuración v4, introducir usuario `USUARIO_MQTT_LOCAL` y contraseña `CLAVE_MQTT_LOCAL`. Estas son las credenciales locales del taller; se introducen en el dashboard y no se incorporan al JSON público del flujo. El segundo broker es ThingsBoard y usa el token del dispositivo gateway como usuario.

El puerto del broker MQTT local es 1883. Comprobar la conexión antes de iniciar las prácticas. La dirección loopback solo apunta al UG56 porque Node-RED se ejecuta allí.

## Prueba de entrada

1. Mantener habilitado el LNS y su transmisión MQTT hacia el broker local. Registrar los dispositivos en la aplicación correspondiente y asignar sus codecs. Anotar su ID; 2 es solo el ejemplo de las muestras.

2. Configurar `LNS_UPLINK_TOPIC` como `application/<APP_ID>/device/+/rx`, sustituyendo el ID real, con salida JSON. Activar Debug “MQTT LNS: mensaje completo”.

3. Revisar `msg.payload.devEUI`, `msg.payload.object`, `msg.payload.time` y `msg.topic`. Las muestras v2 ya incluyen datos decodificados.

## Downlink: topic y contenido

El emisor genérico consulta `DEVICE_REGISTRY` para obtener el DevEUI, `applicationId` y `fPort` del destino. El topic uplink debe incluir las aplicaciones de los equipos. Los ejemplos siguientes usan 2. El campo Topic del MQTT out queda vacío para usar `msg.topic`. Ejemplo con aplicación 2, para cerrar RO1:

```javascript
msg.topic = "application/2/device/0011223344556601/tx";
msg.payload = {confirmed:false, fport:2, data:"AwER"};
msg.qos = "0";
msg.retain = false;
return msg;
```

`data` contiene Base64 de los bytes `030111`. Escribir `fport` en minúsculas; el uplink usa `fPort`. El ID de aplicación del LNS y el FPort LoRaWAN son conceptos distintos, aunque aquí ambos valgan 2. El puerto TCP del broker es 1883.

La simulación no publica comandos. La respuesta RPC confirma preparación local, no entrega MQTT ni actuación física. Se usa QoS 0 local y retain desactivado; comprobar Packets y un uplink posterior. ThingsBoard usa otra conexión MQTT, con QoS 1.

Fuente técnica: [Milesight: topic y formato de downlink MQTT](https://support.milesight-iot.com/support/solutions/articles/73000514234-fail-to-control-device-via-mqtt-downlink-command).
