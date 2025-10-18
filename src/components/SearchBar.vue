<template>
  <form class="search" @submit.prevent="onSubmit">
    <input v-model="q" placeholder="Search movies (e.g. Guardians)" />
    <button type="submit">Search</button>
    <button type="button" v-if="q" @click="clear">Clear</button>
  </form>
</template>

<script setup>
import { ref } from 'vue'
const q = ref('')
const emit = defineEmits(['search'])

function onSubmit() {
  emit('search', q.value.trim())
}
function clear() {
  q.value = ''
  emit('search', '')
}
</script>

<style scoped>
.search { display:flex; gap:8px; margin: 12px 0 }
.search input { flex:1; padding:8px 10px; border-radius:6px; border:1px solid #ddd }
.search button { padding:8px 12px; border-radius:6px; border:none; background:#2b6cb0; color:white }
.search button[type="button"] { background:#666 }
</style>
