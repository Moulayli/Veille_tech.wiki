## Emplacement des variables

Toutes les variables que vous crééz sont stockées dans l'object `window`.

```js
const pouet = "pouet";

console.log(pouet === window.pouet); // true
```

## Fonctions fléchées

Une syntaxe plus courte pour définir des fonctions.
Si la fonction ne sert qu'à retourner une valeur, on peut omettre les `{` `}` et le `return`;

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