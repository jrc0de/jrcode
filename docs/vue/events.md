# Gestion des événements

## Écoute d'événements

La directive `v-on` permet d'écouter les événements du DOM (clic, saisie, soumission, etc.) et d'exécuter du code en réponse. Sa forme est `v-on:nom-événement="gestionnaire"`.

```vue
<template>
   <p>Compteur : {{ count }}</p>
   <button v-on:click="count++">Ajouter 1</button>
</template>

<script setup>
import { ref } from "vue"
const count = ref(0)
</script>
```

La directive `v-on` possède un raccourci : `@`.

```vue
<button @click="count++">Ajouter 1</button>
```

## Expression ou méthode

Le gestionnaire peut prendre deux formes : une expression JavaScript simple, comme `count++`, ou le nom d'une méthode définie dans le script. Dès que la logique dépasse une expression, on préfère la méthode.

```vue
<template>
   <button @click="greet">Dire bonjour</button>
</template>

<script setup>
function greet() {
   alert("Bonjour !")
}
</script>
```
