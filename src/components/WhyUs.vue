<template>
  <section class="why">
    <h2>Kenapa Sewa di <span>Kami?</span></h2>

    <div class="cards">
      <div class="card">
        <div class="icon">⚡</div>
        <h3>Proses Cepat</h3>
        <p>Booking laptop cuma hitungan menit.</p>
      </div>

      <div class="card">
        <div class="icon">💻</div>
        <h3>Laptop Siap Pakai</h3>
        <p>Sudah install software penting.</p>
      </div>

      <div class="card">
        <div class="icon">🔒</div>
        <h3>Aman & Terpercaya</h3>
        <p>Unit dicek & dirawat rutin.</p>
      </div>
    </div>
  </section>
</template>

<script>
export default { name: 'WhyUs' }
</script>

<style scoped>
.why {
  background: #0f0f0f;
  color: white;
  padding: 100px 20px;
  text-align: center;
}

h2 {
  font-size: 2.5rem;
  margin-bottom: 60px;
}

h2 span {
  color: #00f5d4;
}

.cards {
  max-width: 1100px;
  margin: auto;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.card {
  background: #1c1c1c;
  padding: 40px 30px;
  border-radius: 16px;
  transition: transform 0.3s, box-shadow 0.3s;
}

.card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(0, 245, 212, 0.2);
}

.icon {
  font-size: 3rem;
  margin-bottom: 20px;
}

p {
  color: #aaa;
}

@media (max-width: 768px) {
  .cards {
    grid-template-columns: 1fr;
  }
}
</style>
