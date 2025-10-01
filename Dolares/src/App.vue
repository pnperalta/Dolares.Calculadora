<script setup>
import { ref, onMounted } from 'vue'

const dolares = ref([])
const OP = ref("")
const MontoD = ref("")
const MontoP = ref("")
const tipo = ref("")
const TotalD = ref(0)
const TotalP = ref(0)
const loading = ref(true)
const dolarOficial = ref(null)

async function cargarDolares() {
  try {
    const respuesta = await fetch("https://dolarapi.com/v1/dolares")
    const data = await respuesta.json()
    console.log("Datos cargados:", data)
    dolares.value = data
    dolarOficial.value = data.find(d => d.casa === 'oficial')
    loading.value = false
  } catch (error) {
    console.log(error)
    alert("Error al cargar las cotizaciones. Por favor, recarga la página.")
    loading.value = false
  }
}

function calcular() {
  if (!tipo.value) {
    alert("Por favor seleccione un tipo de dólar")
    return
  }
  if (!OP.value) {
    alert("Por favor seleccione una operación (Comprar/Vender)")
    return
  }

  const dolarSeleccionado = dolares.value.find(d => d.casa === tipo.value)

  if (!dolarSeleccionado) {
    alert("No se encontró el tipo de dólar seleccionado")
    return
  }

  const compra = parseFloat(dolarSeleccionado.compra)
  const venta = parseFloat(dolarSeleccionado.venta)

  if (OP.value === 'Comprar') {
    const monto = parseFloat(MontoP.value)
    if (monto > 0) {
      TotalD.value = (monto / venta).toFixed(2)
      TotalP.value = 0
    } else {
      alert("Por favor ingrese un monto en pesos válido")
    }
  } else if (OP.value === 'Vender') {
    const monto = parseFloat(MontoD.value)
    if (monto > 0) {
      TotalP.value = (monto * compra).toFixed(2)
      TotalD.value = 0
    } else {
      alert("Por favor ingrese un monto en dólares válido")
    }
  }
}

function getColor(casa) {
  const colores = {
    oficial: '#6b7280',
    blue: '#3b82f6',
    bolsa: '#6366f1',
    contadoconliqui: '#22c55e',
    mayorista: '#ec4899',
    tarjeta: '#f97316',
    cripto: '#eab308',
  }
  return colores[casa] || '#6b7280'
}

function calcularBrecha(dolar) {
  if (!dolarOficial.value || dolar.casa === 'oficial') return 0
  return ((dolar.venta - dolarOficial.value.venta) / dolarOficial.value.venta * 100).toFixed(2)
}

function cambiarOperacion() {
  MontoD.value = ""
  MontoP.value = ""
  TotalD.value = 0
  TotalP.value = 0
}

onMounted(() => {
  cargarDolares()
})
</script>

<template>
  <div v-if="loading" class="loading-container">
    <div class="loading-content">
      <div class="loading-icon">💵</div>
      <div class="loading-text">Cargando cotizaciones...</div>
    </div>
  </div>

  <div v-else class="container">
    <div class="max-width">
      <h1 class="title">Cotización del Dólar en Argentina</h1>
      <p class="subtitle" v-if="dolares.length > 0" style="color: #222830;">
        Actualizado: {{ new Date(dolares[0].fechaActualizacion).toLocaleString('es-AR') }}
      </p>

      <div class="cards-grid">
        <div v-for="(dolar, index) in dolares" :key="index" class="card">
          <div class="card-header">
            <h2 class="card-title" :style="{ color: getColor(dolar.casa) }">
              {{ dolar.nombre }}
            </h2>
            <span v-if="calcularBrecha(dolar) > 0" class="badge badge-positive">
              +{{ calcularBrecha(dolar) }}%
            </span>
            <span v-else-if="calcularBrecha(dolar) < 0" class="badge badge-negative">
              {{ calcularBrecha(dolar) }}%
            </span>
          </div>
          <div class="card-content">
            <div class="price-row">
              <span class="price-label">Compra</span>
              <span class="price-value price-compra">${{ dolar.compra }}</span>
            </div>
            <div class="price-row">
              <span class="price-label">Venta</span>
              <span class="price-value price-venta">${{ dolar.venta }}</span>
            </div>
          </div>
        </div>
      </div>

      <div class="calculator">
        <h2 class="calculator-title">Calculadora de Conversión</h2>
        <div class="form-container">
          <div class="form-group">
            <label class="form-label">Tipo de dólar</label>
            <select v-model="tipo" class="form-select">
              <option value="">Selecciona tipo de dólar</option>
              <option v-for="(dolar, index) in dolares" :key="index" :value="dolar.casa">
                {{ dolar.nombre }} - Compra: ${{ dolar.compra }} / Venta: ${{ dolar.venta }}
              </option>
            </select>
          </div>

          <div class="form-group">
            <label class="form-label">Operación</label>
            <select v-model="OP" @change="cambiarOperacion" class="form-select">
              <option value="">Selecciona operación</option>
              <option value="Comprar">Comprar Dólares (Tengo Pesos → Quiero USD)</option>
              <option value="Vender">Vender Dólares (Tengo USD → Quiero Pesos)</option>
            </select>
          </div>

          <div v-if="OP === 'Comprar'" class="form-group">
            <label class="form-label">¿Cuántos pesos argentinos tenés?</label>
            <div class="input-wrapper">
              <span class="input-prefix">$</span>
              <input 
                type="number" 
                v-model="MontoP"
                class="form-input input-with-prefix"
                placeholder="100000"
                min="0"
              />
            </div>
            <p class="form-hint">Se usará el precio de VENTA</p>
          </div>

          <div v-if="OP === 'Vender'" class="form-group">
            <label class="form-label">¿Cuántos dólares tenés?</label>
            <div class="input-wrapper">
              <span class="input-prefix input-prefix-usd">USD</span>
              <input 
                type="number" 
                v-model="MontoD"
                class="form-input input-with-prefix-usd"
                placeholder="100"
                min="0"
                step="0.01"
              />
            </div>
            <p class="form-hint">Se usará el precio de COMPRA</p>
          </div>

          <button @click="calcular" class="btn-calcular">
            Calcular
          </button>

          <div v-if="TotalD > 0 && OP === 'Comprar'" class="result result-compra">
            <p class="result-label">Vas a recibir</p>
            <p class="result-value">USD ${{ TotalD }}</p>
            <p class="result-detail">Por ${{ MontoP }} pesos argentinos</p>
          </div>

          <div v-if="TotalP > 0 && OP === 'Vender'" class="result result-venta">
            <p class="result-label">Vas a recibir</p>
            <p class="result-value">${{ TotalP }}</p>
            <p class="result-detail">Por USD ${{ MontoD }} dólares</p>
          </div>
        </div>
      </div>

      <div class="footer">
        <p>Cotizaciones obtenidas de <a href="https://dolarapi.com" target="_blank" rel="noopener noreferrer">DolarAPI.com</a></p>
        <p>Los valores son orientativos y pueden variar según la institución.</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.loading-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(to bottom right, #eff6ff, #f0fdf4);
}

