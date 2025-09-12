<template>
  <v-container class="shapeBg" fluid>
    <div class="imageBg"></div>
    <v-row class="fill-height rowCard" align="center" justify="center">
      <v-col cols="12" sm="10" md="12">
        <v-card elevation="0" class="card rounded-xl pa-6 pa-md-10">
          <v-card-title
            class="nunito-bold-32 text-center"
            style="color: #202224"
          >
            Create an Account
          </v-card-title>
          <v-card-subtitle class="nunito-semibold-18 text-center">
            Create a account to continue
          </v-card-subtitle>
          <v-card-text>
            <v-row class="mt-3">
              <v-col cols="12">
                <div class="pb-3">
                  <span class="nunito-semibold-18 styleTxt"
                    >Email address:</span
                  >
                </div>
                <v-text-field
                  density="comfortable"
                  placeholder="esteban_schiller@gmail.com"
                  variant="outlined"
                  rounded="lg"
                  clearable
                ></v-text-field>
              </v-col>
              <v-col cols="12">
                <div class="pb-3">
                  <span class="nunito-semibold-18 styleTxt"
                    >Username</span
                  >
                </div>
                <v-text-field
                  density="comfortable"
                  placeholder="Username"
                  variant="outlined"
                  rounded="lg"
                  clearable
                ></v-text-field>
              </v-col>
              <v-col cols="12">
                <div class="d-flex justify-space-between pb-3">
                  <span class="nunito-semibold-18 styleTxt">Password</span>
                  <span class="nunito-semibold-18 styleTxt"
                    >Forget Password?</span
                  >
                </div>
                <v-text-field
                  type="password"
                  density="comfortable"
                  variant="outlined"
                  rounded="lg"
                  clearable
                  hide-details="auto"
                ></v-text-field>
                <v-checkbox color="#568AFF">
                  <template #label>
                    <span class="nunito-semibold-18 styleTxt">I accept terms and conditions</span>
                  </template>
                </v-checkbox>
              </v-col>
              <v-col cols="12">
                <v-btn size="x-large" block color="#568AFF" rounded="lg"
                  >Sign Up</v-btn
                >
                <div class="d-flex flex-xs-columns flex-row justify-center mt-3 ga-2">
                  <span class="nunito-semibold-18 styleTxt text-shadow"
                    >Already have an account?</span
                  >
                  <span class="nunito-bold-18 txtCreateAccount text-shadow"
                    @click="$router.push('/')">Login</span
                  >
                </div>
              </v-col>
            </v-row>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup></script>

<style scoped>
.shapeBg {
  margin: 0px !important;
  padding: 0px !important;
  background: #4880ff !important;
}
.imageBg {
  width: 100%;
  height: 110vh;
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
.styleTxt {
  color: #202224;
  opacity: 0.6;
}
.txtCreateAccount {
  color: #568aff;
  cursor: pointer;
  text-decoration: underline;
}
.text-shadow {
  text-shadow: 0px 4px 4px rgba(0, 0, 0, 0.25);
}

@media (max-width: 425px) {
  :deep(.d-flex.flex-xs-columns) {
    flex-direction: column !important;
    align-items: center;
    gap: 8px;
  }
}

@media (max-width: 600px) {
  .card {
    max-width: 95vw;
    padding: 16px !important;
  }
}
</style>
