<script setup>
import pokemonData from "./data/pokemon.json"

</script>

<template>
  <div v-for="p in pokemonData" :key="p.id" class="card">
    <h2>{{ p.name }}</h2>

    <p>Category: {{ p.category }}</p>
    <p>Generation: {{ p.generation }}</p>

    <p>
      Types:
      <span v-for="t in p.types" :key="t">
        {{ t }}
      </span>
    </p>

    <ul>
      <li>HP: {{ p.stats.hp }}</li>
      <li>Attack: {{ p.stats.attack }}</li>
      <li>Defense: {{ p.stats.defense }}</li>
      <li>Speed: {{ p.stats.speed }}</li>
    </ul>
  </div>
</template>


<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
