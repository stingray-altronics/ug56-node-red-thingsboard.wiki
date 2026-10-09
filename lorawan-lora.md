# De los bits a las ondas

Un sensor mide «23 °C». Para cruzar el aire, ese dato debe convertirse en una señal electromagnética. **LoRa define cómo representar y recuperar información mediante radio**; LoRaWAN añade las reglas y funciones de red.

LoRa también puede utilizarse punto a punto sin una red LoRaWAN. En ese caso, la aplicación define el significado de los mensajes y cómo gestionarlos.

## Chirps: barridos de frecuencia

LoRa utiliza una variante de **Chirp Spread Spectrum (CSS)**. Un chirp recorre un intervalo de frecuencias de forma controlada, como un silbido que pasa de grave a agudo. La frecuencia central indica dónde está situado el canal; el ancho de banda indica cuánto espacio ocupa el barrido.

En un gráfico de frecuencia frente al tiempo, una línea ascendente significa una frecuencia creciente, no una mayor potencia.

## Símbolos y desplazamiento

Para representar valores distintos se usan versiones desplazadas de un chirp. Cuando el barrido llega al borde superior de la banda, continúa desde el inferior. Cada patrón enviado durante un intervalo es un **símbolo**.

Con SF7 existen 2⁷ = 128 posiciones posibles. Cada símbolo representa SF bits de la secuencia codificada, pero el paquete incluye redundancia y estructura además de los datos de la aplicación. **SF no es el número de repeticiones del mensaje.**

El receptor compara la señal con una referencia. El *dechirping* combina el chirp recibido con un barrido contrario, convirtiendo el desplazamiento ideal en un tono. El análisis de frecuencias permite identificarlo; el receptor real también resuelve sincronización y errores de frecuencia.

## Los cuatro ajustes principales

| Parámetro                 | Qué controla                                           | Qué ocurre al aumentarlo                                                      |
| ------------------------- | ------------------------------------------------------ | ----------------------------------------------------------------------------- |
| SF · Factor de expansión  | Posibilidades y duración de un símbolo para un BW dado | Símbolos más largos; normalmente mejora la sensibilidad y reduce la velocidad |
| BW · Ancho de banda       | Intervalo de frecuencias recorrido                     | Símbolos más cortos, mayor velocidad y normalmente menor sensibilidad         |
| CR · Tasa de codificación | Redundancia para corregir errores                      | Pasar de 4/5 a 4/8 añade protección y alarga el paquete                       |
| Potencia TX               | Potencia entregada por el transmisor                   | Puede mejorar el enlace, con mayor consumo; no acelera los símbolos           |

Estas tendencias mantienen las demás condiciones iguales. Las opciones disponibles dependen del equipo y del plan de frecuencias.

## Experimenta: tiempo en el aire

Compara SF, BW y CR para observar el mismo mensaje de **20 bytes**:

Comparacion para una carga LoRa de **20 bytes**, con preambulo de 8 simbolos, cabecera explicita y CRC.

