<template>
  <div class="card">
    <div class="flag-wrap">
      <img :src="pais.flags?.svg || pais.flags?.png" :alt="`Bandera de ${nombre}`" class="flag" />
    </div>
    <div class="info">
      <h2 class="nombre">{{ nombre }}</h2>
      <p><span class="label">Capital:</span> {{ capital }}</p>
      <p><span class="label">Región:</span> {{ pais.region }}</p>
      <p><span class="label">Subregión:</span> {{ pais.subregion || '—' }}</p>
      <p><span class="label">Población:</span> {{ formatPoblacion(pais.population) }}</p>
      <p><span class="label">Idiomas:</span> {{ idiomas }}</p>
      <p><span class="label">Moneda:</span> {{ moneda }}</p>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  pais: {
    type: Object,
    required: true
  }
})

const nombre = props.pais.name?.common || 'Desconocido'

const capital = Array.isArray(props.pais.capital)
  ? props.pais.capital[0]
  : props.pais.capital || '—'

const idiomas = props.pais.languages
  ? Object.values(props.pais.languages).join(', ')
  : '—'

const moneda = props.pais.currencies
  ? Object.values(props.pais.currencies).map(c => `${c.name} (${c.symbol || ''})`).join(', ')
  : '—'

function formatPoblacion(num) {
  if (!num) return '—'
  return num.toLocaleString('es-MX')
}
</script>

<style scoped>
.card {
  background: var(--glass-bg);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid var(--glass-border);
  border-radius: 16px;
  overflow: hidden;
  transition: transform 0.25s, box-shadow 0.25s, border-color 0.25s;
  display: flex;
  flex-direction: column;
}

.card:hover {
  transform: translateY(-6px);
  box-shadow: 0 16px 40px rgba(56, 189, 248, 0.15);
  border-color: rgba(56, 189, 248, 0.35);
}

.flag-wrap {
  width: 100%;
  height: 160px;
  overflow: hidden;
  background: rgba(0, 0, 0, 0.2);
}

.flag {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s;
}

.card:hover .flag {
  transform: scale(1.05);
}

.info {
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 0.875rem;
}

.nombre {
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--text);
  margin-bottom: 6px;
}

.label {
  color: var(--accent);
  font-weight: 600;
  margin-right: 4px;
}

p {
  color: var(--muted);
  line-height: 1.4;
}
</style>
