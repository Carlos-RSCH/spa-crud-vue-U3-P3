<template>
  <div class="bg-marino text-white min-vh-100">
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark px-3">
      <router-link class="navbar-brand" to="/">🛍️ Vue Shop</router-link>

      <div class="ms-auto d-flex gap-2">
        <router-link class="btn btn-outline-light" to="/">Inicio</router-link>
        <router-link class="btn btn-outline-light" to="/productos">Productos</router-link>
        <router-link class="btn btn-outline-light" to="/productos/crear">Crear</router-link>
        <router-link class="btn btn-light" to="/carrito">
          Carrito ({{ totalArticulos }})
        </router-link>
      </div>
    </nav>

    <main class="container mt-4">
      <router-view />
    </main>
  </div>
</template>

<script setup>
import { storeToRefs } from 'pinia'
import { useCarritoStore } from './stores/useCarritoStore'
const carrito = useCarritoStore()
const { totalArticulos } = storeToRefs(carrito)
</script>

<style scoped>
.bg-marino {
  background-color: #0b1f3a;
}
</style>