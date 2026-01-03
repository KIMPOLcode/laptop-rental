<template>
  <section class="cta">
    <div class="content">
      <h2>Siap Sewa Laptop Sekarang?</h2>
      <p>Tanpa ribet, harga bersahabat, proses cepat.</p>
      <button>Mulai Sewa</button>
    </div>
  </section>
</template>

<script>
export default { name: 'CTA' }
</script>

<style scoped>
.cta {
  background: linear-gradient(135deg, #00f5d4, #00d9c0);
  padding: 120px 20px;
  text-align: center;
}

.content {
  max-width: 600px;
  margin: auto;
}

h2 {
  font-size: 2.6rem;
  color: #000;
}

p {
  margin-top: 12px;
  color: #003d36;
}

button {
  margin-top: 40px;
  padding: 16px 42px;
  border-radius: 999px;
  border: none;
  background: black;
  color: white;
  font-size: 1rem;
  cursor: pointer;
  transition: transform 0.3s, box-shadow 0.3s;
}

button:hover {
  transform: translateY(-4px) scale(1.05);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
}
</style>