| SF   | BW (kHz) | CR  | Simbolo (ms) | Paquete (ms) |
| ---- | -------- | --- | ------------ | ------------ |
| SF7  | 125      | 4/5 | 1.024        | 56.576       |
| SF7  | 125      | 4/8 | 1.024        | 78.080       |
| SF7  | 250      | 4/5 | 0.512        | 28.288       |
| SF7  | 250      | 4/8 | 0.512        | 39.040       |
| SF7  | 500      | 4/5 | 0.256        | 14.144       |
| SF7  | 500      | 4/8 | 0.256        | 19.520       |
| SF8  | 125      | 4/5 | 2.048        | 102.912      |
| SF8  | 125      | 4/8 | 2.048        | 139.776      |
| SF8  | 250      | 4/5 | 1.024        | 51.456       |
| SF8  | 250      | 4/8 | 1.024        | 69.888       |
| SF8  | 500      | 4/5 | 0.512        | 25.728       |
| SF8  | 500      | 4/8 | 0.512        | 34.944       |
| SF9  | 125      | 4/5 | 4.096        | 185.344      |
| SF9  | 125      | 4/8 | 4.096        | 246.784      |
| SF9  | 250      | 4/5 | 2.048        | 92.672       |
| SF9  | 250      | 4/8 | 2.048        | 123.392      |
| SF9  | 500      | 4/5 | 1.024        | 46.336       |
| SF9  | 500      | 4/8 | 1.024        | 61.696       |
| SF10 | 125      | 4/5 | 8.192        | 370.688      |
| SF10 | 125      | 4/8 | 8.192        | 493.568      |
| SF10 | 250      | 4/5 | 4.096        | 185.344      |
| SF10 | 250      | 4/8 | 4.096        | 246.784      |
| SF10 | 500      | 4/5 | 2.048        | 92.672       |
| SF10 | 500      | 4/8 | 2.048        | 123.392      |
| SF11 | 125      | 4/5 | 16.384       | 741.376      |
| SF11 | 125      | 4/8 | 16.384       | 987.136      |
| SF11 | 250      | 4/5 | 8.192        | 329.728      |
| SF11 | 250      | 4/8 | 8.192        | 428.032      |
| SF11 | 500      | 4/5 | 4.096        | 164.864      |
| SF11 | 500      | 4/8 | 4.096        | 214.016      |
| SF12 | 125      | 4/5 | 32.768       | 1318.912     |
| SF12 | 125      | 4/8 | 32.768       | 1712.128     |
| SF12 | 250      | 4/5 | 16.384       | 659.456      |
| SF12 | 250      | 4/8 | 16.384       | 856.064      |
| SF12 | 500      | 4/5 | 8.192        | 329.728      |
| SF12 | 500      | 4/8 | 8.192        | 428.032      |

Consulta SF8, compara el doble de ancho de banda y luego CR 4/8. SF y BW cambian la duración del símbolo; CR cambia cuántos símbolos necesita el paquete.

La relación básica es `T_símbolo = 2^SF / BW`, con BW en Hz y el resultado en segundos. Con SF7 y 125 kHz: `128 / 125000 = 1,024 ms`. Subir SF en uno duplica la duración del símbolo, aunque la duración total del paquete no tiene por qué duplicarse exactamente.

El cálculo utiliza el modelo SX1276: preámbulo de 8 símbolos, cabecera explícita, CRC activo y optimización de baja tasa cuando el símbolo supera 16 ms. No incluye retransmisiones, pausas ni bytes adicionales de LoRaWAN. El caso SF12, BW 125 kHz y CR 4/5 da **1.318,912 ms**, frente a **56,576 ms** con SF7.

## Anatomía de un paquete

**Preámbulo y sincronización → cabecera → datos codificados → CRC.** El preámbulo permite detectar y alinear el receptor. La cabecera describe el paquete; puede omitirse en modo implícito si ambos extremos conocen la configuración.

La corrección de errores intenta recuperar información dañada mediante redundancia. El CRC detecta errores; por sí solo no los corrige ni autentica al remitente. Los extremos deben usar frecuencia, BW, SF y formato compatibles.

## Alcance, RSSI y SNR

Reconocer un patrón débil requiere tiempo. LoRa puede decodificar señales por debajo del ruido medido en el ancho de banda del receptor en determinadas condiciones. El costo es ocupar más el canal y consumir más energía por mensaje.

- **RSSI**, normalmente en dBm, indica potencia recibida. −100 dBm representa menos potencia que −80 dBm.
- **SNR**, en dB, compara señal y ruido; puede ser negativo en una recepción LoRa válida.
- Antenas, altura, obstáculos, ruido e interferencia afectan el enlace. Un SF no equivale a una distancia fija.
- Las colisiones siguen existiendo, incluso entre señales con distintos SF.

**Fuente:** [LoRa por dentro · Altronics](https://altronics.cl/iotopenlab/lora). Allí se encuentran las ilustraciones y el modelo de desplazamiento de chirps del tutorial original.
