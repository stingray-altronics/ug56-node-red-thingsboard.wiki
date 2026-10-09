# MQTT y Node-RED desde cero

> Los DevEUI mostrados en esta wiki son ficticios. Sustitúyalos por los de su empresa; los valores de medición proceden de las muestras de referencia.

## MQTT en esta práctica

MQTT utiliza un broker. Un cliente publica un mensaje en un **topic**; otro cliente se suscribe a ese topic para recibirlo. El contenido es el **payload**. El topic permite enrutar el mensaje, pero no define por sí mismo la estructura de sus datos.

El flujo usa MQTT con dos brokers separados: el local del UG56 y el de ThingsBoard. La conexión con el LNS utiliza nodos MQTT estándar. La dirección web de ThingsBoard puede usar un puerto diferente al servicio MQTT.

JSON.\
Texto estructurado con nombres y valores. `"temperature":27` representa una medición numérica.

QoS 1.\
Puede volver a entregar un mensaje; no garantiza una única actuación física.

Retain.\
Conserva el último mensaje en un topic. Se desactiva para las publicaciones de este flujo, especialmente los comandos.

TLS.\
Cifra la conexión con ThingsBoard. En este taller se desactiva la verificación del certificado del servidor; la conexión sigue cifrada, pero el cliente no comprueba la identidad del servidor mediante su certificado.

```mermaid
flowchart LR
  sensors["AM102 / LT-22222-L"]
  subgraph gateway["Servicios dentro del UG56"]
    lns["Radio + LNS: registro y codecs"]
    broker["Broker MQTT local: 127.0.0.1:1883"]
    nr["Node-RED: conversion y control"]
  end
  tb["ThingsBoard: altronics.app:8883"]
  sensors <-->|LoRaWAN| lns
  lns <-->|MQTT| broker
  broker <-->|MQTT| nr
  nr <-->|"Internet: MQTT + TLS, QoS 1"| tb
```

**Uplink:** dispositivo → LNS → broker local → Node-RED → ThingsBoard. El LNS publica en:

`application/<APP_ID>/device/<DEV_EUI>/rx`

Node-RED transforma y publica en `v1/gateway/telemetry`.

**Control:** ThingsBoard envía una solicitud RPC; Node-RED prepara el comando y publica en `application/<APP_ID>/device/<DEV_EUI>/tx`. El LNS programa la transmisión LoRaWAN al LT. El ID de aplicación se adapta a cada instalación.

## Las piezas de Node-RED

| Nodo / acción  | Función                                                 |
| :------------- | :------------------------------------------------------ |
| MQTT in local  | Recibe directamente los uplinks del LNS embebido.       |
| MQTT out local | Envía al dispositivo el comando recibido de la función. |
| MQTT in        | Recibe solicitudes RPC desde ThingsBoard.               |
| Function       | Ejecuta la transformación de los datos en JavaScript.   |
| MQTT out       | Publica el mensaje procesado.                           |
| Debug          | Permite observar valores en el panel lateral.           |
| Inject         | Inicia una acción manual o programada.                  |
| Status / Catch | Informa conexiones y errores de procesamiento.          |
| Deploy         | Aplica los cambios del editor al flujo en ejecución.    |

Cada nodo recibe un objeto `msg`. En las muestras MQTT v2, la identidad, los datos decodificados y la hora están dentro de `msg.payload`. El campo `msg.payload.data` contiene la trama de radio en Base64. La función de normalización construye después otro mensaje para ThingsBoard.

```javascript
msg.payload.devEUI              // Identificador del dispositivo
msg.payload.object              // Datos ya decodificados por LNS
msg.payload.data        // Trama de radio en Base64
msg.payload.time        // Hora del uplink
```

## Cómo leer un mensaje JSON

JSON es un formato de texto para intercambiar datos. Un objeto usa llaves y pares *clave: valor*; las claves y cadenas llevan comillas dobles. Los números se escriben sin comillas, con punto decimal. Los booleanos son `true` y `false`; `null` representa ausencia de valor. Los corchetes contienen una lista. Las comas separan elementos; no se coloca coma después del último.

```json
{
  "devEUI": "0011223344556603",
  "object": {
    "temperature": 25.3,
    "humidity": 39,
    "battery": 99
  }
}
```

En este ejemplo, `devEUI` es texto y `object` contiene otro objeto con tres números. Si MQTT in entrega un objeto JSON, `msg.payload.object.temperature` devuelve el número 25.3. Si entrega texto, primero debe convertirse con un nodo JSON o `JSON.parse`; no se puede navegar ese texto como si ya fuera un objeto.

En JavaScript, `JSON.stringify(objeto)` hace la conversión inversa: produce texto JSON. El formato organiza los datos, pero no define sus unidades ni decodifica Base64. El codec del LNS es quien interpreta los bytes de cada sensor. Por ejemplo, `"25.3"` es una cadena y `25.3` es un número: esa diferencia importa al graficar.

**Comprobación:** Localice un nodo de entrada, la función de normalización y el nodo de salida del flujo importado.
