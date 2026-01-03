<script setup>
  import { RouterLink, RouterView } from 'vue-router';
</script>
<template>
  <div class="p-5 m-auto rounded-md black mt-5 text-center justify-between bg-red-700">
    <RouterLink :to="{name: 'home'}" class ="text-white text-xl ">Home</RouterLink>
    <RouterLink :to="{name: 'about'}" class ="text-white text-xl ml-4">About</RouterLink>
  </div>
  <div>
    <RouterView/>
  </div>
</template>
 