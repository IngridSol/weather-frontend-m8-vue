<script setup>
import { computed, onMounted, ref } from 'vue'

const busqueda = ref('')
const unidad = ref('C')
const lugarSeleccionado = ref(null)
const cargando = ref(false)
const error = ref('')

const lugares = ref([
  {
    id: 1,
    nombre: 'Coyhaique',
    latitud: -45.5712,
    longitud: -72.0685,
    temperatura: null,
    estado: 'Cargando...',
    icono: '🌤️',
    pronostico: []
  },
  {
    id: 2,
    nombre: 'Puerto Aysén',
    latitud: -45.4000,
    longitud: -72.7000,
    temperatura: null,
    estado: 'Cargando...',
    icono: '🌧️',
    pronostico: []
  },
  {
    id: 3,
    nombre: 'Chile Chico',
    latitud: -46.5410,
    longitud: -71.7220,
    temperatura: null,
    estado: 'Cargando...',
    icono: '☀️',
    pronostico: []
  },
  {
    id: 4,
    nombre: 'Cochrane',
    latitud: -47.2530,
    longitud: -72.5730,
    temperatura: null,
    estado: 'Cargando...',
    icono: '🌥️',
    pronostico: []
  },
  {
    id: 5,
    nombre: 'Puerto Cisnes',
    latitud: -44.7470,
    longitud: -72.6960,
    temperatura: null,
    estado: 'Cargando...',
    icono: '🌧️',
    pronostico: []
  }
])

const codigosClima = {
  0: { estado: 'Despejado', icono: '☀️' },
  1: { estado: 'Mayormente despejado', icono: '🌤️' },
  2: { estado: 'Parcialmente nublado', icono: '⛅' },
  3: { estado: 'Nublado', icono: '☁️' },
  45: { estado: 'Niebla', icono: '🌫️' },
  48: { estado: 'Niebla con escarcha', icono: '🌫️' },
  51: { estado: 'Llovizna ligera', icono: '🌦️' },
  53: { estado: 'Llovizna moderada', icono: '🌦️' },
  55: { estado: 'Llovizna intensa', icono: '🌧️' },
  61: { estado: 'Lluvia ligera', icono: '🌧️' },
  63: { estado: 'Lluvia moderada', icono: '🌧️' },
  65: { estado: 'Lluvia intensa', icono: '🌧️' },
  71: { estado: 'Nieve ligera', icono: '🌨️' },
  73: { estado: 'Nieve moderada', icono: '🌨️' },
  75: { estado: 'Nieve intensa', icono: '❄️' },
  80: { estado: 'Chubascos ligeros', icono: '🌦️' },
  81: { estado: 'Chubascos moderados', icono: '🌧️' },
  82: { estado: 'Chubascos fuertes', icono: '⛈️' },
  95: { estado: 'Tormenta', icono: '⛈️' },
  96: { estado: 'Tormenta con granizo', icono: '⛈️' },
  99: { estado: 'Tormenta fuerte', icono: '⛈️' }
}

const diasSemana = [
  'Domingo',
  'Lunes',
  'Martes',
  'Miércoles',
  'Jueves',
  'Viernes',
  'Sábado'
]

const lugaresFiltrados = computed(() => {
  return lugares.value.filter((lugar) =>
    lugar.nombre.toLowerCase().includes(busqueda.value.toLowerCase())
  )
})

const estadisticas = computed(() => {
  if (!lugarSeleccionado.value || lugarSeleccionado.value.pronostico.length === 0) {
    return null
  }

  const pronostico = lugarSeleccionado.value.pronostico
  const minimas = pronostico.map((dia) => dia.min)
  const maximas = pronostico.map((dia) => dia.max)

  const promedio =
    pronostico.reduce((suma, dia) => suma + (dia.min + dia.max) / 2, 0) /
    pronostico.length

  return {
    minima: Math.min(...minimas),
    maxima: Math.max(...maximas),
    promedio: promedio.toFixed(1),
    diasLluviosos: pronostico.filter((dia) =>
      dia.estado.toLowerCase().includes('lluv') ||
      dia.estado.toLowerCase().includes('chubasco')
    ).length,
    diasSoleados: pronostico.filter((dia) =>
      dia.estado.toLowerCase().includes('despejado')
    ).length
  }
})

