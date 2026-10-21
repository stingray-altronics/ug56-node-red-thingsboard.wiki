# AM102 y LT-22222-L

## AM102: configuración paso a paso con ToolBox

1. Preparar un teléfono con NFC y la aplicación Milesight ToolBox. Habilitar NFC y seleccionar ese modo en ToolBox.

2. Acercar la zona NFC del teléfono al sensor y pulsar lectura. Mantenerlo cerca hasta completar la operación. Comprobar que el modelo leído es AM102 y copiar digitalmente el DevEUI y registrar el firmware.

3. Cuando solicite autenticación, usar la contraseña del sensor; el valor de fábrica es `123456`. No confundirla con las credenciales del UG56.

4. Abrir **Settings > Network**. Seleccionar OTAA y comprobar AU915. Si la unidad no ofrece esa región, avisar al instructor y verificar su variante antes de continuar.

5. Leer DevEUI, AppEUI/JoinEUI y AppKey y conservar los valores propios del equipo. Registrar el AM102 con una de las dos opciones siguientes antes de activarlo.

6. En la configuración de canales, indicar 8–15 (FSB2). Si el campo permite rangos, introducir `8-15`; si muestra casillas, seleccionar esos canales. Comprobar el resultado al releer.

7. En General Settings, revisar Reporting Interval y colocar el valor asignado por el instructor, atendiendo a la unidad mostrada. Anotarlo: \[completar]. El refresco de pantalla no equivale a la transmisión por radio.

8. Guardar/escribir los cambios con el teléfono junto al sensor. Volver a leer y comprobar región, canales, OTAA e intervalo. Completar el registro en el NS antes de encender o reiniciar el sensor.

9. Elegir el registro manual o Batch Join descritos a continuación; después comprobar un uplink nuevo del AM102.

### Opción A: registrar el AM102 manualmente en el NS

1. Leer el AM102 con ToolBox y copiar digitalmente su DevEUI, AppEUI/JoinEUI y AppKey reales. Registrar el equipo no significa cambiar sus claves.
2. En la web del UG56 abrir **Network Server > Device**, añadir un dispositivo y asignar un nombre que identifique a la empresa y al AM102.
3. Seleccionar la aplicación de la empresa y OTAA. Pegar DevEUI y AppKey; completar AppEUI/JoinEUI cuando la interfaz lo solicite. Conservar Clase A y seleccionar el codec AM102.
4. Guardar y comprobar que aparece el DevEUI correcto. Activar o reiniciar el AM102 desde ToolBox para iniciar su incorporación por radio.

### Opción B: enviar el AM102 con ToolBox Batch Join

Requiere UG56 con firmware 56.0.0.9 o posterior, NS embebido habilitado, Wi-Fi del gateway en modo AP y ToolBox 2.1.5 o posterior. Ambos equipos deben compartir región y canales.

1. Abrir **Join Network** o **More > Batch Join**. Pulsar **Add**, elegir NFC y leer el AM102. Revisar nombre, OTAA y claves; usar **Add Next** para añadir otro equipo.
2. Pulsar **Connect**, conectar el teléfono al AP Wi-Fi del UG56 y volver a ToolBox. Introducir la contraseña Wi-Fi solicitada y confirmar.
3. Seleccionar los dispositivos y pulsar **Send to Gateway**. Consultar **Join Status**. También puede iniciarse con **Send to Gateway** después de leer un dispositivo por NFC.
4. En el NS revisar DevEUI, aplicación y codec del registro creado. No repetir el alta manual si ya existe. No dejar AppKey vacía si no se ha comprobado el valor predeterminado que usará ToolBox.

