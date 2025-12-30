<script setup lang="ts">
import SearchButton from './components/SearchButton.vue';
import { ref } from 'vue';

const query = ref('')

function handleClick() {
  alert('Nuts')
}

</script>

<template>
  <div class="wrapper">
    <h1>Dinner Planner</h1>

    <div class="search-row">
      <SearchButton @click="handleClick">
        Calendar
      </SearchButton>
      <SearchButton @click="handleClick">
        Random Meal
      </SearchButton>
      <SearchButton @click="handleClick">
        New Meal
      </SearchButton>
    </div>

    <input class="search-box" placeholder="Search..." v-model="query" />

    <DinnerList :query="query"/>
    {{ query }}
  </div>
</template>

<style scoped>
  .wrapper {
    display: flex;
    flex-direction: column;
    align-items: center;
    margin: 0;
    background-color: #202030;
    width: 100vw; height: 100vh;
    color: white;

    font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
  }

  h1 {
    font-size: 2.4em;
  }

  .search-row {
    display: flex;
    gap: 0.8em;
    margin-bottom: 1em;
  }

  .search-box {
    outline: 0;
    color: #fff;
    background-color: #404060;
    line-height: 1.5;
    border: 1px solid transparent;
    padding: 6px 12px;
    font-size: 16px;
    border-radius: .25rem;
  }

  .search-box:focus {
    outline: 2px solid #8080c0
  }
</style>
