# Control del LT: ensayo desde el gateway

## Tabla de comandos

Los comandos del taller cambian una salida y conservan las demás. El byte `11` hexadecimal indica que esa salida no cambia. Los comandos DO incluyen una posición adicional, sin salida física DO3 en este modelo.

| Acción          | Bytes hexadecimales | Método del flujo |
| :-------------- | :------------------ | :--------------- |
| Cerrar RO1      | `03 01 11`          | `setRO1(true)`   |
| Abrir RO1       | `03 00 11`          | `setRO1(false)`  |
| Cerrar RO2      | `03 11 01`          | `setRO2(true)`   |
| Abrir RO2       | `03 11 00`          | `setRO2(false)`  |
| Activar DO1 (L) | `02 01 11 11`       | `setDO1(true)`   |
| Liberar DO1     | `02 00 11 11`       | `setDO1(false)`  |
| Activar DO2 (L) | `02 11 01 11`       | `setDO2(true)`   |
| Liberar DO2     | `02 11 00 11`       | `setDO2(false)`  |

Fuente técnica: [Dragino, comandos 0x02 y 0x03](https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/lt-22222-l/).

## Ensayo previo a ThingsBoard

1. Seleccionar el LT correcto en el UG56. Abrir la opción de enviar datos al dispositivo.

2. Elegir tipo hexadecimal e introducir `030111`. Usar el FPort de comandos confirmado para esa unidad; ensayar inicialmente el valor 2 preparado en el flujo.

3. Enviar una sola vez. Revisar el registro de paquetes, el indicador RO1 y el siguiente uplink.

4. Enviar `030011`. Confirmar apertura. Repetir la pareja de comandos para RO2.

5. Repetir para DO1 y DO2 observando sus LED incorporados. Comparar encendido/apagado con el estado reportado; no conectar cargas externas.

**Comprobación:** Demuestre los ocho cambios desde el gateway y anote el FPort probado en la ficha de su empresa.

Si este ensayo falla, no cambiar el código de ThingsBoard todavía. Revisar clase del dispositivo, estado de sesión, bytes, puerto y alimentación. Solo después de verificar esta etapa se habilitan los downlinks del flujo.
