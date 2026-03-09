<template>
  <div class="app">
    <h1>🌍 Explorador de Países</h1>
    
    <!-- Campo de búsqueda -->
    <div class="search-container">
      <input 
        v-model="filtro" 
        type="text" 
        placeholder="Buscar país por nombre o región..."
        class="search-input"
      >
    </div>

    <!-- Indicador de carga -->
    <div v-if="cargando" class="loading">
      <div class="spinner"></div>
      <p>Cargando países...</p>
    </div>

    <!-- Mensaje de error -->
    <div v-else-if="error" class="error">
      <p>❌ {{ error }}</p>
    </div>

    <!-- Mensaje si no hay resultados -->
    <div v-else-if="paisesFiltrados.length === 0" class="no-results">
      <p>No se encontraron países con "{{ filtro }}"</p>
    </div>

    <!-- Lista de países -->
    <div v-else class="countries-grid">
      <div 
        v-for="pais in paisesFiltrados" 
        :key="pais.name.common"
        class="country-card"
      >
        <img 
          :src="pais.flags.png" 
          :alt="`Bandera de ${pais.name.common}`"
          class="flag"
        >
        <div class="country-info">
          <h2>{{ pais.name.common }}</h2>
          <p><strong>Capital:</strong> {{ pais.capital?.[0] || 'N/A' }}</p>
          <p><strong>Región:</strong> {{ pais.region }}</p>
          <p><strong>Población:</strong> {{ formatPoblacion(pais.population) }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'

// Variables reactivas
const paises = ref([])
const cargando = ref(true)
const error = ref(null)
const filtro = ref('')

// Función para formatear la población
const formatPoblacion = (poblacion) => {
  return new Intl.NumberFormat('es-ES').format(poblacion)
}

// Propiedad computada para filtrar países
const paisesFiltrados = computed(() => {
  if (!filtro.value) return paises.value
  
  const filtroLower = filtro.value.toLowerCase()
  return paises.value.filter(pais => {
    return pais.name.common.toLowerCase().includes(filtroLower) ||
          pais.region.toLowerCase().includes(filtroLower)
  })
})

// Obtener datos de la API
const fetchPaises = async () => {
  try {
    const response = await fetch('https://restcountries.com/v3.1/all?fields=name,flags,capital,region,subregion,population,languages,currencies')
    
    if (!response.ok) {
      throw new Error(`Error HTTP: ${response.status}`)
    }
    
    const data = await response.json()
    paises.value = data
  } catch (err) {
    error.value = 'No fue posible obtener los datos de la API. Por favor, intenta de nuevo más tarde.'
    console.error('Error fetching countries:', err)
  } finally {
    cargando.value = false
  }
}

// Llamar a la API cuando el componente se monte
onMounted(() => {
  fetchPaises()
})
</script>

<style scoped>
.app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Arial', sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
}

.search-container {
  margin-bottom: 30px;
  display: flex;
  justify-content: center;
}

.search-input {
  width: 100%;
  max-width: 500px;
  padding: 12px 20px;
  font-size: 16px;
  border: 2px solid #ddd;
  border-radius: 25px;
  outline: none;
  transition: border-color 0.3s;
}

.search-input:focus {
  border-color: #007bff;
}

.countries-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
  padding: 20px 0;
}

.country-card {
  background: white;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s, box-shadow 0.3s;
}

.country-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
}

.flag {
  width: 100%;
  height: 160px;
  object-fit: cover;
  border-bottom: 1px solid #eee;
}

.country-info {
  padding: 15px;
}

.country-info h2 {
  margin: 0 0 10px 0;
  font-size: 1.2rem;
  color: #333;
}

.country-info p {
  margin: 5px 0;
  color: #666;
  font-size: 0.9rem;
}

.country-info strong {
  color: #333;
}

.loading {
  text-align: center;
  padding: 40px;
}

.spinner {
  border: 4px solid #f3f3f3;
  border-top: 4px solid #007bff;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  animation: spin 1s linear infinite;
  margin: 0 auto 20px;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.error {
  text-align: center;
  padding: 40px;
  background: #fff3f3;
  border-radius: 10px;
  color: #dc3545;
  border: 1px solid #f5c6cb;
}

.no-results {
  text-align: center;
  padding: 40px;
  color: #666;
  font-size: 1.1rem;
}
</style>