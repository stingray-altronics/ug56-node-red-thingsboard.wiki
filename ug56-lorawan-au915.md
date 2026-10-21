# LoRaWAN: conceptos para consultar

## LPWAN: qué necesidad resuelve y qué alternativas existen

LPWAN significa **Low Power Wide Area Network**: una familia de redes orientadas a comunicar pequeñas cantidades de datos a larga distancia con bajo consumo. No es una tecnología única. Resulta útil para mediciones periódicas y eventos; no está pensada para vídeo ni para control con tiempos de respuesta estrictos. La autonomía y cobertura dependen del equipo, la instalación y la frecuencia de transmisión.

| Alternativa       | Cómo se utiliza                                               | Qué evaluar                                                     |
| ----------------- | ------------------------------------------------------------- | --------------------------------------------------------------- |
| LoRaWAN           | Red privada con gateways propios o servicio de red disponible | Cobertura, canales, capacidad y operación del NS                |
| NB-IoT / LTE-M    | Tecnologías LPWAN celulares en espectro licenciado            | Servicio del operador, cobertura y conectividad del dispositivo |
| Sigfox            | Red LPWAN con servicio de infraestructura de terceros         | Cobertura y servicio disponibles para el proyecto               |
| Wi-Fi / Bluetooth | Conexiones locales; no son equivalentes a una red LPWAN       | Distancia, alimentación, infraestructura y volumen de datos     |

En este taller utilizamos LoRaWAN para construir la red de sensores con nuestro UG56. Ethernet o Wi-Fi conectan otros tramos del sistema: no sustituyen el enlace LoRaWAN del AM102 y del LT.

