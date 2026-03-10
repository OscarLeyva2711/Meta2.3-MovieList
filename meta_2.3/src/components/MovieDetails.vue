<script setup>
const props = defineProps({
  movie: Object
})

const emit = defineEmits(['close-details'])

const close = () => {
  emit('close-details')
}
</script>

<template>
  <v-card class="mt-6 pa-4">

    <v-card-title class="text-h5">
      {{ movie.Title }}
    </v-card-title>

    <v-row>
      <v-col cols="12" md="4">
        <v-img
          :src="movie.Poster"
          height="400"
          cover
        />
      </v-col>

      <v-col cols="12" md="8">

        <p><strong>Año:</strong> {{ movie.Year }}</p>
        <p><strong>Género:</strong> {{ movie.Genre }}</p>
        <p><strong>Director:</strong> {{ movie.Director }}</p>
        <p><strong>Actores:</strong> {{ movie.Actors }}</p>
        <p><strong>Plot:</strong> {{ movie.Plot }}</p>

        <v-btn
          class="mt-4"
          color="primary"
          @click="close"
        >
          Cerrar
        </v-btn>

      </v-col>
    </v-row>

  </v-card>
</template>