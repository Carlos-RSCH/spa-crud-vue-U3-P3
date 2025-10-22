<template>
  <section class="card card-oscura p-4 mt-4" v-if="producto">
    <h2 class="h5 mb-3 text-white">Editar: {{ producto.nombre }}</h2>

    <form @submit.prevent="actualizar">
      <div class="mb-3">
        <label class="form-label text-white">Nombre</label>
        <input v-model="form.nombre" class="form-control bg-dark text-white" required />
      </div>

      <div class="row mb-3">
        <div class="col-md-6">
          <label class="form-label text-white">Precio</label>
          <input v-model.number="form.precio" type="number" min="0" step="0.01" class="form-control bg-dark text-white" required />
        </div>
        <div class="col-md-6">
          <label class="form-label text-white">Stock</label>
          <input v-model.number="form.stock" type="number" min="0" step="1" class="form-control bg-dark text-white" required />
        </div>
      </div>

      <div class="mb-3">
        <label class="form-label text-white">Descripción</label>
        <textarea v-model="form.descripcion" rows="3" class="form-control bg-dark text-white"></textarea>
      </div>

      <div class="d-flex gap-2">
        <button class="btn btn-primary" type="submit">Actualizar</button>
        <router-link class="btn btn-primary" to="/productos">Cancelar</router-link>
      </div>
    </form>
  </section>

  <div v-else class="card card-oscura p-4 mt-4">
    <p class="text-light mb-0">Producto no encontrado.</p>
  </div>
</template>

<script setup>
import { computed, reactive, watchEffect } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useProductoStore } from '../stores/useProductoStore'

const route = useRoute()
const router = useRouter()
const productos = useProductoStore()

const producto = computed(() => productos.obtenerProductoPorId(route.params.id))
const form = reactive({ nombre: '', precio: 0, stock: 0, descripcion: '' })

watchEffect(() => {
  if (producto.value) {
    form.nombre = producto.value.nombre
    form.precio = producto.value.precio
    form.stock = producto.value.stock
    form.descripcion = producto.value.descripcion
  }
})

const actualizar = () => {
  productos.actualizarProducto(route.params.id, { ...form })
  router.push('/productos')
}
</script>

<style scoped>
.card-oscura {
  background-color: #123456;
  color: #ffffff;
  border-radius: 0.5rem;
  box-shadow: 0 0 8px rgba(0, 0, 0, 0.3);
}
</style>