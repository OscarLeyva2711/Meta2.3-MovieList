<script setup>
const props = defineProps({
  movies: Array
})

const emit = defineEmits(['select-movie'])

const selectMovie = (id) => {
  emit('select-movie', id)
}
</script>

<template>
  <div>
    <h2 class="text-h5 mb-4">Resultados</h2>

    <v-row>
      <v-col
        v-for="movie in movies"
        :key="movie.imdbID"
        cols="12"
        sm="6"
        md="4"
      >
        <v-card
          class="pa-2"
          @click="selectMovie(movie.imdbID)"
        >
          <v-img
            :src="movie.Poster"
            height="300"
            cover
          />

          <v-card-title>
            {{ movie.Title }}
          </v-card-title>

          <v-card-subtitle>
            {{ movie.Year }}
          </v-card-subtitle>

        </v-card>
      </v-col>
    </v-row>
  </div>
</template>