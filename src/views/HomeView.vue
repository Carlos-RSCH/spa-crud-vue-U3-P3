<template>
  <section class="container mt-4">
    <!-- Hero principal -->
    <div class="card card-oscura p-4 mb-4 border-0 shadow-sm">
      <span class="badge bg-secondary mb-2">Proyecto • Vue 3 + Pinia + Router</span>
      <h1 class="h3 text-white">CRUD de Productos y Carrito Global</h1>
      <p class="text-light">
        Single Page Application con estado global administrado con Pinia y navegación con Vue Router.
        Incluye persistencia de carrito en localStorage y un diseño moderno.
      </p>
      <div class="d-flex gap-2 flex-wrap mt-3">
        <router-link class="btn btn-primary" to="/productos">Ver productos</router-link>
        <router-link class="btn btn-primary" to="/productos/crear">Crear producto</router-link>
        <router-link class="btn btn-primary" to="/carrito">Ir al carrito</router-link>
      </div>
    </div>

    <!-- Integrantes del equipo -->
    <div class="card card-oscura p-4">
      <h2 class="h5 mb-3 text-white">Integrantes del equipo</h2>
      <div class="d-grid gap-3">
        <article class="d-flex align-items-center gap-3 border rounded p-3 bg-dark text-white">
          <div class="bg-primary text-white rounded-circle d-flex justify-content-center align-items-center" style="width:40px; height:40px;">A</div>
          <div>
            <strong>Abner Moises Sarmiento Valencia</strong>
            <p class="text-light mb-0">Líder de proyecto / Frontend</p>
          </div>
        </article>
        <article class="d-flex align-items-center gap-3 border rounded p-3 bg-dark text-white">
          <div class="bg-success text-white rounded-circle d-flex justify-content-center align-items-center" style="width:40px; height:40px;">C</div>
          <div>
            <strong>Carlos Roberto Silva Chacón</strong>
            <p class="text-light mb-0">Gestión de estado / QA</p>
          </div>
        </article>
        <article class="d-flex align-items-center gap-3 border rounded p-3 bg-dark text-white">
          <div class="bg-warning text-dark rounded-circle d-flex justify-content-center align-items-center" style="width:40px; height:40px;">M</div>
          <div>
            <strong>Miriam Vázquez Guzmán</strong>
            <p class="text-light mb-0">Ruteo / Documentación</p>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.card-oscura {
  background-color: #123456; /* Azul oscuro complementario */
  color: #ffffff;
  border-radius: 0.5rem;
  box-shadow: 0 0 8px rgba(0, 0, 0, 0.3);
}
</style>