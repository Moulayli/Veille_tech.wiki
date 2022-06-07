## Fonctions fléchées

Une syntaxe plus courte pour définir les fonctions, comme en JavaScript.  
Si la fonction ne sert qu'à retourner une valeur, on peut omettre les `{` `}` et le `return`.

```php
// Fonction basique
function pouet($a, $b) {
	return $a + $b;
}

// Fonction fléchée avec corps
$pouet = fn($a, $b) => {
	return $a + $b;
};

// Fonction fléchée sans corps
$pouet = fn($a, $b) => $a + $b;
```

## Template strings

Similaires aux strings basiques, juste plus courts.  
Attention, la syntaxe est un peu différente de celle des template strings de JavaScript.

```php
$michel = "Michel";

// String basique
$string = "Hello " . $michel;

// Template string
$string = "Hello {$michel}";
```