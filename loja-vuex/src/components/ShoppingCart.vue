<template>
  <div class="cart-container">
    <h2 class="cart-title">CARRINHO DE COMPRAS</h2>
    <p class="cart-count">Total de itens: {{ cartItemCount }}</p>
    <ul class="cart-list">
      <li class="cart-item" v-for="(item, index) in cart" :key="index">
        <span class="item-name">{{ item.name }}</span>
        <span class="item-price">R$ {{ item.price.toFixed(2) }}</span>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useStore } from 'vuex'

const store = useStore()

const cart = computed(() => store.state.cart)
const cartItemCount = computed(() => store.getters.cartItemCount)
</script>

<style scoped>
.cart-container {
  max-width: 600px;
  margin: 0 auto;
  padding: 2rem;
  background: rgba(20, 20, 40, 0.8);
  border: 1px solid #6a00ff;
  border-radius: 12px;
  box-shadow: 0 0 20px #6a00ff, inset 0 0 20px rgba(106, 0, 255, 0.2);
}

.cart-title {
  text-align: center;
  color: #bd00ff;
  text-shadow: 0 0 10px #bd00ff, 0 0 20px #bd00ff;
  font-size: 1.8rem;
  margin-bottom: 1rem;
}

.cart-count {
  text-align: center;
  color: #00f0ff;
  font-size: 1.2rem;
  margin-bottom: 1.5rem;
  text-shadow: 0 0 5px #00f0ff;
}

.cart-list {
  list-style: none;
  padding: 0;
}

.cart-item {
  display: flex;
  justify-content: space-between;
  padding: 1rem;
  margin-bottom: 0.8rem;
  background: rgba(30, 30, 60, 0.6);
  border: 1px solid #00b4ff;
  border-radius: 8px;
  color: #fff;
  box-shadow: 0 0 10px rgba(0, 180, 255, 0.3);
}

.item-name {
  font-size: 1.1rem;
}

.item-price {
  font-size: 1.1rem;
  color: #00f0ff;
  text-shadow: 0 0 5px #00f0ff;
}
</style>