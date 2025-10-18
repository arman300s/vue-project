<template>
  <div class="movie-list">
    <MovieCard v-for="movie in movies" :key="movie.imdbID" :movie="movie" />
  </div>
</template>

<script setup>
import MovieCard from './MovieCard.vue'

const props = defineProps({
  movies: Array
})
</script>



<style scoped>
.movie-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); /* по 4-5 фильмов */
  gap: 20px;
  padding: 40px;
  justify-items: center;
  background-color: #f7faff;
  border-radius: 12px;
  animation: fadeIn 0.6s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 1200px) {
  .movie-list {
    grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  }
}

@media (max-width: 800px) {
  .movie-list {
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
    padding: 20px;
    gap: 15px;
  }
}

@media (max-width: 500px) {
  .movie-list {
    grid-template-columns: repeat(auto-fill, minmax(130px, 1fr));
  }
}
</style>
