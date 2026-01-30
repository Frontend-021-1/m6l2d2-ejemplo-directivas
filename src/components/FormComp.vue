<template>
  <form @submit.prevent="$emit('sendMsg', email, message)">
    <h2>Formulario de contacto</h2>
    <div class="input-group mb-3">
      <label for="email" class="input-group-text">Email</label>
      <input type="email" name="email" class="form-control" v-model="email">
    </div>
    <div class="input-group mb-3">
      <label for="message" class="input-group-text">Mensaje</label>
      <textarea type="email" name="email" class="form-control" v-model="message"></textarea>
    </div>
    <button class="btn btn-secondary" type="submit">Enviar</button>
  </form>

</template>

<script>
export default {
  name: 'FormComp',
  // props: {},
  data: function () {
    return {
      email: 'mail@mail.com',
      message: 'Mensaje por defecto'
    }
  },
  // computed: {},
  methods: {
  },
  // watch: {},
  // components: {},
  // mixins: [],
  // filters: {},
  // -- Lifecycle Methods
  // -- End Lifecycle Methods
}
</script>

<style scoped></style>