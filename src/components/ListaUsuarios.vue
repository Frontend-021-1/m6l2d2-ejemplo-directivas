<template>
  <h2>Lista de Usuarios</h2>
  <ul v-if="usuarios.length" class="list-group">
    <!-- v-bind:key es lo mismo que :key -->
    <!-- key = permite al virtual do de vue rastrear, reutilizar y reordenar elementos cuando la data que hay detrás cambia -->
    <li v-for="usuario in usuarios" :key="usuario.id" class="list-group-item">{{ usuario.nombre }}</li>
  </ul>
  <p v-else class="text-danger">No hay usuarios en la lista</p>
</template>

<script>
export default {
  name: 'ListaUsuarios',
  props: {
    usuarios: Array
  },
  data: function () {
    return {}
  },
  // computed: {},
  //methods: {},
  // watch: {},
  // components: {},
  // mixins: [],
  // filters: {},
  // -- Lifecycle Methods
  // -- End Lifecycle Methods
}
</script>

<style scoped></style>