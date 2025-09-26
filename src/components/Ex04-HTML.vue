<!--SCRIPTS-->
<script setup>
    // Variável
    let texto = '<p style="color:red"> Aprendendo a diretiva v-html</p>';
</script>

<!--HTML-->
<template>
    <div v-html="texto"></div>

    <div style="color: purple">{{ texto }}</div>
</template>