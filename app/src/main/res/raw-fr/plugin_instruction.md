Paddle OCR (PP-OCRv3) reconnaît le texte affiché à l'écran ou contenu dans des images pour les scripts AutoJs6, entièrement hors ligne sur l'appareil. Il peut renvoyer le texte seul, ou aussi la confiance et la position de chaque fragment de texte. Ce plugin est proposé en 12 paquets de langue selon l'écriture à reconnaître, et chaque paquet de langue est un plugin distinct.

### Prise en main

1. Vérifiez que ce plugin est activé dans le centre des plugins d'AutoJs6.
2. Appelez `ocr.paddle()` dans un script pour reconnaître l'écran actuel, ou `ocr.paddle("chemin/vers/image")` pour reconnaître un fichier image; voir les exemples ci-dessous.

### Utilisation dans les scripts

Reconnaître le texte de l'écran actuel et renvoyer un tableau de chaînes (la première exécution demande l'autorisation de capture d'écran):

```js
let texts = ocr.paddle();
console.log(texts);
```

Reconnaître le texte d'un fichier image:

```js
let texts = ocr.paddle("./test.png");
console.log(texts);
```

Utilisez `detect` lorsque la confiance et la position sont aussi nécessaires; chaque résultat contient le texte, sa confiance et son rectangle englobant:

```js
let results = ocr.paddle.detect("./test.png");
results
    .filter((o) => o.confidence >= 0.8)
    .forEach((o) => console.log(o.text, o.bounds));
```

- Le paquet chinois simplifié (par défaut) reconnaît aussi les lettres anglaises et les chiffres. Pour reconnaître le chinois traditionnel, le japonais, le coréen, l'arabe et d'autres écritures, installez le paquet de langue correspondant.
- Lorsque plusieurs plugins Paddle OCR (y compris plusieurs paquets de langue) sont installés, celui utilisé par défaut se règle dans "Priorité de variante" sur l'écran des paramètres de ce plugin; un paquet de langue peut aussi être indiqué à chaque appel avec `profile`, par exemple `ocr.paddle("./test.png", { profile: "ja" })`.
- Les valeurs de `profile` comprennent `zh`, `en`, `zh-hant`, `ja`, `ko` et `arabic`; la liste complète figure sur la [page du projet](https://github.com/SuperMonster003/AutoJs6-Plugin-Paddle-OCR-PP-OCRv3).
- Avec `useCls: true`, l'orientation du texte est déterminée d'abord, ce qui permet de lire un texte tourné de 180 degrés; la reconnaissance prend un peu plus de temps.

### Prérequis

- Android 7.0 ou version ultérieure et AutoJs6 6.8.0 ou version ultérieure.
- La reconnaissance de l'écran nécessite d'autoriser AutoJs6 à capturer l'écran.

Pour d'autres usages, comme les zones de reconnaissance et le filtrage des résultats, consultez le chapitre [Optical Character Recognition (OCR)](https://supermonster003.github.io/AutoJs6-Documentation/#/ocr) de la documentation AutoJs6.
