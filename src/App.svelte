<script>

  import { onMount } from 'svelte';
  import Icon from "@iconify/svelte"; // Ajoute cette ligne

  
  // Déclare une variable réactive pour stocker les recettes
  let recipes = $state([]);

  // Variable pour stocker les données du formulaire ($state pour la réactivité)
  let newRecipe = $state({
    title: '',
    image: '',
    description: ''
  });
  // $state : sans ça, ouvrir/fermer le formulaire d'édition ne rafraîchit pas l'interface
  let editRecipe = $state(null);

  // Fonction pour récupérer les recettes depuis l'API
  async function getRecipes() {
    const response = await fetch('http://localhost:3000/recipes');
    recipes = await response.json();
  }

  // Appelle cette fonction au chargement du composant
  onMount(async () => {
    await getRecipes();
  });

  // Fonction pour ajouter une recette via l'API
  async function handleSubmit(event) {
    event.preventDefault();
    // Calcul du nouvel ID : on prend le maximum des ids existants
    // (l'ancien code plantait si la liste était vide : recipes[-1].id)
    const idMax = recipes.reduce((max, r) => Math.max(max, parseInt(r.id) || 0), 0);
    const nextId = idMax + 1;

    // Envoie la nouvelle recette à l'API
    await fetch('http://localhost:3000/recipes', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ ...newRecipe, id: nextId.toString() }),
    });

    // Réinitialise le formulaire et recharge les recettes
    newRecipe = { title: '', image: '', description: '' };
    await getRecipes();
  }

  // Fonction pour supprimer une recette via l'API
  async function handleDelete(id) {
    await fetch(`http://localhost:3000/recipes/${id}`, {
      method: 'DELETE',
    });

    // Recharge les recettes après suppression
    await getRecipes();
  }

  // Ouvre le formulaire d'édition pré-rempli avec la recette choisie
  function handleEdit(recipe) {
    editRecipe = { ...recipe };
  }

  // Enregistre la recette modifiée via l'API
  async function handleUpdate(event) {
    event.preventDefault();
    await fetch(`http://localhost:3000/recipes/${editRecipe.id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(editRecipe),
    });
    editRecipe = null;
    await getRecipes();
  }

  // Ajoute/retire le "j'aime" d'une recette
  async function handleLike(id) {
    const recipe = recipes.find((r) => r.id === id);
    if (!recipe) return;
    await fetch(`http://localhost:3000/recipes/${id}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ liked: !recipe.liked }),
    });
    await getRecipes();
  }

</script>
<div class="container">
  <header>
    <a href="/">
      <img src="logo.png" alt="Logo" aria-hidden="true">
    </a>
  </header>
</div>

<section>
  <form onsubmit={handleSubmit}>
    <fieldset>
      <legend>Ajouter une recette</legend>
      <div class="form-group">
        <label for="title">Titre</label>
        <input type="text" id="title" bind:value={newRecipe.title} required>
      </div>
      <div class="form-group">
        <label for="image">URL de l'image</label>
        <input type="text" id="image" bind:value={newRecipe.image} required>
      </div>
      <div class="form-group">
        <label for="description">Description</label>
        <textarea id="description" bind:value={newRecipe.description} required></textarea>
      </div>
      <button type="submit">Ajouter</button>
    </fieldset>
  </form>
</section>

{#if editRecipe}
<section>
  <form onsubmit={handleUpdate}>
    <fieldset>
      <legend>Modifier une recette</legend>
      <div class="form-group">
        <label for="edit-title">Titre</label>
        <input type="text" id="edit-title" bind:value={editRecipe.title} required>
      </div>
      <div class="form-group">
        <label for="edit-image">URL de l'image</label>
        <input type="text" id="edit-image" bind:value={editRecipe.image} required>
      </div>
      <div class="form-group">
        <label for="edit-description">Description</label>
        <textarea id="edit-description" bind:value={editRecipe.description} required></textarea>
      </div>
      <div class="form-group">
        <button type="submit">Mettre à jour</button>
        <button type="button" onclick={() => editRecipe = null}>Annuler</button>
      </div>
    </fieldset>
  </form>
</section>
{/if}

<section class="recipes">
  {#each recipes as recipe}
    <article>
      <img src={recipe.image} alt={recipe.title}>
      <h2>{recipe.title}</h2>
      <p>{recipe.description}</p>
      <div class="button-group">
        <button onclick={() => handleDelete(recipe.id)} aria-label="Supprimer">
          <div class="btn-icon">
            <Icon icon="typcn:times-outline" width="20" height="20" />
          </div>
        </button>
        <button onclick={() => handleLike(recipe.id)} aria-label="J'aime">
          <div class="btn-icon">
            <Icon icon="mdi:heart-outline" width="20" height="20" />
          </div>
        </button>
        <button onclick={() => handleEdit(recipe)} aria-label="Modifier">
          <div class="btn-icon">
            <Icon icon="typcn:edit" width="20" height="20" />
          </div>
        </button>
      </div>
    </article>
  {/each}
</section>
<section class="favorite-recipes">
  <h2>Recettes Aimées</h2>
  <div class="recipes">
    {#each recipes.filter(recipe => recipe.liked) as recipe}
      <article>
        <img src={recipe.image} alt={recipe.title}>
        <h3>{recipe.title}</h3>
        <p>{recipe.description}</p>
      </article>
    {/each}
  </div>
</section>

<style>
  img {
    height: 100px;
    width: 100%;
    object-fit: cover;
  }

  .recipes {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 1rem;
    margin: 2rem 0;
  }

  article {
    border: 1px solid #ddd;
    border-radius: 5px;
    padding: 1rem;
    box-shadow: 0 0 5px rgba(0, 0, 0, 0.1);
    position: relative;
  }

  form {
    margin-bottom: 2rem;
    max-width: 500px;
    margin: 0 auto;
    padding: 1rem;
    background: #f9f9f9;
    border-radius: 5px;
  }

  fieldset {
    border: none;
    padding: 0;
  }

  .form-group {
    margin-bottom: 1rem;
  }

  label {
    display: block;
    margin-bottom: 0.5rem;
    font-weight: bold;
  }

  input, textarea {
    width: 100%;
    padding: 0.5rem;
    border: 1px solid #ddd;
    border-radius: 4px;
  }

  button {
    background: #4CAF50;
    color: white;
    border: none;
    padding: 0.5rem 1rem;
    border-radius: 4px;
    cursor: pointer;
  }

  button:hover {
    background: #45a049;
  }

  .btn-icon {
    width: 32px;
    height: 32px;
    cursor: pointer;
  }

  .button-group {
    display: flex;
    gap: 10px;
    position: absolute;
    top: 10px;
    right: 10px;
  }
</style>
