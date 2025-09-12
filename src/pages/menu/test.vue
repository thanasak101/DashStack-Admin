<route lang="yaml">
  name: test
  path: /test/:id
  meta:
    layout: main
</route>

<template>
  <div>test</div>
</template>

<script setup>
import { useRoute } from 'vue-router'
const route = useRoute()
console.log(route.params.id) // Access query parameters here
</script>

<style>

</style>
