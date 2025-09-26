<!--SCRIPT-->
<script setup>
    // Vetor
    let nomes = ['Alice', 'Bruna', 'Caio', 'Helen', 'Roberto'];
</script>

<!--HTML-->
<template>
    <ul>
        <li v-for="nome in nomes">{{ nome }}</li>
    </ul>
</template>