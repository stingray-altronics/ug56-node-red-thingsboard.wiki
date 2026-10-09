# Cómo se organiza una red LoRaWAN

LoRaWAN es una especificación para redes de área amplia y bajo consumo. Se utiliza para sensores y actuadores que intercambian cantidades pequeñas de datos. El alcance, la autonomía y la capacidad dependen del diseño y del tráfico de cada instalación.

## Arquitectura: del dispositivo a la aplicación

| Componente             | Responsabilidad                                                             |
| ---------------------- | --------------------------------------------------------------------------- |
| Dispositivo final      | Medir o actuar; enviar uplinks y recibir downlinks                          |
| Gateway                | Recibir paquetes por radio y reenviarlos al servidor; transmitir downlinks  |
| Servidor de red (LNS)  | Gestionar la red, deduplicar recepciones y coordinar parámetros y downlinks |
| Servidor de aplicación | Interpretar los datos y ofrecerlos a la aplicación                          |

La topología se conoce como **estrella de estrellas**: un mismo uplink puede ser recibido por varios gateways. Un dispositivo no necesita una asociación exclusiva a un único gateway.

En el [workshop UG56](https://github.com/stingray-altronics/ug56-node-red-thingsboard/wiki/ug56-jornada), el gateway dispone de un LNS local. Node-RED toma los datos decodificados mediante MQTT y los lleva a ThingsBoard.

## Clases y recepción

Las [clases A, B y C](https://github.com/stingray-altronics/ug56-node-red-thingsboard/wiki/lorawan-clases) equilibran consumo y disponibilidad para recibir comandos. Clase A abre ventanas tras transmitir; B añade ventanas programadas; C mantiene la recepción casi continua. El intervalo de uplinks de un dispositivo clase A afecta cuándo puede recibir un downlink.

## Parámetros del dispositivo

| Parámetro             | Qué necesitas comprobar                                           |
| --------------------- | ----------------------------------------------------------------- |
| DevEUI                | Identificador de 64 bits, normalmente 16 caracteres hexadecimales |
| JoinEUI / AppEUI      | Identificador de unión según la versión y el fabricante           |
| Claves de activación  | Deben coincidir con el registro en el servidor; no se publican    |
| Región y canales      | Sensor, gateway y LNS deben usar un plan compatible               |
| Data rate / SF        | Relación entre sensibilidad, velocidad y tiempo en el aire        |
| Potencia TX           | Ajuste compatible con equipo, antena y despliegue                 |
| FPort y decodificador | Permiten interpretar correctamente los datos de aplicación        |

Los dispositivos pueden configurarse por UART, NFC, BLE, herramientas del fabricante o mecanismos de gestión remota compatibles. Consulta el manual del modelo y del firmware.

## OTAA y ABP

**OTAA** realiza un procedimiento de unión. El dispositivo envía un *Join Request*; el servidor valida la solicitud y devuelve un *Join Accept*. Las claves de sesión se derivan a partir del proceso de unión y de las claves raíz; no se envían como claves en texto claro dentro del Join Accept.

**ABP** carga directamente los parámetros de sesión. En LoRaWAN 1.0.x incluyen DevAddr, NwkSKey y AppSKey. Hay que gestionar los contadores de trama y las claves de forma consistente, incluidos los reinicios.

| Aspecto              | OTAA                       | ABP                                                |
| -------------------- | -------------------------- | -------------------------------------------------- |
| Inicio               | Procedimiento de unión     | Sesión preconfigurada                              |
| Parámetros de sesión | Derivados durante la unión | Cargados previamente                               |
| Dependencia inicial  | Necesita completar el join | Puede empezar con su sesión configurada            |
| Gestión              | Facilita renovar sesiones  | Requiere gestionar manualmente sesión y contadores |

Los nombres de las claves cambian entre LoRaWAN 1.0.x y 1.1. Comprueba la versión que admite tu sensor y tu LNS.

## ADR y calidad del enlace

ADR (*Adaptive Data Rate*) permite ajustar parámetros como data rate y potencia a partir de la calidad de recepción. Puede reducir el tiempo en el aire y el consumo en enlaces estables. No sustituye una buena instalación de antenas ni garantiza conectividad en dispositivos que se mueven o en entornos cambiantes.

RSSI, SNR, pérdidas de paquetes y número de gateways receptores ayudan a evaluar el enlace. El presupuesto de enlace incluye potencia, ganancias y pérdidas de antena/cable, pérdida de propagación y sensibilidad del receptor.

## Concentradores y capacidad

Un concentrador puede recibir en varios canales y demodular paquetes con diferentes SF. Existen límites de recepción simultánea y pueden producirse colisiones. Planifica la frecuencia de reporte, el tamaño de los mensajes y los downlinks antes de dimensionar la red.

LoRaWAN privilegia bajo consumo y mensajes pequeños. Wi-Fi ofrece mayor caudal sobre una infraestructura local; Bluetooth sirve para enlaces cercanos; Zigbee suele utilizar redes de malla; NB-IoT utiliza infraestructura celular. La elección depende de cobertura, energía, caudal e infraestructura disponibles.

**Fuente:** [Fundamentos técnicos · Altronics](https://altronics.cl/iotopenlab/fundamentos). Las tablas originales se han reorganizado; las cifras de alcance y autonomía se presentan como dependientes del despliegue.
