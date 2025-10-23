<script>
  import { onMount } from 'svelte';
  
  // Déclare une variable réactive pour stocker les recettes
  let recipes = $state([]);

  // Variable pour stocker les données du formulaire
  let newRecipe = {
    title: '',
    image: '',
    description: ''
  };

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
    // Calcul du nouvel ID
      const lastIndex = recipes.length - 1;
      const idMax = recipes[lastIndex].id;
      const nextId = parseInt(idMax) + 1;
newRecipe.id = nextId.toString();

    // Envoie la nouvelle recette à l'API
    await fetch('http://localhost:3000/recipes', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(newRecipe),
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
      <div>
        <label for="title">Titre</label>
        <input type="text" id="title" bind:value={newRecipe.title} required>
      </div>
      <div>
        <label for="image">URL de l'image</label>
        <input type="text" id="image" bind:value={newRecipe.image} required>
      </div>
      <div>
        <label for="description">Description</label>
        <textarea id="description" bind:value={newRecipe.description} required></textarea>
      </div>
      <button type="submit">Ajouter</button>
    </fieldset>
  </form>
</section>

<section class="recipes">
  {#each recipes as recipe}
    <article>
      <img src={recipe.image} alt={recipe.title}>
      <h2>{recipe.title}</h2>
      <p>{recipe.description}</p>
      <button onclick={() => handleDelete(recipe.id)}>Supprimer</button>
    </article>
  {/each}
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
</style>