.loading-content {
  text-align: center;
}

.loading-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
}

.loading-text {
  font-size: 1.25rem;
  font-weight: 600;
  color: #222830;
}

.container {
  min-height: 100vh;
  background: #ffffff;
  padding: 1rem;
}

.max-width {
  max-width: 1152px;
  margin: 0 auto;
}

.title {
  font-size: 1.875rem;
  font-weight: 700;
  text-align: center;
  color: #1f2937;
  margin-top: 1.5rem;
  margin-bottom: 0.5rem;
}

.subtitle {
  text-align: center;
  color: #545964;
  margin-bottom: 2rem;
}

.cards-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
  margin-bottom: 2rem;
}

@media (min-width: 768px) {
  .cards-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .cards-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.card {
  background: rgb(214, 214, 214);
  border-radius: 0.5rem;
  padding: 1.5rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  border: 1px solid rgb(214, 214, 214);
}

.card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 1rem;
}

.card-title {
  font-size: 1.25rem;
  font-weight: 700;
  margin: 0;
}

.badge {
  font-size: 0.875rem;
  font-weight: 600;
  padding: 0.25rem 0.5rem;
  border-radius: 0.25rem;
}

.badge-positive {
  color: #352154;
  background: #d1fae5;
}

.badge-negative {
  color: #dc2626;
  background: #fee2e2;
}

.card-content {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.price-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.price-label {
  color: #6b7280;
}

.price-value {
  font-size: 1.5rem;
  font-weight: 700;
}

.price-compra {
  color: #059669;
}

.price-venta {
  color: #dc2626;
}

.calculator {
  background: white;
  border-radius: 0.5rem;
  padding: 2rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  border: 1px solid #e5e7eb;
}

.calculator-title {
  font-size: 1.5rem;
  font-weight: 700;
  text-align: center;
  margin-bottom: 1.5rem;
  color: #1f2937;
}

.form-container {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-label {
  font-size: 1rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: #374151;
}

.form-select,
.form-input {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #d1d1d1;
  border-radius: 0.5rem;
  font-size: 1rem;
  background: white;
  transition: border-color 0.2s;
}

.form-select:focus,
.form-input:focus {
  outline: none;
  border-color: #b1b1b1;
}

.input-wrapper {
  position: relative;
}

.input-prefix {
  position: absolute;
  left: 0.75rem;
  top: 0.75rem;
  color: #6b7280;
  font-size: 1.125rem;
}

.input-prefix-usd {
  left: 0.75rem;
}

.input-with-prefix {
  padding-left: 2rem;
}

.input-with-prefix-usd {
  padding-left: 3.5rem;
}

.form-hint {
  font-size: 0.875rem;
  color: #6b7280;
  margin-top: 0.25rem;
}

.btn-calcular {
  width: 100%;
  background: #898989;
  color: white;
  font-weight: 700;
  padding: 1rem 1.5rem;
  border-radius: 0.5rem;
  border: none;
  font-size: 1.125rem;
  cursor: pointer;
  transition: background-color 0.2s;
}

.btn-calcular:hover {
  background: #545454;
}

.result {
  margin-top: 1.5rem;
  padding: 1.5rem;
  border-radius: 0.5rem;
  border: 2px solid;
}

.result-compra {
  background: #f0fdf4;
  border-color: #22c55e;
}

.result-venta {
  background: #eff6ff;
  border-color: #3b82f6;
}

.result-label {
  font-size: 1.25rem;
  font-weight: 700;
  text-align: center;
  margin-bottom: 0.5rem;
}

.result-compra .result-label {
  color: #166534;
}

.result-venta .result-label {
  color: #1e40af;
}

.result-value {
  font-size: 2.25rem;
  font-weight: 700;
  text-align: center;
  margin: 0;
}

.result-compra .result-value {
  color: #14532d;
}

.result-venta .result-value {
  color: #1e3a8a;
}

.result-detail {
  font-size: 0.875rem;
  text-align: center;
  margin-top: 0.5rem;
}

.result-compra .result-detail {
  color: #166534;
}

.result-venta .result-detail {
  color: #1e40af;
}

.footer {
  margin-top: 1.5rem;
  text-align: center;
  color: #6b7280;
  font-size: 0.875rem;
}

.footer p {
  margin: 0.25rem 0;
}

.footer a {
  color: #2563eb;
  text-decoration: none;
}

.footer a:hover {
  text-decoration: underline;
}
</style>