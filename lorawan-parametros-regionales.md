# Alinea región, canales y subbanda

El plan regional define frecuencias, canales y data rates de LoRaWAN. Sensor, gateway y servidor deben utilizar configuraciones compatibles. El nombre de una subbanda no basta: compara sus canales y frecuencias.

## Planilla del Open Lab

La página original ofrece una [planilla de parámetros regionales LoRaWAN (.xlsx)](https://altronics.cl/uploads/parametros-regionales-lorawan.xlsx). Se conserva como recurso externo para consultar su edición vigente.

## Ejemplo AU915

Los 64 canales de uplink de 125 kHz se distribuyen desde 915,2 hasta 927,8 MHz en pasos de 200 kHz. Se agrupan en bloques de ocho; existen además canales de 500 kHz.

| Bloque de canales | Frecuencias de los canales de 125 kHz |
| ----------------- | ------------------------------------- |
| 0–7               | 915,2–916,6 MHz                       |
| 8–15              | 916,8–918,2 MHz                       |
| 16–23             | 918,4–919,8 MHz                       |
| 24–31             | 920,0–921,4 MHz                       |
| 32–39             | 921,6–923,0 MHz                       |
| 40–47             | 923,2–924,6 MHz                       |
| 48–55             | 924,8–926,2 MHz                       |
| 56–63             | 926,4–927,8 MHz                       |

> **Numeración y frecuencias**
>
> Algunas herramientas numeran los bloques desde 0 y otras desde 1. Por ejemplo, el segundo bloque contiene los canales 8–15. La tabla de esta wiki corrige los rangos del material original, contrastándolos con la referencia de The Things Network. La región utilizada en una instalación debe confirmarse en su configuración real.

## Antes de buscar otro problema

1. Comprueba el plan regional del sensor.
2. Comprueba los canales que escucha el gateway.
3. Confirma que el LNS utiliza ese mismo plan.
4. Alinea los canales activos del dispositivo con los del gateway.
5. Valida un join y varios uplinks, sin limitarte al primer paquete recibido.

Continúa con [el error habitual de las subbandas](https://github.com/stingray-altronics/ug56-node-red-thingsboard/wiki/lorawan-subbandas).

**Fuentes:** [Fundamentos · Altronics](https://altronics.cl/iotopenlab/fundamentos), [Frequency Plans · The Things Network](https://www.thethingsnetwork.org/docs/lorawan/frequency-plans/).