Referencia: [GSMA, tecnologías LPWA celulares](https://www.gsma.com/solutions-and-impact/technologies/internet-of-things/massive-iot/).

La presentación de referencia organiza la solución en Field, Edge y Cloud. En este taller, Field corresponde al AM102 y LT; Edge, al UG56 con NS y Node-RED; Cloud, a ThingsBoard y los servicios Altronics. El enlace VPN conecta redes IP para acceso autorizado; no es el enlace de radio de los sensores.

## Arquitectura LoRaWAN y funciones de cada componente

Una red LoRaWAN utiliza una topología de estrella de estrellas. Un dispositivo puede ser recibido por varios gateways; no se empareja por radio con uno solo. Los gateways llevan las tramas al **Network Server (NS)** mediante una conexión IP.

- **Dispositivo final:** sensor o actuador; produce mediciones o ejecuta órdenes. Aquí: AM102 y LT-22222-L.
- **Gateway:** puente entre radio e IP. Aquí: UG56.
- **Network Server (NS):** coordina la red, elimina duplicados recibidos por varios gateways y organiza el tráfico y los downlinks.
- **Join Server:** función de activación OTAA y gestión de claves asociadas al ingreso a la red; puede integrarse en la solución del servidor.
- **Application Server:** función que entrega los datos de aplicación a las integraciones. Los codecs interpretan el formato particular de cada dispositivo.
- **Plataforma IoT:** presenta y utiliza la información. Aquí Node-RED adapta los mensajes y ThingsBoard muestra telemetría y controles.

En nuestro montaje, el UG56 reúne la radio y el NS embebido con las funciones de aplicación e integración. Son funciones diferentes aunque compartan un equipo. ThingsBoard no sustituye al NS y el broker MQTT tampoco realiza la gestión LoRaWAN.

**Recorrido:** dispositivo → radio del gateway → NS → integración de aplicación → Node-RED → ThingsBoard. Una orden recorre el camino inverso; el NS programa el downlink.

![Arquitectura funcional de LoRaWAN](https://raw.githubusercontent.com/wiki/stingray-altronics/ug56-node-red-thingsboard/assets/wiki/ug56/assets/arquitectura-lorawan.svg)

Referencia: [LoRa Alliance, arquitectura LoRaWAN](https://lora-alliance.org/about-lorawan-old/) y [funciones de servidores](https://lora-alliance.org/resource_hub/lorawan-back-end-interfaces-v1-0/).

## LoRa, LoRaWAN y activación

LoRa es la modulación de radio. LoRaWAN organiza el acceso a la red y la comunicación de los dispositivos con el servidor. Una radio LoRa transparente, como la usada en una práctica serial, no se registra automáticamente en un NS LoRaWAN.

Un **uplink** lleva datos del dispositivo hacia la red. Un **downlink** lleva datos hacia el dispositivo. El gateway transporta las tramas; el NS gestiona la red. La aplicación interpreta los bytes según el modelo y el puerto de aplicación, llamado **FPort**.

En OTAA, el equipo solicita ingresar a la red. El registro debe contener el DevEUI, los identificadores de aplicación que correspondan y la AppKey del dispositivo. El intercambio de join establece una sesión. Un join correcto no sustituye la prueba posterior de datos.

## Clases de dispositivo

Clase A.\
Recibe downlinks en ventanas asociadas a un uplink. Para el AM102, una orden puede quedar pendiente hasta el siguiente reporte.

Clase B.\
Añade ventanas programadas y sincronizadas. No se utiliza en esta práctica.

Clase C.\
Mantiene disponibilidad de recepción durante gran parte del tiempo. Se utiliza en el LT para control, con alimentación continua. Aun así existen colas, ocupación de radio y posibles pérdidas.

## AU915: banda completa y canales del taller

AU915 utiliza la banda de 915–928 MHz. El plan LoRaWAN define 64 canales uplink de 125 kHz (0–63, centros de 915.2 a 927.8 MHz, separados 0.2 MHz) y ocho de 500 kHz (64–71, centros de 915.9 a 927.1 MHz, separados 1.6 MHz).

Los bloques siguientes agrupan ocho canales de 125 kHz y su canal asociado de 500 kHz. La numeración FSB empieza en 1; la de canales, en 0.

| Subbanda | Canales 125 kHz |   Centros (MHz) | Canal 500 kHz (MHz) |
| :------: | --------------: | --------------: | ------------------: |
|     1    |             0–7 |     915.2–916.6 |          64 (915.9) |
|   **2**  |        **8–15** | **916.8–918.2** |      **65 (917.5)** |
|     3    |           16–23 |     918.4–919.8 |          66 (919.1) |
|     4    |           24–31 |     920.0–921.4 |          67 (920.7) |
|     5    |           32–39 |     921.6–923.0 |          68 (922.3) |
|     6    |           40–47 |     923.2–924.6 |          69 (923.9) |
|     7    |           48–55 |     924.8–926.2 |          70 (925.5) |
|     8    |           56–63 |     926.4–927.8 |          71 (927.1) |

Los ocho canales downlink tienen 500 kHz y centros de 923.3 a 927.5 MHz, separados 0.6 MHz. No se obtienen copiando las frecuencias uplink.

Fuente técnica: [LoRa Alliance, Regional Parameters, AU915](https://lora-alliance.org/wp-content/uploads/2021/05/RP-2-1.0.3.pdf).

**En el taller:** seleccionar AU915 y canales 8–15 (FSB2) en los tres equipos. Comprobar también el canal de 500 kHz si el perfil lo ofrece. AU915 y US915 no son intercambiables.

**Atención a la numeración:** algunos fabricantes o interfaces cuentan las subbandas desde 0 y otros desde 1. Utilizamos la **segunda subbanda**, siempre con canales 8–15: puede aparecer como índice 1 si la cuenta empieza en 0, o como subbanda 2 si empieza en 1. La tabla anterior usa numeración desde 1. Verificar los canales y las frecuencias, no solo el número de la subbanda. En el comando Dragino de esta guía, corresponde `AT+CHE=2`.

**Si el sensor no tiene una subbanda fijada:** algunos firmwares buscan la red enviando intentos de join en distintas subbandas, una tras otra. Un gateway que escucha solo 8–15 recibe únicamente los intentos que coinciden con esos canales; por eso el ingreso puede tardar más. Esta búsqueda depende del firmware, no solamente de la antigüedad. Dragino documenta el cambio a búsqueda en todas las subbandas desde DLS-005, a finales de 2020; otras versiones pueden mantener una subbanda fija. Si el equipo no permite declarar FSB2, comprobar su comportamiento y esperar un ciclo de búsqueda antes de diagnosticar las claves. No asumir que todo sensor antiguo recorre las ocho subbandas.

Fuente técnica: [Dragino, diagnóstico de canales y join](https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/lorawan-debug/).

SF y ancho de banda influyen en el tiempo en aire; ADR permite ajustes por la red. Para esta práctica se conserva el perfil regional preparado por el instructor.

**Comprobación:** Identifique qué equipo transmite el uplink, quién lo recibe y por qué un downlink Clase A puede demorarse.
