<script setup lang="ts">
</script>

<template>
  <v-app>
    <v-app-bar flat height="90">
      <v-container class="d-flex justify-center">
        <v-row class="d-flex justify-center">
          <v-col cols="12" xl="5" lg="8" class="d-flex justify-center flex-wrap">
            <NuxtLink to="/" class="px-4 nav-btn">
              DocumentFill
            </NuxtLink>
            <NuxtLink to="/" class="px-4 nav-btn">
              Войти
            </NuxtLink>
            <NuxtLink to="/" class="px-4 nav-btn">
              Регистрация
            </NuxtLink>
          </v-col>
        </v-row>
      </v-container>
    </v-app-bar>

    <v-main>
      <slot />
    </v-main>

    <Footer />
  </v-app>
</template>

<style scoped lang="scss">

.nav-btn {
  // border: 1px solid #000;
  padding: 6px;
  border-radius: 32px;
  margin: 0 8px;
}

.nav-btn:hover {
  background-color: #5c8fd9 !important;
  color: white !important;
}
</style>