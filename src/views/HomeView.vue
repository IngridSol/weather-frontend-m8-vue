<template>
  <main class="page">
    <header class="header">
      <h1>Weather App - Módulo 8</h1>

      <nav class="menu">
  <router-link to="/">🏠 Inicio</router-link>

  <router-link to="/favoritos">
    ⭐ Favoritos
  </router-link>

  <router-link to="/preferencias">
    ⚙️ Preferencias
  </router-link>

  <router-link
    v-if="!isAuthenticated"
    to="/login"
  >
    🔑 Login
  </router-link>

  <button
    v-else
    @click="cerrarSesion"
  >
    🚪 Cerrar sesión
  </button>
</nav>
    </header>

    <section class="card">
      <h2>Aplicación de clima</h2>

      <p v-if="usuarioActual">
        Bienvenida, {{ usuarioActual.nombre }}.
      </p>

      <p v-else>
        Inicia sesión para ver tus lugares favoritos y preferencias de clima.
      </p>

      <WeatherApp />
    </section>
  </main>
</template>

<script setup>
import { computed } from 'vue'
import { useStore } from 'vuex'
import { useRouter } from 'vue-router'
import WeatherApp from '../WeatherApp.vue'

const store = useStore()
const router = useRouter()

const usuarioActual = computed(() => store.state.usuarioActual)
const isAuthenticated = computed(() => store.getters.isAuthenticated)

function cerrarSesion() {
  store.dispatch('logout')
  router.push('/login')
}
</script>

<style scoped>
.menu {
  display: flex;
  gap: 15px;
  align-items: center;
  margin: 20px 0;
  flex-wrap: wrap;
}

.menu a {
  text-decoration: none;
  color: #1976d2;
  font-weight: bold;
}

.menu a:hover {
  color: #0d47a1;
}

.menu button {
  padding: 6px 12px;
  cursor: pointer;
  border-radius: 6px;
  border: none;
  background: #1976d2;
  color: white;
}

.menu button:hover {
  background: #0d47a1;
}
</style>