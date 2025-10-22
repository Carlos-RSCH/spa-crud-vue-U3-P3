<template>
  <section class="card card-oscura p-4 mt-4">
    <h2 class="h5 mb-3 text-white">Crear producto</h2>

    <form @submit.prevent="guardar">
      <div class="mb-3">
        <label class="form-label text-white">Nombre</label>
        <input
          v-model="form.nombre"
          class="form-control bg-dark text-white"
          required
          placeholder="Ej. Teclado 60%"
        />
      </div>

      <div class="row mb-3">
        <div class="col-md-6">
          <label class="form-label text-white">Precio</label>
          <input
            v-model.number="form.precio"
            type="number"
            min="0"
            step="0.01"
            class="form-control bg-dark text-white"
            required
            placeholder="0.00"
          />
        </div>
        <div class="col-md-6">
          <label class="form-label text-white">Stock</label>
          <input
            v-model.number="form.stock"
            type="number"
            min="0"
            step="1"
            class="form-control bg-dark text-white"
            required
            placeholder="0"
          />
        </div>
      </div>

      <div class="mb-3">
        <label class="form-label text-white">Descripción</label>
        <textarea
          v-model="form.descripcion"
          rows="3"
          class="form-control bg-dark text-white"
          placeholder="Detalles, materiales, etc."
        ></textarea>
      </div>

      <div class="d-flex gap-2">
        <button class="btn btn-primary" type="submit">Guardar</button>
        <router-link class="btn btn-primary" to="/productos">Cancelar</router-link>
      </div>
    </form>
  </section>
</template>

<script setup>
import { reactive } from 'vue'
import { useRouter } from 'vue-router'
import { useProductoStore } from '../stores/useProductoStore'

const router = useRouter()
const productos = useProductoStore()

const form = reactive({ nombre: '', precio: 0, stock: 0, descripcion: '' })

const guardar = () => {
  productos.crearProducto({ ...form })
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