<route lang="yaml">
meta:
  layout: layoutTest
  name: test
  bgColor: yellow
</route>

<template>
  <div>Admin Page Content</div>
  <v-btn @click="$router.push('/')" class="mb-4" color="primary" variant="tonal">
    back to login
  </v-btn>
</template>
