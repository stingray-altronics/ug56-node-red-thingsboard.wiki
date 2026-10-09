# Cuándo puede escuchar tu dispositivo

Las clases LoRaWAN definen cómo se organizan las ventanas de recepción. Elegir una clase depende de la alimentación disponible y de cuánto puedes esperar para entregar un comando.

## Clase A: recibe después de transmitir

El dispositivo inicia un uplink y abre dos ventanas cortas, **RX1** y **RX2**. Fuera de esas ventanas puede permanecer dormido. Es el comportamiento básico que deben soportar todos los dispositivos LoRaWAN.

RX1 y RX2 utilizan retardos configurados en la red; los valores predeterminados habituales para uplinks de datos son 1 y 2 segundos. Los retardos de join son diferentes. Un comando pendiente puede esperar hasta el próximo uplink.

Es adecuada para sensores a batería con lecturas periódicas. Aumentar la frecuencia de reporte puede reducir la espera de un downlink, pero aumenta consumo y tráfico.

## Clase B: escucha en ventanas programadas

Añade *ping slots* sincronizados con beacons de la red. Esto permite programar downlinks sin esperar siempre al siguiente uplink del dispositivo. Requiere soporte de clase B en toda la instalación.

Los beacons se transmiten periódicamente, normalmente cada 128 segundos. **La periodicidad del beacon no equivale a una latencia fija de downlink**: la espera depende de la configuración de ping slots y de la programación de la red.

## Clase C: recepción casi continua

Mantiene la recepción abierta casi todo el tiempo, excepto al transmitir. Permite una menor espera para recibir comandos, con mayor consumo. Es habitual en actuadores con alimentación continua.

La entrega sigue dependiendo del gateway, del servidor, del enlace y de la programación del downlink. La clase C no garantiza una actuación física inmediata.

## Comparación

| Aspecto            | Clase A                     | Clase B                        | Clase C                                 |
| ------------------ | --------------------------- | ------------------------------ | --------------------------------------- |
| Recepción          | Dos ventanas tras un uplink | Ventanas A más ping slots      | Casi continua                           |
| Consumo relativo   | Menor                       | Intermedio                     | Mayor                                   |
| Espera de downlink | Hasta un uplink adecuado    | Hasta un ping slot disponible  | Depende de la programación y del enlace |
| Caso típico        | Sensor a batería            | Recepción periódica programada | Actuador alimentado                     |

Para el LT22222 del taller, comprueba la clase configurada realmente antes de probar comandos. Una respuesta RPC del servidor no demuestra por sí sola que el relé haya cambiado.

**Material original:** [Clases LoRaWAN · Altronics](https://altronics.cl/iotopenlab/clases-lorawan). **Referencia técnica:** [Device Classes · The Things Network](https://www.thethingsnetwork.org/docs/lorawan/classes/).
