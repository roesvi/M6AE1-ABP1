<template>
  <div class="tabla-usuarios">
    <h2 class="text-center mb-4">Tabla de Usuarios</h2>

    <table class="table table-striped table-hover">
      <thead class="table-dark">
        <tr>
          <th>Nombre</th>
          <th>Apellido</th>
          <th>Fecha de Nacimiento</th>
          <th>Edad</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="usuario in usuarios" :key="usuario.id">
          <td>{{ usuario.nombre }}</td>
          <td>{{ usuario.apellido }}</td>
          <td>{{ formatFecha(usuario.fechaNacimiento) }}</td>
          <td>{{ calcularEdad(usuario.fechaNacimiento) }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
export default {
  name: "TablaUsuarios",
  data() {
    return {
      usuarios: [
        {
          id: 1,
          nombre: "María",
          apellido: "García",
          fechaNacimiento: "1990-05-15",
        },
        {
          id: 2,
          nombre: "Carlos",
          apellido: "Rodríguez",
          fechaNacimiento: "1985-11-23",
        },
        {
          id: 3,
          nombre: "Ana",
          apellido: "López",
          fechaNacimiento: "1995-03-08",
        },
      ],
    };
  },
  methods: {
    calcularEdad(fechaNacimiento) {
      const hoy = new Date();
      const nacimiento = new Date(fechaNacimiento);
      let edad = hoy.getFullYear() - nacimiento.getFullYear();
      const mes = hoy.getMonth() - nacimiento.getMonth();

      if (mes < 0 || (mes === 0 && hoy.getDate() < nacimiento.getDate())) {
        edad--;
      }

      return edad;
    },
    formatFecha(fecha) {
      const opciones = { year: "numeric", month: "long", day: "numeric" };
      return new Date(fecha).toLocaleDateString("es-ES", opciones);
    },
  },
};
</script>

<style scoped>
.tabla-usuarios {
  margin: 20px 0;
}

.table th {
  background-color: #42b983;
  color: white;
}

.table-hover tbody tr:hover {
  background-color: rgba(66, 185, 131, 0.1);
}
</style>
