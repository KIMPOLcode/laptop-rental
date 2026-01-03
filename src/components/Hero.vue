<template>
  <section class="hero">
    <div class="hero-content">
      <div class="text">
        <h1>
          Sewa Laptop Cepat & Aman
          <span>Untuk Gen Z</span>
        </h1>

        <p>
          Butuh laptop buat kuliah, kerja, atau ngonten?
          Kami sediain laptop siap pakai, harga santai.
        </p>

        <div class="actions">
          <button class="primary">Lihat Laptop</button>
          <button class="secondary">Sewa Sekarang</button>
        </div>
      </div>

      <div class="visual">💻</div>
    </div>
  </section>
</template>

<script>
export default { name: 'Hero' }
</script>

<style scoped>
.hero {
  min-height: 100vh;
  background: linear-gradient(135deg, #0f0f0f, #1c1c1c);
  display: flex;
  align-items: center;
  color: white;
}

.hero-content {
  max-width: 1100px;
  margin: auto;
  padding: 40px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
}

h1 {
  font-size: 3rem;
}

h1 span {
  display: block;
  color: #00f5d4;
}

p {
  margin-top: 16px;
  color: #ccc;
}

.actions {
  margin-top: 32px;
  display: flex;
  gap: 16px;
}

button {
  padding: 12px 28px;
  border-radius: 999px;
  cursor: pointer;
  border: none;
}

.primary {
  background: #00f5d4;
  color: black;
}

.secondary {
  background: transparent;
  color: white;
  border: 1px solid white;
}

.visual {
  font-size: 8rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

@media (max-width: 768px) {
  .hero-content {
    grid-template-columns: 1fr;
    text-align: center;
  }

  .actions {
    justify-content: center;
  }
}
</style>
