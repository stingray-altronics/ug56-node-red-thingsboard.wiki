# El sensor transmite, pero el gateway no escucha

Un gateway típico de ocho canales escucha un subconjunto del plan regional. Si un nodo transmite por canales fuera de ese subconjunto, algunos paquetes no llegarán. Esto explica conexiones que parecen funcionar al principio y después pierden datos.

## Qué revisar

Compara región, lista de canales y máscara de canales de sensor, gateway y LNS. No te bases solo en la etiqueta «subbanda 2»: la numeración puede cambiar entre herramientas.

El artículo original muestra un ejemplo Dragino con el comando `AT+CHE=2`. Ese comando pertenece al equipo y firmware del ejemplo; consulta el manual del dispositivo antes de aplicarlo. En Milesight, utiliza los ajustes disponibles en la herramienta de configuración del modelo.

## Cómo comprobar el resultado

Recibe varios uplinks consecutivos, registra sus frecuencias y comprueba que pertenecen a los canales habilitados. Si siguen faltando paquetes, revisa señal, interferencia, contadores y decodificación.

**Fuente:** [El error más común de los que se inician en LoRaWAN · Altronics](https://altronics.cl/blog/el-error-mas-comun-de-los-que-se-inician-en-lorawan).
