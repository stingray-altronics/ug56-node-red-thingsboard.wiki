# UG56: acceso y servidor de red

## Acceso por Wi-Fi o red del taller y conexión PoE

**Inicio del Lab 2:** cada empresa abre su kit y configura su propio UG56 con la guía del instructor. Lab 1 es exclusivamente teórico. Después de conectar el gateway a Internet, revisar el firmware antes de configurar el NS.

1. Conectar la antena. Si hay un switch PoE disponible, conectar el puerto Ethernet del UG56 a un puerto PoE activo compatible con IEEE 802.3af. El cable proporciona alimentación y red. El switch debe tener enlace a la red con Internet del taller. Si no hay PoE, usar la fuente del equipo y un cable Ethernet para los datos.

2. Esperar el arranque. Elegir una de las dos vías de acceso siguientes; ambas permiten configurar el mismo gateway.

3. **Por Wi-Fi del UG56:** conectar el computador al AP del equipo. El SSID predeterminado es `Gateway_XXXXXX`, con los últimos seis caracteres de la MAC Wi-Fi; la contraseña predeterminada es `iotpassword`. Usar los valores del instructor si fueron cambiados. Con IP automática, abrir `https://192.168.1.1`, o la dirección personalizada del AP.

4. **Por la red del taller:** conectar el computador a la red indicada por el instructor y abrir la IP del UG56 que él proporcione. No es necesario conectarse también al AP del UG56. Esa IP corresponde a la interfaz Ethernet y puede ser distinta de la del AP.

5. Iniciar sesión con las credenciales web del gateway, distintas de las de Wi-Fi. Revisar Ethernet: dirección IP, puerta de enlace y DNS. Usar DHCP o los valores estáticos indicados por el instructor. Si no abre desde la red del taller, comprobar que el computador puede alcanzar esa IP y que se permite el acceso web por esa interfaz; usar el AP para revisar la configuración.

6. Comprobar Internet. Abrir **System > General Settings > System Time** para revisar hora y NTP; registrar la versión en Status. Poder abrir la interfaz local no demuestra todavía conexión con ThingsBoard.