Referencia: [Milesight ToolBox, Batch Join](https://resource.milesight.com/milesight/iot/document/milesight-toolbox-app-user-guide-en.pdf).

### Comprobar la conexión del AM102 después del registro

Filtrar **Network Server > Packets** por el DevEUI del AM102. Confirmar join y un uplink nuevo con temperatura, humedad y batería decodificadas. Verificar su hora. Que ToolBox haya enviado el registro al gateway no demuestra por sí solo que el sensor haya ingresado a la red. Si falla, revisar AU915, canales 8–15 y claves. Continuar con el LT solo después de esta comprobación.

**Comprobación:** Configuración releída y un reporte nuevo del AM102 visible en el NS.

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

4. Comprobar AU915. El cambio de región requiere firmware apropiado; no se consigue cambiando únicamente la subbanda. Comparar las claves del equipo con el registro OTAA del NS, sin publicarlas en capturas.

5. Aplicar OTAA, Clase C y multicanal con FSB2:

   ```text
   AT+NJM=1
   AT+CLASS=C
   AT+CHS=0
   AT+CHE=2
   ```

6. Consultar el intervalo con `AT+TDC=?`. Se expresa en milisegundos; por ejemplo, `AT+TDC=60000` configura 60 segundos. Usar el valor acordado. Conservar el modo de trabajo previsto para relés y DO.

7. Releer `AT+CFG`, confirmar los cambios y registrar el LT en el NS antes de ejecutar `ATZ`. Si algún comando falla, registrar firmware y respuesta antes de continuar.

8. En el NS, comprobar perfil Clase C, aplicación de la empresa y codec LT. Esperar join y un uplink con estados RO1, RO2, DO1 y DO2.

Fuente técnica: [Dragino, consola y comandos del LT-22222-L](https://wiki.dragino.com/docs/LoRaWAN-End-Node/io-controllers-sensor-nodes/lt-22222-l/).

**Comprobación de radio:** `AT+CHE=2` selecciona canales 8–15 en AU915; `AT+CHS=0` evita una frecuencia única. Comparar siempre la máscara leída con FSB2 y con el UG56.

Fuente técnica: [Dragino, selección de canales](https://wiki.dragino.com/docs/LoRaWAN-General-Configuration/lorawan-debug/).

### Registrar y comprobar el LT después de configurarlo

Antes de reiniciar el LT, abrir **Network Server > Device**, añadir su DevEUI y claves OTAA reales, seleccionar la aplicación de la empresa, Clase C y el codec LT descrito a continuación. Guardar. Reiniciar con `ATZ` y filtrar **Network Server > Packets** por su DevEUI. Confirmar join y un uplink nuevo con `RO1_status`, `RO2_status`, `DO1_status` y `DO2_status`. Comparar con los indicadores del equipo. Si falta el objeto decodificado, comprobar que el codec esté instalado y asignado. Esta prueba se realiza ahora, después de conectar el LT, y es independiente de MQTT y ThingsBoard.

**Comprobación:** LT registrado en Clase C, con uplink decodificado y configuración guardada.

Los relés presentan pares de contactos; DO1 y DO2 son salidas NPN. **Una salida DO no entrega por sí sola la tensión para alimentar una carga.**

## Instalar el decoder LT en el NS del UG56

El archivo `LT22222-Milesight-LNS-decoder.js` contiene el decoder utilizado en este taller, conservado tal como fue suministrado. Su encabezado también menciona LT33222-L; las pruebas de integración del taller se limitan a LT22222. Se ejecuta en el NS, no en un nodo Function de Node-RED.

1. Descargar el archivo JavaScript desde [Descargas](https://github.com/stingray-altronics/ug56-node-red-thingsboard/wiki/ug56-descargas-v4) y abrirlo como texto. En GitHub, usar el contenido Raw, no copiar la página HTML.
2. En el UG56, abrir **Network Server → Payload Codec**, crear un codec personalizado y darle un nombre reconocible, por ejemplo `LT22222 taller`.
3. Pegar el archivo completo en **Payload Decoder Function**, conservando `function Decode(fPort, bytes)`. Guardar. No pegarlo en Payload Encoder: los downlinks ya los construye el flujo Node-RED.
4. En **Network Server → Device**, editar cada LT y seleccionar este codec. Conservar su aplicación, claves y perfil Clase C. No asignarlo al AM102.
5. En **Payload Codec Test**, seleccionar FPort **2**, pegar HEX `0000000000000000810041` y pulsar Decode. Es una trama sintética: debe devolver `Hardware_mode: "LT22222"`, `Work_mode: "2ACI+2AVI"`, `RO1_status: "ON"`, `RO2_status: "OFF"`, `DO1_status: "L"` y `DO2_status: "H"`.
6. Esperar un uplink real en **Network Server → Packets**. En Node-RED, revisar el mensaje MQTT completo: debe conservar DevEUI y el resultado decodificado en `msg.payload.object`. Un JSON con solo las medidas, sin identidad o sin `object`, no cumple el contrato del flujo.
7. Verificar los campos en ThingsBoard y comparar el estado reportado con los indicadores del LT. Los resultados de prueba no demuestran la actuación física.

### Campos y compatibilidad con el flujo

En FPort 2, el decoder interpreta el modo y los estados del equipo. Los valores `ON`/`OFF` de `RO1_status` y `RO2_status` corresponden a los booleanos `ro1_active` y `ro2_active` del adaptador. Para `DO1_status` y `DO2_status`, `L` es activo (`true`) y `H` es liberado (`false`). El conversor genérico conserva también los campos originales. El registro debe incluir el LT como modelo `LT22222` para mantener su estado de control.

En FPort 5 devuelve `FIRMWARE_VERSION`, `FREQUENCY_BAND`, `SUB_BAND` y `TDC_sec`. Por ejemplo, HEX `0402012300003c` devuelve AU915, subbanda 2, versión 1.2.3 y 60 segundos. `TDC_sec` es un dato reportado, no una orden ni una actualización automática de las variables del flujo.

**Límites del archivo suministrado:** el modo 6 (Trigger mode) no devuelve estados RO/DO y un reporte de FPort 5 tampoco los devuelve. El flujo no inventa estados nuevos: conserva los últimos hasta que vence `STATE_MAX_AGE_S`. El decoder no valida de forma completa la longitud: para estas pruebas se usan 11 bytes en FPort 2 y 7 en FPort 5; una trama truncada puede producir valores engañosos. Otros puertos no devuelven un objeto. Estas limitaciones se documentan sin modificar el código suministrado.

Referencia de la interfaz: [Milesight, uso de Payload Codec](https://support.milesight-iot.com/support/solutions/articles/73000600064-how-to-use-payload-codec-on-milesight-gateway). Los nombres de campos y las pruebas anteriores se derivan del decoder del taller.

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
