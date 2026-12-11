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

::: tip Bon à savoir
Les doubles accolades interprètent la valeur comme du texte brut, pas comme du HTML. Pour afficher du HTML, utiliser la directive `v-html` (avec précaution à cause des risques XSS).
:::
