# Fondamentaux de la réactivité

## Qu'est-ce que la réactivité ?

Un état est dit _réactif_ lorsque Vue sait le surveiller : dès qu'il change, tout ce qui en dépend (le template, par exemple) est mis à jour automatiquement. On n'a plus à modifier le DOM soi-même. Une variable JavaScript ordinaire n'est pas réactive. Pour la rendre réactive, on utilise `ref()`.

## La fonction `ref()`

La fonction `ref()` accepte n'importe quel type de valeur (nombre, chaîne, booléen, objet, tableau) et la renvoie dans un objet qui expose la valeur via la propriété `.value`. Dans le `<script>`, on lit et on modifie la valeur avec `.value`. Dans le `<template>`, Vue _déballe_ automatiquement le `ref` : on écrit simplement `count`.

```vue
<template>
   <p>{{ count }}</p>
   <button @click="increment">Ajouter 1</button>
</template>

<script setup>
import { ref } from "vue"
const count = ref(0)
function increment() {
   count.value++
}
</script>
```
