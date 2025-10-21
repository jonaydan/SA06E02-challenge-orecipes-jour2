# O'Recipes : jour 2

## Introduction

Aujourd'hui on s'attaque aux formulaires 📝 et aux événements 🖱️.

On va mettre en place :

- le formulaire d'ajout d'une recette
- la suppression d'une recette (en bonus)

Le code est à écrire dans le repository du jour 1, tu peux reprendre des éléments de la correction faite en cours si certaines choses ne sont pas au point dans ton challenge.

## Préparation

Si tu veux reprendre le code de ton formateur pour repartir sur la même base de code, tu peux utiliser la commande `./update-teacher.sh` de ton dépôt.

Pour plus d'informations, reporte toi à la section **Conseil** de ton dépôt de code.

## Étape 1 : formulaire d'ajout d'une recette

On commence par la structure HTML 🏗️ du formulaire d'ajout d'une recette. Tu peux te baser sur la maquette :

![maquette](resultat.png)

Lorsque la structure est en place, tu peux ajouter les styles 🖌️.

## Étape 2 : `binding`

En Svelte on peut directement lier les éléments d'un formulaire à une ou des variables JavaScript.

C'est très pratique :

- si on modifie une valeur en JavaScript, elle se répercute dans le champ de formulaire
- si l'utilisateur modifie une valeur dans le champ de formulaire, la variable associée est mise à jour.

Quel type de variable est intéressant pour notre formulaire de création de recette 🤔 ?

Quand tu as trouvé, tu peux créer ta variable.

**⚠️ elle doit avoir une déclaration particulière pour être réactive !**

<details><summary>Petit trou de mémoire 🧠 ?</summary>

On a des données qui vont ensemble, un objet JavaScript peut-être pratique pour regrouper le titre, l'image et la description :

```js
const newRecipe = {
    id: '',
    title: '',
    image: '',
    description: ''
};
```

Mais on veut avoir une variable réactive, c'est à dire un [état Svelte](https://sveltefr.dev/docs/svelte/$state) pour pouvoir lier l'état et le formulaire :

```js
const newRecipe = $state({
    id: '',
    title: '',
    image: '',
    description: ''
});
```

</details>

Ensuite, tu peux lier ta variable à tes champs de formulaire.

<details><summary>Ça ne se lie pas 🖇️ ?</summary>

