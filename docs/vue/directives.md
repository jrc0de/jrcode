# Les directives

## Introduction

Une directive est un attribut spécial, préfixé par `v-directive`, qui indique à Vue de faire quelque chose avec l'élément HTML sur lequel elle est placée.

::: info `v-directive:argument.modificateur="expression"`

- `directive` identifie la directive (`bind`, `on`, `model`...)
- `argument` précise sur quoi elle agit (`href`, `click`...)
- `modificateur` ajuste son comportement (`prevent`, `trim`...)
- `expression` est du JavaScript évalué par Vue
  :::

## Directive `v-html`

La syntaxe _moustache_ n'affiche que du texte brut. Si la valeur contient des balises HTML, elles apparaissent telles quelles à l'écran. Pour que le navigateur les interprète comme du HTML, on utilise `v-html`.

```vue
<template>
   <p v-html="rawHtml"></p>
</template>

<script setup>
import { ref } from "vue"
const rawHtml = ref("<strong>Texte en gras</strong>")
</script>
```

::: warning Avertissement
N'utiliser `v-html` que sur du contenu de confiance pour éviter les failles XSS.
:::

## Directives `v-if`, `v-else-if`, `v-else`

La directive `v-if` n'affiche l'élément que si l'expression est vraie. Lorsqu'elle devient fausse, l'élément est retiré du DOM. Les directives `v-else-if` et `v-else` doivent suivre immédiatement un élément portant `v-if` ou `v-else-if`.

```vue
<template>
   <p v-if="note >= 15">Très bien</p>
   <p v-else-if="note >= 10">Passable</p>
   <p v-else>Insuffisant</p>
</template>

<script setup>
import { ref } from "vue"
const note = ref(8)
</script>
```

## Directive `v-show`

La directive `v-show` affiche ou masque un élément en jouant sur la propriété CSS `display`. L'élément reste toujours dans le DOM.

```vue
<template>
   <p v-show="visible">Je suis visible</p>
</template>

<script setup>
import { ref } from "vue"
const visible = ref(true)
</script>
```

::: tip Astuce
Préférer `v-show` pour un élément qui change souvent d'état (un menu déroulant, par exemple), et `v-if` quand la condition change rarement ou que l'élément ne doit pas exister du tout dans la page.
:::

## Directive `v-bind`

La syntaxe _moustache_ ne fonctionne pas pour les attributs HTML. Pour lier un attribut à une donnée, on utilise la directive `v-bind`. Sa forme peut être raccourcie avec la syntaxe `:`. Pour les attributs booléens, l'attribut est présent si la valeur est `true`, et supprimé si elle est `false`.

```vue
<template>
   <a v-bind:href="appLink">Vue.js</a>
   <a :href="appLink">Vue.js</a>
</template>

<script setup>
import { ref } from "vue"
const appLink = ref("https://vuejs.org")
</script>
```

## Directive `v-for`

La directive `v-for` répète un élément pour chaque valeur d'un tableau, sous la forme `element in elements`. On y ajoute un attribut `:key` contenant un identifiant unique, qui permet à Vue de suivre chaque élément quand la liste change.

```vue
<template>
   <ul>
      <li v-for="fruit in fruits" :key="fruit.id">{{ fruit.nom }}</li>
   </ul>
</template>

<script setup>
import { ref } from "vue"
const fruits = ref([
   { id: 1, nom: "Pomme" },
   { id: 2, nom: "Poire" },
   { id: 3, nom: "Cerise" },
])
</script>
```

## Directive `v-model`

La directive `v-model` synchronise une donnée avec un champ de formulaire. La donnée met à jour le champ, et la saisie met à jour la donnée.

```vue
<template>
   <input v-model="name" />
   <p>Bonjour {{ name }}</p>
</template>

<script setup>
import { ref } from "vue"
const name = ref("")
</script>
```

## Directive `v-on`

La directive `v-on` écoute les événements du DOM et exécute du code en réponse. Sa forme peut être raccourcie avec la syntaxe `@`. Le gestionnaire peut être une expression JavaScript simple, ou le nom d'une méthode définie dans le script. Dès que la logique dépasse une expression, on préfère la méthode.

```vue
<template>
   <p>Compteur : {{ count }}</p>
   <button v-on:click="count++">Ajouter 1</button>
   <button @click="count--">Retirer 1</button>
   <button @click="greet">Dire bonjour</button>
   <button @click="greet()">Dire bonjour</button>
</template>

<script setup>
import { ref } from "vue"
const count = ref(0)
function greet() {
   alert("Bonjour !")
}
</script>
```
