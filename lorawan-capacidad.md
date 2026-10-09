# La capacidad depende del tráfico

No existe un número único de dispositivos por gateway. La cantidad de nodos debe evaluarse junto con su frecuencia de reporte, tamaño de payload, SF, distribución de canales, interferencia y necesidad de downlinks.

## Preguntas para dimensionar una red

| Pregunta                                  | Por qué importa                                       |
| ----------------------------------------- | ----------------------------------------------------- |
| ¿Cada cuánto reporta cada nodo?           | Determina cuántos paquetes llegan por hora            |
| ¿Cuántos bytes envía?                     | Afecta el tiempo ocupado por cada paquete             |
| ¿Qué SF necesita?                         | Un SF más alto suele incrementar el tiempo en el aire |
| ¿Se sincronizan los reportes?             | Muchos envíos simultáneos incrementan las colisiones  |
| ¿Cuántos comandos y confirmaciones habrá? | Los downlinks consumen recursos del gateway           |
| ¿Hay varios gateways?                     | Puede mejorar cobertura y diversidad de recepción     |

## Haz una estimación útil

Cuenta paquetes por hora y estima su tiempo en el aire con supuestos explícitos. Distribuye los tiempos de reporte, evita retransmisiones innecesarias y mide pérdidas en una prueba representativa.

El artículo original incluye cálculos ilustrativos de capacidad. Sus máximos teóricos no son una garantía de nodos admitidos en una instalación. Un SF elevado implica paquetes más largos y puede reducir la capacidad de la red.

Consulta el [laboratorio de tiempo en el aire](https://github.com/stingray-altronics/ug56-node-red-thingsboard/wiki/lorawan-lora) y prueba con el tráfico real de tu aplicación.

**Fuente:** [¿Cuántos nodos soporta un gateway LoRaWAN? · Altronics](https://altronics.cl/blog/cuantos-nodos-soporta-un-gateway-lorawan).