const alerta = computed(() => {
  if (!estadisticas.value) {
    return ''
  }

  if (estadisticas.value.minima <= 1) {
    return '❄️ Alerta de frío: se esperan temperaturas muy bajas.'
  }

  if (estadisticas.value.diasLluviosos >= 3) {
    return '🌧️ Semana lluviosa: se esperan varios días de lluvia.'
  }

  if (Number(estadisticas.value.promedio) > 20) {
    return '☀️ Alerta de calor: el promedio semanal supera los 20°C.'
  }

  return '✅ No hay alertas importantes para esta semana.'
})

async function cargarClima() {
  cargando.value = true
  error.value = ''

  try {
    const resultados = await Promise.all(
      lugares.value.map(async (lugar) => {
        const url =
          `https://api.open-meteo.com/v1/forecast?latitude=${lugar.latitud}` +
          `&longitude=${lugar.longitud}` +
          `&current=temperature_2m,weather_code` +
          `&daily=weather_code,temperature_2m_max,temperature_2m_min` +
          `&timezone=auto`

        const respuesta = await fetch(url)

        if (!respuesta.ok) {
          throw new Error('No se pudo obtener la información del clima.')
        }

        const data = await respuesta.json()

        const climaActual =
          codigosClima[data.current.weather_code] ||
          { estado: 'Sin información', icono: '🌡️' }

        const pronostico = data.daily.time.map((fecha, index) => {
          const codigo = data.daily.weather_code[index]
          const climaDia =
            codigosClima[codigo] ||
            { estado: 'Sin información', icono: '🌡️' }

          const diaFecha = new Date(fecha + 'T00:00:00')

          return {
            dia: diasSemana[diaFecha.getDay()],
            min: Math.round(data.daily.temperature_2m_min[index]),
            max: Math.round(data.daily.temperature_2m_max[index]),
            estado: climaDia.estado
          }
        })

        return {
          ...lugar,
          temperatura: Math.round(data.current.temperature_2m),
          estado: climaActual.estado,
          icono: climaActual.icono,
          pronostico
        }
      })
    )

    lugares.value = resultados
  } catch (e) {
    error.value = 'No se pudo cargar la información del clima desde la API.'
  } finally {
    cargando.value = false
  }
}

function seleccionarLugar(lugar) {
  lugarSeleccionado.value = lugar
}

function volverInicio() {
  lugarSeleccionado.value = null
}

function temperaturaConvertida(valor) {
  if (valor === null || valor === undefined) {
    return '--'
  }

  if (unidad.value === 'F') {
    return Math.round((valor * 9) / 5 + 32)
  }

  return valor
}

onMounted(() => {
  cargarClima()
})
</script>

