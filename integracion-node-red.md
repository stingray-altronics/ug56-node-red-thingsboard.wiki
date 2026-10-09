# Programa conectando nodos

Node-RED es una herramienta visual para conectar dispositivos, APIs y servicios. Su editor funciona en el navegador; su motor de ejecución se basa en Node.js. Los flujos se guardan como JSON, lo que facilita importarlos, exportarlos y llevar un historial de cambios.

## Editor y arquitectura

- **Paleta:** nodos disponibles para arrastrar al espacio de trabajo.
- **Flujo:** nodos y conexiones que definen el recorrido de los mensajes.
- **Editor:** interfaz para configurar cada nodo y organizar pestañas y grupos.
- **Runtime:** ejecuta el flujo después de pulsar **Deploy**.

Los casos habituales incluyen pasarelas MQTT, transformación de sensores, automatización, servicios HTTP e integración de sistemas. Los nodos de la biblioteca amplían sus funciones; los subflows permiten reutilizar lógica.

## JavaScript esencial

| Tipo              | Ejemplo               |
| ----------------- | --------------------- |
| String            | `"Hola"`              |
| Number            | `23.5`                |
| Boolean           | `true`                |
| Object            | `{temperatura: 23.5}` |
| Array             | `[1, 2, 3]`           |
| Ausencia de valor | `null`, `undefined`   |

Usa `let` para variables que cambian y `const` para referencias que no se reasignan. Operadores comunes: `+`, `-`, `*`, `/`, `%`; comparaciones `===`, `!==`, `<`, `>`; lógica `&&`, `||`, `!`.

```js
let contador = 0;
contador += 1;
const multiplicar = (a, b) => a * b;
const sensor = {nombre: 'AM102', temperatura: 23.5};
const mensaje = `Sensor ${sensor.nombre}: ${sensor.temperatura} °C`;
```

Los *template literals* usan backticks y `${expresion}` para insertar valores. También admiten texto multilínea. Para serializar datos como JSON, utiliza `JSON.stringify` en lugar de construir manualmente un texto con valores interpolados.

Los objetos contienen pares clave–valor: `sensor.temperatura` y `sensor['temperatura']` acceden a una propiedad. Los arrays son listas ordenadas y su primer índice es 0; `push`, `pop` y `forEach` son operaciones habituales.

## JSON y objetos JavaScript

JSON es un formato de texto. Un objeto JavaScript es un valor que el runtime puede procesar directamente. JSON requiere comillas dobles en claves y strings; no admite funciones, comentarios, `undefined` ni comas finales.

```json
{
  "dispositivo": "sensor_temp",
  "lecturas": {"temperatura": 23.5, "humedad": 45.2},
  "activo": true
}
```

```js
const texto = JSON.stringify({temperatura: 23.5});
const datos = JSON.parse(texto);
```

El nodo **JSON** convierte entre texto JSON y objetos. Es especialmente útil al recibir mensajes MQTT o respuestas HTTP. Comprueba el tipo de `msg.payload` antes de intentar acceder a sus propiedades.

## Mensajes entre nodos

Los mensajes son objetos JavaScript. Su propiedad principal suele ser `payload`; pueden incluir `topic`, `_msgid`, marcas de tiempo y otras propiedades.

```json
{
  "_msgid": "ejemplo-01",
  "payload": 23.5,
  "topic": "sensor/temperatura",
  "unidad": "C"
}
```

Un nodo de entrada crea un mensaje, los nodos intermedios lo transforman y los nodos de salida lo publican o muestran. Conserva las propiedades que necesitan los pasos siguientes. No dependas de una referencia de objeto compartida entre ramas: Node-RED utiliza clonación en varias rutas de envío.

## Tu primer flujo

1. Añade un nodo **Inject** con payload numérico `23.5`.
2. Conéctalo a un nodo **Function** con el código de abajo.
3. Conecta la salida a **Debug** y configura la visualización del mensaje completo.
4. Pulsa **Deploy** y después activa Inject.
5. Comprueba que `payload` pasa a `74.3` y la unidad a `Fahrenheit`.

```js
// Código que se pega directamente en un nodo Function.
if (typeof msg.payload !== 'number' || !Number.isFinite(msg.payload)) {
  node.error('El payload debe ser un número finito', msg);
  return null;
}
msg.payload = msg.payload * 1.8 + 32;
msg.unidad = 'Fahrenheit';
msg.timestamp = new Date().toISOString();
return msg;
```

## Contexto y salidas

`context.get/set` mantiene datos del nodo; `flow.get/set`, de la pestaña; `global.get/set`, del runtime. La persistencia depende del almacenamiento de contexto configurado.

`return null` detiene el envío. En un nodo con dos salidas, `return [msg1, msg2]` dirige mensajes a cada una. Para operaciones asíncronas utiliza `node.send` y completa el procesamiento con `node.done` cuando corresponda.

```js
// Function configurado con dos salidas.
const {temperatura, humedad} = msg.payload;
return [
  {...msg, payload: temperatura, tipo: 'temperatura'},
  {...msg, payload: humedad, tipo: 'humedad'},
];
```

## Patrones de integración

| Patrón               | Nodos o comportamiento                                           |
| -------------------- | ---------------------------------------------------------------- |
| Secuencial           | Inject → HTTP Request → JSON → Function → Debug                  |
| Bifurcación          | Enviar un mensaje a distintas ramas o salidas                    |
| Filtrado             | Switch o Function descarta mensajes que no cumplen una condición |
| Agregación           | Join reúne mensajes relacionados                                 |
| Cambio simple        | Change modifica, elimina o mueve propiedades                     |
| Lógica personalizada | Function valida y transforma datos                               |

Para un sensor MQTT: **MQTT in → JSON → transformación → visualización**. En el taller, el flujo añade registro de dispositivos, estado y envío a ThingsBoard.

## Buenas prácticas

Valida entradas y maneja errores. Nombra los nodos según su función, documenta la estructura esperada del mensaje, agrupa funciones relacionadas y utiliza pestañas o subflows para organizar el proyecto. Mantén la lógica enfocada y respalda tus flujos antes de reemplazarlos.

**Material original:** [Introducción a Node-RED · Altronics](https://altronics.cl/iotopenlab/intronodered). **Referencias:** [Mensajes](https://nodered.org/docs/user-guide/messages), [Function](https://nodered.org/docs/user-guide/writing-functions), [Cookbook](https://cookbook.nodered.org/), [Biblioteca de flujos](https://flows.nodered.org/).
