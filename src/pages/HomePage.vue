<template>
  <div class="home container">
    <SearchBar @search="searchMovies" />

    <div v-if="loading" class="state">⏳ Загрузка фильмов...</div>
    <div v-else-if="error" class="state error">⚠️ {{ error }}</div>

    <transition-group name="fade" tag="div" class="movie-grid">
      <MovieCard v-for="m in movies" :key="m.imdbID" :movie="m" />
    </transition-group>
  </div>
</template>

<script setup>
import SearchBar from '../components/SearchBar.vue'
import MovieCard from '../components/MovieCard.vue'
import { useMovies } from '../composables/useMovies'
import { onMounted } from 'vue'

const { movies, loading, error, searchMovies } = useMovies()

onMounted(() => {
    const randomWords = ['star', 'love', 'man', 'war', 'moon', 'dark', 'life', 'world', 'fire', 'dream']
    const randomQuery = randomWords[Math.floor(Math.random() * randomWords.length)]
    searchMovies(randomQuery)
})

</script>





<style scoped>
.home {
  background-color: #f7faff;
  min-height: 100vh;
  padding: 20px;
}

.state {
  text-align: center;
  color: #1a73e8;
  font-weight: 500;
  margin: 20px 0;
}

.state.error {
  color: #d93025;
}

.movie-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
  margin-top: 20px;
  padding: 10px;
}

.fade-enter-active, .fade-leave-active {
  transition: all 0.4s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
  transform: scale(0.95);
}

/* --- Поиск --- */
.search-bar {
  display: flex;
  justify-content: center;
  align-items: center;
  margin: 30px auto 40px;
  max-width: 600px;
  width: 90%;
}

.search-bar input {
  flex: 1;
  padding: 12px 16px;
  font-size: 1rem;
  border: 2px solid #c8dcff;
  border-radius: 8px 0 0 8px;
  outline: none;
  transition: all 0.25s ease;
  background-color: #ffffff;
  color: #333;
}

.search-bar input::placeholder {
  color: #9cb7e6;
}

.search-bar input:focus {
  border-color: #1a73e8;
  box-shadow: 0 0 5px rgba(26, 115, 232, 0.3);
}

.search-bar button {
  background-color: #1a73e8;
  color: #fff;
  border: none;
  border-radius: 0 8px 8px 0;
  padding: 12px 20px;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.3s ease, transform 0.15s ease;
}

.search-bar button:hover {
  background-color: #0b59d0;
  transform: translateY(-1px);
}

.search-bar button:active {
  transform: scale(0.97);
}
</style>
