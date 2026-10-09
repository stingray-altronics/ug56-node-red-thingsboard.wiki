# Control desde ThingsBoard

## Métodos del flujo

| Salida | Método de lectura | Método de escritura | Parámetro      |
| :----- | :---------------- | :------------------ | :------------- |
| RO1    | `getRO1`          | `setRO1`            | `true`/`false` |
| RO2    | `getRO2`          | `setRO2`            | `true`/`false` |
| DO1    | `getDO1`          | `setDO1`            | `true`/`false` |
| DO2    | `getDO2`          | `setDO2`            | `true`/`false` |

Para control de salidas, usar booleanos JSON sin comillas; también se admiten números 0 y 1. Se rechaza texto `"true"`. Los métodos RO/DO solo se permiten en LT registrados. El método de intervalo se permite también en AM102 registrados.

## Configuración de controles

1. En el dashboard, añadir un widget de control RPC tipo interruptor de la biblioteca disponible en CE 3.5.0. Elegir como entidad de destino el alias del LT, no el gateway UG56.

2. Para RO1, configurar el método de lectura `getRO1`, el de escritura `setRO1` y el valor activado como booleano `true`. Usar un timeout RPC de 10000 ms (10 s). El nombre visual sugerido es “RO1: contacto cerrado”.

3. Repetir para RO2, DO1 y DO2 con sus métodos. Para DO usar la etiqueta “salida activa (L)”.

4. Mantener al lado un indicador de telemetría por salida. Usar las claves booleanas de la sección de muestras. El interruptor representa una solicitud; la telemetría permite verificar lo reportado.

Si la biblioteca instalada no ofrece campos separados de lectura/escritura, usar un widget RPC que permita especificar método y parámetros directamente con el contrato de esta sección. No es necesario cambiar la función de control.

## Prueba en dos pasos

Con `ENABLE_DOWNLINK=false`, solicitar RO1 activado. El Debug de Node-RED debe mostrar `030111`; la respuesta indica `stage=simulation` y no deben cambiar los indicadores por esa solicitud. Con el instructor y después del ensayo manual del UG56, cambiar la variable a `true` y hacer Deploy.

Solicitar RO1 activado nuevamente. Esperar que se encienda su LED. Comprobar en el siguiente uplink que `RO1_status=ON`. Después solicitar desactivación. Repetir para las otras salidas, esperando al menos dos segundos entre órdenes y la actualización de telemetría antes de continuar.

## Cambiar el intervalo de reporte

1. Seleccionar el hijo LT o AM102 en un widget que permita enviar un método RPC y parámetros JSON.

2. Método: `setReportingInterval`. Parámetro: `300`, número sin comillas ni objeto envolvente. Significa 300 segundos, es decir, cinco minutos.

3. Usar solicitud de dos vías y timeout 10000 ms. No configurar una lectura automática: el método `getReportingInterval` no está implementado.

4. Con downlinks deshabilitados, revisar el hex y la ruta en Debug. Activar la variable y enviar una solicitud nueva para transmitir.

5. Comprobar el cambio por ToolBox/consola o varios reportes periódicos posteriores, distinguiendo eventos e históricos.

| Modelo  | Rango aceptado por el flujo | Hex para 300 s |
| :------ | :-------------------------- | :------------- |
| LT22222 | 30–86400 segundos           | `0100012c`     |
| AM102   | 60–64800 segundos           | `ff032c01`     |

El helper LT usa prefijo 01 y tres bytes de segundos en orden big endian. El helper AM102 usa ff03 y dos bytes en little endian. La interfaz ThingsBoard es la misma; el registro determina el encoder, aplicación y FPort. El límite LT de 30 segundos a 24 horas es una política de esta plantilla; el AM102 se limita al rango publicado de 1–1080 minutos.

El AM102 Clase A puede recibir la orden después del siguiente uplink. Hasta entonces conserva el intervalo anterior. Una respuesta RPC aceptada no confirma el cambio: el flujo responde al preparar el mensaje y no modifica automáticamente `STATE_MAX_AGE_S`. No confundir intervalo de reporte, refresco de pantalla, retransmisión histórica y timeout RPC.

Fuente técnica: [AM102, comando de intervalo](https://www.milesight.com/products/docs/en/am102/protocol/am100/am10x-downlink.html).

Fuente técnica: [LT-22222-L, cambio del intervalo](https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/lt-22222-l/).
