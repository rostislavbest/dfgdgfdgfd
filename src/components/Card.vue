<script setup>
defineProps({
    item:Object
})
</script>

<template>
<div class = 'card'>
<img :src="item.image" alt="">
<h3>Name: {{ item.name }}</h3>
<p>Price: {{ item.price }}</p>
</div>




</template>
<style scoped >
.card{
    width:calc( 890px / 3);
    height: 350px;
    position: relative;
    background-color: orange;
}
img{
    width:100%;
    height: 230px;
}
h3,p{
    text-align: center;
}
</style>