<template>
  <div class="api-page">
    <h2>Consult API</h2>
    <form @submit.prevent="consultApi">
      <div class="form-group">
        <label>signal_list_name</label>
        <input v-model="form.signal_list_name" required />
      </div>
      <div class="form-group">
        <label>timeframe</label>
        <input v-model="form.timeframe" required />
      </div>
      <div class="form-group">
        <label>trigger_usability</label>
        <input v-model="form.trigger_usability" required />
      </div>
      <div class="form-group">
        <label>signalname</label>
        <input v-model="form.signalname" required />
      </div>
      <div class="form-group">
        <label>is_signal_active</label>
        <input v-model="form.is_signal_active" required />
      </div>
      <button type="submit">Send</button>
    </form>
    <div v-if="response" class="response">
      <h3>API Response</h3>
      <pre>{{ response }}</pre>
    </div>
    <div v-if="error" class="error">
      <h3>Error</h3>
      <pre>{{ error }}</pre>
    </div>
  </div>

</template>

<script setup>
import { reactive, ref } from 'vue'
import axios from 'axios'

// Interfaces for API response
/**
 * @typedef {Object} InParams
 * @property {string} signal_list_name
 * @property {string} timeframe
 * @property {string} trigger_usability
 * @property {string} signalname
 * @property {string} is_signal_active
 */

/**
 * @typedef {Object} ApiResponse
 * @property {string} resultx
 * @property {string} errorx
 * @property {InParams} inParams
 */

const form = reactive({
  signal_list_name: 'pls_usd',
  timeframe: '5m',
  trigger_usability: 'buy',
  signalname: 'impulse_macd_signal_white<bottom_red_line',
  is_signal_active: '1',
})

const response = ref(null)
const error = ref(null)

async function consultApi() {
  response.value = null
  error.value = null
  try {
    const { data } = await axios.post(
      'https://fastapi-app-production-d82b.up.railway.app/items/',
      { ...form },
      { headers: { 'Content-Type': 'application/json' } }
    )
    response.value = data
  } catch (e) {
    error.value = e.response?.data || e.message
  }
}
</script>

<style scoped>
.api-page {
  max-width: 500px;
  margin: 2rem auto;
  padding: 2rem;
  background: #fff;
  border-radius: 1em;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}
.form-group {
  margin-bottom: 1rem;
}
label {
  display: block;
  margin-bottom: 0.25rem;
  font-weight: bold;
}
input {
  width: 100%;
  padding: 0.5em;
  border: 1px solid #ccc;
  border-radius: 0.5em;
}
button {
  background: #42b883;
  color: #fff;
  border: none;
  padding: 0.75em 2em;
  border-radius: 2em;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.2s;
}
button:hover {
  background: #35495e;
}
.response, .error {
  margin-top: 2rem;
  padding: 1rem;
  border-radius: 0.5em;
  background: #f3f6fa;
  color: #333;
}
.error {
  background: #ffeaea;
  color: #b00020;
}
</style>
