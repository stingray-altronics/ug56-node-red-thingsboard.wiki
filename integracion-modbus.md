# Integra equipos industriales

Modbus es un protocolo de comunicación industrial abierto, desarrollado originalmente por Modicon en 1979. Su estructura permite que un cliente solicite datos o escriba valores en un servidor. En documentación serial también aparecen los términos maestro y esclavo.

## El intercambio básico

El cliente inicia la solicitud. El servidor con la dirección correspondiente responde; los servidores no envían datos espontáneamente en el modelo básico. Cada fabricante define el mapa de registros de su equipo, por lo que siempre necesitas su manual.

## Tipos de datos

| Área              | Tamaño de cada elemento | Acceso            | Uso habitual               |
| ----------------- | ----------------------- | ----------------- | -------------------------- |
| Coils             | 1 bit                   | Lectura/escritura | Salidas digitales          |
| Discrete Inputs   | 1 bit                   | Lectura           | Entradas digitales         |
| Input Registers   | 16 bits                 | Lectura           | Mediciones                 |
| Holding Registers | 16 bits                 | Lectura/escritura | Ajustes y datos de proceso |

Un valor de 32 bits o de punto flotante puede ocupar varios registros. Confirma tipo, orden de palabras/bytes, escala y convención de direcciones del fabricante.

## Modbus RTU

Utiliza comunicación serial, normalmente RS-485 y también RS-232. Transmite una trama binaria compacta:

| Campo                  | Tamaño   |
| ---------------------- | -------- |
| Dirección del servidor | 1 byte   |
| Código de función      | 1 byte   |
| Datos                  | Variable |
| CRC                    | 2 bytes  |

Las direcciones individuales habituales son 1–247. En RS-485 varios dispositivos comparten un bus; en RS-232 el enlace es normalmente punto a punto. Configura velocidad, paridad y bits de parada iguales en ambos extremos. Revisa cableado, polaridad, referencia y terminación según el equipo.

RTU es adecuado para integrar equipos seriales existentes con una infraestructura simple. La longitud útil y la inmunidad al ruido dependen del cableado y de las condiciones de instalación.

## Modbus TCP

Encapsula Modbus sobre TCP/IP, habitualmente en el puerto **502**. El cliente utiliza la dirección IP del servidor. Puede haber varios clientes si el equipo lo admite.

La cabecera **MBAP** precede al código de función y a los datos:

| Campo MBAP     | Tamaño  | Función                                            |
| -------------- | ------- | -------------------------------------------------- |
| Transaction ID | 2 bytes | Relaciona solicitudes y respuestas                 |
| Protocol ID    | 2 bytes | 0 para Modbus TCP                                  |
| Length         | 2 bytes | Longitud de los campos siguientes                  |
| Unit ID        | 1 byte  | Identificador de unidad, útil también en pasarelas |

Modbus TCP aprovecha una red Ethernet y herramientas de diagnóstico IP. No utiliza el CRC serial dentro de la trama TCP.

## RTU frente a TCP

| Aspecto         | RTU                               | TCP                               |
| --------------- | --------------------------------- | --------------------------------- |
| Transporte      | Serial RS-232 / RS-485            | TCP/IP sobre una red              |
| Identificación  | Dirección del servidor            | IP, puerto y Unit ID              |
| Trama           | Dirección + función + datos + CRC | MBAP + función + datos            |
| Infraestructura | Bus serial                        | Red Ethernet/IP                   |
| Elección típica | Instrumentación serial existente  | Integración en una red disponible |

La velocidad Ethernet no equivale a la velocidad de respuesta del instrumento. Para seleccionar una variante considera equipos existentes, tiempos de actualización, número de clientes y posibilidad de usar una pasarela.

## Códigos de función habituales

| Código    | Acción                    |
| --------- | ------------------------- |
| 01 / 0x01 | Leer coils                |
| 02 / 0x02 | Leer discrete inputs      |
| 03 / 0x03 | Leer holding registers    |
| 04 / 0x04 | Leer input registers      |
| 05 / 0x05 | Escribir un coil          |
| 06 / 0x06 | Escribir un registro      |
| 15 / 0x0F | Escribir varios coils     |
| 16 / 0x10 | Escribir varios registros |

## Checklist de integración

1. Localiza en el manual la dirección, el tipo, la escala y el acceso del dato.
2. Confirma si la herramienta usa offsets desde 0 o referencias desde 1.
3. Configura dirección serial o IP/puerto/Unit ID.
4. Lee un registro conocido y compara con la medición local.
5. Agrupa lecturas compatibles y ajusta el intervalo de consulta.
6. Antes de escribir, comprueba que el registro admite escritura y conoce su efecto.

**Fuente:** [Introducción al protocolo Modbus · Altronics](https://altronics.cl/iotopenlab/intromodbus/). El original incluye diagramas de arquitectura, tramas y modelo de datos.
