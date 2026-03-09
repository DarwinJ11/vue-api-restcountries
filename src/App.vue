<template>
  <div class="app">

    <header class="header">
      <div class="header-inner">
        <div class="titulo-wrap">
          <img src="/public/atlas-2319505_640.png" alt="Atlas" class="atlas-img" />
          <div>
            <h1 class="titulo">Explorador de Países</h1>
            <p class="subtitulo">Información en tiempo real de todos los países del mundo</p>
          </div>
        </div>
      </div>
    </header>

    <section class="controles">
      <input
        v-model="busqueda"
        type="text"
        placeholder="🔎 Buscar país por nombre..."
        class="input-busqueda"
      />
      <select v-model="regionFiltro" class="select-region">
        <option value="">Todas las regiones</option>
        <option v-for="region in regiones" :key="region" :value="region">{{ region }}</option>
      </select>
    </section>

    <div class="contador" v-if="!cargando">
      Mostrando <strong>{{ paisesFiltrados.length }}</strong> países
    </div>

    <div v-if="cargando" class="cargando">
      <div class="spinner"></div>
      <p>Cargando países...</p>
    </div>

    <div v-else-if="error" class="error">
       No fue posible obtener los datos de la API. Intenta de nuevo más tarde.
    </div>

    <div v-else-if="paisesFiltrados.length === 0" class="sin-resultados">
       No se encontraron países con "<strong>{{ busqueda }}</strong>"
    </div>

    <main v-else class="grid">
      <PaisCard
        v-for="pais in paisesFiltrados"
        :key="pais.name?.common"
        :pais="pais"
      />
    </main>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import PaisCard from './components/PaisCard.vue'

const paises = ref([])
const busqueda = ref('')
const regionFiltro = ref('')
const cargando = ref(true)
const error = ref(false)

const regiones = computed(() => {
  const set = new Set(paises.value.map(p => p.region).filter(Boolean))
  return [...set].sort()
})

const paisesFiltrados = computed(() => {
  return paises.value.filter(pais => {
    const nombre = pais.name?.common?.toLowerCase() || ''
    const coincideNombre = nombre.includes(busqueda.value.toLowerCase())
    const coincideRegion = regionFiltro.value === '' || pais.region === regionFiltro.value
    return coincideNombre && coincideRegion
  })
})


onMounted(async () => {
  try {
    const respuesta = await fetch(
      'https://restcountries.com/v3.1/all?fields=name,flags,capital,region,subregion,population,languages,currencies'
    )
    if (!respuesta.ok) throw new Error('Error en la respuesta de la API')
    const datos = await respuesta.json()

    paises.value = datos.sort((a, b) =>
      (a.name?.common || '').localeCompare(b.name?.common || '')
    )
  } catch (e) {
    error.value = true
    console.error(e)
  } finally {
    cargando.value = false
  }
})
</script>

<style scoped>
.app {
  min-height: 100vh;
  padding-bottom: 60px;
}


.header {
  background: rgba(255, 255, 255, 0.03);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--glass-border);
  padding: 40px 24px 32px;
  text-align: center;
}

.titulo-wrap {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
}

.atlas-img {
  width: 90px;
  height: 90px;
  object-fit: contain;
  filter: brightness(0.9) drop-shadow(0 0 12px rgba(56, 189, 248, 0.4));
  border-radius: 8px;
}

.titulo {
  font-size: clamp(1.8rem, 4vw, 2.8rem);
  font-weight: 700;
  background: linear-gradient(90deg, var(--accent), var(--accent2));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 8px;
}

.subtitulo {
  color: var(--muted);
  font-size: 1rem;
  font-weight: 300;
}


.controles {
  max-width: 900px;
  margin: 30px auto 10px;
  padding: 0 20px;
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.input-busqueda {
  flex: 1;
  min-width: 200px;
  padding: 12px 18px;
  background: var(--glass-bg);
  backdrop-filter: blur(12px);
  border: 1px solid var(--glass-border);
  border-radius: 12px;
  color: var(--text);
  font-family: 'Outfit', sans-serif;
  font-size: 0.95rem;
  outline: none;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.input-busqueda:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(56, 189, 248, 0.15);
}

.input-busqueda::placeholder {
  color: var(--muted);
}

.select-region {
  padding: 12px 18px;
  background: var(--glass-bg);
  backdrop-filter: blur(12px);
  border: 1px solid var(--glass-border);
  border-radius: 12px;
  color: var(--text);
  font-family: 'Outfit', sans-serif;
  font-size: 0.95rem;
  outline: none;
  cursor: pointer;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.select-region:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(56, 189, 248, 0.15);
}

.select-region option {
  background: #0d2744;
  color: var(--text);
}

.contador {
  max-width: 900px;
  margin: 10px auto 20px;
  padding: 0 20px;
  color: var(--muted);
  font-size: 0.875rem;
}

.contador strong {
  color: var(--accent);
}

.cargando, .error, .sin-resultados {
  text-align: center;
  padding: 80px 20px;
  color: var(--muted);
  font-size: 1.1rem;
}

.spinner {
  width: 48px;
  height: 48px;
  border: 4px solid var(--glass-border);
  border-top-color: var(--accent);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
  margin: 0 auto 20px;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.error {
  color: #f87171;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 20px;
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 20px;
}
</style>