La [directive `bind:`](https://sveltefr.dev/docs/svelte/bind) permet de faire circuler les données d'un élément vers le code JavaScript :

```html
<input id="title" type="text" bind:value={newRecipe.title}>
```

</details>

## Étape 3 : réagir à la soumission du formulaire

On veut réagir à la soumission du formulaire avec un console.log (on remplacera ça par l'ajout de la recette à l'étape suivante). 

Pour rappel, c'est l'événement [`submit`](https://developer.mozilla.org/fr/docs/Web/API/HTMLFormElement/submit_event) qui est émis lorsqu'un formulaire est soumis. Il faut penser à [bloquer l'action par défaut](https://developer.mozilla.org/fr/docs/Web/API/Event/preventDefault).

## Étape 4 : ajouter la recette

Quand le formulaire est soumis, il faut ajouter les données dans notre liste de recettes.

D'ailleurs, ne faut-il pas aussi modifier légèrement la déclaration de la variable qui contient les recettes, pour que l'affichage des recettes se mette à jour automatiquement ?

<details><summary>Un coup de 👍🏽</summary>

On réalise l'action dans une fonction.

Les données sont directement dans l'objet de l'étape 2.

La fonction [`push()`](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/push) permet d'ajouter un élément à un tableau.

Mais il faut que notre tableau soit un état réactif ([`$state`](https://sveltefr.dev/docs/svelte/$state)).

</details>

**⚠️ ne pas oublier que l'on a ajouté des `id` à nos recettes !**

<details><summary>Un problème ? 🤯</summary>

Pour créer un nouvel `id`, on peut se baser sur le plus grand `id` contenu dans le tableau `recipes`. Comme on n'a pas prévu de changer l'ordre des recettes au fil du projet, ce plus grand `id` est forcément celui du dernier élément du tableau.

Le dernier élément du tableau est situé à l'index _taille du tableau - 1_ car les index commencent à zéro dans un tableau JS : `const lastIndex = recipes.length - 1;`

On récupère l'`id` de cet élément : `const idMax = recipes[lastIndex];`

Et on ajoute 1 pour obtenir l'`id` à utiliser pour le prochain élément : `idMax + 1` => JS va voir ici une concaténation car `idMax` est une chaîne de caractères, on aurait alors l'`id` "101" après l'id 10 💥 . On va convertir `idMax` en nombre avant de faire le calcul `const nextId = parseInt(idMax + 1);`

Les ids de nos recettes sont des chaînes de caractères, on convertit avec [_toString_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toString) : `nextId.toString()`

Code complet pour attribuer le prochain id à la recette qu'on ajoute :

```js
const lastIndex = recipes.length - 1;
const idMax = recipes[lastIndex].id;
const nextId = parseInt(idMax) + 1;
newRecipe.id = nextId.toString();
```

Note 1 : sur ce challenge on pourrait calculer plus simplement l'`id` suivant en faisant "taille du tableau + 1", mais on a prévu de supprimer des recettes dans un prochain challenge, et donc il faut que la technique de calcul d'`id` fonctionne même si des éléments ont été supprimés (par exemple la taille du tableau pourrait être 5 et l'un des éléments du tableau aurait 9 comme id parce qu'à un moment il y a eu 10 éléments).

Note 2 : _oui_ c'est possible d'écrire ce code sans passer par toutes ces étapes intermédiaires, et _non_ dans ce cas les `+1` / `-1` et `parseInt` / `toString` ne s'annulent pas

```js
newRecipe.id = (parseInt(recipes[recipes.length - 1].id) + 1).toString();
// code difficile à comprendre : vos futurs collègues vous remercieront si vous évitez d'écrire du code de ce genre 😉
```

</details>

## Étape 5 : bouton de suppression

Ici, on va vous guider 👉🏼.

On pourrait chercher des icônes sur le Web qui correspondent à la maquette. Ou on peut utiliser une [bibliothèque](https://fr.wikipedia.org/wiki/Biblioth%C3%A8que_logicielle) qui permet d'intégrer "facilement" des icônes.

On propose d'utiliser le projet [Iconify](https://iconify.design/). Ce projet permet l'intégration d'environ 200 000 icônes issues de sources différentes !

Mais en plus, ce projet propose une intégration pour [Svelte](https://iconify.design/docs/icon-components/svelte/) 😃 !

Suivons donc la documentation pour installer Iconify pour Svelte  :

- lancer la commande `npm install --save-dev @iconify/svelte`
  - `--save-dev` c'est pour indiquer que l'on utilise la bibliothèque que pour le développement. En mode production les icônes sont intégrées sans avoir de dépendance.

Pour utiliser l'icône de suppression, il faut importer la gestion des icônes dans le fichier `App.svelte` :

```js
<script>
  // on importe les icônes
  import Icon from "@iconify/svelte";
```

Ici on indique que l'on importe, que l'on charge un module nommé `Icon` depuis `@iconify/svelte`.

On peut ensuite rechercher l'icône que l'on souhaite utiliser sur le site : https://icon-sets.iconify.design/.

Mais comme il y a un paquet d'icônes, on vous indique la suite de la démarche avec la bonne icône 🎁 (pour info, la bibliothèque d'icônes utilisée est [Typicons](https://icon-sets.iconify.design/typcn/), et l'icône [times-outline](https://icon-sets.iconify.design/typcn/?icon-filter=times-outline)).

Quand on a trouvé l'icône, on peut l'utiliser directement dans notre code comme une balise HTML :

```html
<Icon icon="typcn:times-outline" width="20" height="20" />
```

Vous retrouvez le code dans la page de l'[icône](https://icon-sets.iconify.design/typcn/?icon-filter=times-outline) (il faut cliquer sur l'icône puis regarder en bas de page et enfin sélectionner l'onglet "Svelte").

C'est ce que l'on appelle un **composant**.

On peut donc directement utiliser le composant dans un bouton :

```html
<button aria-label="Supprimer">
  <div class="btn-icon"><Icon icon="typcn:times-outline" width="20" height="20" /></div>
</button>
```

Et voici en cadeau 🎁 bonus la classe CSS `.btn-icon` :

```css
.btn-icon {
  width: 32px;
  height: 32px;
}
```

Après, pour bien caler le bouton, c'est à toi de jouer !

## Bonus : action de suppression

Il faut maintenant écrire un handler pour supprimer la recette du tableau des recettes.

La fonction [`filter()`](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/filter) est une piste pour réaliser l'action, une boucle for ou forEach peut aussi fonctionner.

Un clic sur le bouton doit appeler la fonction.

**⚠️ comment savoir quelle recette on doit supprimer ?**

<details><summary>Un indice 🔍 ?</summary>

Tu peux passer directement l'`id` de la recette à la fonction :

```html
<button onclick={() => handleDelete(recipe.id)}>
```

</details>
