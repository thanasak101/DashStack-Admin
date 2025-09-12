<template>
  <v-container class="shapeBg" fluid>
    <div class="imageBg"></div>
    <v-row class="fill-height rowCard" align="center" justify="center">
      <v-col cols="12" sm="10" md="12">
        <v-card elevation="0" class="card rounded-xl pa-6 pa-md-10">
          <v-card-text>
            <v-row class="mt-3">
              <v-col cols="12" class="d-flex justify-center">
                <img class="notFoundImage" :src="notFound" alt="notFound" />
              </v-col>
              <v-col cols="12" class="d-flex flex-column justify-center align-center ga-5 mt-15 mb-5">
                <span class="nunito-bold-32" style="color: #202224">Looks like you’ve got lost….</span>
                <button class="btnBackDashboard nunito-bold-20"
                  @click="$router.push({ name: 'dashboard' })">Back to Dashboard
                </button>
              </v-col>
            </v-row>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
import notFound from "@/assets/notFound.svg";
</script>

<style scoped>
.shapeBg {
  margin: 0px !important;
  padding: 0px !important;
  background: #4880ff !important;
}
.imageBg {
  width: 100%;
  height: 100vh;
  background-image: url("@/assets/shape-bg.svg");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}
.rowCard {
  margin: 0px !important;
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100vh;
  z-index: 1;
}
.card {
  width: 100%;
  max-width: 630px;
  margin: 0 auto;
}
.btnBackDashboard{
  max-width: 418px;
  width: 100%;
  height: 56px;
  background-color: #568AFF;
  color: white;
  border-radius: 8px;
}
.btnBackDashboard:hover {
  background-color: #3a6fe0;
  cursor: pointer;
}
.notFoundImage{
  max-width: 390px;
  width: 100%;
  height: auto;
}

@media (max-width: 600px) {
  .card {
    max-width: 95vw;
    padding: 16px !important;
  }
}
</style>
