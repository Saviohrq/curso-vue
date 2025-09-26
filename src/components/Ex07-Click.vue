<!--SCRIP-->
<script setup>

 // Função
 function message(){
    alert('Trabalhando com eventos de clique!')
 }
</script>

<!--HTML-->
<template>
    <button @click="message">Clique aqui!</button>
</template>