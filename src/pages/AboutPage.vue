<template>
  <div class="about container">
    <h1>🎬 Movie Recommendation Hub</h1>
    <p>
      This website is created to demonstrate working with <strong>Vue 3</strong> and
      <strong>OMDb API</strong>. You can search for movies, view details, and check ratings.
    </p>
    <p>
      💻 Developed by: <strong>Danara Bagauova</strong>, <strong>Makhamet Yerdaúlet</strong>, and <strong>Shoibek Arman</strong><br />
      📚 Technologies used: Vue 3, Vue Router, Axios, Vite, OMDb API
    </p>
  </div>
</template>

<script setup>
</script>




<style scoped>
.about {
  background-color: #f7faff;
  min-height: 100vh;
  padding: 60px 20px;
  text-align: center;
  color: #1a1a1a;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.about h1 {
  color: #1a73e8;
  font-size: 2.2rem;
  margin-bottom: 20px;
}

.about p {
  font-size: 1.1rem;
  line-height: 1.7;
  color: #333;
  max-width: 700px;
  margin: 0 auto 20px;
  background: #ffffff;
  border-radius: 10px;
  padding: 20px 25px;
  box-shadow: 0 2px 10px rgba(26, 115, 232, 0.1);
  transition: transform 0.3s ease;
}

.about p:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 14px rgba(26, 115, 232, 0.15);
}

.about strong {
  color: #1a73e8;
}

/* Адаптивность */
@media (max-width: 600px) {
  .about h1 {
    font-size: 1.8rem;
  }

  .about p {
    font-size: 1rem;
    padding: 15px 18px;
  }
}
</style>
