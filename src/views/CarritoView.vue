<template>
  <section class="container mt-4">
    <!-- Encabezado -->
    <header class="d-flex align-items-center justify-content-between mb-3">
      <div>
        <h2 class="h5 mb-0 text-white">Carrito</h2>
        <p class="text-light mb-0">Resumen de tu pedido.</p>
      </div>
      <button
        class="btn btn-danger"
        @click="vaciar"
        :disabled="!carrito.length"
      >
        Vaciar carrito
      </button>
    </header>

    <!-- Tabla del carrito -->
    <div class="card card-oscura p-3" v-if="carrito.length">
      <table class="table table-dark table-striped align-middle">
        <thead>
          <tr>
            <th>Producto</th>
            <th class="text-end">Precio</th>
            <th class="text-end">Cantidad</th>
            <th class="text-end">Subtotal</th>
            <th class="text-end"></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="item in carrito" :key="item.id">
            <td>{{ item.nombre }}</td>
            <td class="text-end">$ {{ item.precio.toFixed(2) }}</td>
            <td class="text-end">
              <div class="d-flex justify-content-end align-items-center gap-2">
                <button class="btn btn-outline-light btn-sm" @click="decrementar(item.id)">−</button>
                <strong>{{ item.cantidad }}</strong>
                <button class="btn btn-outline-light btn-sm" @click="incrementar(item.id)">+</button>
              </div>
            </td>
            <td class="text-end">$ {{ (item.precio * item.cantidad).toFixed(2) }}</td>
            <td class="text-end">
              <button class="btn btn-outline-danger btn-sm" @click="eliminar(item.id)">Eliminar</button>
            </td>
          </tr>
        </tbody>
        <tfoot>
          <tr>
            <td><strong>Totales</strong></td>
            <td class="text-end"><strong>—</strong></td>
            <td class="text-end"><strong>{{ totalArticulos }}</strong></td>
            <td class="text-end"><strong>$ {{ totalPrecio.toFixed(2) }}</strong></td>
            <td></td>
          </tr>
        </tfoot>
      </table>
    </div>

    <!-- Mensaje si el carrito está vacío -->
    <div v-else class="card card-oscura p-4">
      <p class="text-light mb-0">Tu carrito está vacío.</p>
    </div>
  </section>
</template>

<script setup>
import { storeToRefs } from 'pinia'
import { useCarritoStore } from '../stores/useCarritoStore'
import { useProductoStore } from '../stores/useProductoStore'

const carritoStore = useCarritoStore()
const productosStore = useProductoStore()

const { carrito, totalArticulos, totalPrecio } = storeToRefs(carritoStore)

const eliminar = (id) => carritoStore.eliminarDelCarrito(id)
const vaciar = () => carritoStore.vaciarCarrito()
const decrementar = (id) => carritoStore.decrementarCantidad(id)
const incrementar = (id) => {
  const p = productosStore.obtenerProductoPorId(id)
  if (p) carritoStore.agregarAlCarrito(p)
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