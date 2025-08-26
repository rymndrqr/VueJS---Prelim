<template>
  <h1>
    Hello {{ capitalizedName }}
  </h1>
  
</template>

<script setup>
import { capitalize } from './utils.js'

defineProps({
  username: {
    type: String,
    required: true
  }
})

const capitalizedName = capitalize(username)
</script>