<template>
  <div class="contenedor">
    <header class="hero">
      <h1>App de Clima Región de Aysén</h1>
      <p class="subtitulo">
        Datos obtenidos desde una API real de clima.
      </p>
    </header>

    <main>
      <section v-if="!lugarSeleccionado" class="bloque">
        <h2>Inicio</h2>

        <p>
          Consulta el clima actual de distintas localidades de la Región de Aysén.
        </p>

        <p v-if="cargando" class="mensaje">
          Cargando información desde la API...
        </p>

        <p v-if="error" class="error">
          {{ error }}
        </p>

        <div class="formulario">
          <label>Buscar localidad</label>
          <input
            type="text"
            v-model="busqueda"
            placeholder="Ejemplo: Coyhaique"
          >

          <label>Unidad de temperatura</label>
          <select v-model="unidad">
            <option value="C">Celsius °C</option>
            <option value="F">Fahrenheit °F</option>
          </select>
        </div>

        <p v-if="lugaresFiltrados.length === 0">
          No se encontró la localidad buscada.
        </p>

        <div class="grid">
          <article
            v-for="lugar in lugaresFiltrados"
            :key="lugar.id"
            class="card"
          >
            <h3>{{ lugar.icono }} {{ lugar.nombre }}</h3>
            <p>
              Temperatura:
              {{ temperaturaConvertida(lugar.temperatura) }}°{{ unidad }}
            </p>
            <p>Estado: {{ lugar.estado }}</p>

            <button
              :disabled="lugar.pronostico.length === 0"
              @click="seleccionarLugar(lugar)"
            >
              Ver detalle
            </button>
          </article>
        </div>
      </section>

      <section v-else class="bloque">
        <button class="volver" @click="volverInicio">
          ← Volver al Inicio
        </button>

        <h2>Detalle de {{ lugarSeleccionado.nombre }}</h2>

        <div class="detalle">
          <h3>
            {{ lugarSeleccionado.icono }}
            Clima actual
          </h3>

          <p>
            Temperatura actual:
            {{ temperaturaConvertida(lugarSeleccionado.temperatura) }}°{{ unidad }}
          </p>

          <p>Estado: {{ lugarSeleccionado.estado }}</p>
        </div>

        <h3>Pronóstico semanal</h3>

        <div class="grid">
          <article
            v-for="dia in lugarSeleccionado.pronostico"
            :key="dia.dia"
            class="card"
          >
            <h4>{{ dia.dia }}</h4>
            <p>{{ dia.estado }}</p>
            <p>
              Mín:
              {{ temperaturaConvertida(dia.min) }}°{{ unidad }}
            </p>
            <p>
              Máx:
              {{ temperaturaConvertida(dia.max) }}°{{ unidad }}
            </p>
          </article>
        </div>

        <div v-if="estadisticas" class="detalle">
          <h3>Estadísticas de la semana</h3>

          <p>
            Temperatura mínima:
            {{ temperaturaConvertida(estadisticas.minima) }}°{{ unidad }}
          </p>

          <p>
            Temperatura máxima:
            {{ temperaturaConvertida(estadisticas.maxima) }}°{{ unidad }}
          </p>

          <p>
            Temperatura promedio:
            {{ temperaturaConvertida(Number(estadisticas.promedio)) }}°{{ unidad }}
          </p>

          <p>Días lluviosos: {{ estadisticas.diasLluviosos }}</p>
          <p>Días despejados: {{ estadisticas.diasSoleados }}</p>
        </div>

        <div class="alerta">
          <h3>Alertas de clima</h3>
          <p>{{ alerta }}</p>
        </div>
      </section>
    </main>
  </div>
</template>

<style>
body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background-color: #eef5fb;
  color: #333;
}

.contenedor {
  max-width: 1100px;
  margin: 0 auto;
  padding: 24px;
}

.hero {
  text-align: center;
  padding: 28px;
  background-color: #2e8b57;
  color: white;
  border-radius: 14px;
  margin-bottom: 24px;
}

.hero h1 {
  margin-bottom: 8px;
}

.subtitulo {
  font-size: 1rem;
  opacity: 0.9;
  margin-top: 5px;
}

.bloque {
  background-color: white;
  padding: 24px;
  border-radius: 14px;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.08);
}

.formulario {
  display: grid;
  gap: 10px;
  margin: 20px 0;
}

input,
select {
  padding: 10px;
  border: 1px solid #bbb;
  border-radius: 8px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 16px;
  margin-top: 20px;
}

.card {
  border: 1px solid #ddd;
  border-radius: 12px;
  padding: 18px;
  background-color: #f9fbfc;
  text-align: center;
}

.card h3 {
  color: #2e8b57;
}

button {
  padding: 10px 16px;
  border: none;
  border-radius: 8px;
  background-color: #2e8b57;
  color: white;
  cursor: pointer;
}

button:hover {
  background-color: #256f46;
}

button:disabled {
  background-color: #9ab8a7;
  cursor: not-allowed;
}

.volver {
  margin-bottom: 20px;
}

.detalle,
.alerta {
  margin-top: 22px;
  padding: 18px;
  border-radius: 12px;
  background-color: #f4f8fb;
}

.mensaje {
  color: #1976d2;
  font-weight: bold;
}

.error {
  color: #c0392b;
  font-weight: bold;
}
</style>