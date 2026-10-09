# Importación y puesta en marcha de Node-RED

Los archivos públicos están en [Descargas v4](https://github.com/stingray-altronics/ug56-node-red-thingsboard/wiki/ug56-descargas-v4). Las credenciales locales se entregan por un canal privado; los marcadores de esta wiki no son contraseñas válidas.

## Editor, asistente y flujo generado: revisión v4

Esta guía utiliza la revisión v4: **completar el asistente, descargar JSON, importar en el editor y pulsar Deploy**. La pantalla prepara un archivo privado en el navegador; no aplica cambios en vivo ni muestra el estado de conexión de los brokers. No se necesita SSH ni editar `settings.js` para esta configuración.

1. Acceder a APP / Node-RED del UG56 y exportar un respaldo privado del flujo actual. Instalar `@flowfuse/node-red-dashboard` desde Manage palette si aún no está disponible. Comprobar antes compatibilidad de Node.js, Node-RED y firmware.

2. Importar únicamente `UG56-Configurator-v4.json` y hacer Deploy. Este archivo contiene el asistente y la plantilla de transporte que utilizará para generar el resultado.

3. Abrir `/ug56-configurator-v4/setup` en el mismo origen y puerto que Node-RED; conservar cualquier prefijo HTTP propio de la instalación.

4. Añadir una fila por equipo con DevEUI, modelo, aplicación LNS y FPort. Para varias aplicaciones, usar `application/+/device/+/rx`. Dejar downlinks reales desactivados al comenzar.

5. MQTT local: `127.0.0.1:1883`, sin TLS; usuario `USUARIO_MQTT_LOCAL`, contraseña `CLAVE_MQTT_LOCAL`. Revisar la transmisión MQTT del LNS.

6. ThingsBoard: `altronics.app:8883`, TLS, token del gateway lógico como usuario y contraseña vacía. En el taller, desactivar verificación del certificado del servidor; no cargar certificados de cliente. QoS 1. El gateway lógico y su token se obtienen siguiendo la sección de ThingsBoard.

7. Revisar los datos y marcar la confirmación de archivo privado. Pulsar **Descargar flujo configurado**. Guardar `UG56-configured-v4.private.json`; contiene las credenciales en texto claro. No subirlo a GitHub ni a la wiki.

8. En el editor, deshabilitar el transporte anterior e importar el archivo descargado. Si ya existe transporte v4, reemplazar los nodos existentes, sin crear otra copia. Revisar las variables de la pestaña y las dos conexiones MQTT; pulsar **Deploy**.

9. Comprobar las conexiones en los nodos MQTT del editor, un uplink nuevo y la telemetría en ThingsBoard. Probar RPC en simulación. La descarga por sí sola no confirma conexión ni actuación.

`UG56-Transport-v4-template.json` es una referencia sin credenciales, con registro vacío y deshabilitada: no es necesario importarla aparte. El archivo generado contiene el transporte configurado y habilitado. No ejecutar dos versiones del transporte a la vez.

**Comprobación:** Asistente importado, JSON privado generado e importado, Deploy realizado y telemetría comprobada.

## Variables de entorno: dónde están y cómo cambiarlas

Son ajustes de la pestaña del flujo, **no son nodos Function ni nodos que deban arrastrarse al lienzo**. Permiten adaptar el mismo flujo a los equipos y a la aplicación de la empresa.

1. Hacer doble clic en la pestaña del flujo, en la parte superior del editor:

   `Open Lab UG56 MQTT - Import v4`.

2. Buscar **Environment variables** en sus propiedades.

3. Localizar la variable por su nombre exacto y cambiar el valor conservando el tipo indicado abajo.

4. Pulsar **Done** y después **Deploy**. El cambio se aplica al transporte desplegado. Si después genera otro archivo con el asistente, cargue primero una exportación v4 actualizada para no recuperar valores antiguos.

Las funciones leen estos ajustes con `env.get("ENABLE_DOWNLINK")`, por ejemplo. En v4 son variables reales de la pestaña: el asistente las escribe en el JSON que se importa. Las credenciales se guardan en las configuraciones MQTT de Node-RED al desplegar. No hay una capa de ajustes en vivo que prevalezca sobre estas variables.

Fuente técnica: [Node-RED, variables de entorno](https://nodered.org/docs/user-guide/environment-variables).

| Variable            | Tipo     | Significado                                                                                                             |
| :------------------ | :------- | :---------------------------------------------------------------------------------------------------------------------- |
| `DEVICE_REGISTRY`   | JSON     | Una entrada por DevEUI, con modelo, aplicación y FPort. Se usa para registro inicial, estados LT y autorización de RPC. |
| `LNS_UPLINK_TOPIC`  | Texto    | Suscripción a uplinks. Para una aplicación: `application/2/device/+/rx`. Para varias: `application/+/device/+/rx`.      |
| `ENABLE_DOWNLINK`   | Booleano | `false`: simular. `true`: publicar comandos. Cambiar y desplegar no reenvía solicitudes anteriores.                     |
| `STATE_MAX_AGE_S`   | Número   | Antigüedad máxima del estado de cada salida para get; inicial 900 s. No es el intervalo del sensor ni el timeout RPC.   |
| `MIN_COMMAND_GAP_S` | Número   | Pausa mínima entre escrituras al mismo dispositivo; inicial 2 s. No bloquea comandos a otros equipos.                   |

El registro sustituye las variables antiguas de DevEUI, ID de aplicación downlink y FPort LT. No es necesario crear una variable por dispositivo.

Si el LT reporta cada 300 segundos, 900 segundos permite tolerar reportes perdidos. Elegir un margen sobre el intervalo real, por ejemplo dos o tres intervalos, según la antigüedad aceptable. Aumentarlo permite aceptar datos más antiguos; no provoca un nuevo uplink. El timeout RPC del widget es independiente y se expresa en milisegundos.

## Lectura del recorrido

El conversor genérico acepta cualquier DevEUI válido y su objeto decodificado. Conserva campos escalares y añade metadatos sin sobrescribir claves del codec. Publica registro antes de telemetría. La reconexión registra los dispositivos descubiertos y todos los incluidos en el registro. El adaptador LT guarda cada salida por DevEUI y añade booleanos para el dashboard. El nodo de registro resuelve el destino RPC; el helper de control o de intervalo genera bytes. El emisor genérico valida, aplica deduplicación y publica la envoltura MQTT con el FPort y la aplicación del destino. Las respuestas RPC vuelven por la conexión ThingsBoard.

Los nodos Catch y Debug muestran errores de estructura. Si MQTT in local no entrega `object`, revisar el codec. No inventar temperatura o estado por defecto. Activar el Debug completo del nodo de entrada para comparar con las muestras.

## Añadir un modelo sin modificar el conversor

El nodo **Uplink generico: object a ThingsBoard** utiliza el DevEUI como identidad y copia los campos de `object`. No contiene una lista de modelos ni restringe el uplink al AM102 y al LT. El registro sirve para precargar equipos y habilitar sus RPC; no limita la telemetría genérica.

1. Registrar el nuevo dispositivo en el LNS y asignar el codec de su modelo.

2. Verificar DevEUI y `object` en MQTT in local. Se admiten los alias `deveui`, `devEUI` y `eui`, en la raíz o en una envoltura JSON dentro de `msg.payload`.

3. Esperar un uplink válido: el flujo registra su DevEUI en minúsculas y envía la telemetría. Añadir las nuevas claves al dashboard.

Números, booleanos y cadenas conservan sus nombres y tipos, incluidos cero y falso. Objetos y listas anidados se envían como texto JSON bajo su clave original; para graficar sus elementos se necesita un mapeo adicional. Se omiten null y valores no publicables. No se calculan unidades ni se adivina el significado de las mediciones.

El conversor no es un decoder universal. Si falta `object`, está vacío o no es válido, se emite un error: revisar el codec. Una envoltura aplanada debe adaptarse a `object` antes del conversor. Los dispositivos descubiertos se recuerdan en contexto de flujo; con memoria predeterminada, después de un reinicio se redescubren con sus siguientes uplinks.

El nodo **Estados LT por dispositivo y salida** conserva la lógica específica de relés y salidas digitales. Para telemetría genérica puede puentearse conectando el conversor directamente a MQTT. Mantenerlo para los controles del LT. Los downlinks siguen requiriendo el protocolo específico de cada modelo.

## Registro: añadir varios LT y AM102

`DEVICE_REGISTRY` contiene un objeto JSON cuyas claves son los DevEUI. Las plantillas v4, tanto pública como local, comienzan con un registro vacío. Añadir los equipos de su empresa desde el asistente o editar esta variable en el editor. Ejemplo con identificadores ficticios:

```json
{
  "0011223344556601": {
    "model": "LT22222", "applicationId": "2", "fPort": 2
  },
  "0011223344556602": {
    "model": "LT22222", "applicationId": "7", "fPort": 2,
    "stateMaxAgeS": 1800
  },
  "0011223344556603": {
    "model": "AM102", "applicationId": "2", "fPort": 85
  }
}
```

1. Registrar cada sensor en el LNS con sus propias claves OTAA y codec.

2. Añadir una entrada al JSON, sustituyendo el DevEUI ficticio por los 16 caracteres del equipo. El modelo debe ser `LT22222` o `AM102`.

3. Colocar el ID de aplicación en `applicationId` y el puerto de comandos en `fPort`. El campo opcional `stateMaxAgeS` sustituye la antigüedad general para ese LT; omitirlo para usar `STATE_MAX_AGE_S`.

4. Revisar que `LNS_UPLINK_TOPIC` incluye esas aplicaciones. Para varias, usar:

   `application/+/device/+/rx`

   El registro no amplía automáticamente esta suscripción.

5. Desplegar y pulsar **Registrar dispositivos conocidos**. Crear el alias y los controles del nuevo hijo en ThingsBoard, usando su DevEUI en minúsculas como nombre.

Cada LT conserva sus estados y timestamps por salida; las escrituras tienen deduplicación y separación temporal por dispositivo. No se necesitan variables adicionales ni copias completas del flujo.

Para telemetría solamente, basta registrar el equipo en el LNS y recibir su primer uplink válido: el conversor también acepta dispositivos fuera del registro. Para RPC sí se exige una entrada válida. Modelos nuevos necesitan su encoder de downlink; el emisor común puede mantenerse.
