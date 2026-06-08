<script setup lang="ts">
import AppHeader from './components/AppHeader.vue'
import TodoList from './components/TodoList.vue'
</script>

<template>
  <main class="app">
    <AppHeader />
    <TodoList />
  </main>
</template>

<style scoped>
.app {
  width: min(900px, 92%);
  margin: 40px auto;
}
</style>