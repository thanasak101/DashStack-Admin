<template>
  <v-app id="inspire">
    <v-navigation-drawer v-model="drawer">
      <v-list>
        <v-list-item v-for="(item, index) in items" :key="index" :to="item.to">
          <template #prepend>
            <v-icon>{{ item.icon }}</v-icon>
          </template>
          <template #title>
            <v-list-item-title>{{ item.title }}</v-list-item-title>
          </template>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-app-bar>
      <v-app-bar-nav-icon @click="drawer = !drawer"> </v-app-bar-nav-icon>

      <v-app-bar-title>
        <v-row>
          <v-col cols="4">
            <v-text-field
              v-model="search"
              label="Search"
              prepend-inner-icon="mdi-magnify"
              variant="outlined"
              hide-details
              single-line
              density="compact"
              rounded="pill"
              class="textField-regular-14"
            ></v-text-field>
          </v-col>
        </v-row>
      </v-app-bar-title>
    </v-app-bar>

    <v-main>
      <router-view />
    </v-main>
  </v-app>
</template>

<script setup>
import { ref } from "vue";

const drawer = ref(true);
const items = ref([
  { title: "Home", icon: "mdi-home", to: "/" },
  { title: "About", icon: "mdi-information", to: "/about" },
  { title: "Contact", icon: "mdi-phone", to: "/contact" },
]);

const search = ref("");
</script>

<style scoped lang="scss">
</style>
