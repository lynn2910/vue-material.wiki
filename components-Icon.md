Le composant `Icon` est une enveloppe simple pour les icônes **Material Symbols** de Google. Il permet d'afficher n'importe quelle icône de la bibliothèque Google Fonts en utilisant une syntaxe simplifiée.

---

# Utilisation basique

Pour afficher une icône, il suffit d'utiliser le composant `Icon` et de lui passer le nom de l'icône via la prop `icon`. Vous trouverez la liste complète des noms d'icônes sur le site officiel de Google Fonts : [https://fonts.google.com/icons](https://fonts.google.com/icons).

```vue
<template>
  <div>
    <Icon icon="home" />

    <Icon icon="settings" />
  </div>
</template>

<script setup>
import Icon from './Icon.vue';
</script>
```

---

# Personalisation

La personnalisation de l'icône se fait via la prop `class`. Vous pouvez utiliser les classes de Tailwind CSS pour modifier l'apparence de l'icône, ou des classes customs.

## Changer la couleur

Pour modifier la couleur de l'icône, utilisez une classe `text-{color}` avec le modificateur `!important`.
```
<Icon icon="favorite" class="text-on-primary!" />
```

## Modifier la taille

Pour modifier la taille de l'icône, utilisez une classe `text-{size}` avec le modificateur `!important`.
```
<Icon icon="favorite" class="text-headline-medium!" />
```