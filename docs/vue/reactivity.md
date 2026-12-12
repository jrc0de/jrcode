# Syntaxe de template et réactivité

## Interpolation de texte

Le `<template>` d'un composant est du HTML enrichi : il peut afficher des données du `<script>`. La forme la plus simple est l'interpolation de texte, avec la syntaxe _moustache_ : la balise est remplacée par la valeur de la variable. Entre les doubles accolades, on peut aussi écrire n'importe quelle expression JavaScript simple, c'est-à-dire tout ce qui renvoie une valeur.

```vue
<template>
   <p>{{ msg }}</p>
   <p>{{ msg.toUpperCase() }}</p>
</template>

<script setup>
const msg = "Bonjour !"
</script>
```

## La fonction `ref()`

Pour rendre une variable réactive, on utilise la fonction `ref()`. Elle accepte n'importe quel type de valeur et renvoie un objet dont la valeur est accessible via la propriété `.value`.

```vue
<template>
   <p>Secondes écoulées : {{ seconds }}</p>
</template>

<script setup>
import { ref } from "vue"
const seconds = ref(0)
setInterval(() => {
   seconds.value++
}, 1000)
</script>
```

::: tip Astuce
Dans le `<script>`, on lit et on modifie la valeur avec `.value`. Dans le `<template>`, Vue _déballe_ automatiquement le `ref` : on écrit simplement `seconds`.
:::
