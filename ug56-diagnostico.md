# Diagnóstico y ejercicio final

| Síntoma                         | Qué revisar primero                                                                             |
| :------------------------------ | :---------------------------------------------------------------------------------------------- |
| No existe join                  | AU915, canales 8–15, claves OTAA, DevEUI y antena.                                              |
| Hay join, no hay valores        | Esperar reporte y comprobar codec/modelo en el LNS.                                             |
| Uplink en LNS, nada en Node-RED | LNS habilitado, MQTT in local, filtros y Debug completo.                                        |
| Error “Falta object”            | Revisar el codec del LNS y el mensaje completo de MQTT in local.                                |
| No conecta a ThingsBoard        | Host y puerto MQTT, token del gateway, TLS y hora del equipo.                                   |
| No aparecen hijos               | Gateway habilitado y publicación en `v1/gateway/connect`; nombres DevEUI.                       |
| Dashboard sin datos             | Alias correcto y ventana temporal. Las muestras conservan su fecha de captura.                  |
| RPC no llega                    | Seleccionar el hijo LT y registrarlo mediante Gateway API. Revisar la suscripción RPC.          |
| RPC indica simulación           | Cambiar `ENABLE_DOWNLINK` después del ensayo manual.                                            |
| RPC preparado, sin actuación    | Payload dinámico, MQTT out local, EUI, FPort, clase C y registro de paquetes.                   |
| DO reporta H y LED apagado      | Corresponde a salida liberada. Sin carga puede flotar; no significa que suministre una tensión. |
| Consulta de estado antigua      | Esperar uplink reciente y revisar intervalo frente a `STATE_MAX_AGE_S`.                         |
| Segundo comando rechazado       | Esperar dos segundos y usar una nueva solicitud RPC.                                            |

## Ejercicio de cierre

Sin copiar un flujo nuevo, cada empresa debe:

1. Identificar ambos equipos por DevEUI y mostrar la temperatura del AM102.

2. Activar y desactivar RO1 y RO2 desde ThingsBoard.

3. Activar y liberar DO1 y DO2; explicar por qué activar equivale a L.

4. Mostrar el dato de estado recibido después de una orden y explicar la diferencia con la respuesta RPC.

5. Diagnosticar una consulta de estado antiguo o un filtro incorrecto en una copia de prueba.

**Comprobación:** Registre cada salida comprobada, la hora del uplink y el indicador observado en su hoja de evidencias.

Al finalizar, dejar relés abiertos y DO liberadas, comprobar que los cuatro indicadores están apagados, exportar el flujo de la empresa y guardar la ficha. Conservar las credenciales en el entorno autorizado del laboratorio.
