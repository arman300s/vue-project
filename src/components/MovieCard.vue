<template>
  <div class="movie-card" @click="goToDetails">
    <img
      :src="movie.Poster !== 'N/A' ? movie.Poster : '/no-poster.png'"
      :alt="movie.Title"
      class="poster"
    />
    <div class="movie-info">
      <h3 class="title">{{ movie.Title }}</h3>
      <p class="year">{{ movie.Year }}</p>
    </div>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router'

const props = defineProps({ movie: Object })
const router = useRouter()

function goToDetails() {
  router.push(`/movie/${props.movie.imdbID}`)
}
</script>



<style scoped>
.movie-card {
  background: #ffffff;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(25, 118, 210, 0.1);
  overflow: hidden;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.movie-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 6px 16px rgba(25, 118, 210, 0.25);
}

.poster {
  width: 100%;
  height: 360px;
  object-fit: cover;
  border-bottom: 3px solid #e3f2fd;
}

.movie-info {
  padding: 12px 10px 18px;
  text-align: center;
}

.title {
  font-size: 1.1rem;
  color: #0d47a1;
  font-weight: 600;
  margin: 8px 0 4px;
}

.year {
  color: #1565c0;
  font-size: 0.95rem;
  font-weight: 500;
}

@media (max-width: 768px) {
  .poster {
    height: 300px;
  }
}
</style>
