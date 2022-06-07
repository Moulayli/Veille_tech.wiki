## Fonctions fléchées

Une syntaxe plus courte pour définir les fonctions.  
Si la fonction ne sert qu'à retourner une valeur, on peut ommettre les `{`, `}` et le `return`.

```php
// Fonction basique
function pouet($a, $b) {
	return $a + $b;
}

// Fonction fléchée avec corps
$pouet = fn($a, $b) => {
	return $a + $b;
};

// Fonction fléchée sans corps (one-liner)
$pouet = fn($a, $b) => $a + $b;
```

## Template strings

Similaires aux strings basiques, juste plus courts.

```php
$michel = "Michel";

// String basique
$string = "Hello " . $michel;

// Template string
$string = "Hello {$michel}";
```