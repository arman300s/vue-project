<template>
  <header class="navbar">
    <div class="logo" @click="goHome">🎬 MovieHub</div>
    <nav class="nav-links">
      <router-link to="/" class="link" active-class="active">Home</router-link>
      <router-link to="/about" class="link" active-class="active">About</router-link>
    </nav>
  </header>
</template>

<script setup>
import { useRouter } from 'vue-router'
const router = useRouter()
const goHome = () => router.push('/')
</script>

<style scoped>
.navbar {
  background-color: #ffffff;
  border-bottom: 2px solid #e3f2fd;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 40px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  position: sticky;
  top: 0;
  z-index: 1000;
}

.logo {
  cursor: pointer;
  color: #1976d2;
  font-size: 1.6rem;
  font-weight: 700;
  letter-spacing: 0.5px;
  transition: transform 0.2s ease, color 0.2s ease;
}

.logo:hover {
  color: #0b59d0;
  transform: scale(1.05);
}

.nav-links {
  display: flex;
  gap: 24px;
}

.link {
  color: #1565c0;
  text-decoration: none;
  font-weight: 500;
  font-size: 1.05rem;
  transition: all 0.25s ease;
  position: relative;
}

/* Подчёркивание при наведении */
.link::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: -4px;
  width: 0%;
  height: 2px;
  background-color: #1565c0;
  transition: width 0.3s ease;
}

.link:hover::after {
  width: 100%;
}

.link.active {
  color: #0d47a1;
  font-weight: 600;
}

@media (max-width: 600px) {
  .navbar {
    flex-direction: column;
    gap: 10px;
    padding: 10px 20px;
  }

  .nav-links {
    gap: 16px;
  }
}
</style>
