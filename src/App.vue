<script>
import ListaUsuarios from './components/ListaUsuarios.vue';
import FormComp from './components/FormComp.vue';

export default {
  data() {
    return {
      usuarios: [
        { id: 1, nombre: 'Ana', edad: 28 },
        { id: 2, nombre: 'Luis', edad: 34 },
        { id: 3, nombre: 'María', edad: 22 },
        { id: 4, nombre: 'Carlos', edad: 45 }
      ],
      muestraDiv: true
    }
  },
  components: {
    ListaUsuarios,
    FormComp
  },
  methods: {
    enviarMensaje(email, message) {
      console.log(`Usuario: ${email} escribió un mensaje`)
      console.log(message)
    },

    crearAlert() {
      alert('Mensaje para ti')
    },

    alertPadre() {
      alert('Has hecho click en el PADRE')
    },
    alertHijo() {
      alert('Has hecho alert en el HIJO')
    }
  }
}
</script>

<template>
  <main class="container">
    <section>
      <!-- <ListaUsuarios :usuarios /> -->
      <ListaUsuarios :usuarios="usuarios" />
    </section>

    <section class="my-4">
      <FormComp @sendMsg="enviarMensaje" />
    </section>

    <section>
      <h2>Usando modificador Once</h2>
      <!-- <button class="btn btn-success" @click.once="crearAlert">Funciona solo una vez</button> -->
      <button class="btn btn-success" v-on:click.once="crearAlert">Funciona solo una vez</button>
    </section>

    <section class="my-4">
      <h2>Usando Stop Propagation</h2>
      <p>Método evita que el evento se propague hacia los elementos padres</p>
      <div id="padre" @click="alertPadre"> Padre
        <!-- Para evitar efecto Bubbling -->
        <div id="hijo" @click.stop="alertHijo">
          Hijo
        </div>
      </div>
    </section>

    <section class="my-4">
      <h2>Usando v-show</h2>
      <p>Funciona dándole la propiedad CSS display a un elemento utilizando estilos en línea</p>
      <div v-show="muestraDiv">
        <h4>¿Me muestro?</h4>
      </div>

      <button class="btn btn-primary" @click="muestraDiv = !muestraDiv">Jugar con el div</button>
    </section>
  </main>
</template>

<style scoped>
#padre {
  width: 200px;
  height: 200px;
  background-color: lightblue;
  display: flex;
  justify-content: center;
  align-items: center;
  border-radius: 5px;
}

#hijo {
  width: 100px;
  height: 100px;
  background-color: lightcoral;
  border-radius: 5px;
}
</style>
