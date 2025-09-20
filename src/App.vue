

<script setup>
import ApiConsult from './components/ApiConsult.vue'
</script>

<template>
  <main class="landing-page">
   
    <section class="api-section">
      <ApiConsult />
    </section>
   
  </main>
</template>

<style scoped>
.landing-page {
  font-family: 'Segoe UI', Arial, sans-serif;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #f8fafc 0%, #e0e7ef 100%);
}
.hero {
  text-align: center;
  padding: 5rem 1rem 3rem 1rem;
  background: linear-gradient(120deg, #42b883 0%, #35495e 100%);
  color: #fff;
}
.hero h1 {
  font-size: 3rem;
  margin-bottom: 1rem;
}
.subtitle {
  font-size: 1.5rem;
  margin-bottom: 2rem;
}
.cta {
  display: inline-block;
  padding: 0.75em 2em;
  background: #fff;
  color: #42b883;
  border-radius: 2em;
  font-weight: bold;
  text-decoration: none;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
  transition: background 0.2s, color 0.2s;
}
.cta:hover {
  background: #42b883;
  color: #fff;
}
.features {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 2rem;
  padding: 3rem 1rem;
  background: #fff;
}
.feature {
  background: #f3f6fa;
  border-radius: 1em;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
  padding: 2rem;
  max-width: 300px;
  flex: 1 1 250px;
  text-align: center;
}
.feature h2 {
  margin-bottom: 0.5rem;
  color: #35495e;
}
.footer {
  text-align: center;
  padding: 2rem 1rem 1rem 1rem;
  color: #888;
  font-size: 1rem;
}
</style>
