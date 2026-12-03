Paddle OCR (PP-OCRv3) reconoce el texto de la pantalla o de imágenes para los scripts de AutoJs6, completamente sin conexión en el dispositivo. Puede devolver solo el texto o también la confianza y la posición de cada fragmento de texto. Este plugin se divide en 12 paquetes de idioma según la escritura que reconoce, y cada paquete de idioma es un plugin independiente.

### Primeros pasos

1. Compruebe que este plugin está activado en el centro de plugins de AutoJs6.
2. Llame a `ocr.paddle()` en un script para reconocer la pantalla actual, o a `ocr.paddle("ruta/a/la/imagen")` para reconocer un archivo de imagen; vea los ejemplos más abajo.

### Uso en scripts

Reconocer el texto de la pantalla actual y devolver un array de cadenas (la primera ejecución solicita el permiso de captura de pantalla):

```js
let texts = ocr.paddle();
console.log(texts);
```

Reconocer el texto de un archivo de imagen:

```js
let texts = ocr.paddle("./test.png");
console.log(texts);
```

Use `detect` cuando también se necesiten la confianza y la posición; cada resultado contiene el texto, su confianza y su rectángulo delimitador:

```js
let results = ocr.paddle.detect("./test.png");
results
    .filter((o) => o.confidence >= 0.8)
    .forEach((o) => console.log(o.text, o.bounds));
```

- El paquete de chino simplificado (predeterminado) también reconoce letras inglesas y dígitos. Para reconocer chino tradicional, japonés, coreano, árabe y otras escrituras, instale el paquete de idioma correspondiente.
- Cuando hay varios plugins de Paddle OCR instalados (incluidos varios paquetes de idioma), el que se usa de forma predeterminada se ajusta en "Prioridad de variante" en la pantalla de ajustes de este plugin; también se puede indicar un paquete de idioma en cada llamada con `profile`, por ejemplo `ocr.paddle("./test.png", { profile: "ja" })`.
- Los valores de `profile` incluyen `zh`, `en`, `zh-hant`, `ja`, `ko` y `arabic`; la lista completa está en la [página del proyecto](https://github.com/SuperMonster003/AutoJs6-Plugin-Paddle-OCR-PP-OCRv3).
- Con `useCls: true` primero se determina la orientación del texto, de modo que también se lee el texto girado 180 grados; el reconocimiento tarda un poco más.

### Requisitos

- Android 7.0 o posterior y AutoJs6 6.8.0 o posterior.
- Para reconocer la pantalla hay que permitir que AutoJs6 capture la pantalla.

Para más usos, como las regiones de reconocimiento y el filtrado de resultados, consulte el capítulo [Optical Character Recognition (OCR)](https://supermonster003.github.io/AutoJs6-Documentation/#/ocr) de la documentación de AutoJs6.
