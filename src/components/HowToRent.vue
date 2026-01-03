<template>
  <section class="how">
    <h2>Cara <span>Sewa</span></h2>
    <p class="subtitle">Cuma 3 langkah gampang</p>

    <div class="steps">
      <div class="step">
        <div class="icon">📱</div>
        <h3>Pilih Laptop</h3>
        <p>Sesuaikan dengan kebutuhanmu</p>
      </div>

      <div class="line"></div>

      <div class="step">
        <div class="icon">📝</div>
        <h3>Isi Data</h3>
        <p>Proses cepat & aman</p>
      </div>

      <div class="line"></div>

      <div class="step">
        <div class="icon">🚀</div>
        <h3>Laptop Dikirim</h3>
        <p>Siap langsung dipakai</p>
      </div>
    </div>
  </section>
</template>

<script>
export default { name: 'HowToRent' }
</script>

<style scoped>
.how {
  background: radial-gradient(circle at top, #111, #000);
  color: white;
  padding: 120px 20px;
  text-align: center;
}

h2 {
  font-size: 2.8rem;
}

h2 span {
  color: #00f5d4;
}

.subtitle {
  margin-top: 12px;
  color: #aaa;
}

.steps {
  margin-top: 80px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.step {
  background: #1c1c1c;
  padding: 40px 30px;
  border-radius: 20px;
  width: 220px;
  transition: transform 0.3s, box-shadow 0.3s;
}

.step:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(0, 245, 212, 0.25);
}

.icon {
  font-size: 3rem;
  margin-bottom: 16px;
}

.step h3 {
  margin-bottom: 8px;
}

.step p {
  color: #aaa;
  font-size: 0.95rem;
}

.line {
  width: 60px;
  height: 2px;
  background: linear-gradient(to right, transparent, #00f5d4, transparent);
}

@media (max-width: 768px) {
  .steps {
    flex-direction: column;
  }

  .line {
    width: 2px;
    height: 40px;
    margin: 10px 0;
  }
}
</style>
