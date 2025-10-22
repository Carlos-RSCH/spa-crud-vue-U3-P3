<template>
  <div class="card card-oscura p-3 mb-3">
    <div class="d-flex justify-content-between align-items-center mb-2">
      <h5 class="mb-0 text-white">{{ producto.nombre }}</h5>
      <span class="badge bg-secondary">Stock: {{ producto.stock }}</span>
    </div>
    <p class="text-light" style="min-height:40px;">{{ producto.descripcion }}</p>
    <div class="d-flex justify-content-between align-items-center mt-3">
      <strong>$ {{ producto.precio.toFixed(2) }}</strong>
      <div class="btn-group">
        <router-link class="btn btn-primary btn-sm" :to="`/productos/${producto.id}`">Editar</router-link>
        <button class="btn btn-outline-danger btn-sm" @click="$emit('eliminar', producto.id)">Eliminar</button>
        <button class="btn btn-primary btn-sm" @click="$emit('agregar', producto)">Agregar</button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({ producto: { type: Object, required: true } })
defineEmits(['eliminar', 'agregar'])
</script>

<style scoped>
.card-oscura {
  background-color: #123456; 
  color: #ffffff;
  border: none;
  box-shadow: 0 0 8px rgba(0, 0, 0, 0.3);
  border-radius: 0.5rem;
}
</style>