Fuente técnica: [Milesight UG56: alimentación PoE IEEE 802.3af](https://www.milesight.com/getting-start/en/ug56-quick-start-guide.html).

**Comprobación:** Acceso al UG56 por su AP o por la IP indicada por el instructor; salida a Internet por Ethernet.

## Revisión y actualización de firmware

En Lab 2 el instructor demuestra este procedimiento y cada empresa comprueba si su propio gateway requiere actualizarse, una vez conectado a Internet.

1. Leer la versión instalada y comprobar la imagen y ruta de actualización oficiales para UG56. El instructor proporciona o identifica el archivo correcto; no usar firmware de otro modelo.

2. Respaldar la configuración en Maintenance / Backup and Restore y exportar los flujos de Node-RED, si existen.

3. Si hace falta actualizar, abrir Maintenance / Upgrade, seleccionar el archivo de firmware y ejecutar Upgrade. Conservar la configuración: no activar el restablecimiento de fábrica.

4. Mantener la alimentación y esperar el reinicio sin interrumpir la operación. Volver a ingresar y verificar versión, acceso Wi-Fi, Ethernet e Internet; después comprobar NS y Node-RED.

Fuente técnica: [UG56 User Guide, Maintenance: Upgrade y Backup and Restore](https://resource.milesight.com/milesight/iot/document/ug56-user-guide-en.pdf).

**Comprobación:** Firmware comprobado; actualización realizada solo si era necesaria.

## Registro en el NS embebido

En las secciones LoRaWAN / Packet Forwarder y Network Server, seleccionar la operación con el servidor embebido y habilitarlo. Configurar AU915 y canales 8–15. Crear una aplicación del taller.

Fuente técnica: [Milesight UG56 User Guide, acceso y Network Server](https://resource.milesight.com/milesight/iot/document/ug56-user-guide-en.pdf).

Configurar ahora WireGuard y después continuar con [AM102 y LT](https://github.com/stingray-altronics/ug56-node-red-thingsboard/wiki/ug56-configurar-sensores).

## WireGuard: conectar el UG56 a la VPN Altronics

Realizar este paso al terminar el recorrido del gateway, antes de registrar los sensores. La VPN crea un enlace IP cifrado entre el UG56 y el servidor Altronics; no reemplaza LoRaWAN ni el NS. El instructor entrega un archivo de configuración **de cliente, exclusivo para cada gateway**, generado en el servidor. No usar la configuración del servidor ni compartir el mismo cliente entre empresas.

### Preparar el archivo y reconocer sus bloques

Comprobar acceso a Internet, DNS y hora del UG56. Milesight documenta WireGuard desde firmware 56.0.0.5; verificar que aparezca **Network > VPN > WireGuard**. Abrir el `.conf` con un editor de texto, sin modificarlo. `[Interface]` describe este UG56; `[Peer]` describe el servidor remoto. Guardar el archivo de forma privada: contiene una clave privada.

Ejemplo didáctico, **no utilizable**: direcciones y dominio ficticios; reemplazar todo por el archivo asignado. DNS, MTU, ListenPort y PresharedKey son opcionales y pueden no aparecer.

```ini
[Interface]
PrivateKey = CLAVE_PRIVADA_DEL_CLIENTE
Address = 10.77.0.12/32
DNS = 10.77.0.1
MTU = 1420

[Peer]
PublicKey = CLAVE_PUBLICA_DEL_SERVIDOR
PresharedKey = CLAVE_COMPARTIDA_SI_EXISTE
AllowedIPs = 10.77.0.0/24
Endpoint = vpn.example.invalid:51820
PersistentKeepalive = 25
```

El dominio MQTT de ThingsBoard no determina el endpoint de la VPN. Usar exactamente el host y puerto del archivo Altronics. Si el archivo contiene varios peers o direcciones IPv6 que la interfaz instalada no acepta, pedir al instructor una configuración compatible; no descartar campos sin revisar.

### Copiar los valores de Interface

En **Network > VPN > WireGuard**, abrir una interfaz disponible y activar **Enable**. Usar la tabla para trasladar los valores; los nombres corresponden a la interfaz documentada por Milesight.

| Campo del archivo        | Campo del UG56                       | Qué introducir                                                                                                                                                     |
| ------------------------ | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `[Interface] PrivateKey` | Customized Private Key / Private Key | Activar la opción y pegar la clave del cliente completa, incluidos los signos = finales.                                                                           |
| `[Interface] Address`    | IP Address                           | Dirección VPN del UG56 con prefijo, por ejemplo 10.77.0.12/32. No es su IP Ethernet.                                                                               |
| `[Interface] ListenPort` | Listening Port                       | Puerto local si está indicado. Si falta, conservar un puerto local válido propuesto por el gateway o indicado por el instructor; no confundirlo con Endpoint Port. |
| `[Interface] DNS`        | DNS                                  | Copiar solo si aparece. Si falta, dejar vacío para conservar el DNS de la conectividad normal.                                                                     |
| `[Interface] MTU`        | MTU                                  | Copiar si aparece; si falta, conservar el ajuste predeterminado.                                                                                                   |

La **Public Key de la interfaz** se deriva de su PrivateKey: identifica al UG56. El servidor debe tener registrada esa clave pública de cliente. No pegar aquí la clave pública del servidor ni generar otra clave privada si se va a utilizar el archivo ya emitido.

### Crear el Peer del servidor Altronics

En **Peer Table**, pulsar **+** y asignar un nombre, por ejemplo `Altronics`. Completar y guardar el peer:

| Campo del archivo            | Campo del peer UG56              | Qué introducir                                                                                                                |
| ---------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `[Peer] PublicKey`           | Public Key                       | Clave pública del servidor; no la del propio UG56.                                                                            |
| `[Peer] PresharedKey`        | Preshared Key                    | Copiar si existe. Si no existe, dejar vacío. No es la contraseña web ni Wi-Fi.                                                |
| `[Peer] AllowedIPs`          | Allowed IP                       | Añadir cada red/IP con su prefijo como entrada separada usando +. Conservar todos los valores autorizados del archivo.        |
| `[Peer] Endpoint`            | Endpoint Address / Endpoint Port | Separar host y puerto: vpn.example.invalid y 51820 en el ejemplo. No escribir https\://.                                      |
| `[Peer] PersistentKeepalive` | Keepalive Interval               | Copiar los segundos indicados. Si no aparece, 0 lo desactiva; el instructor puede indicar 25 s para un gateway detrás de NAT. |

Activar **Route Allowed IP** para crear las rutas correspondientes a los destinos autorizados; si la red ya tiene rutas administradas, seguir la indicación del instructor. Guardar el peer y guardar/aplicar la configuración de la interfaz.

**Cómo leer AllowedIPs:** en el ejemplo, solo 10.77.0.0/24 se dirige al túnel. `0.0.0.0/0` incluye todo el tráfico IPv4 y `::/0` todo IPv6: si aparecen, confirmar con el instructor que el servidor está preparado para transportar ese tráfico antes de aplicar. No sustituirlos silenciosamente por otra red. La IP VPN del UG56, las redes remotas y las redes locales deben planificarse sin conflictos.

El archivo puede contener `PostUp`, `PostDown`, `PreUp`, `PreDown` o `Table`, propios de herramientas como wg-quick. No son campos de esta pantalla: pedir al instructor que revise su efecto en rutas o firewall. No pegarlos como claves ni ejecutarlos en el gateway.

### Comprobar el túnel antes de continuar

1. Generar tráfico hacia la **IP VPN del servidor indicada por el instructor** (no asumir que termina en .1), mediante el diagnóstico Ping del gateway, si está permitido.
2. Comprobar un handshake reciente y contadores de tráfico en el servidor Altronics; el instructor puede revisarlos. Consultar también el estado disponible en el firmware del UG56. Una interfaz habilitada no demuestra conexión.
3. Desde un equipo autorizado conectado a la VPN, abrir la interfaz web del UG56 usando su IP VPN y el puerto web configurado. Si Ping está bloqueado, comprobar el servicio autorizado. Verificar también que el acceso local e Internet siguen funcionando.
4. Registrar IP VPN del UG56, hora del handshake y resultado del acceso, **sin copiar claves**. Continuar con los sensores después de esta comprobación.

Si no hay handshake, revisar endpoint, resolución DNS, puerto UDP permitido, clave privada del cliente y clave pública del servidor. Si hay handshake pero no acceso, revisar AllowedIPs, rutas, reglas de firewall y permisos de administración en ambos extremos. Llegar al UG56 no habilita automáticamente acceso a todos los equipos de su LAN; eso requiere rutas y permisos adicionales del servidor. No abrir puertos de administración a Internet para resolverlo.

La VPN no cambia automáticamente el host MQTT ni el flujo Node-RED. La conectividad MQTT local continúa en 127.0.0.1:1883; el recorrido hacia ThingsBoard dependerá de las rutas del archivo autorizado.

Referencias: [Milesight, WireGuard en gateways](https://support.milesight-iot.com/support/solutions/articles/73000646008-how-to-set-up-wireguard-vpn-on-milesight-gateway), [UG56 User Guide, WireGuard](https://resource.milesight.com/milesight/iot/document/ug56-user-guide-en.pdf) y [WireGuard, Quick Start](https://www.wireguard.com/quickstart/).
