# Syntaxe de template

## Interpolation de texte

La forme la plus simple de liaison de données est l'interpolation de texte, avec la syntaxe _moustache_. La balise est remplacée par la valeur de `msg` et se met à jour automatiquement à chaque changement.

```vue
<template>
   <p>Message : {{ msg }}</p>
</template>

<script setup>
import { ref } from "vue"
const msg = ref("Bonjour !")
</script>
```

## HTML brut

Les doubles accolades affichent toujours du texte. Si la valeur contient des balises, elles apparaissent telles quelles à l'écran. Pour que le navigateur les interprète comme du HTML, on utilise la directive `v-html`.

```vue
<template>
   <p>Avec v-html : <span v-html="rawHtml"></span></p>
</template>

<script setup>
import { ref } from "vue"
const rawHtml = ref('<strong style="color: red">Texte en rouge</strong>')
</script>
```

::: warning Avertissement
N'utiliser `v-html` que sur du contenu de confiance. Injecter du HTML fourni par un utilisateur (commentaire, formulaire, etc.) permet à un attaquant d'exécuter du JavaScript sur la page. Ne jamais l'utiliser pour construire un morceau de template : préférer les composants.
:::

## Liaison d'attributs

La syntaxe _moustache_ ne fonctionne pas pour les attributs HTML. Pour lier un attribut à une donnée, on utilise la directive `v-bind`.

```vue
<template>
   <a v-bind:href="appLink">Vue.js</a>
</template>

<script setup>
import { ref } from "vue"
const appLink = ref("https://vuejs.org/")
</script>
```

La directive `v-bind` est tellement courante qu'elle peut être raccourcie en `:`.

```vue
<a :href="appLink">Vue.js</a>
```

Pour les attributs booléens, l'attribut est présent si la valeur est vraie, et supprimé si elle est fausse, `null` ou `undefined`.

```vue
<template>
   <button :disabled="isLoading">Envoyer</button>
</template>

<script setup>
import { ref } from "vue"
const isLoading = ref(true)
</script>
```
