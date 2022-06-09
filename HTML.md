# `<template>`

Un template est une sorte de cache dont le contenu peut être réutilisé en JS.  
Le contenu du template n'est jamais visible sur la page : il doit être cloné.  
On peut accéder au contenu d'un template en sélectionnant l'élément puis en allant dans sa propriété `content`.

```html
<template>
	<p>Ceci vient d'un template.</p>
</template>
```

```js
const template = document.querySelector("template");

// Deep-cloning du paragraphe venant du template
const pouet = template.content.querySelector("p").cloneNode(true);

document.body.appendChild(pouet);
```

### Cas d'utilisation

Généralement on utilise les templates lorsqu'on veut réutiliser un élément beaucoup de fois dans la page.  
Par exemple, pour une page de résultats de recherche dans laquelle chaque résultat est un élément complexe.  
Ou encore, pour stocker l'élément contenant chaque message dans un chat en ligne.