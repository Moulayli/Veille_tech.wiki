## `scroll-behavior`

Permet de définir le comportement de la page lors du scroll.  
Pour que la propriété soit prise en compte, elle doit être mise dans l'élément `html`.  
Attention, tous les navigateurs ne l'acceptent pas encore.  

```css
html {
	scroll-behavior: auto; /* Scroll instantané (valeur par défaut) */
	scroll-behavior: smooth; /* Scroll doux */
}
```

**Remarque :** cela ne change pas le comportement de la page lorsque l'utilisateur la fait défiler avec la molette, mais plutôt lors d'une animation JS avec un `scrollTop` ou d'un clic sur une ancre dans la page.