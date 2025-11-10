<script setup>
import { ref } from 'vue';

import { products } from './data';
import  Card from'./components/Card.vue';
import Parse from './components/Parse.vue';

let info  = 'My company'

let name = ref('')
let check = ref(true)
let data = products 

</script>

<template>

<router-link to = '/about'>Про нас  </router-link>
   <router-view></router-view>
 <div class = 'container' >
<Card v-for = "el in data" :item = "el"/>


 </div>
 <Parse />
</template>

<style scoped>

.container{
    max-width:900px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: center;
    gap:5px;
    flex-wrap: wrap;
}


</style>

