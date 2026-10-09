# AM102 y LT-22222-L

## AM102: configuración paso a paso con ToolBox

1. Preparar un teléfono con NFC y la aplicación Milesight ToolBox. Habilitar NFC y seleccionar ese modo en ToolBox.

2. Acercar la zona NFC del teléfono al sensor y pulsar lectura. Mantenerlo cerca hasta completar la operación. Comprobar que el modelo leído es AM102 y copiar digitalmente el DevEUI y registrar el firmware.

3. Cuando solicite autenticación, usar la contraseña del sensor; el valor de fábrica es `123456`. No confundirla con las credenciales del UG56.

4. Abrir LoRaWAN Settings. Seleccionar OTAA y comprobar AU915. Si la unidad no ofrece esa región, avisar al instructor y verificar su variante antes de continuar.

5. Revisar DevEUI, AppEUI/JoinEUI y AppKey contra el registro del LNS. Conservar los valores propios del equipo. Asignar el AM102 a la aplicación de la empresa con perfil Clase A y codec AM102.

6. En la configuración de canales, indicar 8–15 (FSB2). Si el campo permite rangos, introducir `8-15`; si muestra casillas, seleccionar esos canales. Comprobar el resultado al releer.

7. En General Settings, revisar Reporting Interval y colocar el valor asignado por el instructor, atendiendo a la unidad mostrada. Anotarlo: \[completar]. El refresco de pantalla no equivale a la transmisión por radio.

8. Guardar/escribir los cambios con el teléfono junto al sensor. Volver a leer y comprobar región, canales, OTAA e intervalo. Encender o reiniciar el sensor mediante la opción de ToolBox correspondiente.

9. En el UG56, filtrar Packets por su DevEUI. Confirmar join y después un uplink con temperatura, humedad y batería decodificadas. Comparar su hora con la hora actual; una lectura antigua no verifica el envío nuevo.

Fuente técnica: [Milesight, acceso NFC al AM102](https://www.milesight.com/products/docs/en/am102/steps/am100/access-the-sensor.html).

Fuente técnica: [AM102, LoRaWAN Settings](https://www.milesight.com/products/docs/en/am102/steps/am100/lorawan-settings.html).

Fuente técnica: [AM102, General Settings](https://www.milesight.com/products/docs/en/am102/steps/am100/general-settings.html).

**Comprobación:** Configuración releída y un reporte nuevo del AM102 visible en el LNS.

## LT: configuración paso a paso por cable

1. Identificar la variante LT-22222-L y alimentar con 7–24 VCC. Usar el cable de programación de 3.5 mm y adaptador USB–TTL preparado por el instructor.

2. Conectar al PC, identificar el puerto COM y abrir el terminal a 9600 baudios. Introducir la contraseña de consola (de fábrica, `123456`).

3. Consultar versión, región y configuración:

   ```text
   AT+VER
   AT+CFG
   AT+DEUI=?
   AT+APPEUI=?
   ```

4. Comprobar AU915. El cambio de región requiere firmware apropiado; no se consigue cambiando únicamente la subbanda. Comparar las claves del equipo con el registro OTAA del LNS, sin publicarlas en capturas.

5. Aplicar OTAA, Clase C y multicanal con FSB2:

   ```text
   AT+NJM=1
   AT+CLASS=C
   AT+CHS=0
   AT+CHE=2
   ```

6. Consultar el intervalo con `AT+TDC=?`. Se expresa en milisegundos; por ejemplo, `AT+TDC=60000` configura 60 segundos. Usar el valor acordado. Conservar el modo de trabajo previsto para relés y DO.

7. Releer `AT+CFG`, confirmar los cambios y ejecutar `ATZ`. Si algún comando falla, registrar firmware y respuesta antes de continuar.

8. En el LNS, comprobar perfil Clase C, aplicación de la empresa y codec LT. Esperar join y un uplink con estados RO1, RO2, DO1 y DO2.

Fuente técnica: [Dragino, consola y comandos del LT-22222-L](https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/lt-22222-l/).

**Comprobación de radio:** `AT+CHE=2` selecciona canales 8–15 en AU915; `AT+CHS=0` evita una frecuencia única. Comparar siempre la máscara leída con FSB2 y con el UG56.

Fuente técnica: [Dragino, selección de canales](https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/lorawan-debug/).

**Comprobación:** LT registrado en Clase C, con uplink decodificado y configuración guardada.

Los relés presentan pares de contactos; DO1 y DO2 son salidas NPN. **Una salida DO no entrega por sí sola la tensión para alimentar una carga.**

## Prueba con los indicadores incorporados del LT

El taller utiliza únicamente el LT alimentado y sus indicadores. Dejar las salidas RO1, RO2, DO1 y DO2 sin cargas externas. Identificar sus cuatro LED en el panel antes de enviar órdenes.

| Indicador | Encendido                  | Apagado                    |
| :-------- | :------------------------- | :------------------------- |
| RO1 / RO2 | Relé indicado como cerrado | Relé indicado como abierto |
| DO1 / DO2 | Salida activa, nivel L     | Salida liberada            |

1. Anotar el estado inicial de los cuatro indicadores.

2. Enviar una orden para una sola salida mediante el ensayo del apartado Control del LT. Observar su LED y compararlo con el siguiente uplink.

3. Enviar la orden inversa y comprobar que el indicador vuelve al estado esperado. Repetir para las demás salidas.

4. Registrar el LED observado y la hora del uplink. El LED muestra el estado indicado por el equipo; no constituye una medición eléctrica de los contactos o de una carga externa.

Para DO, `true` solicita el estado activo L y enciende su indicador. `false` libera la salida y apaga el indicador. Sin carga, una DO liberada puede quedar flotante: no interpretar H como una tensión suministrada por el LT.

Fuente técnica: [Dragino, indicadores LED del LT-22222-L](https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/lt-22222-l/).

**Comprobación:** Identifique los cuatro LED y explique qué significa activarlos o desactivarlos.
