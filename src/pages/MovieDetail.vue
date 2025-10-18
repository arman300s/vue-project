<template>
  <div class="movie-detail" v-if="movie">
    <button class="back-btn" @click="goBack">⬅ Back to Movies</button>

    <div class="poster-section">
      <img :src="movie.Poster" alt="Poster" />
    </div>

    <div class="info-section">
      <h1>{{ movie.Title }}</h1>
      <p><strong>Year:</strong> {{ movie.Year }}</p>
      <p><strong>Genre:</strong> {{ movie.Genre }}</p>
      <p><strong>Director:</strong> {{ movie.Director }}</p>
      <p><strong>Actors:</strong> {{ movie.Actors }}</p>
      <p class="plot"><strong>Plot:</strong> {{ movie.Plot }}</p>
    </div>
  </div>

  <p v-else class="loading">Loading movie details...</p>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()
const movie = ref(null)

function goBack() {
  router.push('/')
}

onMounted(async () => {
  const id = route.params.id
  const res = await fetch(`https://www.omdbapi.com/?apikey=${import.meta.env.VITE_OMDB_API_KEY}&i=${id}`)
  const data = await res.json()
  movie.value = data
})
</script>



<style scoped>
.movie-detail {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: flex-start;
  background-color: #f7faff;
  min-height: 100vh;
  padding: 40px 20px;
  color: #222;
  gap: 40px;
}


.back-btn {
  position: fixed;
  top: 80px; 
  left: 30px;
  background-color: #1a73e8;
  color: white;
  border: none;
  padding: 10px 18px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
  z-index: 1000; 
  transition: all 0.3s ease;
}


.back-btn:hover {
  background-color: #0b59d0;
  transform: translateY(-2px);
}

.poster-section {
  flex: 1 1 300px;
  display: flex;
  justify-content: center;
}

.poster-section img {
  max-width: 300px;
  width: 100%;
  border-radius: 12px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.15);
}

.info-section {
  flex: 2 1 400px;
  background-color: #ffffff;
  border-radius: 12px;
  padding: 25px 30px;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
}

.info-section h1 {
  color: #1a73e8;
  margin-bottom: 15px;
  font-size: 2rem;
}

.info-section p {
  margin: 8px 0;
  font-size: 1.05rem;
  color: #333;
}

.info-section strong {
  color: #0b59d0;
}

.plot {
  margin-top: 15px;
  line-height: 1.6;
}

.loading {
  text-align: center;
  font-size: 1.3rem;
  color: #1a73e8;
  margin-top: 100px;
}

@media (max-width: 768px) {
  .movie-detail {
    flex-direction: column;
    align-items: center;
  }

  .info-section {
    width: 100%;
  }

  .back-btn {
    position: static;
    margin-bottom: 20px;
  }
}
</style>
