# Mensajes del sensor a la aplicación

MQTT es un protocolo ligero de mensajería que utiliza el patrón **publicación/suscripción**. Resulta útil para IoT, telemetría, monitoreo remoto y automatización porque separa a quien produce los datos de quien los consume.

## La arquitectura

**Publicador → broker → suscriptores.**

- El **broker** recibe los mensajes y los distribuye según las suscripciones. También gestiona conexiones y permisos.
- Un **publicador** envía mensajes a un topic concreto.
- Un **suscriptor** recibe los mensajes que coinciden con su filtro.
- Un cliente puede publicar y suscribirse a la vez.

El emisor no necesita conocer a los receptores. Un mensaje puede llegar a varios clientes. El payload puede ser texto, JSON o binario: MQTT no define su estructura.

## Conexión y sesión

MQTT suele utilizar TCP, con puerto **1883** para conexiones sin TLS y **8883** para TLS. El puerto real depende del broker. La autenticación puede utilizar usuario/contraseña, tokens o certificados según el servicio.

Cada cliente utiliza un identificador. Los mensajes CONNECT, SUBSCRIBE y PUBLISH gestionan el intercambio; el *keep-alive* ayuda a detectar desconexiones. Las sesiones persistentes requieren soporte y configuración compatibles en cliente y broker.

Existen implementaciones MQTT 3.1.1 y 5.0. MQTT 5 añade propiedades, códigos de razón y mecanismos de expiración, entre otras funciones. Selecciona la versión que admite tu instalación.

## Topics y comodines

Los topics son cadenas UTF-8, sensibles a mayúsculas y minúsculas, con `/` como separador de niveles. Mantén una estructura clara, por ejemplo `casa/salon/temperatura`.

| Filtro de suscripción       | Qué recibe                                   |
| --------------------------- | -------------------------------------------- |
| `casa/salon/temperatura`    | Solo ese topic                               |
| `casa/+/temperatura`        | Temperatura de un nivel, como salón o cocina |
| `casa/#`                    | Cero o más niveles bajo casa                 |
| `application/2/device/+/rx` | Uplinks de los dispositivos de aplicación 2  |

`+` sustituye un nivel completo. `#` ocupa el último nivel y cubre varios niveles. **Los comodines se usan para suscribirse, nunca para publicar.** Evitar barras iniciales o finales es una convención útil, aunque MQTT permite niveles vacíos.

## Niveles de servicio

| QoS | Entrega en el intercambio MQTT | Uso y costo                                                 |
| --- | ------------------------------ | ----------------------------------------------------------- |
| 0   | A lo sumo una vez              | Sin confirmación; puede perderse un mensaje                 |
| 1   | Al menos una vez               | Usa PUBACK; puede haber duplicados                          |
| 2   | Exactamente una vez            | Intercambio PUBLISH/PUBREC/PUBREL/PUBCOMP; mayor sobrecarga |

La entrega MQTT no demuestra que un actuador físico haya ejecutado una orden. Diseña comandos idempotentes y comprueba su estado real.

## Ejemplo: medir temperatura

Un sensor publica en `casa/salon/temperatura` y una aplicación de monitoreo se suscribe:

```json
{"valor":22.5,"unidad":"C","bateria":87}
```

Para lecturas frecuentes puede ser aceptable QoS 0. Si cada evento debe registrarse, considera confirmaciones y tratamiento de duplicados.

## Ejemplo: controlar iluminación

Separa órdenes y estado:

| Topic                    | Payload de ejemplo                          |
| ------------------------ | ------------------------------------------- |
| `casa/salon/luz/comando` | `{"estado":"on","brillo":80}`               |
| `casa/salon/luz/estado`  | `{"estado":"on","brillo":80,"consumo":4.2}` |

No uses un mensaje retenido como comando sin estudiar qué ocurrirá cuando el dispositivo se reconecte. En el workshop UG56, **retain está desactivado**, MQTT local usa QoS 0 y ThingsBoard usa QoS 1.

## Prueba con Node-RED

1. Configura un nodo **MQTT in** con el broker de tu instalación.
2. Suscríbelo a un topic de prueba.
3. Conéctalo a un nodo **JSON** y a **Debug**.
4. Publica un payload JSON desde **Inject → MQTT out**.
5. Comprueba topic, payload, QoS y conexión del broker.

Para herramientas de diagnóstico puedes usar los clientes de Mosquitto, MQTT Explorer o las herramientas de tu broker. Las bibliotecas incluyen Eclipse Paho y MQTT.js; comprueba los ejemplos correspondientes a la versión instalada.

## MQTT en el taller UG56

La ruta es **LNS local → MQTT → Node-RED → MQTT → ThingsBoard**. Para varias aplicaciones, el filtro puede ser `application/+/device/+/rx`. El configurador valida que el topic cubra las aplicaciones registradas.

El broker local dentro del UG56 se configura normalmente como `127.0.0.1:1883`. ThingsBoard utiliza el Access Token del dispositivo gateway como usuario, normalmente sin contraseña. Mantén el token fuera de los archivos públicos.

**Fuente:** [Introducción a MQTT · Altronics](https://altronics.cl/iotopenlab/intromqtt). Continúa con [el configurador UG56](https://github.com/stingray-altronics/ug56-node-red-thingsboard/wiki/ug56-node-red-v4).
