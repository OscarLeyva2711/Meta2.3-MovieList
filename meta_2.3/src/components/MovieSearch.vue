<template>
  <v-card class="pa-4">
    <v-card-title>Buscar Películas</v-card-title>

    <v-text-field
      v-model="query"
      label="Título de la película"
      prepend-icon="mdi-movie-search"
      class="mb-3"
    ></v-text-field>

    <v-select
      v-model="type"
      :items="types"
      label="Tipo"
      class="mb-3"
    ></v-select>

    <v-text-field
      v-model="year"
      label="Año"
      type="number"
      class="mb-3"
    ></v-text-field>

    <v-card-actions>
      <v-btn color="primary" @click="searchMovies">
        Buscar
      </v-btn>

      <v-btn color="secondary" @click="clearResults">
        Limpiar
      </v-btn>
    </v-card-actions>
  </v-card>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['search-movies', 'clear-results'])

const query = ref('')
const type = ref('movie')
const year = ref('')

const types = [
  'movie',
  'series',
  'episode'
]

const searchMovies = () => {
  if (!query.value) return

  emit('search-movies', {
    query: query.value,
    type: type.value,
    year: year.value
  })
}

const clearResults = () => {
  query.value = ''
  type.value = 'movie'
  year.value = ''

  emit('clear-results')
}
</script>