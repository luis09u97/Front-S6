<template>
  <div class="app-container">
    <h1 class="title">LOJA VIRTUAL</h1>
    <button class="btn-add" @click="adicionarProduto">ADICIONAR PRODUTO</button>
    <ShoppingCart />
  </div>
</template>

<script setup>
import { useStore } from 'vuex'
import ShoppingCart from './components/ShoppingCart.vue'

const store = useStore()

const adicionarProduto = () => {
  const produto = {
    name: 'Produto Exemplo',
    price: 99.90
  }
  store.dispatch('addToCart', produto)
}
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  background: #0a0a0f;
  padding: 2rem;
  font-family: 'Orbitron', sans-serif;
}

.title {
  text-align: center;
  color: #00f0ff;
  text-shadow: 0 0 10px #00f0ff, 0 0 20px #00f0ff, 0 0 30px #00f0ff;
  font-size: 2.5rem;
  margin-bottom: 2rem;
}

.btn-add {
  display: block;
  margin: 0 auto 2rem;
  padding: 1rem 2rem;
  font-size: 1.2rem;
  font-family: 'Orbitron', sans-serif;
  color: #fff;
  background: linear-gradient(45deg, #6a00ff, #00b4ff);
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 0 15px #6a00ff, 0 0 30px #00b4ff;
}

.btn-add:hover {
  transform: scale(1.05);
  box-shadow: 0 0 25px #6a00ff, 0 0 40px #00b4ff;
}
</style>