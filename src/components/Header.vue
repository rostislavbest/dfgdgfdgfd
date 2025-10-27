<script setup>
defineProps({
    name:String,
    count:Number
})
</script>

<template>
<header>

<div class="container">

<div class="menu">
    <span>{{name}}</span>
    <nav>
        <a href="">Про нас</a>
        <a href="">Товар</a>
        <a href="">Відгуки {{ count }}</a>
    </nav>
</div>


</div>

</header>
</template>

<style scoped>
header{
    background-color: blueviolet;
}
.container{
    max-width:900px;
    margin: 0 auto;
}
.menu{
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 15px;
}
</style>
