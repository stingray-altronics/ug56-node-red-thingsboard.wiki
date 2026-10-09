# Asistente v4: guardar, modificar y retirar la pantalla

## Qué guarda cada paso

Formulario.\
Vive en el navegador. Recargar o cerrar la página pierde sus valores. No modifica los brokers ni las variables del transporte activo.

Descarga.\
Produce un JSON privado con el transporte, las variables y credenciales introducidas. No realiza conexiones ni despliega nodos.

Importar y Deploy.\
Node-RED aplica el flujo y guarda las variables y credenciales mediante su almacenamiento habitual. No requiere contexto persistente adicional ni acceso SSH.

El archivo privado descargado contiene secretos en texto claro, aunque Node-RED utilice posteriormente su almacén nativo de credenciales. No publicarlo. Los estados recibidos, equipos descubiertos y memoria de deduplicación siguen siendo temporales: después de un reinicio esperar un uplink nuevo para consultar estados RO/DO.

## Cambiar ajustes sin duplicar el transporte

1. Si el asistente está deshabilitado, habilitar su pestaña y hacer Deploy. Abrir la ruta del configurador v4.

2. Usar **Cargar ajustes de un JSON v4** con una exportación actual del transporte o con el último archivo privado generado. Solo se extraen ajustes: el asistente no incorpora código Function del archivo cargado.

3. Volver a introducir usuario/token y contraseñas: no se recuperan desde el archivo. Un campo vacío aquí no conserva una contraseña anterior. Revisar registro, topic, downlinks, edad máxima, pausa, host, puerto y TLS.

4. Descargar un nuevo archivo privado e importarlo reemplazando los nodos v4 existentes. No importar una copia con IDs nuevos. Si el editor no permite reemplazar, respaldar y retirar la pestaña de transporte v4 y sus configuraciones MQTT/TLS no utilizadas antes de importar la nueva.

5. Revisar los cambios, hacer Deploy y comprobar conexión y telemetría. No enviar RPC durante la sustitución. Esperar un estado recibido reciente antes de usar métodos get.

Para un cambio pequeño, como `ENABLE_DOWNLINK`, también puede editar la variable de la pestaña, Done y Deploy. Mantener una exportación actualizada antes de volver al asistente.

## Apagar el asistente después de configurar

1. Comprobar telemetría y RPC con el transporte v4; el botón de descarga no es una prueba de funcionamiento.

2. Deshabilitar solo **Open Lab · Configurador v4** y pulsar Deploy. Mantener habilitado **Open Lab UG56 MQTT - Import v4**.

3. Verificar que la telemetría y los RPC siguen funcionando. Deshabilitar la pestaña detiene el asistente; no equivale a un control de acceso. Para retirar completamente su interfaz, eliminar su pestaña y configuraciones de dashboard no utilizadas.

4. Guardar el respaldo privado fuera de carpetas públicas. Para GitHub o wiki, utilizar exclusivamente los JSON públicos sin credenciales.

La pantalla no tiene autenticación propia. Utilizar el acceso de red autorizado para el taller. No confundir la protección del editor con la del dashboard.

Fuente técnica: [FlowFuse Dashboard 2, ui-template](https://dashboard.flowfuse.com/nodes/widgets/ui-template.html).

Fuente técnica: [Node-RED, importar y exportar](https://nodered.org/docs/user-guide/editor/workspace/import-export).
