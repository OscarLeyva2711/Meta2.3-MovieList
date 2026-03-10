<script setup>
const props = defineProps({
  loading: Boolean
})
</script>

<template>
  <div v-if="loading" class="text-center my-6">
    <v-progress-circular
      indeterminate
      color="primary"
      size="60"
    />
  </div>
</template>