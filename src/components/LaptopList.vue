<template>
  <section class="laptops">
    <h2>Pilihan <span>Laptop</span></h2>

    <div class="list">
      <div class="item" v-for="l in laptops" :key="l.id">
        <h3>{{ l.name }}</h3>
        <p>{{ l.spec }}</p>
        <strong>{{ l.price }}/hari</strong>
        <button>Sewa Sekarang</button>
      </div>
    </div>
  </section>
</template>

<script setup>
const laptops = [
  { id: 1, name: 'Laptop Office', spec: 'i5 • 8GB • SSD', price: '50K' },
  { id: 2, name: 'Laptop Design', spec: 'i7 • 16GB • SSD', price: '80K' },
  { id: 3, name: 'Laptop Gaming', spec: 'Ryzen 7 • RTX • 16GB', price: '120K' },
]
</script>

<style scoped>
.laptops {
  background: #121212;
  color: white;
  padding: 100px 20px;
  text-align: center;
}

h2 span {
  color: #00f5d4;
}

.list {
  max-width: 1100px;
  margin: 60px auto 0;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.item {
  background: #1e1e1e;
  padding: 30px;
  border-radius: 16px;
}

strong {
  display: block;
  margin: 20px 0;
  color: #00f5d4;
}

button {
  background: #00f5d4;
  border: none;
  padding: 10px 24px;
  border-radius: 999px;
  cursor: pointer;
}

@media (max-width: 768px) {
  .list {
    grid-template-columns: 1fr;
  }
}
</style>
