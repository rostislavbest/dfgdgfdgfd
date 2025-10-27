<script setup>
import { ref } from 'vue';
import Header from './components/Header.vue';
let info  = 'My company'
let clicks = ref(0)
</script>

<template>

  <Header :name = "info" :count = "clicks" />
   
 <h1>Привіт</h1>
 <button @click="clicks +=1" >Додати відгук</button>
</template>

<style scoped>

</style>
