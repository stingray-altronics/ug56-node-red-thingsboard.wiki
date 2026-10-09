# UG56: acceso y servidor de red

## Acceso por Wi-Fi o red del taller y conexión PoE

**Inicio del Lab 2:** cada empresa abre su kit y configura su propio UG56 con la guía del instructor. Lab 1 es exclusivamente teórico. Después de conectar el gateway a Internet, revisar el firmware antes de configurar el LNS.

1. Conectar la antena. Si hay un switch PoE disponible, conectar el puerto Ethernet del UG56 a un puerto PoE activo compatible con IEEE 802.3af. El cable proporciona alimentación y red. El switch debe tener enlace a la red con Internet del taller. Si no hay PoE, usar la fuente del equipo y un cable Ethernet para los datos.

2. Esperar el arranque. Elegir una de las dos vías de acceso siguientes; ambas permiten configurar el mismo gateway.

3. **Por Wi-Fi del UG56:** conectar el computador al AP del equipo. El SSID predeterminado es `Gateway_XXXXXX`, con los últimos seis caracteres de la MAC Wi-Fi; la contraseña predeterminada es `iotpassword`. Usar los valores del instructor si fueron cambiados. Con IP automática, abrir `https://192.168.1.1`, o la dirección personalizada del AP.

4. **Por la red del taller:** conectar el computador a la red indicada por el instructor y abrir la IP del UG56 que él proporcione. No es necesario conectarse también al AP del UG56. Esa IP corresponde a la interfaz Ethernet y puede ser distinta de la del AP.

5. Iniciar sesión con las credenciales web del gateway, distintas de las de Wi-Fi y MQTT. Revisar Ethernet: dirección IP, puerta de enlace y DNS. Usar DHCP o los valores estáticos indicados por el instructor. Si no abre desde la red del taller, comprobar que el computador puede alcanzar esa IP y que se permite el acceso web por esa interfaz; usar el AP para revisar la configuración.

6. Comprobar Internet y hora/NTP; registrar la versión en Status. Poder abrir la interfaz local no demuestra todavía conexión con ThingsBoard.

Fuente técnica: [Milesight UG56: alimentación PoE IEEE 802.3af](https://www.milesight.com/getting-start/en/ug56-quick-start-guide.html).

**Comprobación:** Acceso al UG56 por su AP o por la IP indicada por el instructor; salida a Internet por Ethernet.

## Revisión y actualización de firmware

En Lab 2 el instructor demuestra este procedimiento y cada empresa comprueba si su propio gateway requiere actualizarse, una vez conectado a Internet.

1. Leer la versión instalada y comprobar la imagen y ruta de actualización oficiales para UG56. El instructor proporciona o identifica el archivo correcto; no usar firmware de otro modelo.

2. Respaldar la configuración en Maintenance / Backup and Restore y exportar los flujos de Node-RED, si existen.

3. Si hace falta actualizar, abrir Maintenance / Upgrade, seleccionar el archivo de firmware y ejecutar Upgrade. Conservar la configuración: no activar el restablecimiento de fábrica.

4. Mantener la alimentación y esperar el reinicio sin interrumpir la operación. Volver a ingresar y verificar versión, acceso Wi-Fi, Ethernet e Internet; después comprobar LNS y Node-RED.

Fuente técnica: [UG56 User Guide, Maintenance: Upgrade y Backup and Restore](https://resource.milesight.com/milesight/iot/document/ug56-user-guide-en.pdf).

**Comprobación:** Firmware comprobado; actualización realizada solo si era necesaria.

## Registro en el LNS embebido

En las secciones LoRaWAN / Packet Forwarder y Network Server, seleccionar la operación con el servidor embebido y habilitarlo. Configurar AU915 y canales 8–15. Crear una aplicación del taller. Preparar perfiles adecuados para AM102 Clase A y LT Clase C; las versiones LoRaWAN y regionales deben corresponder al firmware instalado.

En Device, añadir cada DevEUI con OTAA, las claves de su etiqueta/configuración, su perfil y aplicación. Asignar el codec correspondiente a cada modelo. Si el firmware presenta el codec en otra sección, seguir la asociación indicada por esa interfaz.

Fuente técnica: [Milesight UG56 User Guide, acceso y Network Server](https://resource.milesight.com/milesight/iot/document/ug56-user-guide-en.pdf).

## Secuencia de comprobación del registro

1. Revisar los dos registros antes de activar los dispositivos.

2. Activar primero el AM102. Buscar su DevEUI en Packets.

3. Identificar la solicitud de join y la aceptación. Esperar un uplink de aplicación.

4. Repetir con el LT. Revisar que el servidor lo trate como Clase C.

5. Abrir los datos decodificados y comparar nombres y tipos con las muestras de la sección [Lectura de las muestras](https://github.com/stingray-altronics/ug56-node-red-thingsboard/wiki/ug56-muestras-uplink).

**Comprobación:** Los dos equipos tienen una sesión y un uplink decodificado identificable por DevEUI.

**Si falla:** revisar banda, canales, DevEUI, claves y perfil antes de modificar MQTT. La conexión a ThingsBoard todavía no interviene en esta prueba.
