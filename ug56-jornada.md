# El laboratorio y la jornada

![Altronics](https://raw.githubusercontent.com/wiki/stingray-altronics/ug56-node-red-thingsboard/assets/wiki/ug56/assets/logo-altronics.png)

> Revisión v4 · Octubre de 2026 · Guía en español. Lab 1 es solo teoría; toda configuración comienza en Lab 2.

LNS significa **LoRaWAN Network Server**. En esta guía usamos **Network Server** o **NS**, como Milesight. Los identificadores del código y nombres de archivos se conservan.

## Objetivos y alcance

La práctica integra una red privada LoRaWAN con un tablero de supervisión. El AM102 aporta temperatura, humedad y batería. El LT-22222-L permite actuar sobre RO1, RO2, DO1 y DO2. No se realizan ejercicios con entradas analógicas, entradas digitales ni contadores, aunque el codec pueda reportarlas.

Los ejemplos usan mensajes reales recibidos por MQTT local. Archivos de referencia:

`AM102-uplink-v2.json` y `LT22222-uplink-v2.json`.

| Equipo o servicio    | Trabajo en el laboratorio                                                |
| :------------------- | :----------------------------------------------------------------------- |
| AM102                | Genera las mediciones ambientales.                                       |
| LT-22222-L           | Recibe órdenes y reporta el estado de sus salidas.                       |
| UG56                 | Recibe y transmite las tramas de radio. Aloja el NS Milesight.           |
| NS embebido          | Registra dispositivos, gestiona sesiones y procesa los datos con codecs. |
| MQTT local           | Conecta Node-RED con el NS dentro del UG56.                              |
| Node-RED             | Adapta la información y las órdenes a cada interfaz.                     |
| ThingsBoard CE 3.5.0 | Presenta mediciones y permite solicitar cambios de salida.               |

## Programa del día: 08:45 a 17:40

| Horario     | Actividad                                                     |
| :---------- | :------------------------------------------------------------ |
| 08:45–09:00 | Inicio: claves de acceso y cuentas ThingsBoard.               |
| 09:00–10:15 | Lab 1: teoría, arquitectura LoRaWAN y parámetros regionales.  |
| 10:15–10:30 | Recarga: café, Game IOTK y espacio Teltonika.                 |
| 10:30–10:45 | Demostración 1: medición IoT y NB-IoT en la nube.             |
| 10:45–13:00 | Lab 2: abrir los kits, configurar y comprobar datos en el NS. |
| 13:00–14:30 | Almuerzo.                                                     |
| 14:30–14:45 | Demostración 2: ThingsBoard Energy.                           |
| 14:45–15:45 | Lab 3: MQTT, Node-RED y dashboard en ThingsBoard.             |
| 15:45–16:15 | Descanso y café.                                              |
| 16:15–17:30 | Lab 4: controlar relés y salidas digitales desde la nube.     |
| 17:30–17:40 | Conclusiones y cierre.                                        |
