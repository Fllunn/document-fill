<script setup lang="ts"></script>
<template>
  <v-row>
    <v-col class="full-height-block" cols="12">
      <v-img src=" /images/first-section.png" class="h-100 d-flex justify-center align-center" draggable="false" cover>
        <v-row class="d-flex justify-center align-center">
          <v-col cols="12" class="d-flex justify-center align-center px-8 py-4">
            <v-img src="/icons/logo.png" height="64px" draggable="false" class="user-select-none"></v-img>
          </v-col>
          <v-col cols="12" class="d-flex justify-center align-center">
            <v-col cols="8" class="text-center">
              <h1>
                Автоматизация документов
                <br>
                без головной боли
              </h1>
              <h2>
                <br>
                Создавайте, заполняйте и управляйте шаблонами документов с помощью умной автоматизации. Экономьте часы рутинной работы каждый день
              </h2>
            </v-col>  
          </v-col>
          <v-col cols="12" class="d-flex justify-center align-center mt-8">
            <v-btn color="primary" class="btn-autorize ml-4">
              Создать аккаунт
            </v-btn>
              
            <!-- <v-btn outlined color="primary" class="btn-autorize ml-4">
              Войти
            </v-btn> -->
          </v-col>
        </v-row>
      </v-img>
    </v-col>

    <v-col cols="12">
      <v-row class="d-flex justify-center align-center">
        <v-col cols="8" class="d-flex justify-center align-center py-8">
          <h1>
            Почему DocumentFill?
          </h1>
        </v-col>
        <v-col cols="12" class="d-flex justify-center align-center">
          <v-col class="d-flex justify-center align-center px-4">
            <h2>
              Причина1. Lorem ipsum dolor sit amet, consectetur adipisicing elit. Accusantium quas corporis quidem deserunt eaque explicabo laborum magni. Dolores tempora, repellat omnis excepturi impedit dolore mollitia dicta. Ut deserunt velit fuga.
            </h2>
          </v-col>
          <v-col class="d-flex justify-center align-center">
            <h2>
              Причина2. Lorem ipsum dolor sit amet consectetur, adipisicing elit. Quasi et nulla minima ullam impedit, quisquam deleniti reprehenderit id, expedita facere quae repudiandae ad similique natus minus recusandae, repellat molestiae eveniet.
            </h2>
          </v-col>
          <v-col class="d-flex justify-center align-center">
            <h2>
              Причина3. Lorem ipsum dolor sit, amet consectetur adipisicing elit. Tempore, cupiditate dolorem aliquid commodi veritatis nulla. Ipsam modi sequi eaque enim amet sunt est? Impedit itaque quaerat placeat modi animi rem.
            </h2>
          </v-col>
        </v-col>
      </v-row>
    </v-col>

  </v-row>
</template>
<style scoped lang="scss">
.full-height-block {
  height: calc(100vh - 90px);
}

.user-select-none {
  user-select: none;
}

.btn-autorize {
  transition: 0.25s;
  border-radius: 32px !important;
  // width: 300px !important;
  // background-color: #5c8fd9 !important;
  // color: white !important;
  font-size: clamp(1rem, 0.7rem + 1.2vw, 1.5rem); // h3
}

.btn-autorize:hover {
  background-color: #5c8fd9 !important;
  color: white !important;
}
</style>