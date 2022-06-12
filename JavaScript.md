## Documenter une fonction

Il existe un standard de documentation pour les fonctions JavaScript : [JSDoc](https://jsdoc.app/).  
Il se présente sous la forme d'un commentaire multiligne où vous mettez des tags qui donnent des infos sur la fonction.

```js
/**
 * Retourne la somme de a + b.
 * 
 * @param {number} a - Premier nombre
 * @param {number} b - Deuxième nombre
 * 
 * @returns {number}
 */
const somme = (a, b) => a + b;
```

## Emplacement des variables

Toutes les variables que vous crééz sont stockées dans l'object `window` (non Timothée ce n'est pas un easter-egg).

```js
const pouet = "pouet";

console.log(pouet === window.pouet); // true
```

## Fonctions fléchées

Une syntaxe plus courte pour définir des fonctions.
Si la fonction ne sert qu'à retourner une valeur, on peut omettre les `{` `}` et le `return`.

```js
// Fonction basique
function pouet(a, b) {
	return a + b;
}

// Fonction fléchée avec corps
const pouet = (a, b) => {
	return a + b;
};

// Fonction fléchée sans corps
const pouet = (a, b) => a + b;
```

## Import asynchrone de modules

Vous n'êtes pas obligés d'importer des modules en début de script, vous pouvez aussi le faire pendant l'exécution d'un script avec la fonction `import`. Elle prend en paramètre un nom de fichier avec une syntaxe identique à celle des `import` basiques et retourne une Promise (elle doit donc être dans une fonction asynchrone).

```js
// Code random...

const pouet = async () => {
	const module = await import("./monfichierdefou.js");

	// On éxécute la fonction pit() du module
	module.pit();
};

pouet();

// Code random...
```

**Remarque :** `import()` ne permet pas de sélectionner les parties dans le module comme avec `import from`. Elle retourne un objet avec tous les imports du fichier et nous utilisons celles qui nous intéressent.

## Modifier le titre de la page

Vous pouvez modifier le titre de la page HTML sans avoir à sélectionner le `<title>` et à modifier son `textContent`.

```js
document.title = "New title";
```

**Remarque :** si vous travaillez en local et que votre page n'a pas de titre prédéfini, vous verrez le chemin local de votre page à la place du titre. Mais vous ne pouvez pas récupérer ce chemin avec `document.title`. Oui, c'est dommage.

## Parcourir un objet pouvant être `undefined`

Si vous devez parcourir un objet en profondeur qui peut être `undefined` dans certains cas :

```js
pouet.pit.pat;
```

Vous pouvez rajouter des `?` derrière les propriétés posant problème.

```js
pouet?.pit?.pat;
```

Ceci permettra au script de continuer à tourner même si la propriété n'a pas pû être atteinte.  
**Remarque :** pas besoin de `?` sur la dernière propriété car si son parent n'existe pas elle renverra tout de suite `undefined`.

## `requestAnimationFrame()`

`window.requestAnimationFrame()` prend une fonction en paramètre et la rappelle au frame suivant. Indispensable pour créer des jeux web nécessitant d'être rendus chaque frame.  
Elle peut être annulée avec `window.cancelAnimationFrame()`.  
**Remarque :** `setInterval()` peut faire l'affaire aussi mais est moins performante et se base sur des millisecondes alors que `requestAnimationFrame()` respecte le framerate configuré dans l'OS.

```js
let loop = () => {
		// Rappel de la fonction au frame suivant
		requestAnimationFrame(loop);

		frames++;
		if (frames >= 1000) {
			frames = 0;
			console.log("pouet");
	},
	frames = 0;
```

Cet exemple loggera "pouet" tous les 1000 frames.  
_Attention, ici le framerate de l'écran n'est pas pris en compte._ Les "pouet" seront affichés plus vite sur un 165Hz que sur un 60Hz car les frames du 165Hz arriveront plus rapidement.

## Sélection du DOM

`document.getElementById()`,  
`document.getElementsByClassName()` et  
`document.getElementsByTagName()` sont dépassés, not gonna lie.  

Aujourd'hui on utilise `document.querySelector()` et `document.querySelectorAll()` pour sélectionner un et plusieurs éléments du DOM.  

Toutefois il est possible de hacker la matrice, Timothée.  
J'ai une `<div>` avec l'ID "pouet". Si j'inclus un script qui se lance après que le DOM soit chargé, et que j'écris dedans

```js
console.log(pouet);
```

je récupérerai l'élément que j'ai créé plus haut. Weird.

## Template strings

Similaires aux strings basiques, juste plus courts.

```js
const michel = "Michel";

// String basique
const string = "Hello " + $michel;

// Template string
const string = "Hello ${michel}";
```